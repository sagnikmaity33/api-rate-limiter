# 🛡️ Distributed API Rate Limiter & Policy Enforcement Engine

### A security-first, rule-driven request governance system on Spring Boot + Redis + PostgreSQL

> **One-line pitch:** A stateless, horizontally scalable edge that decides in a single atomic step whether a request is *trusted*, *throttled*, or *denied* — before it ever reaches your application or database.

---

## Table of Contents

1. [Why this project matters for a security company](#1-why-this-project-matters-for-a-security-company)
2. [Executive summary](#2-executive-summary)
3. [Threat model](#3-threat-model)
4. [High-level architecture](#4-high-level-architecture)
5. [End-to-end request lifecycle (the real flow)](#5-end-to-end-request-lifecycle-the-real-flow)
6. [Module-by-module deep dive](#6-module-by-module-deep-dive)
7. [The token bucket algorithm (math + intuition)](#7-the-token-bucket-algorithm-math--intuition)
8. [Redis + Lua atomicity (the heart of correctness)](#8-redis--lua-atomicity-the-heart-of-correctness)
9. [Resilience: circuit breaker + database fallback](#9-resilience-circuit-breaker--database-fallback)
10. [Tier & subscription management](#10-tier--subscription-management)
11. [Data model](#11-data-model)
12. [Observability & analytics](#12-observability--analytics)
13. [Admin APIs](#13-admin-apis)
14. [Concurrency & failure analysis](#14-concurrency--failure-analysis)
15. [Security hardening analysis](#15-security-hardening-analysis)
16. [Implementation status: implemented vs. designed](#16-implementation-status-implemented-vs-designed)
17. [Known limitations & fixes before a demo](#17-known-limitations--fixes-before-a-demo)
18. [Deployment](#18-deployment)
19. [How to run & demo script](#19-how-to-run--demo-script)
20. [Interview Q&A (deep answers)](#20-interview-qa-deep-answers)
21. [Glossary](#21-glossary)

---

## 1. Why this project matters for a security company

Rate limiting is usually explained as a "performance" feature. In a security context it is a **control plane for abuse**:

| Security problem | How this system addresses it |
|---|---|
| Credential stuffing / brute force | Per-identity request caps stop spray attempts at the edge |
| API scraping / enumeration | Per-endpoint caps and burst windows slow data harvesting |
| Cost-based DoS (expensive AI/compute endpoints) | Endpoint-aware budgets (design) protect backend economics |
| Multi-tenant fairness / noisy neighbor | Per-tier quotas isolate tenants from each other |
| Distributed counting race | Atomic Lua accounting prevents "race the limiter" bypasses |
| Infrastructure outage abuse | Fail towards the **database** (still enforce) instead of failing open |
| Forensic accountability | Every decision is logged for analytics and post-incident review |

The valuable part in an interview is not "I built a rate limiter". It is **"I understand the adversary model, where the trust boundaries are, and why each design choice is safe under concurrency and failure."** This document is written to give you exactly that.

---

## 2. Executive summary

The system is an **edge filter** (`OncePerRequestFilter`) that, for every inbound request:

1. Resolves an **identity** (currently the client IP).
2. Loads the identity's **subscription tier**.
3. Builds an immutable **`RequestContext`**.
4. Runs a chain of **`RateLimitRule`s** (a composable policy engine).
5. Each applicable rule **atomically consumes a token** from a **Redis token bucket** (Lua). If Redis is down, a **Resilience4j circuit breaker** routes consumption to a **PostgreSQL fallback** protected by **pessimistic row locks**.
6. On deny → `429 Too Many Requests`. On allow → logs the decision and continues.

Core properties:

- **Stateless app** → scale horizontally behind a load balancer; all shared state lives in Redis/Postgres.
- **No database in the hot path** for the primary limiter → Redis only.
- **Atomicity over cleverness** → one Lua script does read-refill-check-decrement-write.
- **Composition over conditionals** → new policy = new `RateLimitRule` bean, zero edits to existing logic.
- **Graceful degradation** → Redis failure does not disable protection; it degrades to a slower, locked DB path.

---

## 3. Threat model

### Assets to protect
- **Availability** of the API and backend services.
- **Compute/cost budget** (expensive endpoints, AI, report generation).
- **Fairness** across tenants (no single tenant starves others).
- **The database** itself (keep expensive operations off the hot path).

### Adversaries
| Adversary | Goal | Primary control |
|---|---|---|
| Anonymous external attacker | Exhaust API / cause DoS | IP burst + time-window buckets |
| Authenticated low-tier tenant | Exceed purchased quota | Tier-based capacity |
| Credential stuffing bot | High request rate from one origin | Burst caps, (planned) strike-based circuit |
| Data scraper | Enumerate endpoints slowly/fast | Per-endpoint caps, burst windows |
| Compromised API key | Abuse a trusted identity | Per-identity caps + revocable access control |
| Insider / misconfiguration | Bypass limits | Deny-first blacklist, audit logs |

### Trust boundaries
```
Untrusted client
   │  (spoofable: source IP is real, but headers are attacker-controlled)
   ▼
[RateLimitFilter]  ── identity resolution happens here
   │
   ├──▶ Redis   (shared, fast, authoritative counters)
   └──▶ Postgres(source of truth: policies, subscriptions, ACL, audit log)
```

**Key security insight:** any identity taken from a *header* (`X-API-Key`, `X-User-Id`) is **only trustworthy behind an authenticated gateway** that strips/forges it. Taking identity from `request.getRemoteAddr()` cannot be spoofed at the value level, but is coarse (NAT/shared IP collateral damage). This tradeoff is discussed in [§15](#15-security-hardening-analysis).

---

## 4. High-level architecture

```mermaid
flowchart TD
    C[Client] --> F[RateLimitFilter<br/>OncePerRequestFilter]
    F --> IR[Identifier Resolution]
    F --> SS[SubscriptionService.getTier]
    SS --> PG[(PostgreSQL)]
    F --> RE[RuleEngineService]
    RE --> R0[AccessControlRule @Order 0]
    RE --> R2a[BurstRule @Order 2]
    RE --> R2b[IpUserCombinedRule @Order 2]
    RE --> R3a[EndpointRule @Order 3]
    RE --> R3b[TimeBasedRule @Order 3]
    R0 --> PG
    R2a --> BE[BucketExecutionService]
    R2b --> BE
    R3a --> BE
    R3b --> BE
    BE --> RS[RedisTokenBucketService]
    RS -->|Lua atomic| RD[(Redis)]
    RS -.circuit open.-> DB[DbTokenBucketService]
    DB -->|PESSIMISTIC_WRITE| PG
    F -->|allow| LOG[RequestLogService]
    LOG --> PG
    F -->|deny| H429[429 Too Many Requests]
```

**Layering principle:** the filter does *orchestration*, rules do *policy decisions*, bucket services do *accounting*, Redis/Postgres do *state*. No layer knows more than it must.

---

## 5. End-to-end request lifecycle (the real flow)

This is the exact path the code takes today. Code references use `File.java:line`.

### Step 1 — Entry: `RateLimitFilter.doFilterInternal`
`filter/RateLimitFilter.java:28`

Spring runs this `OncePerRequestFilter` for **every** request before controllers.

### Step 2 — Identity resolution
`filter/RateLimitFilter.java:33` → `extractIdentifier()` at `:61`

```java
return "IP:" + request.getRemoteAddr();
```
The identity is namespaced (e.g. `IP:10.0.0.5`) so different identity types can never collide in shared key spaces.

> There is also an `IdentifierResolver` (`resolver/IdentifierResolver.java`) that supports `API_KEY:` / `USER:` / `IP:` priority, but the filter currently calls its own inline `extractIdentifier()` and does **not** use it. See [§17](#17-known-limitations--fixes-before-a-demo).

### Step 3 — Build the canonical request view
`filter/RateLimitFilter.java:35` creates a **`RequestContext`** (`engine/RequestContext.java`):

| Field | Source | Why it exists |
|---|---|---|
| `identifier` | resolved identity | the subject being limited |
| `endpoint` | `request.getRequestURI()` | per-endpoint policy |
| `httpMethod` | `request.getMethod()` | method+path policy keys |
| `requestTime` | `LocalDateTime.now()` | time-of-day policy |
| `tier` | `subscriptionService.getTier(identifier)` | tier policy |
| `userId` | **not set by the filter** | intended for combined IP+user rule |

Passing an immutable context object means every rule sees a **consistent snapshot** and rules stay stateless/testable.

### Step 4 — Tier lookup
`service/SubscriptionService.java:25` → DB `findByIdentifier`. If no row → **default `FREE`**. If expired → downgrade to `FREE` and invalidate buckets (`:36`–`:49`).

### Step 5 — Delegate to the rule engine
`filter/RateLimitFilter.java:43` → `HybridRateLimiterService.allowRequest` (`service/HybridRateLimiterService.java:19`) → `RuleEngineService.evaluate` (`engine/RuleEngineService.java:15`).

`HybridRateLimiterService` is the single active `RateLimiterService` implementation, so the filter is coupled only to an interface, not to Redis/DB details.

### Step 6 — Rule evaluation (AND-composition)
`engine/RuleEngineService.java:17`–`27`:

```java
for (RateLimitRule rule : rules) {
    if (rule.supports(context)) {
        if (!rule.isAllowed(context)) return false;
    }
}
return true;
```

Spring injects **all `@Component RateLimitRule` beans**. First deny wins (short-circuit). This is a **policy pipeline**, and ordering matters because each `isAllowed` may *consume* tokens (see [§14](#14-concurrency--failure-analysis)).

Rules actually active as beans today (and their order):

| Order | Rule | Active? | Condition to run |
|---|---|---|---|
| 0 | `AccessControlRule` | ✅ | always |
| 2 | `BurstRule` | ✅ | tier ≠ UNLIMITED |
| 2 | `IpUserCombinedRule` | ⚠️ registered but **never runs** | `userId != null` (filter never sets it) |
| 3 | `EndpointRule` | ✅ | an `endpoint_limits` row matches method+path |
| 3 | `TimeBasedRule` | ✅ | hour ∈ [9,17] |
| 1 | `TierRule` | ❌ **not a bean** (`@Component` commented out) | tier ≠ UNLIMITED |

### Step 7 — Token accounting
Each active rule calls `BucketExecutionService.execute(key, capacity, refillRate, ttl)` (`service/BucketExecutionService.java:15`) → `RedisTokenBucketService.consume` (`service/RedisTokenBucketService.java:69`).

- `@CircuitBreaker(name = "redisRateLimiter", fallbackMethod = "fallbackToDb")`
- Executes the Lua script atomically in Redis.

### Step 8 — Decision
`filter/RateLimitFilter.java:44`:

| Outcome | Response |
|---|---|
| Denied | `429`, header `X-RateLimit-Status: BLOCKED`, body `Too Many Requests` (`:45`–`:48`) |
| Allowed | header `X-RateLimit-Status: ALLOWED` (`:51`), then `RequestLogService.log(...)` (`:53`) |

> **Important:** the current filter does **not** call `filterChain.doFilter(...)`, so it acts as a pure gate and does not forward to controllers. This is documented and fixed in [§17](#17-known-limitations--fixes-before-a-demo).

---

## 6. Module-by-module deep dive

### 6.1 `RateLimitFilter` — the enforcement point

**What:** A `OncePerRequestFilter` that intercepts all requests and converts the engine's boolean decision into HTTP behavior.

**Why a servlet filter (not a Spring interceptor/AOP)?**
- Runs **before** controller mapping and Spring MVC work → cheapest possible rejection point.
- Applies uniformly to every route, including ones added later — no per-controller annotations to forget.
- `OncePerRequestFilter` guarantees a single evaluation even with internal forwards.

**Why here (edge) and not in each service?** Security controls must be **fail-safe by default**. If a developer adds a new endpoint, it is *automatically* protected. Opt-in controls get forgotten; opt-out controls fail closed.

**Failure behavior:** depends on `RateLimiterService.allowRequest` — which is where resilience lives (circuit breaker). The filter itself does not know whether Redis or Postgres answered.

---

### 6.2 `RequestContext` — the canonical request view

**What:** An immutable (`@Getter`, `@Builder`) value object capturing everything a policy needs.

**Why:** Rules receive exactly one argument and cannot mutate shared state. This makes rules:
- **Stateless** → thread-safe, horizontally scalable.
- **Independently testable** → construct a context, assert a boolean.
- **Decoupled** from `HttpServletRequest` → the engine is not web-aware.

---

### 6.3 Identity resolution — `IdentifierResolver`

**What:** A resolver that picks the strongest available identity:
```
X-API-Key  → API_KEY:<value>   (highest trust, if from a trusted gateway)
X-User-Id  → USER:<value>
otherwise  → IP:<remoteAddr>
```

**Why priority order:** an API key maps to a billing identity; a user id to an account; IP is the weakest/common fallback.

**Security caveat:** header-based identity is **spoofable unless set by an authenticated upstream**. The current filter avoids that risk by using IP only, at the cost of per-user granularity. Real deployments terminate auth at a gateway that strips client-supplied identity headers. See [§15](#15-security-hardening-analysis).

---

### 6.4 `RateLimitRule` + `RuleEngineService` — the policy engine

```java
public interface RateLimitRule {
    boolean supports(RequestContext context); // should this policy apply?
    boolean isAllowed(RequestContext context); // does it pass?
}
```

**Why two methods (not one)?** `supports()` separates *applicability* from *decision*. A rule can cheaply decline ("no endpoint policy for this path") without doing work or consuming tokens. This is the Strategy pattern with a predicate guard.

**Why a `List<RateLimitRule>` injected by Spring?** Open/Closed principle: adding a new policy is adding a `@Component`, not editing the engine. The engine is a stable loop.

**AND semantics:** every supporting rule must pass. This is the correct model for security controls (all applicable policies are enforced, not any). Note the tradeoff: since rules consume tokens as side effects and there is **no compensating rollback**, a later deny does not refund earlier consumption — see [§14](#14-concurrency--failure-analysis).

---

### 6.5 Rule catalog

#### `AccessControlRule` — deny-first gate (`@Order(0)`)

- **What:** Looks up the identifier in `access_control`; denies if type is `BLACKLIST` (`rule/AccessControlRule.java:25`).
- **Why first?** A blacklisted actor should be rejected *before* consuming any bucket tokens or doing further work. Cheapest, strongest control runs first.
- **How:** `repository.findByIdentifier(...).map(e -> e.getType() != BLACKLIST).orElse(true)`. Default is **allow** when no entry exists (deny-list model).
- **Security note:** `WHITELIST` is modeled in the enum but **does not bypass** rate limits today (there is no bypass branch). It currently behaves like "not blacklisted".
- **Hot-path note:** this is a **DB read per request**, which contradicts the "no DB in hot path" goal for the primary limiter. In production this would be a Redis-cached ACL with DB as source of truth.

#### `BurstRule` — two-window abuse control (`@Order(2)`)

- **What:** Enforces **two nested token buckets**: an hourly bucket and a 5-minute burst bucket (`rule/BurstRule.java:36`, `:47`).
- **Why two windows?** A single hourly bucket with a large capacity allows a user to burn the whole hour's budget in one second — a mini-DoS. The 5-minute bucket smooths spikes while the hourly bucket caps total volume.
- **How:** both must pass:
  1. `burst:hour:<id>` — `BurstPolicy.hourlyCapacity`, refill `hourlyRefill/3600` tokens/sec.
  2. `burst:5min:<id>` — `burstCapacity`, refill `burstRefill/300` tokens/sec.
- **Policy resolution:** `BurstPolicyResolver.resolve(tier)` returns hardcoded policies (`resolver/BurstPolicyResolver.java:10`):

| Tier | Hourly cap | Burst cap (5 min) | Burst refill |
|---|---|---|---|
| FREE | 100 | 120 | 120 / 300 = 0.4 tok/s |
| PRO | 1,000 | 1,500 | 5 tok/s |
| ENTERPRISE | 10,000 | 20,000 | 66.67 tok/s |
| UNLIMITED | — | — | rule skipped |

- **Security note:** the hourly bucket is consumed first; if the 5-minute bucket then denies, the hourly token is **not refunded** (see §14).

#### `EndpointRule` — per-route caps (`@Order(3)`)

- **What:** If a `endpoint_limits` row matches `(method, path)`, enforce its bucket keyed `endpoint:<path>:<id>` (`rule/EndpointRule.java:39`).
- **Why:** Some routes are disproportionately expensive or sensitive (e.g. `POST /ai/analyze`, `POST /reports/generate`). A global quota lets a user spend it all on the cheapest route; endpoint caps let you price risk per route.
- **Current state:** `EndpointRule.supports()` is true only if a row exists; `DataInitializer` seeds **no** endpoint limits and there is no admin API to create them, so in practice this rule is inactive until rows are inserted manually. This is the hook where **cost/weighted limiting** would attach.

#### `TimeBasedRule` — peak-hour adjustment (`@Order(3)`)

- **What:** Between 09:00–17:00 (server local time) it adds a `time:peak:<id>` bucket (`rule/TimeBasedRule.java:19`, `:26`) with capacity 50, refill 50/s, TTL 1h.
- **Why:** Model business-hours load shedding — tighten during peak, relax off-peak. Demonstrates *time-aware* policy without duplicating the algorithm.
- **Accuracy note:** values are hardcoded and `refillRate = 50 tokens/sec` makes the bucket refill almost instantly, so it is closer to a burst absorb than a sustained cap. A production version would read these from `time_based_limits` (the entity already exists) and use `capacity/window` semantics.

#### `IpUserCombinedRule` — defense in depth (`@Order(2)`)

- **What:** Intended to enforce **both** a per-user bucket (1000/h) and a per-IP bucket (2000/h) (`rule/IpUserCombinedRule.java:24`, `:33`).
- **Why both?** Prevents bypass by rotating IPs (user cap) and by rotating accounts behind one IP (IP cap). This is classic layered identity limiting.
- **Current state:** `supports()` requires `context.getUserId() != null`, but the filter never populates `userId`, so this rule **never executes** today. It is correct-by-design but not wired.

#### `TierRule` — tier quota from DB (`@Order(1)`)

- **What:** Would enforce a per-tier bucket `tier:<id>` using `rate_limit_policy` (`rule/TierRule.java:28`, `:32`).
- **Current state:** its `@Component` annotation is **commented out** (`rule/TierRule.java:12`), so it is not a bean and does not run. Tier enforcement today effectively comes from `BurstRule` + `BurstPolicyResolver`.
- **Why it exists:** it is the DB-driven counterpart to the hardcoded burst resolver, and the natural place to add cost-based quotas from `rate_limit_policy`.

---

### 6.6 `BucketExecutionService` — the accounting seam

**What:** A thin indirection between rules and the concrete bucket backend (`service/BucketExecutionService.java:15`). Rules call `execute(key, capacity, refillRate, ttl)`.

**Why:** Decouples policy (rules) from mechanism (Redis/DB). If you later swap Redis for another store, rules never change. It is also the single place to add per-call metrics/latency.

**Current state:** delegates only to Redis. The commented-out tier/DB path shows the intended pluggability.

---

## 7. The token bucket algorithm (math + intuition)

A bucket holds up to `capacity` tokens. Tokens refill continuously at `refillRate` tokens/second. Each request costs tokens; allowed only if enough tokens exist.

Refill over elapsed time `Δt`:
```
tokens = min(capacity, tokens + Δt × refillRate)
if tokens ≥ cost:  tokens -= cost; allow
else:              deny
```

**Why token bucket (vs fixed window):**
- **Smooths bursts** while still allowing short spikes up to `capacity`.
- **No hard reset boundary** (fixed windows allow double the rate across a boundary).
- **Cheap state**: two numbers per identity (`tokens`, `last_refill`).

**Parameterization examples:**
| Goal | capacity | refillRate |
|---|---|---|
| "100 req/hour, small burst" | 100 | 100/3600 ≈ 0.028/s |
| "1500 req per 5 min burst" | 1500 | 1500/300 = 5/s |
| "20 req/s sustained" | 20 | 20/s |

**Current cost:** the Lua script deducts exactly **1** token per call (`tokens >= 1`). The `cost` parameter is **not** implemented — weighted/cost-based limiting is a designed extension, not current behavior (see [§16](#16-implementation-status-implemented-vs-designed)).

---

## 8. Redis + Lua atomicity (the heart of correctness)

Redis executes a Lua script **atomically** on its single-threaded command loop: no other command interleaves mid-script. The script (`service/RedisTokenBucketService.java:28`–`:60`):

```lua
local tokens      = HGET KEYS[1] tokens
local last_refill = HGET KEYS[1] last_refill
-- init bucket if absent
if not tokens then tokens = capacity; last_refill = now
else tokens = tonumber(tokens); last_refill = tonumber(last_refill) end
-- refill
local delta  = max(0, now - last_refill)
tokens = min(capacity, tokens + delta * refill_rate)
-- decide + deduct
local allowed = 0
if tokens >= 1 then tokens = tokens - 1; allowed = 1 end
-- persist + ttl
HSET KEYS[1] tokens tokens
HSET KEYS[1] last_refill now
EXPIRE KEYS[1] ttl
return allowed
```

### Why Lua and not `GET` → compute → `SET`?
Two clients can both read `tokens=1`, both compute "allowed", both decrement → **two requests allowed from one token**. That is exactly the race an attacker exploits to bypass a limiter under load. Lua collapses read-modify-write into one atomic unit.

### Why Lua and not `MULTI/EXEC` (transactions)?
`MULTI/EXEC` only guarantees that a *batch* runs without interleaving — it **cannot branch** on a value read inside the batch (no conditional logic server-side, pre-`WATCH` gymnastics). Our decision (`if tokens >= 1`) depends on state, so we'd need optimistic `WATCH`+retry loops. Lua does it in **one round trip with no retries**.

### Why `HGETALL`-style hash + `EXPIRE`?
- A hash keeps both counters under one key (atomic access, fewer keys).
- `EXPIRE` ensures idle identities **self-clean** — no unbounded memory growth, no cron sweeper. This is a key production detail: rate-limit keys must always have TTLs or you leak memory under attack.

### Time source
`now` is passed from the app as `Instant.now().getEpochSecond()` (`service/RedisTokenBucketService.java:79`). Consequence: **clock skew between app nodes** slightly affects refill. Alternatives: Redis `TIME` inside the script (authoritative single clock) — a good upgrade talking point.

---

## 9. Resilience: circuit breaker + database fallback

If Redis is slow or down, we must not (a) let the whole API die, nor (b) silently stop enforcing limits.

`RedisTokenBucketService.consume` is guarded by Resilience4j (`service/RedisTokenBucketService.java:68`):

```java
@CircuitBreaker(name = "redisRateLimiter", fallbackMethod = "fallbackToDb")
```

Config (`src/main/resources/application.yml`):
```yaml
resilience4j:
  circuitbreaker:
    instances:
      redisRateLimiter:
        failure-rate-threshold: 50      # open after 50% failures
        wait-duration-in-open-state: 60s # stay open 60s before probing
        sliding-window-size: 10          # over last 10 calls
        minimum-number-of-calls: 5       # need 5 calls before judging
```

**State machine:**
```
CLOSED ──(≥50% failures over ≥5 calls)──▶ OPEN
  ▲                                          │ (after 60s)
  │                                          ▼
  └──────── HALF_OPEN ◀──── probe calls ─────┘
              success → CLOSED
              failure → OPEN again
```

**Fallback:** `fallbackToDb(...)` (`service/RedisTokenBucketService.java:86`) calls `DbTokenBucketService.consume` (`service/DbTokenBucketService.java:53`).

**DB fallback safety:** `findByIdentifierForUpdate` uses `@Lock(PESSIMISTIC_WRITE)` (`repository/TokenBucketRepository.java:19`) → a `SELECT ... FOR UPDATE` row lock inside a `@Transactional` method. Concurrent requests for the same identity **serialize** on that row, preventing double-spend without any Redis.

**Tradeoff (be able to explain this):**

| Redis (primary) | DB (fallback) |
|---|---|
| ~single-digit ms, scales horizontally | row-lock contention, not built for high QPS |
| no DB load | puts write load on Postgres |
| atomic via Lua | atomic via pessimistic lock |
| *fails → degrade to DB* | *fails → fail closed/hard* |

**Why this is a good security choice:** on infrastructure failure you **degrade performance, not protection**. A fail-open limiter is a trivial DoS bypass ("just knock over Redis").

**Fallback correctness caveat:** the DB path recreates/refills a `TokenBucket` and deducts 1, but a first-time concurrent create can hit the `unique` constraint on `identifier` (two transactions both see "no row"). Mitigation: upsert/`INSERT ... ON CONFLICT` or catch-and-retry. See §17.

---

## 10. Tier & subscription management

`service/SubscriptionService.java`

- **`getTier(identifier)`** (`:25`): reads `subscriptions`; missing → `FREE`.
- **Expiry enforcement** (`:36`): if `expiresAt < now`, downgrade to `FREE`, clear expiry, delete Redis `bucket:<id>` and the DB `TokenBucket` (`:44`–`:48`). This prevents a paid customer from keeping PRO capacity after expiry.
- **`assignTier(identifier, tier)`** (`:59`): upsert the subscription, then invalidate buckets so the new quota takes effect immediately rather than after TTL.

**Why immediate invalidation matters:** token buckets cache capacity in their fields. If you upgrade a user but leave old bucket state, they keep the old (lower) capacity until TTL expiry — a correctness and support-ticket bug.

**Known bug to discuss:** invalidation deletes `"bucket:" + identifier`, but the live keys are namespaced `burst:hour:`, `burst:5min:`, `endpoint:`, `time:peak:` — **none match `"bucket:"`**. So tier changes currently do **not** clear the burst buckets. The correct fix is prefix-based invalidation (`SCAN` + `DEL` by `*:<identifier>`) or **versioning the keys by tier** (e.g. `burst:hour:<tier>:<id>`) so old keys become naturally unused. This is an excellent "I found this myself" interview story.

---

## 11. Data model

```
subscriptions(id, identifier UNIQUE, tier, updated_at, expires_at)
        └─ maps identity → tier (source of truth for quotas)

rate_limit_policy(id, tier, identifier_type, capacity, refill_rate, active, created_at)
        └─ per-tier quota definition (seeded by DataInitializer)

token_bucket(id, identifier UNIQUE, tokens, capacity, refill_rate, last_refill)
        └─ DB fallback bucket state (also manual reset target)

endpoint_limits(id, method, path, capacity, refill_rate, ttl)
        └─ per-route quota (inactive until rows exist)

time_based_limits(id, start_hour, end_hour, capacity, refill_rate, ttl)
        └─ modeled for DB-driven peak policy (rule currently hardcoded)

access_control(id, identifier, type[WHITELIST|BLACKLIST])
        └─ deny-first gate

request_logs(id, identifier, tier, allowed, timestamp, endpoint)
        └─ audit + analytics source
```

**Schema management:** `spring.jpa.hibernate.ddl-auto: update` (convenient for dev; in production you'd use Flyway/Liquibase migrations — mention this).

**Seed data** (`config/DataInitializer.java:15`):
| Tier | capacity | refillRate |
|---|---|---|
| FREE | 100 | 1.0/s |
| PRO | 1000 | 5.0/s |
| ENTERPRISE | 5000 | 10.0/s |
| UNLIMITED | 999999 | 1000.0/s |

---

## 12. Observability & analytics

### Response headers (current)
- `X-RateLimit-Status: ALLOWED | BLOCKED` (`filter/RateLimitFilter.java:46`,`:51`).

### Audit logging
`RequestLogService.log(...)` (`service/RequestLogService.java:17`) persists `identifier, endpoint, tier, allowed, timestamp` to `request_logs`. This is the **forensic trail**: who hit what, when, and whether it was blocked.

> Current behavior: logging is only invoked on the **allowed** path (`filter/RateLimitFilter.java:53`), so blocked requests are not recorded. Fix in §17 — this matters because "top violators" analytics depend on blocked rows.

### Analytics API (`controller/AnalyticsController.java`)
| Endpoint | What it returns |
|---|---|
| `GET /analytics/overview` | today's total / allowed / blocked / success % (`AnalyticsService`) |
| `GET /analytics/top-violators` | top 10 identifiers by blocked count |
| `GET /analytics/endpoints` | most requested endpoints |
| `GET /analytics/blocked-endpoints` | most blocked endpoints |
| `GET /analytics/timeseries` | requests per minute (`DATE_TRUNC('minute', ...)`) |

**Why analytics instead of just blocking?** Detection without visibility is blind. In a security product, the audit + analytics layer is what lets you answer "was this an attack, a misconfiguration, or a noisy customer?" It turns the limiter into a **monitoring + response** system.

**DB notes:** queries use PostgreSQL-specific `DATE_TRUNC` and JPQL `FUNCTION(...)` — portable to Postgres only. At high volume `request_logs` would need partitioning/retention or a stream (Kafka) — good scaling talking point.

---

## 13. Admin APIs

`controller/AdminRateLimitController.java` (`/admin`)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/admin/tier/assign` | assign/upgrade a subscription tier |
| `POST` | `/admin/bucket/reset/{identifier}` | delete DB bucket(s) for an identity |
| `GET` | `/admin/report/tier/{tier}` | tier usage report (total/allowed/blocked) |
| `GET` | `/admin/buckets` | list all DB buckets |

**Note:** these are currently **unauthenticated** — in production they must sit behind admin auth/authorization (`/admin/**` security). That's an explicit, important gap to call out. There is also no admin API yet for `access_control` or `endpoint_limits` CRUD.

---

## 14. Concurrency & failure analysis

This section is the "senior" part — the failure modes you should be able to reason about aloud.

### 14.1 The distributed race (solved)
Two app instances, same identity, one remaining token. Without atomicity both allow. Lua makes the read-decide-write a single atomic Redis operation → exactly one allowed. **This is the core reason the system is safe under horizontal scaling.**

### 14.2 Partial deduction across rules (known limitation)
`RuleEngineService` short-circuits, but earlier rules already **consumed** tokens:
```
AccessControl ✓ → Burst.hour consumes ✓ → Burst.5min consumes ✗ → deny
```
The hourly token is gone even though the request was denied. Consequences: under some patterns users lose tokens on denied requests (over-charging), and an attacker can drain one bucket while being blocked by another.
**Better design:** a two-phase approach — (1) evaluate all rules against a read-only snapshot to decide, (2) commit consumption only if all pass; or make refunds idempotent; or move all counters into one atomic multiscript. Be ready to discuss this tradeoff.

### 14.3 DB fallback creation race (known limitation)
Two concurrent first requests both `findByIdentifierForUpdate` → `null` → both `INSERT` → unique constraint violation on one. **Fix:** `INSERT ... ON CONFLICT DO NOTHING` then re-select, or catch `DataIntegrityViolationException` and retry the locked read.

### 14.4 Redis outage
Circuit opens after the failure threshold; requests route to DB fallback (PESSIMISTIC locks). Protection continues, throughput drops. After 60s, HALF_OPEN probes; success returns to Redis. This is **graceful degradation**, not fail-open.

### 14.5 Clock skew
Refill uses app-supplied epoch seconds; skewed nodes slightly over/under-refill. Mitigations: Redis `TIME` in Lua, or bounded skew. Low impact but worth naming.

### 14.6 Key expiry
Every write sets `EXPIRE ttl` → idle identities vanish → no memory leak under attack (critical: an attacker rotating identities must not be able to grow Redis without bound). TTL must always be set on every branch; if an `HSET` runs without `EXPIRE`, keys leak.

### 14.7 Rule ordering ties
`BurstRule` and `IpUserCombinedRule` both `@Order(2)`; `EndpointRule` and `TimeBasedRule` both `@Order(3)`. Equal order values give non-deterministic relative ordering. Since rules have side effects, **give every rule a unique order** when ordering affects outcomes.

---

## 15. Security hardening analysis

Present these as "how I think about it", whether or not each is fully implemented.

| Concern | Current state | Hardening |
|---|---|---|
| Header identity spoofing | Filter uses IP only (safe but coarse) | Terminate auth at gateway; strip `X-API-Key`/`X-User-Id` from clients; derive identity from validated credential |
| NAT / shared IP collateral | IP-based caps can block many users behind one IP | Prefer authenticated identity; use IP only as a secondary signal |
| Fail-open risk | DB fallback = fail-closed-ish | Keep fallback; never allow on limiter error |
| Blacklist bypass | Deny-list only | Add allow-list semantics; keep blacklist fast |
| Admin API exposure | No auth on `/admin/**` | Require admin authn/authz; network-restrict |
| Secrets in config | DB password in compose/yml defaults | Use env/secret manager; never commit real secrets |
| Log injection | Raw endpoint/identifier logged | Sanitize/encode; structured logging |
| DB in hot path | ACL + tier lookup per request hit Postgres | Cache in Redis/Caffeine with short TTL + invalidation |
| Redis as SPOF | Circuit breaker + DB fallback | Redis Sentinel/Cluster; multi-AZ |
| Enumeration/timing | Deny returns quickly | Rate-limit even denied responses to avoid feedback loops (see §17) |
| Resource exhaustion of log table | Unbounded growth | Retention/partitioning/async ship to SIEM |

**Key message:** the limiter is a *control*, so its own failure and bypass characteristics are part of the security model, not an afterthought.

---

## 16. Implementation status: implemented vs. designed

Be transparent — this is what makes an interview answer credible. Say "implemented", "designed", or "roadmap" accurately.

| Capability | Status | Where |
|---|---|---|
| Servlet-filter enforcement gate | ✅ Implemented | `RateLimitFilter` |
| Immutable request context | ✅ Implemented | `RequestContext` |
| Composable rule pipeline (AND) | ✅ Implemented | `RateLimitRule`, `RuleEngineService` |
| Blacklist deny gate | ✅ Implemented | `AccessControlRule` |
| Tier-based burst limiting (hourly + 5-min) | ✅ Implemented | `BurstRule`, `BurstPolicyResolver` |
| Per-endpoint limiting | ✅ Implemented (needs data) | `EndpointRule` |
| Peak-hour adjustment | ✅ Implemented (hardcoded) | `TimeBasedRule` |
| Redis token bucket + atomic Lua + TTL | ✅ Implemented | `RedisTokenBucketService` |
| Resilience4j circuit breaker | ✅ Implemented | `@CircuitBreaker` + yml |
| DB fallback with pessimistic locking | ✅ Implemented | `DbTokenBucketService`, `TokenBucketRepository` |
| Subscription expiry + tier assignment | ✅ Implemented | `SubscriptionService` |
| Audit logging | ✅ Implemented (allowed path only) | `RequestLogService` |
| Analytics endpoints | ✅ Implemented | `AnalyticsController` |
| Deployment (Docker Compose) | ✅ Implemented | `docker-compose.yml`, `Dockerfile` |
| **Forwarding to controllers** | ❌ Missing (`filterChain` not called) | §17 |
| **Blocked-request logging** | ❌ Missing | §17 |
| **DB-driven TierRule active** | ❌ `@Component` commented | `TierRule` |
| **IP+User combined rule active** | ❌ `userId` never set | `IpUserCombinedRule` |
| **Whitelist bypass** | ❌ Not implemented | `AccessControlRule` |
| **Cost/weighted limiting** | 🔜 Designed | Lua currently deducts 1 |
| **Per-user strike circuit breaker** | 🔜 Designed | not in code |
| **Caffeine policy cache** | 🔜 Designed | not in deps |
| **Temporary ACL expiry** | 🔜 Designed | no expiry column |
| **Sliding-window algorithm** | 🔜 Roadmap | token bucket today |
| **Global multi-region limiting** | 🔜 Roadmap | single Redis |

---

## 17. Known limitations & fixes before a demo

These are real, verified from the code. Fixing at least the first two makes the live demo coherent — and *explaining* them shows senior-level self-review.

### 17.1 The filter never forwards the request
**File:** `filter/RateLimitFilter.java:53` — after logging it returns without `filterChain.doFilter(request, response)`.
**Impact:** allowed requests stop at the filter; controllers (`/api/data`, etc.) are never reached.
**Fix:**
```java
response.setHeader("X-RateLimit-Status", "ALLOWED");
requestLogService.log(context.getIdentifier(), context.getEndpoint(), context.getTier(), true);
filterChain.doFilter(request, response);   // <-- add this
```

### 17.2 Blocked requests are not logged
**File:** `filter/RateLimitFilter.java:44` — the deny branch returns before `RequestLogService.log`.
**Impact:** `/analytics/top-violators` and blocked counts are empty.
**Fix:** log with `allowed=false` in the deny branch before returning.

### 17.3 Tier-change invalidation deletes the wrong keys
**File:** `service/SubscriptionService.java:44`,`:72` deletes `bucket:<id>`, but live keys are `burst:hour:*`, `burst:5min:*`, `endpoint:*`, `time:peak:*`.
**Fix:** `SCAN` + `DEL` by suffix, or version keys by tier (e.g. `burst:hour:<tier>:<id>`).

### 17.4 `TierRule` disabled / `IpUserCombinedRule` unreachable
- Uncomment `@Component` in `TierRule` to activate DB-driven tier quotas.
- Populate `context.userId` (use `IdentifierResolver`, set `userId` when `USER:` identity) to activate `IpUserCombinedRule`.

### 17.5 Identity resolver unused
`IdentifierResolver` exists but `RateLimitFilter.extractIdentifier()` uses IP only. Wire the resolver for API-key/user identities (behind a trusted gateway).

### 17.6 Weak/meaningless parameters
- `TimeBasedRule` refill `50.0/s` ≈ instant refill → not a real cap.
- DB `refillRate` seeded as tokens/sec (1/5/10/1000) → near-instant refill if `TierRule` enabled.
- Choose `refillRate = capacity / windowSeconds`.

### 17.7 Rule ordering ties
Give every rule a unique `@Order` when side effects exist.

### 17.8 Duplicate/dead code
- `HybridRateLimiterService.fallbackToDb` is unreferenced (resilience is on the Redis service).
- `GlobalExceptionHandler`/`RateLimitExceededException` are never triggered (filter writes 429 directly). Either throw the exception from the filter or remove the handler.
- `ReportController` is an empty class.

### 17.9 No admin auth on `/admin/**`
Protect it before any real deployment.

---

## 18. Deployment

```
docker-compose up --build
```

```
Client ──▶ app:8080 (Spring Boot)
             ├─▶ postgres:5432  (policies, subscriptions, ACL, logs, fallback buckets)
             └─▶ redis:6379     (atomic token buckets)
```

- **Dockerfile** — multi-stage: Maven build stage → slim JRE runtime (`eclipse-temurin:17-jdk-alpine`), copies only the jar.
- **compose** — `app` waits for `postgres` healthcheck; `redis` started; postgres volume persisted; isolated bridge network `rate_limiter_net`.
- **Config via env** (`application.yml`): `DB_HOST/PORT/NAME/USERNAME/PASSWORD`, `REDIS_HOST` (defaults to `redis`).
- **Stateless app** → scale with `docker compose up --scale app=3` behind a load balancer.

---

## 19. How to run & demo script

### Run
```bash
docker-compose up --build
# app on http://localhost:8080
```

### Exercise the flow
```bash
# 1) Normal allowed request
curl -i http://localhost:8080/api/data

# 2) Watch the limiter kick in (FREE burst bucket)
for i in $(seq 1 200); do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/api/data; done | sort | uniq -c

# 3) Blacklist the caller (insert directly, no admin API yet)
#    In psql:
#    INSERT INTO access_control(identifier, type) VALUES ('IP:127.0.0.1','BLACKLIST');
#    then repeat a request → expect 429

# 4) Assign PRO tier (invalidates buckets)
curl -X POST http://localhost:8080/admin/tier/assign \
  -H 'Content-Type: application/json' \
  -d '{"identifier":"IP:127.0.0.1","tier":"PRO"}'

# 5) Analytics
curl http://localhost:8080/analytics/overview
curl http://localhost:8080/analytics/top-violators
curl http://localhost:8080/analytics/timeseries

# 6) Observability
curl -i http://localhost:8080/api/data   # check X-RateLimit-Status
```

### Load test (measure, don't guess)
```bash
hey -n 50000 -c 500 http://localhost:8080/api/data
```
What to verify (not just throughput):
- No **over-admission**: allowed count must not exceed configured capacity + refill for the window.
- Stable p95/p99 under concurrency.
- Redis CPU and Postgres connections stay flat (no hot-path DB writes).
- Kill Redis mid-test → confirm circuit opens, DB fallback enforces, and recovery after 60s.

---

## 20. Interview Q&A (deep answers)

**Q: Why Redis instead of an in-memory map?**
In-memory counters are per-instance. With N replicas each allows the full quota → effective limit = N × quota, and it resets on restart. Redis is shared, atomic, and survives app restarts, so the limit is global. Also gives TTL/expiry for free.

**Q: Why Lua and not `MULTI/EXEC`?**
`MULTI/EXEC` gives isolation but not conditional logic; decisions based on a read value need `WATCH` + optimistic retries. Lua runs read-modify-write atomically server-side in one round trip, with branching, and no retry loop. It's the standard distributed-counter primitive.

**Q: How do you prevent double-spend under concurrency?**
Lua makes decrement atomic in Redis. In the DB fallback, `SELECT ... FOR UPDATE` (pessimistic write lock) serializes per-identity updates inside a transaction. Both guarantee at-most-one success per remaining token.

**Q: Why a token bucket vs. fixed or sliding window?**
Token bucket allows controlled bursts up to capacity while enforcing a sustained average, with O(1) state. Fixed window allows 2× at the boundary. Sliding window is more precise but needs more state/computation (sorted sets or logs). Chosen for fairness + simplicity + burst tolerance.

**Q: What happens when Redis dies?**
Resilience4j opens the circuit after the failure threshold and routes to a PostgreSQL fallback guarded by pessimistic locks. We **degrade throughput, not protection** — deliberately fail toward enforcement, never fail-open. After 60s we half-open and test recovery.

**Q: Is the DB fallback scalable?**
No — row locks cause contention and it puts write load on Postgres. It's an **emergency** path, which is explicitly the tradeoff. At scale you'd use Redis Cluster/Sentinel or a local in-process fallback with reconciliation, not a shared DB hot path.

**Q: How would you scale globally?**
Multi-region with regional Redis clusters and a small per-region *share* of the global quota (token-bucket partitioning), or a central authoritative counter with local leasing (each region leases a batch of tokens). Accept eventual consistency within a bounded error. Also: use Redis `TIME` for authoritative clock, and version keys by tier for cheap invalidation.

**Q: How does the tier system prevent quota abuse after expiry?**
`getTier` checks `expiresAt`; on expiry it downgrades to FREE and invalidates buckets so the user can't keep PRO capacity. The bug I found: invalidation used the wrong key namespace, so burst buckets survived — fix by prefix/versioned keys. (Great story: *I reviewed my own invalidation and found it silently ineffective.*)

**Q: Why rules instead of if/else?**
Open/Closed: each policy is an isolated `RateLimitRule` bean, independently testable and orderable. Adding "per-endpoint cost" is a new bean; the engine, filter, and other rules are untouched. It also makes the AND-policy semantics explicit.

**Q: How would you add cost-based (weighted) limiting?**
Add `cost` to the request context (from `endpoint_limits`), thread it through `BucketExecutionService` into the Lua script (`ARGV[5]`, then `if tokens >= cost then tokens -= cost`), and use the existing `EndpointRule` as the attachment point. Then a PRO budget of 1000 points = 1000 reads, 200 searches (cost 5), or 20 report generations (cost 50). This enables **usage-based billing** and protects expensive compute.

**Q: What's the biggest weakness of the current implementation?**
The refusal to over-claim: several features are **designed but not wired** (TierRule disabled, IpUserCombined unreachable, whitelist bypass, cost, per-user circuit breaker), the filter doesn't forward to controllers, and blocked requests aren't logged. The architecture is sound; the last mile needs hardening. I can point to exact lines and fixes.

**Q: How would you make it production-ready?** (checklist)
Authenticate `/admin/**`; cache ACL/tier in Redis with invalidation; fix key-prefix invalidation; enable TierRule and wire userId; add cost param; log blocked requests and forward the chain; unique rule orders; DB migrations (Flyway); Redis HA; secrets via vault; async log shipping to SIEM/Kafka with retention/partitioning; metrics (Micrometer/Prometheus); distributed tracing; contract tests + load tests in CI.

---

## 21. Glossary

| Term | Meaning |
|---|---|
| **Token bucket** | Counter refilled continuously; each request spends tokens; allows bursts up to capacity |
| **Refill rate** | Tokens added per second (`capacity / windowSeconds` for a per-window quota) |
| **Burst window** | Short sub-window (5 min) that smooths spikes on top of a longer window |
| **Rule** | A pluggable policy with `supports()` + `isAllowed()` |
| **RequestContext** | Immutable snapshot of identity/route/time/tier passed to rules |
| **Circuit breaker** | Wraps a flaky call; opens after failures and routes to fallback |
| **Pessimistic lock** | `SELECT ... FOR UPDATE`; serializes concurrent updates on a row |
| **Fail-open / fail-closed** | Whether requests are allowed or denied when the limiter itself fails |
| **Cost/weighted limiting** | Charging N tokens per request based on endpoint expense |

---

## 22. Conclusion

This project demonstrates the things a security-focused backend role actually cares about:

- **Adversary-aware design** — controls mapped to concrete abuse cases.
- **Correctness under concurrency** — atomic accounting, not "it worked on my machine".
- **Failure thinking** — degrade performance, not protection.
- **Clean architecture** — a policy engine you can extend without rewiring the system.
- **Honest engineering** — know exactly what is implemented, what is designed, and what to fix next.

> The strongest interview move is this sentence: *"Here is what's implemented, here is the tradeoff I chose and why, and here are the exact bugs I found in my own code and how I'd fix them."*

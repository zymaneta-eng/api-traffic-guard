# 🛡️ API Traffic Guard (`api-traffic-guard`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI 0.110+](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![Code Style: Ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI/CLI previews of the commercial `api-traffic-guard` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

An **adaptive multi-tier API rate-limiting, load-shedding, and traffic-shaping service** built with Python, FastAPI, Pydantic v2, and Typer/Rich. It combines **Sliding Window Counter** and **Token Bucket** quota enforcement, **nearest-rank P95 latency and concurrency load shedding**, trusted **server-side API-key-to-tier resolution** with IP-bucketed fallback, RFC rate-limit response headers, a standalone sidecar evaluation endpoint (`/v1/guard/check`), WebSocket live telemetry (`/ws/traffic`), and a Rich CLI (`atg`).

---

## 🎯 Who It Is For

Designed for **SaaS API providers, B2B platform gateways, and microservice ingress teams** that need deterministic quota governance and brownout protection across subscription tiers:
- Smooth out **boundary double-spike bursts** that bypass naive fixed-window counters.
- Protect `PRO` and `ENTERPRISE` traffic during upstream slowdowns by **automatically shedding low-priority `FREE` requests** (`HTTP 503`, `X-Load-Shed: true`) when rolling P95 latency or active concurrency crosses configured thresholds.
- Prevent **tier-spoofing and key-rotation attacks** by resolving tiers strictly from a trusted server-side key map and bucketing unauthenticated or unknown keys by client IP under the `FREE` tier.
- Deploy either as an **in-process Starlette/FastAPI ASGI middleware** (`TrafficGuardMiddleware`) or as an **external sidecar evaluator** (`POST /v1/guard/check`) for NGINX `auth_request` / Envoy `ext_authz`.

---

## ✨ Key Features

- **Dual Rate-Limiting Algorithms (`limiter.py` — `InMemoryLimiter`)**:
  - **Sliding Window Counter (`LimiterAlgorithm.SLIDING_WINDOW`)**: $O(1)$ state per key using time-weighted decay of the previous window count plus the current window count.
  - **Token Bucket (`LimiterAlgorithm.TOKEN_BUCKET`)**: Continuous floating-point token replenishment (`rate_limit_per_min / window_size_sec`) up to `burst_capacity`, with monotonic refill-clock protection against out-of-order timestamps.
- **Multi-Tier Quota & Priority Policies (`PolicyConfig` / `TierPolicy`)**:
  - Built-in defaults for `FREE` (`60` req/min, burst `15`, priority `1`), `PRO` (`600` req/min, burst `80`, priority `5`), and `ENTERPRISE` (`6000` req/min, burst `500`, priority `10`).
- **Trusted Server-Side Tier Resolution (`GuardConfig.resolve_api_key_tiers`)**:
  - Maps API keys (`X-API-Key`) to `ClientTier` from a JSON file (`ATG_API_KEYS_FILE`), inline JSON environment variable (`ATG_API_KEYS`), or Python configuration (`api_key_tiers`). Client-supplied tier fields/headers are ignored; unknown or missing keys fall back to `(client_ip, ClientTier.FREE)`.
- **Latency & Concurrency-Aware Load Shedding (`shedder.py` — `AdaptiveLoadShedder`)**:
  - Tracks a bounded rolling deque of latency samples (`latency_window_samples=200`), computes **nearest-rank P95 latency**, and monitors in-flight concurrency. When overloaded (`p95 >= 400.0 ms` across $\ge 5$ samples, or `active_concurrency >= 100`), sheds tiers with `priority_level <= 3` (`HTTP 503` + `X-Load-Shed: true` + `Retry-After: 5`).
- **RFC Rate-Limit Headers (`RateLimitResult.to_rfc_headers`)**:
  - Emits `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` on evaluated responses, plus `Retry-After` on throttled (`429`) or shed (`503`) decisions and `X-Load-Shed: true` when shed.
- **FastAPI Service, WebSocket Stream & Rich CLI (`api.py`, `cli.py`)**:
  - REST endpoints for health checks, sidecar quota evaluation, active tier inspection, runtime telemetry, per-key counter resets, demonstration proxied routes (`/proxy/{target_path}`), a `0.5s` WebSocket metrics feed (`/ws/traffic`), and the `atg` CLI (`test-load`, `inspect-keys`, `metrics`, `serve`).

---

## 🏗 System Architecture

```mermaid
flowchart TD
    subgraph Inbound["Inbound Traffic & Sidecar Callers"]
        HTTP["HTTP Client Request\n(X-API-Key or Client IP)"]
        SIDE["API Gateway / Sidecar Caller\n(POST /v1/guard/check)"]
    end

    subgraph Core["Traffic Guard Engine (src/api_traffic_guard)"]
        MW["TrafficGuardMiddleware\n(ASGI Dispatch & Latency Timer)"]
        MGR["TrafficGuardManager\n(identify_client / resolve_tier / evaluate)"]
        SHED{"AdaptiveLoadShedder\n(P95 >= 400ms or Concurrency >= 100?)"}
        LIM{"BaseLimiterBackend\n(InMemoryLimiter: SLIDING_WINDOW / TOKEN_BUCKET)"}
    end

    subgraph Outcomes["HTTP Decisions & Telemetry"]
        R503["HTTP 503 Service Degraded\n(X-Load-Shed: true, Retry-After: 5)"]
        R429["HTTP 429 Too Many Requests\n(Retry-After, X-RateLimit-*)"]
        R200["HTTP 200 Allowed\n(X-RateLimit-Limit / Remaining / Reset)"]
        TELEM["TrafficMetrics\n(GET /v1/guard/metrics & WS /ws/traffic)"]
    end

    HTTP --> MW
    MW --> MGR
    SIDE --> MGR
    MGR --> SHED
    SHED -->|"Overloaded & priority_level <= 3"| R503
    SHED -->|"Healthy OR priority_level > 3"| LIM
    LIM -->|"Quota Exceeded"| R429
    LIM -->|"Quota Available"| R200
    R503 --> TELEM
    R429 --> TELEM
    R200 --> TELEM
```

---

## 🔄 Adaptive Load Shedding & Rate-Limit Sequence

```mermaid
sequenceDiagram
    participant Free as FREE Client (Priority 1)
    participant Ent as ENTERPRISE Client (Priority 10)
    participant MW as TrafficGuardMiddleware
    participant Mgr as TrafficGuardManager
    participant Shed as AdaptiveLoadShedder
    participant Lim as InMemoryLimiter
    participant App as Route Handler (/proxy/{target_path})

    Note over Shed: Rolling nearest-rank P95 >= 400.0 ms (Overloaded)

    Free->>MW: GET /proxy/orders (Unknown key -> IP bucket, FREE)
    MW->>Mgr: evaluate(key=client_ip, tier=FREE, cost=1)
    Mgr->>Shed: should_shed(TierPolicy[FREE])
    Shed-->>Mgr: True (priority_level 1 <= min_shed_priority 3)
    Mgr-->>MW: RateLimitResult(allowed=False, shed=True, retry_after=5)
    MW-->>Free: HTTP 503 (X-Load-Shed: true, Retry-After: 5)

    Ent->>MW: GET /proxy/orders (X-API-Key mapped to ENTERPRISE)
    MW->>Mgr: evaluate(key=api_key, tier=ENTERPRISE, cost=1)
    Mgr->>Shed: should_shed(TierPolicy[ENTERPRISE])
    Shed-->>Mgr: False (priority_level 10 > min_shed_priority 3)
    Mgr->>Lim: check(key=api_key, policy=ENTERPRISE, cost=1)
    Lim-->>Mgr: RateLimitResult(allowed=True, remaining=5999)
    MW->>App: call_next(request) (+ concurrency & latency tracking)
    App-->>MW: HTTP 200 JSON
    MW-->>Ent: HTTP 200 + X-RateLimit-Limit / Remaining / Reset
```

---

## 📐 Rate-Limiting Algorithms

### 1. Sliding Window Counter (`LimiterAlgorithm.SLIDING_WINDOW`)
Approximates rolling request counts across window $W$ (`window_size_sec`, default `60` seconds) with $O(1)$ memory per tracked key:

$$\text{Count}_{\text{estimated}} = \text{Count}_{\text{prev}} \times \max\left(0, \frac{W - (t - t_{\text{window\_start}})}{W}\right) + \text{Count}_{\text{curr}}$$

A request with quota cost $C$ is allowed when $\text{Count}_{\text{estimated}} + C \le \text{rate\_limit\_per\_min}$.

### 2. Token Bucket with Burst Capacity (`LimiterAlgorithm.TOKEN_BUCKET`)
Maintains a floating-point token balance capped at $C_{\text{burst}}$ (`burst_capacity`) and replenished continuously at rate $R = \frac{\text{rate\_limit\_per\_min}}{W}$ tokens/second:

$$\text{Tokens}(t) = \min\left(C_{\text{burst}},\; \text{Tokens}(t_{\text{last}}) + \max(0, t - t_{\text{last}}) \times R\right)$$

If $\text{Tokens}(t) \ge C$, the request is permitted and $C$ tokens are deducted; otherwise it is rejected with:

$$\text{Retry-After} = \max\left(1,\; \left\lceil \frac{C - \text{Tokens}(t)}{R} \right\rceil\right)$$

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs `api_traffic_guard` and registers the `atg` CLI script
cp .env.example .env
```

### 2. Run Traffic Simulations & Diagnostics via CLI (`atg`)

```bash
# View CLI commands and help:
python -m api_traffic_guard.cli --help

# Simulate 500 requests across 5 FREE, 3 PRO, and 2 ENTERPRISE clients:
atg test-load --requests 500 --free 5 --pro 3 --ent 2

# Simulate an upstream latency spike (650 ms > 400 ms P95 threshold) to verify load shedding:
atg test-load --requests 200 --spike

# Inspect configured tier quotas and initial sliding-window / token-bucket capacities for keys:
atg inspect-keys --keys "client_free_0,pro_client_0,ent_client_0"

# Display configured tier policy table and local runtime health summary:
atg metrics
```

### 3. Launch the FastAPI Service & Swagger UI

```bash
# Using the CLI wrapper:
atg serve --host 127.0.0.1 --port 8000

# Or directly via Uvicorn:
uvicorn api_traffic_guard.api:app --host 127.0.0.1 --port 8000 --reload
```

Open interactive OpenAPI documentation at `http://127.0.0.1:8000/docs`.

### 4. Docker Deployment

```bash
docker compose up -d --build
docker compose logs -f traffic-guard
```

---

## 🌐 REST & WebSocket API Reference

Paths `/health`, `/docs`, `/openapi.json`, `/ws/*`, and `/v1/guard/*` bypass outer `TrafficGuardMiddleware` throttling so operational and sidecar endpoints remain reachable during traffic spikes.

| Method | Endpoint | Tag | Description |
|--------|----------|-----|-------------|
| `GET` | `/health` | `System` | Health check returning `{"status": "ok", "service": "api-traffic-guard"}`. |
| `POST` | `/v1/guard/check` | `Sidecar Evaluator` | Evaluates `CheckRequest` (`key`, `cost`; `tier` in body is deprecated and ignored in favor of server-side key mapping). Returns `200`, `429`, or `503` with `RateLimitResult` JSON and RFC headers. |
| `GET` | `/v1/guard/tiers` | `Configuration` | Returns active `FREE`, `PRO`, and `ENTERPRISE` `TierPolicy` definitions. |
| `GET` | `/v1/guard/metrics` | `Telemetry` | Returns `TrafficMetrics` (request totals, RPS, rolling P95 latency, active concurrency, `is_shedding`, per-tier breakdown). |
| `POST` | `/v1/guard/reset/{key}` | `Management` | Resets rate-limit counters for a specific client `key`. |
| `GET`, `POST` | `/proxy/{target_path}` | `Reverse Proxy` | Middleware-protected demonstration proxy route returning resolved `client_key`, `client_tier`, `target_path`, and timestamp. |
| `WS` | `/ws/traffic` | WebSocket | Streams `TrafficMetrics` JSON snapshots every `0.5` seconds. |

---

## ⚙️ Configuration (`.env.example` & `GuardConfig`)

`GuardConfig.resolve_api_key_tiers()` reads `ATG_API_KEYS_FILE` and `ATG_API_KEYS` directly from the process environment (`os.environ`). Engine, tier policy, and load-shedding parameters are defined in `.env.example` and validated through Pydantic v2 configuration models (`GuardConfig`, `EngineConfig`, `PolicyConfig`, `AdaptiveShedConfig`):

| Variable (`.env.example`) | `GuardConfig` Field | Default | Description |
|---------------------------|---------------------|---------|-------------|
| `ATG_SERVICE_HOST` | `service_host` | `0.0.0.0` | Bind host for the FastAPI service (`atg serve` defaults to `127.0.0.1` unless `--host` is passed). |
| `ATG_SERVICE_PORT` | `service_port` | `8000` | TCP listen port (`1024`–`65535`). |
| `ATG_API_KEY_HEADER` | `api_key_header` | `X-API-Key` | HTTP header inspected for client API key lookup. |
| `ATG_API_KEYS_FILE` | `api_keys_file` | `None` | Path to a JSON file mapping API keys to tiers (`{"key": "PRO"}`), loaded via `os.environ`. |
| `ATG_API_KEYS` | `api_key_tiers` | `{}` | Inline JSON object in `os.environ` mapping API keys to `FREE`, `PRO`, or `ENTERPRISE`. |
| `ATG_STORAGE_BACKEND` | `engine.storage_backend` | `memory` | Storage engine selector: `memory` (`InMemoryLimiter`) or `redis` (`RedisLimiter` fallback adapter). |
| `ATG_REDIS_URL` | `engine.redis_url` | `redis://localhost:6379/0` | Redis connection URL setting on `EngineConfig`. |
| `ATG_DEFAULT_ALGORITHM` | `engine.default_algorithm` | `SLIDING_WINDOW` | Default rate-limiting algorithm (`SLIDING_WINDOW` or `TOKEN_BUCKET`). |
| `ATG_WINDOW_SIZE_SEC` | `engine.window_size_sec` | `60` | Base rate-limiting window duration in seconds (`1`–`3600`). |
| `ATG_FREE_RATE_PER_MIN` | `policies.free_rate_per_min` | `60` | `FREE` tier allowed requests per minute (`priority_level=1`). |
| `ATG_FREE_BURST` | `policies.free_burst` | `15` | `FREE` tier token-bucket burst capacity. |
| `ATG_PRO_RATE_PER_MIN` | `policies.pro_rate_per_min` | `600` | `PRO` tier allowed requests per minute (`priority_level=5`). |
| `ATG_PRO_BURST` | `policies.pro_burst` | `80` | `PRO` tier token-bucket burst capacity. |
| `ATG_ENTERPRISE_RATE_PER_MIN` | `policies.enterprise_rate_per_min` | `6000` | `ENTERPRISE` tier allowed requests per minute (`priority_level=10`). |
| `ATG_ENTERPRISE_BURST` | `policies.enterprise_burst` | `500` | `ENTERPRISE` tier token-bucket burst capacity. |
| `ATG_SHED_ENABLED` | `shedding.enabled` | `true` | Enables adaptive latency and concurrency load shedding. |
| `ATG_SHED_P95_LATENCY_THRESHOLD_MS` | `shedding.p95_latency_threshold_ms` | `400.0` | Rolling nearest-rank P95 latency threshold (ms) that triggers overload shedding. |
| `ATG_SHED_CONCURRENCY_CEILING` | `shedding.concurrency_ceiling` | `100` | Active concurrent request ceiling that triggers overload shedding. |
| `ATG_SHED_LATENCY_WINDOW_SAMPLES` | `shedding.latency_window_samples` | `200` | Maximum rolling latency samples retained in the P95 evaluation deque. |
| `ATG_SHED_MIN_SHED_PRIORITY` | `shedding.min_shed_priority` | `3` | Tiers with `priority_level <= min_shed_priority` are shed during overload. |

---

## 🧪 Running Tests & Linter

The automated test suite verifies sliding-window decay, token-bucket burst replenishment and monotonic clock handling, multithreaded `RLock` safety, nearest-rank P95 load shedding, server-side API-key tier resolution, anti-spoofing middleware behavior, WebSocket telemetry, OpenAPI examples, and CLI commands:

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Extension Points

- **Storage Backend (`RedisLimiter` Adapter)**: `InMemoryLimiter` provides full thread-safe single-process rate limiting out of the box with zero external dependencies. `RedisLimiter` currently acts as a drop-in `BaseLimiterBackend` scaffold that delegates to `InMemoryLimiter` for standalone/CI execution; multi-replica shared counters require wiring an async Redis Lua driver into `RedisLimiter`.
- **Demonstration Proxy Route**: `GET/POST /proxy/{target_path}` demonstrates `TrafficGuardMiddleware` quota enforcement and client identification; production reverse-proxy forwarding to upstream origin URLs is performed either by mounting `TrafficGuardMiddleware` directly on your FastAPI application or calling `POST /v1/guard/check` from NGINX/Envoy.
- **In-Process CLI Inspection**: `atg inspect-keys` and `atg metrics` instantiate a local `TrafficGuardManager` from `GuardConfig`; live telemetry from a running `atg serve` process is queried via `GET /v1/guard/metrics` or `WS /ws/traffic`.

---

## 🖼️ User Interface & System Preview

*Captured directly from the FastAPI Swagger UI (`/docs`), CLI runner (`python -m api_traffic_guard.cli --help`), and automated `pytest` suite.*

![FastAPI Swagger UI overview showing System, Sidecar Evaluator, Configuration, Telemetry, Management, and Reverse Proxy endpoints](screenshots/03_api_docs.png)

![Swagger UI POST /v1/guard/check evaluation returning HTTP 200 with RateLimitResult JSON and X-RateLimit headers](screenshots/03_api_call1_post-v1-guard-check.png)

![Automated test suite execution output showing 26 pytest checks passing](screenshots/01_tests.png)

![CLI help output displaying test-load, inspect-keys, metrics, and serve commands](screenshots/04_cli_1.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.

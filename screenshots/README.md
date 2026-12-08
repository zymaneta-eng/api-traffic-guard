# Screenshots

### Automated Test Suite Summary (`pytest -q`)

![Automated test suite execution output showing 26 pytest checks passing](01_tests.png)

### Swagger UI: Sidecar Rate-Limit Evaluation (`POST /v1/guard/check`)

![Swagger UI POST /v1/guard/check response showing RateLimitResult JSON and X-RateLimit HTTP headers for a PRO tier key](03_api_call1_post-v1-guard-check.png)

### Swagger UI: Active Client Tier Policies (`GET /v1/guard/tiers`)

![Swagger UI GET /v1/guard/tiers response showing FREE, PRO, and ENTERPRISE rate limits, burst capacities, and priority levels](03_api_call2_get-v1-guard-tiers.png)

### FastAPI OpenAPI 3.1 Interactive Documentation (`/docs`)

![FastAPI Swagger UI endpoint reference and Pydantic schemas for API Traffic Guard v1.0.0](03_api_docs.png)

### CLI Help & Available Commands (`python -m api_traffic_guard.cli --help`)

![CLI help output listing test-load, inspect-keys, metrics, and serve commands](04_cli_1.png)

---
name: simulate-failures
description: Configure Beeceptor mock rules that simulate failures, latency, rate limits, timeouts, and retry scenarios. Use when the user wants to test error handling, retries, backoff, circuit breakers, or resilience — e.g. "first call returns 500, second succeeds", "add a 3 second delay", "return 429 on /limited".
---

# Simulate failures and latency

1. **Identify the scenario**: fixed error, intermittent failure, slow response, rate limit, or sequence (fail N times, then succeed).
2. **Pick the mechanism.**
   - Fixed error or delay: a dedicated mock rule with the status code, body, and delay.
   - Sequences (e.g. 500 then 200) or intermittent failures: use Beeceptor's stateful or weighted response features so behavior changes across calls.
3. **Use realistic error bodies and headers** (e.g. `Retry-After` on 429, a JSON error object matching the real service).
4. **Keep failure rules separate** from happy-path rules, on distinct paths where possible, so tests stay deterministic.
5. **Hand back a test plan**: for each scenario, the curl command, the expected sequence of responses, and how to reset state if the scenario is stateful.

Never remove or overwrite existing success rules to add a failure; add alongside them or ask first.

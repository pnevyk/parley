# Software, `propose n` (solution design)

> **User:** we need rate limiting on the public API. propose 3

> **Agent:**
> **Recommendation:** a) gateway-level limits. Cheapest, and it covers every endpoint.
>
> - a) **Gateway limits.** Config only, ~2 h. Per-IP limits only, no per-user quotas.
> - b) **Middleware with Redis.** ~2 days. Per-user and per-plan quotas. Adds a Redis dependency.
> - c) **Third-party service.** ~1 day. Analytics included. Monthly cost, and a vendor in the request path.
>
> Reply `go a`, `refine b`, or `more` for details.

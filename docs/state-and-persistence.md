# State and persistence

## Summary

The application is stateless apart from one in-process cache. It has no database, no session store, no cookie, and no files written at runtime.

## Server-side state inventory

| State | Location | Representation | Lifetime | Consistency |
|-------|----------|----------------|----------|-------------|
| Output-cache entry for `/api/nucicraft/server` | ASP.NET Core Output Cache (memory) | Serialised `200 OK` response bytes | `NuciCraftApi:CacheDurationInMinutes`, minimum 30 minutes | Per process; not shared between instances |
| Configuration | `IConfiguration` | Settings from files, environment, and arguments | Process lifetime (with provider-specific reload) | Read on access |
| Shared `HttpClient` | DI singleton | Socket pool and handler | Process lifetime | Thread-safe by design |

There is no application state that survives a restart, and no state that must be migrated.

## What the output cache does and does not hold

- The `NuciCraft` policy is registered as `policy => policy.Expire(TimeSpan.FromMinutes(cacheDurationInMinutes))`. It declares only an expiry, no tag, no vary-by, and no response predicate.
- The endpoint is cached with `.CacheOutput(CachePolicyName)`.
- ASP.NET Core's default behaviour does not cache responses that are not `200` or that have no body, so the `503` outcome is not held for the window. Whether an empty `200` (the `NOT_FOUND` case) is retained is not asserted by any test; see [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md).

## Scaling implications

```mermaid
flowchart LR
    U1[Visitor] --> I1[Instance A cache]
    U2[Visitor] --> I2[Instance B cache]
    I1 -->|miss| API[NuciCraft API]
    I2 -->|miss| API
```

Because the cache is in-memory and per-process, each instance maintains an independent entry. With *N* instances behind a load balancer, the upstream may receive up to *N* calls per cache window instead of one. The minimum 30-minute expiry bounds that rate rather than eliminating it.

To share state across instances, a distributed cache (for example Redis) would be required, and the output cache policy would need a distributed store. No such dependency is present today.

## Restart behaviour

A restart clears the cache. The first request afterwards performs an upstream call, subject to the 30-second client timeout. There is no warm-up step.

## Browser-side state

The site sets no cookie and stores nothing in `localStorage` or `sessionStorage`. The only transient client state is the value written into `#server-players` until the page is reloaded.

## Related documents

- [data-model.md](./data-model.md)
- [flows/player-count-retrieval.md](./flows/player-count-retrieval.md)
- [concurrency-and-scheduling.md](./concurrency-and-scheduling.md)
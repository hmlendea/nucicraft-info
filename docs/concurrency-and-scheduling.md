# Concurrency and scheduling

## Threading model

The application is a standard ASP.NET Core host: each inbound HTTP request is handled by a thread-pool thread, and all upstream work is asynchronous I/O. There is no background service, no scheduled job, no timer, and no worker thread created by this repository.

## Asynchronous boundaries

| Boundary | Async mechanism |
|----------|-----------------|
| Endpoint handler | `async` lambda returning `Task<IResult>` internally, awaiting `GetServerAsync()`. |
| Service | `Task<GetServerResponse?> GetServerAsync()` awaits `client.SendRequestAsync(...)`. |
| HTTP transport | `HttpClient.SendAsync`, asynchronous and non-blocking. |

No `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()` is used in the production code, so no thread-pool starvation risk is introduced by blocking. The architecture convention suite enforces broad style rules and would flag many blocking patterns.

## Shared resources

| Resource | Sharing | Thread-safety notes |
|----------|---------|---------------------|
| `HttpClient` | Singleton, shared by every request | `HttpClient` is safe for concurrent requests. The 30-second timeout applies per request. |
| `INuciApiClient` | Singleton | `NuciApiClient` wraps the shared `HttpClient`; safe for concurrent use assuming the library is stateless. |
| `INuciCraftService` | Singleton | Stateless apart from immutable static properties and injected dependencies; builds a fresh authorisation-info object per call. No mutable shared field exists, so concurrent calls cannot interfere. |
| Output cache | Singleton (framework) | Thread-safe framework implementation. |
| `IConfiguration` | Singleton | Safe for concurrent reads. |

## Concurrency behaviour with the cache

Concurrent misses for the same route may each perform an upstream call because the output cache does not implement request coalescing by default. Under a burst of first requests after a restart, the upstream could receive several near-simultaneous calls. The 30-minute window makes this rare, and the design tolerates it; the upstream rate is bounded by the burst size, not the total traffic.

## Requests per second

No rate limiter is registered. The practical inbound ceiling is set by the web server and the process, and the upstream ceiling is set by the cache window per instance (see [state-and-persistence.md](./state-and-persistence.md)).

## Related documents

- [components/host-and-composition.md](./components/host-and-composition.md)
- [state-and-persistence.md](./state-and-persistence.md)
- [error-handling.md](./error-handling.md)
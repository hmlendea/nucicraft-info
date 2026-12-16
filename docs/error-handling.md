# Error handling

## Error taxonomy by layer

| Layer | Source of error | Handling |
|-------|-----------------|----------|
| Startup | Invalid `CacheDurationInMinutes` | `ArgumentOutOfRangeException` thrown from `Program.Main`; the process does not start. |
| Startup | Empty `BaseUrl` | `ArgumentException` thrown while resolving `INuciApiClient`; the process does not start. |
| Service | Upstream `NOT_FOUND` | Returned as `null`; not an error. |
| Service | Any other API error or non-content success | `HttpRequestException` with a message naming the `Server` resource. |
| Service | Transport failure, timeout | Propagates as an exception from the client. For the `503` mapping to occur, it must be an `HttpRequestException` or derive from it. |
| Endpoint | `HttpRequestException` | `Results.StatusCode(503)`. |
| Endpoint | Any other exception | Unhandled at the endpoint; reaches the pipeline exception handler in non-Development, producing `/Error`. |
| Presentation | Unhandled component exception | Framework exception handler; `/Error` outside Development. |
| Browser | Failed fetch, non-OK status, missing count, JSON parse failure | Swallowed; the `—` placeholder remains. |

## Deliberate choices

### `NOT_FOUND` is not a `404`

The upstream reporting that the `Server` resource does not exist is treated as "no data", not as a client error on the local endpoint. The browser script has no meaningful distinction to draw and simply leaves the placeholder. Returning `404` would also be cached differently and would risk confusing a browser or monitoring tool. `ServerEndpointTests` locks this behaviour.

### `503` carries no body

The endpoint returns a bare status code. No error envelope is defined, so monitoring should rely on the status code. If a machine-readable error is needed later, it must be added consistently with the cache policy, since a cached error body would persist for the window.

### No retry, no circuit breaker

The service performs a single upstream attempt. There is no retry loop and no circuit breaker. The cache window and the 30-second timeout are the resilience mechanisms. This is adequate for a best-effort player count; a retry policy would need to avoid amplifying load on an already failing upstream.

### Silent client degradation

`info.js` uses an empty `catch`. This is intentional because the count is supplementary information. The consequence, recorded in the README's limitations, is that a permanently unavailable API is indistinguishable from a slow one.

## Startup failure behaviour

A configuration error throws before `app.Run()`, so the host never begins listening. Container orchestration or a process manager will observe a non-zero exit and, depending on policy, restart or surface the failure. The exception messages name the exact configuration key, which is deliberate for operability.

## Related documents

- [flows/player-count-retrieval.md](./flows/player-count-retrieval.md)
- [logging.md](./logging.md)
- [troubleshooting.md](./troubleshooting.md)
- [invariants.md](./invariants.md)
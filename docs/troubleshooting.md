# Troubleshooting

| Symptom | Probable cause | Resolution |
|----------|----------------|------------|
| The process exits immediately with `ArgumentOutOfRangeException` naming `NuciCraftApi:CacheDurationInMinutes` | The configured cache duration is below 30 | Set `NuciCraftApi:CacheDurationInMinutes` to 30 or more. The minimum is enforced to protect the upstream API. |
| The process exits immediately with `ArgumentException` naming `baseUrl` | `NuciCraftApi:BaseUrl` is empty or whitespace | Provide a non-empty base address to the running NuciCraft API. |
| The player count stays at `—` | The script received a non-OK status, the response lacked `onlinePlayersCount`, or the request failed | Inspect `/api/nucicraft/server` directly. A `503` points to the API key or the base URL; an empty `200` means the upstream reported `NOT_FOUND`. |
| `/api/nucicraft/server` returns `503 Service Unavailable` | The API rejected the bearer token, the base URL does not resolve, or the transport failed | Confirm `NuciCraftApi:ApiKey` is a valid token and `NuciCraftApi:BaseUrl` is reachable from the host. |
| `/api/nucicraft/server` returns `200` with an empty body | The upstream returned `NOT_FOUND`, or a non-content response that did not raise an exception | Verify the upstream exposes the `Server` resource. This is by design; see [error-handling.md](./error-handling.md). |
| `dotnet test` fails with a missing `Microsoft.NET.Sdk.Common.targets` under a versioned SDK path | The required .NET 10 SDK is not installed, or the SDK installation is incomplete | Install the .NET 10 SDK matching the target framework and re-run. |
| `/api/nucicraft/server` returns `503`, but the API is healthy and the key is valid | The response was not a `NuciApiContentResponse<GetServerResponse>` and the error code was not `NOT_FOUND`, so the service threw | Check the upstream response envelope shape; an unexpected envelope causes the generic failure path. |
| The presentation looks unstyled or icons are missing | A browser-facing CDN is unreachable | This is a CDN outage. The content remains readable; see [integrations.md](./integrations.md). |
| A redirect page shows `Redirecting...` and does not navigate | JavaScript is disabled in the browser | Enable JavaScript. The navigation runs in the client after hydration. |
| The player count is stale | The response is cached for `NuciCraftApi:CacheDurationInMinutes` | Expected. Reduce the duration to a value of at least 30 if a shorter window is acceptable. |
| A new page is not reached (`/not-found` shown) | The route is not declared on a component in the production assembly | Declare `@page "/path"` on a component under `Components/Pages/` and rebuild. |
| A new source file fails the architecture tests | A repository convention is violated | Review the failing convention test; the usual causes are a missing `sealed`, an unbraced body, a file-scoped namespace, or a type name that does not match the file name. |

## Diagnostic sequence for the player count

1. Request `/api/nucicraft/server` directly and record the status and body.
2. If `503`, inspect `NuciCraftApi:BaseUrl` and `NuciCraftApi:ApiKey` as the process sees them.
3. If the body is empty, the upstream reported the resource as absent or returned a non-content response.
4. If the status is `200` with server JSON but the page still shows `—`, the problem is in the browser: check the request in the network panel and whether `#server-players` exists.

## Related documents

- [error-handling.md](./error-handling.md)
- [configuration.md](./configuration.md)
- [flows/player-count-retrieval.md](./flows/player-count-retrieval.md)
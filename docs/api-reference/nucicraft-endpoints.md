# Component: NuciCraftEndpoints

Source: `NuciCraftInfo/Endpoints/NuciCraftEndpoints.cs`.

This file declares the API endpoint mapper; it is called a Minimal API endpoint, not an MVC controller. It is documented here as the API surface's controller file for indexing purposes.

## Route

### `GET /api/nucicraft/server`

| Field | Contract |
|-------|----------|
| Controller action | `NuciCraftInfo.Endpoints.NuciCraftEndpoints.MapNuciCraftEndpoints` (maps an inline lambda) |
| Authentication / authorisation | None for the inbound browser request. The server authenticates outbound to the upstream API with a bearer key. |
| Request | No path parameters, query parameters, required headers, or body. |
| Success | `200 OK`, JSON `GetServerResponse` with top-level fields `name`, `hostname`, `javaEditionPort`, `bedrockEditionPort`, and `onlinePlayersCount`. |
| Empty result | `200 OK` with an empty body when the upstream returns `NOT_FOUND` or another non-content response that does not cause an exception. |
| Upstream failure | `503 Service Unavailable` with no documented JSON error body. |
| Cache | Output cache policy `NuciCraft`, expiry `NuciCraftApi:CacheDurationInMinutes` (default 30; minimum 30). |
| Side effects | On cache miss, issues an authenticated `GET` to the upstream `Server` resource. No mutation. |
| Idempotency | GET is read-only. Repeated calls during the cache window may be served without an upstream request. |

**Example success response:**

```json
{
  "name": "NuciCraft",
  "hostname": "mc.nucilandia.ro",
  "javaEditionPort": 25565,
  "bedrockEditionPort": 19132,
  "onlinePlayersCount": 12
}
```

Values are illustrative.

**Error scenarios:**

| Condition | Status | Body |
|-----------|--------|------|
| Upstream returns a content response | `200` | Serialised `GetServerResponse` at top level. |
| Upstream returns error code `NOT_FOUND` | `200` | Empty. |
| Upstream returns a different error or the HTTP transport raises `HttpRequestException` | `503` | No error body is specified in this code. |
| Endpoint request itself is malformed | No custom validation; framework routing handles it. The route has no client-supplied parameters. |

**Flow:** [Player count retrieval](../flows/player-count-retrieval.md).

**Verification:** `NuciCraftInfo.IntegrationTests.Endpoints.ServerEndpointTests` tests success, bearer token, required metadata headers, `NOT_FOUND`, a non-content response, HTTP errors, transport failure, and output-cache reuse.

## Global API policies

- **Versioning:** No version segment, version header, or version negotiation is implemented. The stable route is unversioned.
- **Authentication:** No inbound authentication or authorisation is configured.
- **Rate limiting:** No ASP.NET Core rate limiter is registered. Output caching is the only control on repeated requests.
- **Throttling:** None beyond the 30-minute minimum output-cache expiry.

## Related documents

- [INDEX.md](./INDEX.md)
- [application services](../components/application-services.md)
- [data model](../data-model.md)
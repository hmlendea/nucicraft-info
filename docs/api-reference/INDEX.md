# API reference

## Endpoints

| Method | Path | Controller | Action | Auth |
|--------|------|------------|--------|------|
| `GET` | `/api/nucicraft/server` | `NuciCraftEndpoints` | Inline lambda in `MapNuciCraftEndpoints` | None inbound; server-to-server bearer key upstream. |

[Detailed endpoint contract](./nucicraft-endpoints.md).

## Global policies

- **Authentication schemes:** No inbound authentication scheme. The application uses a bearer token when calling the NuciCraft API; the credential is server-side configuration.
- **Versioning:** The route is unversioned; no route, query, header, or media-type versioning is configured.
- **Rate limiting / throttling:** No rate-limiting middleware is configured. The named `NuciCraft` output cache policy caches the endpoint for `NuciCraftApi:CacheDurationInMinutes` (default 30, minimum 30) and is the only request-reduction mechanism.
- **Error policy:** Upstream `HttpRequestException` maps to `503 Service Unavailable`. `NOT_FOUND` maps to `200 OK` with an empty body. See [Error handling](../error-handling.md).

## Related documentation

- [Flow: player count retrieval](../flows/player-count-retrieval.md)
- [Component: application services](../components/application-services.md)
- [Data model](../data-model.md)
- [API usage examples](../api-usage-examples.md)
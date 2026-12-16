# API usage examples

Examples for the application's own public API. The NuciCraft API key is used only by the server; do not pass it in a browser request.

## Retrieve server information

```http
GET /api/nucicraft/server HTTP/1.1
Host: nucicraft.example
Accept: application/json
```

The endpoint requires no inbound authentication, query string, or body. Replace `nucicraft.example` with the hostname of the deployed application.

### Success

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "name": "NuciCraft",
  "hostname": "mc.nucilandia.ro",
  "javaEditionPort": 25565,
  "bedrockEditionPort": 19132,
  "onlinePlayersCount": 12
}
```

The values are illustrative; the endpoint relays the upstream API's current public server information. JSON fields are defined in [`GetServerResponse`](./components/integration-models.md).

### Missing upstream resource

When the NuciCraft API reports the resource as `NOT_FOUND`, the application returns `200 OK` with an empty body. It does not return a `404` in this case.

### Upstream failure

When the API client reports a different API error or a network failure as `HttpRequestException`, the endpoint returns:

```http
HTTP/1.1 503 Service Unavailable
```

The endpoint does not define a JSON error envelope or a response body for this status.

## Caching

The endpoint response is cached under the `NuciCraft` output-cache policy. `NuciCraftApi:CacheDurationInMinutes` controls expiry and defaults to 30 minutes. Startup rejects any value below 30. A repeat `GET` inside the expiry window returns the cached response and does not issue another upstream call.

## Browser consumer

`wwwroot/js/info.js` calls the endpoint with a same-origin `fetch`, parses JSON only for an `ok` response, and reads only `onlinePlayersCount`. A non-OK response, absent count, or network error leaves the placeholder `—` in place.

## Related documents

- [Endpoint reference](./api-reference/nucicraft-endpoints.md)
- [Player-count flow](./flows/player-count-retrieval.md)
- [Data model](./data-model.md)
# Player Count Retrieval Flow

The only non-trivial runtime flow: from the browser script through the cached endpoint to the upstream API and back. This is the path to reason about when the count is wrong, stale, or missing.

## End-to-end sequence

```mermaid
sequenceDiagram
    autonumber
    participant JS as info.js
    participant EP as NuciCraftEndpoints
    participant OC as OutputCache
    participant SVC as NuciCraftService
    participant CL as NuciAPI.Client
    participant API as NuciCraft API
    participant DOM as #server-players

    JS->>EP: GET /api/nucicraft/server
    EP->>OC: lookup policy "NuciCraft"
    alt cache hit and not expired
        OC-->>JS: 200 OK (cached JSON)
    else cache miss
        OC->>SVC: GetServerAsync()
        SVC->>SVC: build NuciApiRequestAuthorisationInfo(ClientId, BearerToken)
        SVC->>CL: SendRequestAsync<GetServerRequest, NuciApiContentResponse<GetServerResponse>>(GET, "Server", auth)
        CL->>API: HTTPS GET /Server with bearer and X-Client-ID/Request-ID/Timestamp
        alt content response
            API-->>CL: NuciApiContentResponse<GetServerResponse>
            CL-->>SVC: response
            SVC-->>OC: contentResponse.Content
        else error NOT_FOUND
            API-->>CL: NuciApiErrorResponse(code NOT_FOUND)
            CL-->>SVC: response
            SVC-->>OC: null
        else other error or transport failure
            API-->>CL: error / exception
            CL-->>SVC: response / HttpRequestException
            SVC-->>EP: HttpRequestException
            EP-->>JS: 503 Service Unavailable
        end
        OC-->>JS: 200 OK (content JSON, or empty body for null)
        JS->>JS: if onlinePlayersCount is present, continue; else return
    end
    JS->>DOM: textContent = onlinePlayersCount
```

## Step-by-step reasoning

### 1. The trigger

`info.js` is loaded at the end of `App.razor`'s body and runs inside an immediately invoked function. It first resolves `document.getElementById('server-players')`. If the element is absent — as on the error, not-found, and redirect pages — the function returns before any request, so the endpoint is called only from the informational page.

### 2. The request

```javascript
fetch('/api/nucicraft/server')
```

A relative URL, so the same scheme, host, and port as the page. No headers are set and no credentials are included.

### 3. The cache lookup

The endpoint carries `.CacheOutput(CachePolicyName)` with `CachePolicyName == "NuciCraft"`. The policy, registered in `Program`, is `Expire(TimeSpan.FromMinutes(cacheDurationInMinutes))`. On a hit the browser receives the previously stored response and `NuciCraftService` is not invoked, so the upstream is not contacted. This is what makes the endpoint safe to poll.

### 4. The service call

On a miss, `NuciCraftService.GetServerAsync()`:

1. Builds `new NuciApiRequestAuthorisationInfo { ClientId = "NuciCraftInfo", BearerToken = configuration.GetValue<string>("NuciCraftApi:ApiKey") }`.
2. Sends `HttpMethod.Get` with `new GetServerRequest()` (an empty request contract) and the resource `"Server"`.

`ClientId` and `ServerResource` are static properties (`ClientIdentifier`, `ServerResource`), so they are single-sourced.

### 5. Response classification — the key decision

`NuciCraftService` inspects the returned `NuciApiResponse` in this order:

| Condition | Result |
|-----------|--------|
| `response is NuciApiContentResponse<GetServerResponse>` | Return `contentResponse.Content`. |
| `response is NuciApiErrorResponse` with `Code == NuciApiResponseCodes.ErrorCodes.NotFound` | Return `null`. |
| Anything else | Throw `HttpRequestException` with a message naming the `Server` resource. |

The ordering matters: the content check comes first, so a content response is never misread as an error. The `NOT_FOUND` check is a string comparison through `string.Equals`. Every remaining outcome — a non-content success, a different error code such as `FORBIDDEN` or `UNAUTHORIZED`, or an exception thrown by the client — becomes an `HttpRequestException`.

### 6. The endpoint decision

```csharp
try { return Results.Json(await service.GetServerAsync()); }
catch (HttpRequestException) { return Results.StatusCode(503); }
```

`Results.Json(null)` produces a `200` with no meaningful body, so the `null` case from a `NOT_FOUND` yields an empty `200`, not a `404`. The `503` is emitted only for `HttpRequestException`.

### 7. Serialisation

`Results.Json` serialises the `GetServerResponse` instance. Because the contract declares `[JsonPropertyName]` names (`name`, `hostname`, `javaEditionPort`, `bedrockEditionPort`, `onlinePlayersCount`) and derives from `NuciApiResponseContent`, the JSON returned to the browser carries those properties at the top level, with no `content` envelope. `ServerEndpointTests` asserts this: it checks `hostname` and `onlinePlayersCount` at the root and that a `content` property does **not** exist.

### 8. The DOM update

`info.js` continues only when the response is `ok` and the parsed object exposes a non-null `onlinePlayersCount`; otherwise it returns, leaving `—`. It then sets `playersElement.textContent` to the count. Network and parse failures are swallowed by an empty `catch`, so the page never surfaces a scripting error to the visitor.

## Timings and thresholds

| Parameter | Value | Source |
|-----------|-------|--------|
| HTTP client timeout | 30 seconds | `Program.cs` |
| Cache expiry | `NuciCraftApi:CacheDurationInMinutes`, minimum 30 | `Program.cs` |
| Typewriter period | 2000 ms | `Home.razor` `data-period` |

## Failure matrix

| Failure | Endpoint result | Browser result |
|---------|-----------------|----------------|
| Upstream `FORBIDDEN` / `UNAUTHORIZED` / `500` | `503` | `—` remains |
| Upstream unreachable | `503` (client throws, service throws) | `—` remains |
| Upstream `NOT_FOUND` | `200` empty | `—` remains |
| Upstream non-content success with a different code | `503` | `—` remains |
| Script fails to parse the response | Not applicable | `—` remains |

## Related documents

- [components/application-services.md](../components/application-services.md)
- [components/integration-models.md](../components/integration-models.md)
- [api-reference/nucicraft-endpoints.md](../api-reference/nucicraft-endpoints.md)
- [error-handling.md](../error-handling.md)
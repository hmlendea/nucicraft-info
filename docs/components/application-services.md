# Application Services

The service layer in `NuciCraftInfo/Service/`, composed of the `INuciCraftService` contract and the sealed `NuciCraftService` implementation.

## Contract

```csharp
public interface INuciCraftService
{
    public Task<GetServerResponse?> GetServerAsync();
}
```

A single nullable-returning asynchronous operation. The nullable return is the mechanism by which "the API reports this resource does not exist" is expressed without an exception.

## Implementation

`NuciCraftService` is a `sealed` class using a primary constructor:

```csharp
public sealed class NuciCraftService(
    IConfiguration configuration,
    INuciApiClient client) : INuciCraftService
```

Two static read-only properties single-source the constants:

| Member | Value | Purpose |
|--------|-------|---------|
| `ServerResource` | `"Server"` | The API resource name appended to the base URL. |
| `ClientIdentifier` | `"NuciCraftInfo"` | The `X-Client-ID` metadata the API boundary expects. |

## `GetServerAsync` in detail

```mermaid
flowchart TD
    Start[GetServerAsync] --> Auth[Build authorisation info: ClientId, BearerToken from NuciCraftApi:ApiKey]
    Auth --> Send[client.SendRequestAsync with GET, GetServerRequest, resource Server]
    Send --> Content{is NuciApiContentResponse?}
    Content -->|yes| Return[return Content]
    Content -->|no| NotFound{is NuciApiErrorResponse with code NOT_FOUND?}
    NotFound -->|yes| Null[return null]
    NotFound -->|no| Throw[throw HttpRequestException]
```

### Authorisation metadata

```csharp
NuciApiRequestAuthorisationInfo authorisationInfo = new()
{
    ClientId = ClientIdentifier,
    BearerToken = configuration.GetValue<string>("NuciCraftApi:ApiKey")
};
```

The key is read from configuration on every call, so a configuration provider that supplies a changed value is honoured without restarting. The value is used only as the bearer token on the outbound request and never appears in a response.

### The request

```csharp
NuciApiResponse response = await client.SendRequestAsync<
    GetServerRequest,
    NuciApiContentResponse<GetServerResponse>>(
        HttpMethod.Get,
        new GetServerRequest(),
        authorisationInfo,
        ServerResource
    );
```

`NuciAPI.Client` derives the request URL from the resource name and attaches the bearer token and the `X-Client-ID`, `X-Request-ID`, and `X-Timestamp` headers that the API boundary requires.

### Classification

The three-way classification is ordered deliberately:

1. **Content response first.** If the response can be interpreted as `NuciApiContentResponse<GetServerResponse>`, its `Content` is returned. Checking content before errors ensures a successful payload is never misclassified.
2. **`NOT_FOUND` second.** Only when the response is a `NuciApiErrorResponse` whose `Code` equals `NuciApiResponseCodes.ErrorCodes.NotFound` is `null` returned. The comparison uses `string.Equals`.
3. **Everything else throws.** Any other error code, and any non-content success, produces `throw new HttpRequestException($"The NuciCraft API did not return the '{ServerResource}' resource information successfully.")`.

A transport failure raised inside `SendRequestAsync` propagates as whatever exception the client surfaces; the endpoint catches `HttpRequestException`, so the client's transport exceptions must be of that type or derive from it for the `503` mapping to occur (the integration test's `StubHttpMessageHandler` throws `HttpRequestException` to model this).

### Why the service owns classification

The endpoint must not know about `NuciApiErrorResponse` or `NuciApiResponseCodes`; those are integration concerns. The service must not know about HTTP status codes; those are transport concerns. Placing the boundary between them makes the endpoint a two-branch decision and keeps the API vocabulary in one file.

## Testability

The integration tests replace the singleton `HttpClient` with one backed by `StubHttpMessageHandler`, so the whole chain from endpoint through `NuciApiClient` to the handler is exercised without network access. The service itself has no dedicated unit test; it is covered through the endpoint integration tests.

## Related documents

- [components/integration-models.md](./integration-models.md)
- [flows/player-count-retrieval.md](../flows/player-count-retrieval.md)
- [error-handling.md](../error-handling.md)
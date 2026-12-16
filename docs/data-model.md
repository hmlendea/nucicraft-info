# Data model

NuciCraft Info Website has no database and persists no durable state. Its data model is limited to the request and response contracts that cross the upstream API boundary and the transient cache entry that holds a serialised response.

## Contracts

```mermaid
classDiagram
    class NuciApiRequest
    class GetServerRequest
    class NuciApiResponseContent
    class GetServerResponse {
        +string Name
        +string Hostname
        +int JavaEditionPort
        +int BedrockEditionPort
        +int OnlinePlayersCount
    }

    NuciApiRequest <|-- GetServerRequest
    NuciApiResponseContent <|-- GetServerResponse
```

| Type | Namespace | Base | Wire role |
|------|-----------|------|-----------|
| `GetServerRequest` | `NuciCraftInfo.Requests` | `NuciApiRequest` | Outbound request to the `Server` resource. Declares no fields. |
| `GetServerResponse` | `NuciCraftInfo.Responses` | `NuciApiResponseContent` | Upstream content and the browser-facing JSON payload. |

## Field mapping

| C# property | JSON name | Type | Default | Notes |
|-------------|-----------|------|---------|-------|
| `Name` | `name` | `string` | `string.Empty` | Server name. |
| `Hostname` | `hostname` | `string` | `string.Empty` | Connection address. |
| `JavaEditionPort` | `javaEditionPort` | `int` | `0` | Java edition port. |
| `BedrockEditionPort` | `bedrockEditionPort` | `int` | `0` | Bedrock edition port. |
| `OnlinePlayersCount` | `onlinePlayersCount` | `int` | `0` | Online players. |

The `[JsonPropertyName]` attributes are authoritative; the global JSON naming policy is not relied upon.

## Relationships and invariants

- A `GetServerResponse` is always produced by deserialising the `content` field of an upstream `NuciApiContentResponse<GetServerResponse>`, or it is absent (`null`) when the upstream reports `NOT_FOUND`.
- No relationship exists between `GetServerResponse` instances; there is no identity, no aggregate, and no collection.
- The empty response case is modelled as `null` at the service boundary, which the endpoint serialises to an empty body. See [invariants.md](./invariants.md).

## Storage

| Store | Contents | Lifetime |
|-------|----------|----------|
| Output cache (`NuciCraft` policy) | The serialised `200 OK` HTTP response for `/api/nucicraft/server`. | `NuciCraftApi:CacheDurationInMinutes`, minimum 30 minutes; lost on process restart. |

There is no entity framework, no migration, and no schema. See [state-and-persistence.md](./state-and-persistence.md).

## Related documents

- [components/integration-models.md](./components/integration-models.md)
- [state-and-persistence.md](./state-and-persistence.md)
- [api-usage-examples.md](./api-usage-examples.md)
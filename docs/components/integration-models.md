# Integration Models

The NuciCraft API request and response contracts in `NuciCraftInfo/Requests/` and `NuciCraftInfo/Responses/`.

## `GetServerRequest`

```csharp
public sealed class GetServerRequest : NuciApiRequest
{
}
```

An empty request type. The HTTP verb and resource name (`GET`, `Server`) are supplied separately by `NuciCraftService`; no query or body fields are declared here. The type exists because `NuciAPI.Client.SendRequestAsync<TRequest, TResponse>` is generic over a request type.

## `GetServerResponse`

```csharp
public sealed class GetServerResponse : NuciApiResponseContent
```

A mutable class that derives from the NuciAPI content base and provides defaults for every field. The `JsonPropertyName` attributes are wire-contract names, not implementation details.

| JSON property | C# property | Type | Default | Meaning |
|---------------|-------------|------|---------|---------|
| `name` | `Name` | `string` | `string.Empty` | Server display name. |
| `hostname` | `Hostname` | `string` | `string.Empty` | Address players use to connect. |
| `javaEditionPort` | `JavaEditionPort` | `int` | `0` | Port for Java Edition. |
| `bedrockEditionPort` | `BedrockEditionPort` | `int` | `0` | Port for Bedrock Edition. |
| `onlinePlayersCount` | `OnlinePlayersCount` | `int` | `0` | Current online player count. |

## Two different envelopes

The upstream API returns the `GetServerResponse` inside a `NuciApiContentResponse<GetServerResponse>` envelope, whose other fields include the success flag, message, response code, and HMAC. `NuciCraftService` unwraps this by returning `contentResponse.Content`. The local Minimal API endpoint then serialises that content object at the top level, omitting the upstream envelope. The browser therefore consumes:

```json
{
  "name": "NuciCraft",
  "hostname": "mc.nucilandia.ro",
  "javaEditionPort": 25565,
  "bedrockEditionPort": 19132,
  "onlinePlayersCount": 12
}
```

The values above are illustrative. The real values are supplied by the upstream service and may change.

A `NOT_FOUND` response is not represented by the model: the service returns `null`, and the local endpoint produces an empty body with a `200` status. See [flows/player-count-retrieval.md](../flows/player-count-retrieval.md).

## Compatibility

`wwwroot/js/info.js` consumes the exact property spelling `onlinePlayersCount`. All five JSON names are explicit with `[JsonPropertyName]`, so the contract does not rely on the current global JSON naming policy. Do not rename the JSON properties without updating every consumer and the integration tests.

## Related documents

- [data-model.md](../data-model.md)
- [api-reference/nucicraft-endpoints.md](../api-reference/nucicraft-endpoints.md)
- [api-usage-examples.md](../api-usage-examples.md)
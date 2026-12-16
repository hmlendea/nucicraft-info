# Invariants

Contracts that a modification must preserve. Each entry names its evidence and, where one exists, the test that detects a violation.

## Configuration invariants

| Invariant | Evidence | Detected by |
|----------|----------|-------------|
| `NuciCraftApi:CacheDurationInMinutes` is at least 30. | `Program.Main` throws `ArgumentOutOfRangeException` with parameter name `NuciCraftApi:CacheDurationInMinutes` when the value is below 30. | `StartupConfigurationTests` (cases `29`, `0`, `-30`). |
| `NuciCraftApi:BaseUrl` is non-empty and non-whitespace. | `Program.Main` throws `ArgumentException` naming `baseUrl` when the setting is empty or whitespace. | No test; inspect on change. |
| The API key never reaches the browser. | The key is read only in `NuciCraftService` from `NuciCraftApi:ApiKey` and is used only as a bearer token on the outbound request. | `ServerEndpointTests.GivenTheServerEndpoint_WhenRequestingIt_ThenTheApiKeyIsSentAsABearerToken` and source review. |

## Endpoint invariants

| Invariant | Evidence | Detected by |
|----------|----------|-------------|
| `GET /api/nucicraft/server` returns JSON with the `GetServerResponse` shape, unwrapped, without the API envelope. | The endpoint returns `Results.Json(await service.GetServerAsync())`; `GetServerResponse` derives from `NuciApiResponseContent`, but its properties are serialised at the top level. | `ServerEndpointTests` asserts `hostname` and `onlinePlayersCount` at the root and that no `content` property exists. |
| The endpoint returns `200 OK` with an empty body when the upstream reports `NOT_FOUND` or carries no content. | `NuciCraftService` returns `null` for `NuciApiErrorResponse` with code `NOT_FOUND`, and also for any non-content response; `Results.Json(null)` serialises to nothing. | `ServerEndpointTests` `..._WhenTheApiReturnsNotFound_...` and `..._WhenTheApiReturnsNoContent_...`. |
| The endpoint returns `503 Service Unavailable` for every upstream failure. | The lambda catches `HttpRequestException`. `NuciCraftService` throws it for forbidden, unauthorised, server errors, and unreachable transports. | `ServerEndpointTests` failing-status cases and the unreachable case. |
| The endpoint is cached for the configured duration. | `CacheOutput(NuciCraftEndpoints.CachePolicyName)` with the `NuciCraft` policy registered in `Program`. | `ServerEndpointTests.GivenTheServerEndpoint_WhenRequestingItTwice_ThenTheApiIsQueriedOnce`. |
| The outbound request carries `X-Client-ID`, `X-Request-ID`, and `X-Timestamp`. | `NuciApiClient` supplies them; the service passes `ClientId = "NuciCraftInfo"`. | `ServerEndpointTests.GivenTheServerEndpoint_WhenRequestingIt_ThenTheApiMetadataHeadersAreSent`. |

## Presentation invariants

| Invariant | Evidence | Detected by |
|----------|----------|-------------|
| The `#server-players` element starts with `—`. | `Home.razor` renders `<p id="server-players">—</p>`. | `HomeTests.GivenTheHomePage_WhenRendering_ThenThePlayerCountStartsUnresolved`. |
| The Info section lists exactly seven rows. | `Home.razor` renders seven `.row` blocks in `#info`. | `HomeTests.GivenTheHomePage_WhenRendering_ThenEveryInformationRowIsListed`. |
| The three dialogs are reachable and titled. | `#modalDiscord`, `#modalMinecraftLauncher`, and `#modalSkins` each have a trigger in `#info` and a non-empty title. | `HomeTests.GivenTheHomePage_WhenRendering_ThenEveryModalIsReachableFromTheInfoSection`. |
| The Discord dialog links to the short-link redirect, not directly to Discord. | The dialog button has `href="/links/discord-invitation"`. | `HomeTests.GivenTheHomePage_WhenRendering_ThenTheDiscordModalLinksToTheInvitation`. |
| `MainLayout` renders its body unchanged. | `MainLayout.razor` is `@Body` only. | `MainLayoutTests`. |
| Each redirect page renders `Redirecting...` and navigates on first render. | Every page under `Components/Pages/Links/` has the `OnAfterRender(bool firstRender)` guard and the `NavigateTo(..., forceLoad: true)` call. | `DiscordInvitationPageTests` for the Discord page; the other four are untested (see [testing.md](./testing.md)). |
| The error page prefers the current `Activity` identifier and falls back to the HTTP trace identifier. | `Error.razor` sets `RequestId = Activity.Current?.Id ?? HttpContext?.TraceIdentifier`. | `ErrorTests` (three cases). |

## Architecture invariants

| Invariant | Evidence | Detected by |
|----------|----------|-------------|
| Every documented namespace exists. | `LayerDependencyTests.DocumentedNamespaces`. | `LayerDependencyTests`. |
| No dependency cycle exists between namespaces. | Slices `NuciCraftInfo.(**)` and `NuciCraftInfo.(*)` must be cycle-free. | `LayerDependencyTests`. |
| The production assembly references no test, persistence, or mediator framework. | `DependencyBoundaryTests` forbidden-assembly cases. | `DependencyBoundaryTests`. |
| HTTP clients are created only through `NuciWeb.HTTP`. | The production assembly must reference `NuciWeb.HTTP`, and `HttpClientCreator` must be the only creation path. | `DependencyBoundaryTests` and the source rule asserting `HttpClientCreator` is the only creation path. |
| No `InternalsVisibleTo` is declared. | `DependencyBoundaryTests`. | `DependencyBoundaryTests`. |
| Only the production assembly is loaded into the architecture model. | `DependencyBoundaryTests`. | `DependencyBoundaryTests`. |
| Every source file declares exactly one type matching the file name, in a block namespace matching its folder, with a single trailing line feed and no BOM or carriage returns. | `SourceConventionTests`, `TestSourceConventionTests`. | The corresponding architecture tests. |
| Every non-static class is sealed, every type and member declares explicit accessibility, and single-statement members are expression-bodied. | `TypeShapeConventionTests`, `ExpressionBodyConventionTests`, `CodeFormConventionTests`. | The corresponding architecture tests. |

## Compatibility invariants

| Invariant | Evidence | Change policy |
|----------|----------|---------------|
| `/api/nucicraft/server` keeps its JSON field names. | `GetServerResponse` declares the `[JsonPropertyName]` names `name`, `hostname`, `javaEditionPort`, `bedrockEditionPort`, and `onlinePlayersCount`, consumed by `info.js`. | Additive properties are safe; renaming requires updating `info.js` and the tests. |
| `/links/*` responds on both the extensionless and the `.html` path. | Every link page declares two `@page` directives. | Existing external bookmarks and voting-site links rely on these paths. |

## Related documents

- [change-guide.md](./change-guide.md)
- [testing.md](./testing.md)
- [configuration.md](./configuration.md)
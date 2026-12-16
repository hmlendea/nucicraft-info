# Design decisions

Each decision records the choice, the alternatives considered, and the evidence from the repository.

## 1. Minimal API endpoint rather than a controller

**Decision:** The proxy is a single `MapGet` lambda in `NuciCraftEndpoints`, not an MVC or API controller.

**Rationale:** The endpoint has one route and one responsibility — return the cached JSON or `503`. A controller would add routing and action infrastructure with no benefit, and the architecture rules load only the production assembly without MVC.

**Relationship:** `NuciCraftEndpoints` returns `Results.Json(...)` for the success path and `Results.StatusCode(503)` for the failure path in the same lambda.

## 2. Service contract in front of the API client

**Decision:** The endpoint depends on `INuciCraftService`, and `NuciCraftService` depends on `INuciApiClient`.

**Alternatives rejected:** The endpoint could call `INuciApiClient` directly, removing a layer.

**Rationale:** The service centralises authorisation-metadata construction, `NOT_FOUND` handling, and exception mapping, and it is the seam that the integration tests replace. A direct endpoint call to the client would scatter those concerns into the endpoint and make `DependencyBoundaryTests` and `LayerDependencyTests` boundaries harder to hold.

**Evidence:** `INuciCraftService` declares a single `GetServerAsync();` `NuciCraftService` is the only implementation.

## 3. Static rendering with JavaScript interactivity

**Decision:** Razor components render statically; the live player count and the animations are done by browser scripts.

**Alternatives rejected:** An interactive Blazor Server circuit or Blazor WebAssembly, which would have kept the count in C#.

**Rationale:** A live count is the only dynamic datum. A Blazor circuit would add a persistent connection, server-side component state, and antiforgery interaction for one number. Plain `fetch` against the cached endpoint is sufficient and keeps the process stateless. The consequence is a JavaScript dependency and a brief `—` placeholder.

## 4. In-memory output cache as the upstream shield

**Decision:** Cache the HTTP response with `AddOutputCache` and `CacheOutput(CachePolicyName)`, with an enforced minimum of 30 minutes.

**Alternatives rejected:** An in-memory `IMemoryCache` keyed by a custom string, or no cache at all.

**Rationale:** The output cache matches on the route and stores the serialised HTTP response, which is exactly what the browser consumes, requiring no manual serialisation or cache-key design. The 30-minute floor is enforced at startup so the API cannot be accidentally hammered.

## 5. Fail fast on invalid configuration

**Decision:** Throw `ArgumentOutOfRangeException` when `CacheDurationInMinutes` is below 30 and `ArgumentException` when `BaseUrl` is empty, both during startup.

**Rationale:** A misconfigured instance that silently serves stale data or that cannot reach the API is harder to diagnose than one that refuses to start. `StartupConfigurationTests` asserts the cache-duration refusal.

## 6. `NuciAPI.Client` rather than a hand-written HTTP client

**Decision:** Reach the API through `NuciApiClient` and `NuciApiRequestAuthorisationInfo`.

**Rationale:** The API boundary requires the metadata headers `X-Client-ID`, `X-Request-ID`, and `X-Timestamp` alongside the bearer token. The shared client supplies these consistently across repositories. `DependencyBoundaryTests` asserts that the production assembly references `NuciWeb.HTTP` and that `HttpClientCreator` is the sole creation path for HTTP clients, forbidding ad-hoc `new HttpClient()`.

**Evidence:** `ServerEndpointTests.GivenTheServerEndpoint_WhenRequestingIt_ThenTheApiMetadataHeadersAreSent` asserts the three metadata headers.

## 7. Redirect pages rather than HTTP redirect middleware

**Decision:** Each legacy short link is a Razor page that calls `NavigationManager.NavigateTo(url, forceLoad: true)` in `OnAfterRender`.

**Alternatives rejected:** ASP.NET Core `MapRedirect` or rewrite rules.

**Rationale:** The pages serve a `Redirecting...` body first and then navigate in the browser, which preserves the original user-visible behaviour of the legacy site and keeps the destination in C# where the tests can assert it. Both the extensionless and the `.html` route are declared so existing external bookmarks keep working.

## 8. Unresolved placeholders in committed configuration

**Decision:** `appsettings.json` ships with `[[NUCICRAFT_API_BASE_URL]]` and `[[NUCICRAFT_API_KEY]]` as literal values.

**Rationale:** No secret is committed. The real values are expected to arrive through the environment or command-line arguments, which take precedence over `appsettings.json`. No templating or substitution script exists in the repository, so these placeholders are replaced by the operator, not by the build. See [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md).

## 9. Architecture tests as executable documentation

**Decision:** A dedicated project embeds every source file and every project file as a resource and asserts the conventions with Roslyn and ArchUnit.NET.

**Rationale:** Many of the conventions the codebase follows (one type per file, block namespaces matching the folder, expression-bodied single-statement members, sealed classes, no `const`, no ternaries) are invisible to a compiler. Encoding them as tests makes them enforced rather than aspirational. This means a change that violates a convention fails the build, not merely a review.

## Related documents

- [architecture.md](./architecture.md)
- [invariants.md](./invariants.md)
- [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md)

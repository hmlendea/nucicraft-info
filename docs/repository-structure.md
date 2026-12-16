# Repository structure

## Root layout

| Path | Purpose |
|------|---------|
| `NuciCraftInfo.slnx` | XML solution file listing the four projects. |
| `NuciCraftInfo/` | The ASP.NET Core web application. |
| `NuciCraftInfo.ArchitectureTests/` | ArchUnit.NET and Roslyn convention tests. |
| `NuciCraftInfo.UnitTests/` | bUnit component tests. |
| `NuciCraftInfo.IntegrationTests/` | In-memory host endpoint and startup tests. |
| `.github/workflows/` | `dotnet.yml`, `github-release.yml`, and `security.yml`. |
| `.github/dependabot.yml` | Dependabot configuration for the weekly grouped NuGet dependency updates. |
| `.github/FUNDING.yml` | Funding configuration. |
| `.vscode/` | `tasks.json` (build, publish, watch) and `launch.json`. |
| `ARCHITECTURE.md`, `README.md`, `SECURITY.md`, `PRIVACY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE` | Root documentation. |

## Production project

`NuciCraftInfo/NuciCraftInfo.csproj` uses the `Microsoft.NET.Sdk.Web` SDK with `net10.0`, `Nullable` enabled, `ImplicitUsings` disabled, `LangVersion` `latest`, and `IsPackable` false.

| Path | Responsibility |
|------|----------------|
| `Program.cs` | Composition root: configuration validation, service registration, middleware pipeline, endpoint and component mapping. |
| `appsettings.json` | Base configuration, including the NuciCraft API settings and log levels. |
| `appsettings.Development.json` | Development log levels. |
| `Properties/launchSettings.json` | The `http` and `https` local launch profiles. |
| `Components/App.razor` | The root HTML document: head, stylesheet and script imports, and the `<Routes />` host. |
| `Components/Routes.razor` | The router, the default layout, and the not-found page. |
| `Components/_Imports.razor` | Shared `@using` directives for the Razor components. |
| `Components/Layout/MainLayout.razor` | A pass-through layout that renders `@Body`. |
| `Components/Layout/MainLayout.razor.css` | Scoped CSS for the Blazor error UI banner. |
| `Components/Pages/Home.razor` | The informational landing page (`/`). |
| `Components/Pages/Error.razor` | The error surface (`/Error`). |
| `Components/Pages/NotFound.razor` | The not-found page (`/not-found`). |
| `Components/Pages/Links/*.razor` | Five redirect pages, each answering on an extensionless and a `.html` route. |
| `Endpoints/NuciCraftEndpoints.cs` | The `GET /api/nucicraft/server` Minimal API endpoint and its cache policy. |
| `Requests/GetServerRequest.cs` | The request contract sent to the NuciCraft API. |
| `Responses/GetServerResponse.cs` | The response contract received from the NuciCraft API and returned to the browser. |
| `Service/INuciCraftService.cs` | The service contract consumed by the endpoint. |
| `Service/NuciCraftService.cs` | The service implementation that calls the NuciCraft API. |
| `wwwroot/css/hori.css` | Local style overrides for the masthead and section sizing. |
| `wwwroot/js/info.js` | Retrieves the live player count and writes it into the DOM. |
| `wwwroot/js/typewriter.js` | The masthead typewriter effect. |
| `wwwroot/js/hori.js` | Initialises the WOW.js scroll animations. |
| `wwwroot/robots.txt` | `User-agent: *` / `Allow: /` search-engine exclusion rules. |

## Test projects

| Project | Path convention | Purpose |
|---------|-----------------|---------|
| `NuciCraftInfo.UnitTests` | Mirrors the component tree (`Components/Layout/`, `Components/Pages/`, `Components/Pages/Links/`) | Renders components with bUnit and asserts DOM output and navigation. |
| `NuciCraftInfo.IntegrationTests` | `Endpoints/` and `Infrastructure/` | Hosts the application with `WebApplicationFactory<App>` and asserts endpoint, authorisation-header, and startup behaviour. |
| `NuciCraftInfo.ArchitectureTests` | Flat file per convention area | Evaluates ArchUnit.NET rules against the compiled assembly and Roslyn rules over the embedded sources. |

The architecture test project embeds the production, unit-test, integration-test, and architecture-test sources, the solution file, and every `.csproj` as manifest resources. `ArchitectureResources.cs` reads them, and `SourceSyntax.cs` parses them with Roslyn into a shared compilation for the source-convention checks.

## Conventions enforced by the repository

The architecture suite enforces, among many others: one type per file matching the file name, block namespaces matching the folder path, sealed non-static classes, expression-bodied single-statement members, explicit accessibility, four-space indentation, and the `Given..._When..._Then...` test naming. See [testing.md](./testing.md) and [invariants.md](./invariants.md).

## Related documents

- [repository-overview.md](./repository-overview.md)
- [components/host-and-composition.md](./components/host-and-composition.md)
- [build-and-deployment.md](./build-and-deployment.md)

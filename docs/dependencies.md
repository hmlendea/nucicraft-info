# Dependencies

## Internal project references

```mermaid
flowchart LR
    Web[NuciCraftInfo]
    Arch[NuciCraftInfo.ArchitectureTests]
    Unit[NuciCraftInfo.UnitTests]
    Integration[NuciCraftInfo.IntegrationTests]

    Arch --> Web
    Unit --> Web
    Integration --> Web
```

All three test projects reference the production project. No test project references another test project. `ProjectConventionTests` and `DependencyBoundaryTests` enforce that the production project references no test project and declares no test package.

The architecture test project additionally embeds the other projects' sources and project files as manifest resources; this is a build-time data dependency, not a compiled reference.

## Runtime packages

| Package | Version | Purpose |
|---------|---------|---------|
| `NuciAPI.Client` | 1.2.4 | Request/response base contracts, `INuciApiClient`, `NuciApiClient`, `NuciApiRequestAuthorisationInfo`, and the response envelope types. |
| `NuciWeb.HTTP` | 1.7.3 | `HttpClientCreator.Create()`, the sole permitted HTTP-client creation path. |

The web framework (`Microsoft.AspNetCore.App`) is supplied by the `Microsoft.NET.Sdk.Web` SDK as a framework reference rather than a package reference.

## Test packages

| Package | Version | Project | Purpose |
|---------|---------|---------|---------|
| `Microsoft.NET.Test.Sdk` | 18.11.0 | Unit, Integration | Test runner infrastructure. |
| `Microsoft.NET.Test.Sdk` | 18.12.0 | Architecture | Test runner infrastructure. |
| `NUnit` | 5.0.0 | All test projects | Test framework. |
| `NUnit.Analyzers` | 4.15.0 | Unit, Integration | NUnit API and assertion analysers. |
| `NUnit3TestAdapter` | 6.3.1 | All test projects | VS Test Platform adapter. |
| `bunit` | 2.15.2 | Unit | Razor component rendering and navigation doubles. |
| `coverlet.collector` | 10.1.0 | Unit, Integration | Coverage collection. |
| `Microsoft.AspNetCore.Mvc.Testing` | 10.0.14 | Integration | `WebApplicationFactory` hosting. |
| `Microsoft.CodeAnalysis.CSharp` | 5.12.0 | Architecture | Roslyn source parsing for the convention checks. |
| `TngTech.ArchUnitNET.NUnit` | 0.13.5 | Architecture | ArchUnit.NET rules with NUnit integration. |

The two `Microsoft.NET.Test.Sdk` versions differ deliberately: the architecture project uses 18.12.0 while the unit and integration projects use 18.11.0. A version bump should consider both.

## Browser-facing third-party assets

These are loaded directly by the visitor's browser, not by the server.

| Asset | Version | Source |
|-------|---------|--------|
| Bootstrap | 4.6.0 | jsDelivr |
| Start Bootstrap Freelancer theme (CSS and JS) | Unpinned | `startbootstrap.github.io` |
| Animate.css | 4.1.1 | cdnjs |
| Font Awesome | 6.4.0 | `use.fontawesome.com` |
| jQuery | 3.6.3 | cdnjs |
| jQuery Easing | 1.12.1 | cdnjs |
| WOW.js | 1.1.2 | cdnjs |
| Google Fonts (Montserrat, Lato) | Unpinned | `fonts.googleapis.com` |
| Coat of arms image | Unpinned | `raw.githubusercontent.com` |

These are unpinned to a sub-resource-integrity hash and are fetched at runtime; an outage degrades presentation. See [integrations.md](./integrations.md).

## Upgrade guidance

- Bump a package in the `.csproj` and rely on `dotnet list package --outdated` for the candidate version.
- Re-run `dotnet test`; the architecture suite will fail if a package reintroduces a forbidden assembly reference or changes a documented contract.
- The security workflow runs `dotnet list package --vulnerable --include-transitive` weekly and on every push, so a vulnerable transitive dependency surfaces without a manual audit.

## Related documents

- [build-and-deployment.md](./build-and-deployment.md)
- [security.md](./security.md)
- [integrations.md](./integrations.md)
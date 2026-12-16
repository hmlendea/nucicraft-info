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
| `NuciWeb.HTTP` | 2.0.2 | `HttpClientCreator.Create()`, the sole permitted HTTP-client creation path. |

The web framework (`Microsoft.AspNetCore.App`) is supplied by the `Microsoft.NET.Sdk.Web` SDK as a framework reference rather than a package reference.

## Test packages

| Package | Version | Project | Purpose |
|---------|---------|---------|---------|
| `Microsoft.NET.Test.Sdk` | 18.13.0 | All | Test runner infrastructure. |
| `NUnit` | 5.0.0 | All test projects | Test framework. |
| `NUnit.Analyzers` | 4.16.0 | Unit, Integration | NUnit API and assertion analysers. |
| `NUnit3TestAdapter` | 6.4.0 | All test projects | VS Test Platform adapter. |
| `bunit` | 2.15.2 | Unit | Razor component rendering and navigation doubles. |
| `coverlet.collector` | 10.1.1 | Unit, Integration | Coverage collection. |
| `Microsoft.AspNetCore.Mvc.Testing` | 10.0.16 | Integration | `WebApplicationFactory` hosting. |
| `Microsoft.CodeAnalysis.CSharp` | 5.13.0 | Architecture | Roslyn source parsing for the convention checks. |
| `TngTech.ArchUnitNET.NUnit` | 0.13.5 | Architecture | ArchUnit.NET rules with NUnit integration. |

`Microsoft.AspNetCore.Mvc.Testing` is held on the `10.0.x` line because the projects target `net10.0`; the `11.0.x` releases track .NET 11 and are not compatible with the target framework.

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
- The [`.github/dependabot.yml`](../.github/dependabot.yml) configuration opens weekly grouped pull requests for the NuGet references, each validated by the [`.NET` workflow](../.github/workflows/dotnet.yml).
- The security workflow runs `dotnet list package --vulnerable --include-transitive` weekly and on every push, so a vulnerable transitive dependency surfaces without a manual audit.

## Related documents

- [build-and-deployment.md](./build-and-deployment.md)
- [security.md](./security.md)
- [integrations.md](./integrations.md)
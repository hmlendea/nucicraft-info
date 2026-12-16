# Build and deployment

## Prerequisites

- .NET 10.0 SDK, matching the `net10.0` target framework. The CI workflows derive the SDK version from `<TargetFramework>` in `NuciCraftInfo/NuciCraftInfo.csproj`.
- For the live player count, configuration for `NuciCraftApi:BaseUrl` and `NuciCraftApi:ApiKey`.

## Build

```bash
dotnet restore NuciCraftInfo.slnx
dotnet build NuciCraftInfo.slnx --no-restore
```

The equivalent VS Code tasks are declared in `.vscode/tasks.json` (`build`, `publish`, `watch`).

## Publish

```bash
dotnet publish NuciCraftInfo/NuciCraftInfo.csproj --configuration Release --runtime <rid> --self-contained true
```

`IsPackable` is false; the project produces no NuGet package.

## Continuous integration

The [`.NET` workflow](../.github/workflows/dotnet.yml) runs on pushes and pull requests to `master`:

1. Check out.
2. Determine the .NET version from the project's `<TargetFramework>` and install the matching SDK.
3. `dotnet restore`.
4. `dotnet build --no-restore`.
5. `dotnet test --no-build --verbosity normal`.

## Dependency updates

The [`.github/dependabot.yml`](../.github/dependabot.yml) configuration makes Dependabot open weekly pull requests that refresh the NuGet package references. The test dependencies are grouped into a single pull request, and every pull request is validated by the [`.NET` workflow](../.github/workflows/dotnet.yml) before merge.

## Security scanning

The [`Security` workflow](../.github/workflows/security.yml) runs on pushes and pull requests to `master` and on a weekly schedule:

1. Check out.
2. Install the .NET 10 SDK.
3. `dotnet restore`.
4. `dotnet list package --vulnerable --include-transitive`.
5. CodeQL initialisation for C#, a build, and CodeQL analysis.

It declares `security-events: write` and `contents: read`.

## Release

Releases are produced by the [`GitHub Release` workflow](../.github/workflows/github-release.yml), triggered by publishing a GitHub release:

1. Check out with full history.
2. Determine the .NET version from the project file and install the SDK.
3. Extract the version from the release tag, stripping a leading `v`.
4. Normalise the origin remote URL.
5. Download an external release helper from `https://raw.githubusercontent.com/hmlendea/dotnet-release-scripts/refs/heads/master/dotnet/<version>.sh` and execute it with the version.
6. Publish the produced archives as release assets matching `NuciCraftInfo/bin/Release/nucicraft-info_*`.

The README notes that piping a downloaded script into a shell is contentious and advises reviewing the script before running it. The same warning applies here.

The published runtime identifiers are `linux-arm`, `linux-arm64`, `linux-x64`, `osx-arm64`, `osx-x64`, `win-arm64`, and `win-x64`, each as a self-contained archive.

## Deployment

| Concern | Guidance |
|---------|----------|
| Runtime | A host that runs a self-contained ASP.NET Core application. |
| TLS | Terminate HTTPS at the host or an upstream reverse proxy. The application redirects HTTP to HTTPS and, outside Development, emits HSTS headers. |
| Configuration | Supply `NuciCraftApi:BaseUrl` and `NuciCraftApi:ApiKey` through the host environment. The committed `appsettings.json` placeholders are not valid values. |
| State | None to migrate. The output cache is per-process and lost on restart. |
| Scaling | Stateless. Multiple instances cache independently, so plan the upstream call rate as instances × one call per cache window. |
| Ports | Bind according to `ASPNETCORE_URLS` or the reverse proxy. The development defaults are 5039 (HTTP) and 7226 (HTTPS). |

### Reverse proxy considerations

- Forward the correct scheme and host headers so that HTTPS redirection and HSTS behave correctly behind a proxy.
- Serve the static assets (`/css`, `/js`, `_framework`) either from the application or from the proxy; the application maps them with `MapStaticAssets`.

## Health checks

No dedicated health or readiness endpoint is mapped. `/api/nucicraft/server` is the closest readiness signal, but a `503` from it indicates an upstream problem rather than an unready process. Consider an orchestrator probe against `/` (a static `200`) for liveness, and treat the endpoint status as a dependency indicator.

## Observability in deployment

Console logging only (see [logging.md](./logging.md)). Capture the process output.

## Related documents

- [quick-start.md](./quick-start.md)
- [configuration.md](./configuration.md)
- [state-and-persistence.md](./state-and-persistence.md)
- [dependencies.md](./dependencies.md)
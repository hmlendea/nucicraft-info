# Quick start

## Prerequisites

- [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). The projects target `net10.0`, and the CI workflow derives the SDK version from `<TargetFramework>`.
- A reachable NuciCraft API instance and an accepted API key, if the live player count is required. Without them the application still starts, but the count endpoint answers `503 Service Unavailable`.

## Clone and restore

```bash
git clone https://github.com/hmlendea/nucicraft-info.git
cd nucicraft-info
dotnet restore NuciCraftInfo.slnx
```

## Configure

The committed `NuciCraftInfo/appsettings.json` contains unresolved placeholders (`[[NUCICRAFT_API_BASE_URL]]`, `[[NUCICRAFT_API_KEY]]`). Supply the real values through the environment or command-line arguments rather than editing the tracked file. The API key is a credential and must never be committed.

```bash
export NuciCraftApi__BaseUrl='https://api.mc.nucilandia.ro/'
export NuciCraftApi__ApiKey='…'   # read locally; never commit
```

The double-underscore form is the environment-variable spelling of a nested configuration key. See [configuration.md](./configuration.md).

## Run

```bash
dotnet run --project NuciCraftInfo/NuciCraftInfo.csproj
```

The `http` launch profile applies by default, so the site is served at `http://localhost:5039`. For automatic restart after every change:

```bash
dotnet watch run --project NuciCraftInfo/NuciCraftInfo.csproj
```

## Verify manually

| Check | Expected result |
|-------|-----------------|
| Open `http://localhost:5039/` | The NuciCraft masthead and the Info section render, with the player count showing `—` until the script resolves it. |
| Open `http://localhost:5039/api/nucicraft/server` | A JSON object with `name`, `hostname`, `javaEditionPort`, `bedrockEditionPort`, and `onlinePlayersCount`, or `503` when the API is unreachable or the key is rejected. |
| Open `http://localhost:5039/links/discord-invitation` | A brief `Redirecting...` page, then the browser navigates to the Discord invitation. |

## Test

```bash
dotnet test NuciCraftInfo.slnx
```

The suite comprises the architecture, unit (bUnit), and integration (in-memory host) projects. See [testing.md](./testing.md).

## Build for release

```bash
dotnet publish NuciCraftInfo/NuciCraftInfo.csproj --configuration Release --runtime linux-x64 --self-contained true
```

See [build-and-deployment.md](./build-and-deployment.md) for the full release process.

## Next steps

- [repository-overview.md](./repository-overview.md)
- [architecture.md](./architecture.md)
- [change-guide.md](./change-guide.md)

# Configuration

Configuration is provided through the standard ASP.NET Core configuration providers. The application defines its own settings under the `NuciCraftApi` section, plus framework log levels and host filtering.

## Settings

| Section | Key | Type | Default | Required | Description |
|---------|-----|------|---------|----------|-------------|
| `NuciCraftApi` | `BaseUrl` | `string` | None (placeholder in `appsettings.json`) | Yes at runtime | Base address of the NuciCraft API. Startup throws `ArgumentException` when empty or whitespace. |
| `NuciCraftApi` | `ApiKey` | `string` | None (placeholder in `appsettings.json`) | Yes | Bearer token accepted by the NuciCraft API. Read on each service call. |
| `NuciCraftApi` | `CacheDurationInMinutes` | `int` | 30 | No | Output-cache expiry for the proxied endpoint. Must be ≥ 30; otherwise startup throws `ArgumentOutOfRangeException`. |
| `Logging:LogLevel` | `Default` | `string` | `Information` | No | Minimum level for the default logger category. |
| `Logging:LogLevel` | `Microsoft.AspNetCore` | `string` | `Warning` | No | Minimum level for ASP.NET Core categories. |
| — | `AllowedHosts` | `string` | `*` | No | Host header filtering. |

## Files

### `NuciCraftInfo/appsettings.json`

Contains the `NuciCraftApi` section with literal placeholder values `[[NUCICRAFT_API_BASE_URL]]` and `[[NUCICRAFT_API_KEY]]`, `CacheDurationInMinutes` of 30, the log levels, and `AllowedHosts` of `*`. No templating step replaces the placeholders; they must be overridden at deployment.

### `NuciCraftInfo/appsettings.Development.json`

Restates the two log-level keys. It does not set the `NuciCraftApi` section, so the API values still come from the base file or the environment.

## Precedence

The effective provider order supplied by `WebApplication.CreateBuilder(args)` applies. From highest to lowest precedence:

1. Command-line arguments (for example `--NuciCraftApi:BaseUrl=...`).
2. Environment variables, using the double-underscore form for nesting (for example `NuciCraftApi__ApiKey`).
3. `appsettings.{Environment}.json`.
4. `appsettings.json`.

Because a placeholder is a non-empty string, `BaseUrl` validation passes even when no real value is supplied. Confirm the effective value by calling the endpoint; an unresolved host produces `503`.

## Reload behaviour

- `CacheDurationInMinutes` is read once during startup.
- `BaseUrl` is read once when the `INuciApiClient` singleton is created.
- `ApiKey` is read on every `GetServerAsync` call.

`WebApplication.CreateBuilder` enables configuration reload on file change by default, so `ApiKey` picks up a changed value from a reloading source without a restart. The output-cache duration and base URL do not change after start.

## Secrets

`NuciCraftApi:ApiKey` is a credential. The repository never commits a real value. Supply it through the environment or command-line arguments in every environment, and never place it in `appsettings.json`. Command-line arguments are visible to other local users of the process, so prefer environment variables for multi-user hosts.

## Environment profiles

`NuciCraftInfo/Properties/launchSettings.json` declares two profiles, both with `ASPNETCORE_ENVIRONMENT=Development`:

| Profile | URLs |
|---------|------|
| `http` | `http://localhost:5039` |
| `https` | `https://localhost:7226` and `http://localhost:5039` |

The environment determines whether the exception handler and HSTS are registered. Development omits both.

## Ports

| Port | Protocol | Direction | Purpose | Required |
|------|----------|-----------|---------|----------|
| `5039` | HTTP | Inbound | Local development via the `http` profile. | No |
| `7226` | HTTPS | Inbound | Local development via the `https` profile. | No |

Deployed instances bind according to the host's configuration (`ASPNETCORE_URLS`, the process manager, or a reverse proxy); the values above are development defaults only.

## Validation

- Disallowed: `CacheDurationInMinutes < 30` → startup failure. Exercised by `StartupConfigurationTests`.
- Disallowed: empty or whitespace `BaseUrl` → startup failure.
- Observable check: `GET /api/nucicraft/server` returning server JSON confirms both a reachable base URL and an accepted key; `503` indicates otherwise.

## Related documents

- [components/host-and-composition.md](./components/host-and-composition.md)
- [invariants.md](./invariants.md)
- [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md)
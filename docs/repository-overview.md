# Repository overview

## Purpose

NuciCraft Info Website publishes the connection details of the NuciCraft Minecraft server, the live count of connected players, community and voting links, and player-facing guidance for joining the server, linking a Discord account, installing a launcher, and setting a skin. It is the `nucicraft-info` repository owned by `hmlendea`.

## Scope

The repository owns:

- The static server-rendered informational page and its dialogs.
- A cached HTTP proxy of the upstream NuciCraft API `Server` resource.
- The legacy short-link redirect pages.
- The client-side scripts that animate the page and retrieve the live player count.
- The architecture, unit, and integration test suites that enforce the layering and behavioural contracts.

## Deliberate non-scope

The repository does not own:

- The NuciCraft API itself; it is a separate service consumed over HTTPS.
- Any Minecraft server provisioning or operations tooling; that lives in a separate repository (see [integrations.md](./integrations.md)).
- User accounts, authentication of visitors, or any persistence of visitor data.
- The wine or webmap assets referenced by the page; those are served by the Minecraft server host.

## Entry points

| Entry point | Location | Invocation |
|-------------|----------|------------|
| Process entry point | `NuciCraftInfo/Program.cs` (`Program.Main`) | The ASP.NET Core host, started by `dotnet run` or the published executable. |
| HTML document root | `NuciCraftInfo/Components/App.razor` | Every rendered page, through the Blazor component tree. |
| Router | `NuciCraftInfo/Components/Routes.razor` | Resolves an inbound URL path to a page component. |
| HTTP API | `NuciCraftInfo/Endpoints/NuciCraftEndpoints.cs` | `GET /api/nucicraft/server`, invoked by the browser. |

## Runtime shape

At runtime a single stateless process serves every request:

1. Static server-rendered HTML is produced for each page by the Razor component tree.
2. The browser executes `wwwroot/js/info.js`, which requests `/api/nucicraft/server`.
3. The endpoint answers from the ASP.NET Core output cache, or on a miss calls `NuciCraftService`, which calls the NuciCraft API through `NuciAPI.Client`.
4. The browser writes the returned `onlinePlayersCount` into the `#server-players` element.

The only server-side state is the in-memory output cache entry, which expires after `NuciCraftApi:CacheDurationInMinutes` (minimum 30 minutes) and is discarded on restart. There is no database, no session store, and no cookie.

## Technology

| Concern | Technology |
|---------|------------|
| Language and platform | C# 13+ (`LangVersion` `latest`) on `net10.0` |
| Web framework | ASP.NET Core with Razor Components (Blazor) server-side rendering and Minimal APIs |
| Caching | ASP.NET Core Output Cache |
| Upstream client | `NuciAPI.Client` 1.2.4 |
| HTTP transport | `NuciWeb.HTTP` 1.7.3 |
| Test frameworks | NUnit 5, bUnit 2, ArchUnit.NET, `Microsoft.AspNetCore.Mvc.Testing` |
| Front-end | Bootstrap 4.6, Start Bootstrap Freelancer, Font Awesome 6.4, jQuery, Animate.css, WOW.js, Google Fonts |

## Related documents

- [repository-structure.md](./repository-structure.md)
- [architecture.md](./architecture.md)
- [quick-start.md](./quick-start.md)

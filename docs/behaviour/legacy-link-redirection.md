# Legacy Link Redirection

Behaviour of the short-link redirect pages under `/links/`.

## Purpose

These pages preserve the addresses published on external voting sites, in Discord, and in older versions of the site. Each answers on both an extensionless path and a legacy `.html` path, renders a brief placeholder, and navigates the browser to an external destination.

## Routes and destinations

| Component | Routes | Destination |
|-----------|--------|-------------|
| `DiscordInvitationPage` | `/links/discord-invitation`, `/links/discord-invitation.html` | `https://discord.gg/zFM5xWGF7c` |
| `VoteMinecraftMpPage` | `/links/vote-minecraft-mp`, `/links/vote-minecraft-mp.html` | `https://minecraft-mp.com/server/329223/vote` |
| `VoteMinecraftServerListPage` | `/links/vote-minecraftserverlist`, `/links/vote-minecraftserverlist.html` | `https://minecraft-server-list.com/server/507877/vote` |
| `VotePlanetMinecraftPage` | `/links/vote-planetminecraft`, `/links/vote-planetminecraft.html` | `https://planetminecraft.com/server/nucicraft-6185337/vote` |
| `VoteTopMinecraftServersPage` | `/links/vote-topminecraftservers`, `/links/vote-topminecraftservers.html` | `https://topminecraftservers.org/server/36792` |

## Observable behaviour

1. The browser requests a route.
2. The server renders the page, whose body is the single paragraph `Redirecting...`, with the `PageTitle` set to the human-readable destination name (for example `Discord Invitation`).
3. On the first client render, the component's `OnAfterRender(bool firstRender)` guard calls `NavigationManager.NavigateTo(destination, forceLoad: true)`.
4. The browser performs a full page load of the external URL.

The `forceLoad: true` argument is significant: without it, Blazor's client router would attempt an in-app navigation for a URL the SPA does not own.

## Why the page rather than a server redirect

See [design-decisions.md](../design-decisions.md), decision 7. The visible placeholder and the C#-declared destination preserve the original behaviour and keep the destination testable.

## Failure modes

| Condition | Result |
|-----------|--------|
| JavaScript disabled | The `Redirecting...` page remains; no navigation occurs. |
| Destination unreachable | The browser shows its own error page; this application is no longer involved. |

## Verification

`DiscordInvitationPageTests` asserts that rendering the Discord page sets `BunitNavigationManager.Uri` to the invitation and that the markup contains `Redirecting`. The other four pages are structurally identical but untested; see [ambiguities-and-open-questions.md](../ambiguities-and-open-questions.md).

## Related documents

- [flows/legacy-link-redirection.md](../flows/legacy-link-redirection.md)
- [invariants.md](../invariants.md)
- [components/presentation.md](../components/presentation.md)
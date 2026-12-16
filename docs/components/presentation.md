# Presentation

The Razor components under `NuciCraftInfo/Components/`.

## Component inventory

| Component | Kind | Route(s) |
|-----------|------|----------|
| `App` | Root document | — (hosted by `MapRazorComponents<App>`) |
| `Routes` | Router | — |
| `_Imports` | Shared usings | — |
| `MainLayout` | Layout | — |
| `Home` | Page | `/` |
| `Error` | Page | `/Error` |
| `NotFound` | Page | `/not-found` |
| `DiscordInvitationPage` | Redirect page | `/links/discord-invitation`, `.html` |
| `VoteMinecraftMpPage` | Redirect page | `/links/vote-minecraft-mp`, `.html` |
| `VoteMinecraftServerListPage` | Redirect page | `/links/vote-minecraftserverlist`, `.html` |
| `VotePlanetMinecraftPage` | Redirect page | `/links/vote-planetminecraft`, `.html` |
| `VoteTopMinecraftServersPage` | Redirect page | `/links/vote-topminecraftservers`, `.html` |

## `App.razor` — the document

Structure:

- `<html lang="en">`.
- Head: charset, `X-UA-Compatible`, viewport, `<base href="/" />`, a favicon from `i.imgur.com`, preconnects to cdnjs, jsDelivr, and Google Fonts, then the CDN stylesheets (Bootstrap 4.6, Start Bootstrap Freelancer, Animate.css), the local `css/hori.css`, and the Google Fonts links.
- `<ResourcePreloader />`, `<ImportMap />`, `<HeadOutlet />` — framework components providing asset preloading, the JS import map, and per-page head content.
- Body (`id="page-top" class="index"`): `<Routes />`, then the scripts — jQuery, jQuery Easing, Bootstrap bundle, WOW.js, Font Awesome, the Start Bootstrap script, then the local `js/info.js`, `js/typewriter.js`, `js/hori.js`, and finally `@Assets["_framework/blazor.web.js"]`.

Ordering consequences: jQuery must precede `hori.js` and the theme script because both depend on it. `blazor.web.js` loads last, so the client-side Blazor runtime hydrates after the presentation scripts are available.

## `Routes.razor` — the router

```razor
<Router AppAssembly="typeof(Program).Assembly" NotFoundPage="typeof(Pages.NotFound)">
    <Found Context="routeData">
        <RouteView RouteData="routeData" DefaultLayout="typeof(Layout.MainLayout)" />
        <FocusOnNavigate RouteData="routeData" Selector="h1" />
    </Found>
</Router>
```

The `AppAssembly` is the production assembly, which is why every page must reside in it. `FocusOnNavigate` moves focus to the first `h1` after navigation, which aids keyboard and screen-reader users.

## `_Imports.razor`

Supplies the shared `@using` directives: the HTTP, forms, routing, web, virtualisation, and JS-interop namespaces, the static `RenderMode` import, and the `NuciCraftInfo`, `.Components`, and `.Components.Layout` namespaces. A page that needs `Microsoft.AspNetCore.Components.NavigationManager` in a `@code` block still references it through these imports.

## `MainLayout.razor`

```razor
@inherits LayoutComponentBase

@Body
```

A pass-through. It carries no chrome. `MainLayoutTests` asserts that arbitrary body content renders unchanged.

## `Home.razor` — the informational page

The largest component. It declares `@page "/"`, a `PageTitle`, a `HeadContent` block (description, author, keywords), an accessibility `rel="me"` Mastodon link, a fixed navigation bar, a masthead with the coat of arms and the typewriter element, the seven-row Info section, and the three dialogs. The component has no `@code` block: it is pure markup. See [behaviour/server-information-display.md](../behaviour/server-information-display.md) for the content.

## Redirect pages

Five components under `Pages/Links/`, each declaring two `@page` templates, injecting `NavigationManager`, and redirecting on first render. See [behaviour/legacy-link-redirection.md](../behaviour/legacy-link-redirection.md).

## Styling

- `Layout/MainLayout.razor.css` is a scoped stylesheet styling the Blazor error UI banner (`#blazor-error-ui`). No component emits that element (see [ambiguities-and-open-questions.md](../ambiguities-and-open-questions.md)).
- `wwwroot/css/hori.css` adjusts the masthead padding, the section padding, and the typewriter font size.
- The bulk of the presentation comes from the CDN theme, not from repository CSS.

## Related documents

- [components/client-assets.md](./client-assets.md)
- [behaviour/server-information-display.md](../behaviour/server-information-display.md)
- [flows/startup-and-rendering.md](../flows/startup-and-rendering.md)
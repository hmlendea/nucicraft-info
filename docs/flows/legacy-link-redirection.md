# Legacy Link Redirection Flow

The end-to-end flow for a `/links/*` request.

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant Router as Routes.razor
    participant Page as Link page
    participant Nav as NavigationManager
    participant Target as External destination

    Browser->>Router: GET /links/discord-invitation
    Router->>Page: resolve to DiscordInvitationPage
    Page-->>Browser: 200 with "Redirecting..."
    Browser->>Browser: hydrate blazor.web.js
    Browser->>Page: first client render
    Page->>Nav: NavigateTo("https://discord.gg/zFM5xWGF7c", forceLoad: true)
    Nav->>Browser: full navigation
    Browser->>Target: GET destination
```

## Mechanics

1. The route resolves through the `@page` template on the component. Every link page declares two templates, one extensionless and one with the `.html` suffix.
2. The component renders the literal body `Redirecting...` with a `PageTitle`.
3. `OnAfterRender(bool firstRender)` runs on the client after the component is rendered. The `if (firstRender)` guard prevents a redundant navigation on any subsequent render.
4. `NavigationManager.NavigateTo(destination, forceLoad: true)` triggers a full browser navigation. Because the target is external, this cannot be an enhanced navigation.

## Why the guard and `forceLoad`

- **`firstRender` guard:** `OnAfterRender` can run again if the component re-renders. Without the guard, a re-render would re-trigger an already completed navigation.
- **`forceLoad: true`:** the Blazor client router would otherwise attempt to resolve the URL internally, which is impossible for an external host.

## Adding a new redirect

1. Add a component under `NuciCraftInfo/Components/Pages/Links/`.
2. Declare both `@page` templates.
3. Inject `NavigationManager`, override `OnAfterRender`, and guard on `firstRender`.
4. Add a unit test mirroring `DiscordInvitationPageTests`.

The architecture suite imposes the file, namespace, and naming conventions on the new file, so follow the existing page's shape exactly.

## Related documents

- [behaviour/legacy-link-redirection.md](../behaviour/legacy-link-redirection.md)
- [components/presentation.md](../components/presentation.md)
- [change-guide.md](../change-guide.md)
# Startup and Rendering Flow

The end-to-end flow from process start through composition to a rendered page.

## Startup sequence

```mermaid
sequenceDiagram
    autonumber
    participant CLI as dotnet run
    participant Main as Program.Main
    participant Config as Configuration
    participant DI as Service container
    participant Pipeline as Middleware pipeline
    participant Host as Web host

    CLI->>Main: invoke
    Main->>Config: read NuciCraftApi:CacheDurationInMinutes (default 30)
    alt value below 30
        Main-->>CLI: throw ArgumentOutOfRangeException
    else valid
        Main->>DI: AddRazorComponents
        Main->>DI: AddOutputCache(policy "NuciCraft", Expire(minutes))
        Main->>DI: AddSingleton<HttpClient>(HttpClientCreator.Create(), timeout 30s)
        Main->>Config: read NuciCraftApi:BaseUrl
        alt BaseUrl empty or whitespace
            Main-->>CLI: throw ArgumentException
        else non-empty
            Main->>DI: AddSingleton<INuciApiClient>(NuciApiClient(baseUrl, client))
            Main->>DI: AddSingleton<INuciCraftService, NuciCraftService>
            Main->>Pipeline: build
            alt not Development
                Pipeline->>Pipeline: UseExceptionHandler("/Error")
                Pipeline->>Pipeline: UseHsts()
            end
            Pipeline->>Pipeline: UseHttpsRedirection, UseStaticFiles, UseAntiforgery, UseOutputCache
            Main->>Pipeline: MapNuciCraftEndpoints, MapStaticAssets, MapRazorComponents<App>
            Main->>Host: app.Run()
        end
    end
```

### Order matters

1. **Configuration validation before registration.** The cache duration is read and validated before any service is registered, so a misconfiguration aborts startup without a partially built container. `StartupConfigurationTests` relies on this: it calls `Program.Main` with an override argument and expects the exception.
2. **`HttpClient` before `INuciApiClient`.** The client factory closure resolves the singleton `HttpClient` from the container, so the transport is registered first.
3. **`BaseUrl` read inside the client factory.** The `BaseUrl` check therefore runs during container build, after the cache-duration check.
4. **Output cache before the pipeline.** `AddOutputCache` registers both the middleware and the named policy; `UseOutputCache` activates the middleware; the endpoint then opts in with `CacheOutput(CachePolicyName)`.

## Service lifetimes

| Service | Lifetime | Consequence |
|---------|----------|-------------|
| `HttpClient` | Singleton | One socket pool for the process; a 30-second timeout applies to every request. |
| `INuciApiClient` | Singleton | Constructed once with the base URL and the shared client. |
| `INuciCraftService` | Singleton | Stateless; builds a fresh `NuciApiRequestAuthorisationInfo` per call from the current configuration. |
| Output cache store | Singleton (framework-managed) | In-memory; lost on restart. |

## Page rendering

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant Router as Routes.razor
    participant Page as Home / Link / Error page
    participant Document as App.razor

    Browser->>Document: GET /
    Document->>Router: render <Routes />
    Router->>Page: resolve route, apply MainLayout
    Page->>Page: run OnInitialized / OnAfterRender
    Page-->>Document: HTML body
    Document-->>Browser: full HTML document with head metadata and script tags
    Browser->>Browser: load CDN stylesheets and scripts
    Browser->>Browser: execute info.js (fetch player count)
    Browser->>Browser: execute typewriter.js and hori.js (animations)
```

### The document

`App.razor` is the HTML document. It declares the charset, compatibility meta, viewport, `<base href="/" />`, the icon and preconnects, the CDN stylesheets (Bootstrap, Start Bootstrap Freelancer, Animate.css), the local `css/hori.css`, the Google Fonts, then `<ResourcePreloader />`, `<ImportMap />`, and `<HeadOutlet />` inside the head. The body hosts `<Routes />` followed by the CDN scripts, the three local scripts, and `@Assets["_framework/blazor.web.js"]`.

`ResourcePreloader` and `ImportMap` are framework components; `HeadOutlet` renders the per-page `HeadContent`.

### Static rendering

No render mode is declared on the component mapping, so pages render statically. There is no interactive circuit, no SignalR connection, and no persistent server-side component state. `MainLayout` is a pass-through that renders `@Body`.

### Router

`Routes.razor` maps the assembly's components, uses `MainLayout` as the default layout, wraps the output in `FocusOnNavigate` targeting `h1` for accessibility on navigation, and declares `NotFound` as the unmatched-path page.

## Related documents

- [components/host-and-composition.md](../components/host-and-composition.md)
- [flows/player-count-retrieval.md](./player-count-retrieval.md)
- [configuration.md](../configuration.md)
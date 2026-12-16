# Architecture

This document elaborates the layered decomposition of the application. It complements the root [ARCHITECTURE.md](../ARCHITECTURE.md), which holds the system context, component table, and extension points; it does not restate them. Read both.

## Layered decomposition

```mermaid
flowchart TD
    subgraph Host [Host and Composition]
        Program[Program.Main]
        Builder[WebApplicationBuilder]
    end

    subgraph Presentation [Presentation Layer]
        App[App.razor]
        Routes[Routes.razor]
        Home[Home.razor]
        Links[Link redirect pages]
        ErrorPages[Error / NotFound]
    end

    subgraph Endpoints [Endpoint Layer]
        Endpoint[NuciCraftEndpoints]
        Cache[Output Cache policy NuciCraft]
    end

    subgraph Services [Service Layer]
        Contract[INuciCraftService]
        Service[NuciCraftService]
    end

    subgraph Integration [Integration Layer]
        Request[GetServerRequest]
        Response[GetServerResponse]
        Client[NuciAPI.Client]
        Http[NuciWeb.HTTP]
    end

    Program --> Presentation
    Program --> Endpoints
    Program --> Services
    Program --> Integration
    Presentation -->|renders| Home
    Home -->|browser fetch| Endpoint
    Endpoint --> Cache
    Endpoint -->|cache miss| Contract
    Contract -.implemented by.-> Service
    Service --> Request
    Service --> Response
    Service --> Client
    Client --> Http
```

## Layer responsibilities and boundaries

| Layer | Namespace | Responsibility | Depends on | Must not depend on |
|-------|-----------|----------------|------------|--------------------|
| Presentation | `NuciCraftInfo.Components.*` | Render HTML, host routing, and produce redirects. | Razor and layout abstractions. | Service implementations, HTTP clients, external services. |
| Endpoint | `NuciCraftInfo.Endpoints` | Map the proxy route, apply the cache policy, translate exceptions to status codes. | The `INuciCraftService` contract and ASP.NET Core routing. | Concrete service type, external HTTP clients. |
| Service | `NuciCraftInfo.Service` | Build authorisation metadata, call the API, classify the response. | `INuciApiClient`, `IConfiguration`, and the request/response contracts. | ASP.NET Core HTTP context, Razor components. |
| Contracts | `NuciCraftInfo.Requests`, `NuciCraftInfo.Responses` | Define the wire contracts. | `NuciAPI` base types only. | Higher layers. |
| Composition | `NuciCraftInfo` (`Program`) | Assemble the container and the pipeline. | Every layer. | Nothing; it is the root. |

The architecture suite enforces these boundaries: `LayerDependencyTests` asserts that every documented namespace exists and that no dependency cycle exists between namespaces, and `DependencyBoundaryTests` asserts that the production assembly carries only the expected references and depends on no test or persistence frameworks. See [testing.md](./testing.md).

## Why the presentation layer never touches the API directly

`Home.razor` renders server-side and, being statically rendered, holds no live data on first paint. Rather than embedding a service call in the component, the page emits the placeholder `—` in the `#server-players` element and delegates the retrieval to browser JavaScript that calls the cached endpoint. This keeps server rendering deterministic, lets the output cache absorb upstream load, and keeps the API key entirely server-side. The trade-off is that the count appears only after the browser script runs, and it depends on JavaScript being enabled.

## Why the service layer exists between the endpoint and the client

`NuciCraftService` isolates three concerns that the endpoint must not own: the construction of `NuciApiRequestAuthorisationInfo` (client identifier and bearer token), the translation of an API `NOT_FOUND` code into a `null` result rather than an exception, and the conversion of every other adverse outcome into an `HttpRequestException`. The endpoint consequently has a single decision to make — return the content or `503` — which keeps the transport concern out of the service and the API concern out of the endpoint.

## Why the output cache is central to the design

The NuciCraft API is a private, rate-sensitive upstream. The output cache is the mechanism that protects it: the first request within the cache window performs the upstream call, and every subsequent request is served from memory without touching the API. Because the cache lives in the process, the design assumes a small number of instances; a horizontally scaled deployment caches independently per node (see [state-and-persistence.md](./state-and-persistence.md)).

## Static versus interactive rendering

`Program` calls `AddRazorComponents()` and maps `App` with `MapRazorComponents<App>()`, without any interactive server or WebAssembly render mode. Pages therefore render statically on the server, and interactivity is provided by the plain JavaScript under `wwwroot/js/`. `app.UseAntiforgery()` is registered because the Blazor endpoint pipeline expects it, even though the application exposes no forms.

## Related documents

- [components/host-and-composition.md](./components/host-and-composition.md)
- [flows/player-count-retrieval.md](./flows/player-count-retrieval.md)
- [design-decisions.md](./design-decisions.md)
- [invariants.md](./invariants.md)

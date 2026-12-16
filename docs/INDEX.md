# Documentation index

Master index and navigation aid for the NuciCraft Info Website knowledge base.

## Repository summary

NuciCraft Info Website is the public player-information site for the NuciCraft Minecraft server. It is an ASP.NET Core Blazor application targeting `net10.0` that statically server-renders a single scrolling informational page, exposes a cached Minimal API proxy (`GET /api/nucicraft/server`) of the upstream NuciCraft API, and serves a small set of legacy short-link redirect pages. The site holds no database, sets no cookies, and keeps its only state in the ASP.NET Core in-memory output cache.

## Root document map

- [ARCHITECTURE.md](../ARCHITECTURE.md) — architectural boundaries, runtime flows, dependency rules, and extension points.
- [README.md](../README.md) — capabilities, usage, configuration, development, and deployment.
- [SECURITY.md](../SECURITY.md) — vulnerability reporting, supported versions, and scope.
- [PRIVACY.md](../PRIVACY.md) — privacy and personal-data handling.
- [CONTRIBUTING.md](../CONTRIBUTING.md) — contribution process.
- [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) — conduct standards.
- [LICENSE](../LICENSE) — GNU General Public License v3.0.

`ROADMAP.md` does not exist in this repository.

## Documentation catalogue

### Orientation

- [repository-overview.md](./repository-overview.md) — purpose, scope, entry points, and the shape of the running system.
- [repository-structure.md](./repository-structure.md) — source tree layout and the responsibility of each directory.
- [quick-start.md](./quick-start.md) — clone, configure, build, and run the site locally.
- [faq.md](./faq.md) — frequently raised questions answered from repository evidence.

### Architecture and design

- [architecture.md](./architecture.md) — layered decomposition that complements the root `ARCHITECTURE.md`.
- [design-decisions.md](./design-decisions.md) — the reasoning recorded for the principal design choices.
- [invariants.md](./invariants.md) — system-wide invariants that a modification must preserve.
- [dependencies.md](./dependencies.md) — internal project references and external package dependencies.
- [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md) — unresolved questions, gaps, and traps discovered while documenting.

### Behaviour and flows

- [behaviour/server-information-display.md](./behaviour/server-information-display.md) — the informational page and its dialogs.
- [behaviour/legacy-link-redirection.md](./behaviour/legacy-link-redirection.md) — the short-link redirect pages.
- [behaviour/error-pages.md](./behaviour/error-pages.md) — the error and not-found surfaces.
- [flows/startup-and-rendering.md](./flows/startup-and-rendering.md) — process start, composition, and page rendering.
- [flows/player-count-retrieval.md](./flows/player-count-retrieval.md) — the end-to-end live player count flow.
- [flows/legacy-link-redirection.md](./flows/legacy-link-redirection.md) — the end-to-end redirect flow.

### Components

- [components/host-and-composition.md](./components/host-and-composition.md) — `Program`, the dependency-injection container, and the middleware pipeline.
- [components/presentation.md](./components/presentation.md) — the Razor components, layout, and routing.
- [components/application-services.md](./components/application-services.md) — `INuciCraftService` and `NuciCraftService`.
- [components/integration-models.md](./components/integration-models.md) — the request and response contracts and the `NuciAPI.Client` boundary.
- [components/client-assets.md](./components/client-assets.md) — the static assets under `wwwroot/`.

### Reference

- [api-reference/INDEX.md](./api-reference/INDEX.md) — API reference index, endpoint summary, and policies.
- [api-reference/nucicraft-endpoints.md](./api-reference/nucicraft-endpoints.md) — the `NuciCraftEndpoints` controller file.
- [api-usage-examples.md](./api-usage-examples.md) — example requests and responses for the proxied endpoint.
- [data-model.md](./data-model.md) — the request/response contracts and their wire representation.
- [configuration.md](./configuration.md) — configuration schema, sources, precedence, and secret handling.
- [integrations.md](./integrations.md) — the upstream NuciCraft API and the browser-facing CDN dependencies.
- [state-and-persistence.md](./state-and-persistence.md) — the in-memory output cache and the absence of durable state.
- [concurrency-and-scheduling.md](./concurrency-and-scheduling.md) — threading, asynchronous I/O, and the shared `HttpClient`.
- [error-handling.md](./error-handling.md) — the error taxonomy and the handling patterns at each boundary.
- [logging.md](./logging.md) — the logging framework, configured levels, and the absence of structured or audit logging.
- [security.md](./security.md) — the security model and its mitigations.
- [testing.md](./testing.md) — the test strategy, organisation, and coverage.

### Operations and maintenance

- [build-and-deployment.md](./build-and-deployment.md) — build pipeline, release artefacts, and deployment guidance.
- [troubleshooting.md](./troubleshooting.md) — recurring problems and their resolutions.
- [change-guide.md](./change-guide.md) — how to modify common areas safely.
- [documentation-maintenance.md](./documentation-maintenance.md) — how to keep this knowledge base current.

## Navigation aids

**Start here (newcomers):** [repository-overview.md](./repository-overview.md) then [quick-start.md](./quick-start.md), then [architecture.md](./architecture.md).

**Deep dive (component owners):** [components/host-and-composition.md](./components/host-and-composition.md), [components/application-services.md](./components/application-services.md), and the [architecture.md](./architecture.md) decomposition.

**Flows (debuggers):** [flows/player-count-retrieval.md](./flows/player-count-retrieval.md) for the only non-trivial runtime path, then [flows/startup-and-rendering.md](./flows/startup-and-rendering.md).

**Change safety:** read [invariants.md](./invariants.md) and [change-guide.md](./change-guide.md) before editing.

## Maintenance metadata

| Field | Value |
|-------|-------|
| Last reviewed | 2026-12-16 |
| Owner | Project maintainers (`hmlendea`) |
| Coverage status | Complete for the production project, configuration, workflows, and all three test projects |
| Verification basis | Source inspection; the automated suite could not be executed in the documenting environment (see [testing.md](./testing.md)) |

# Security

This document elaborates the application's security model. It complements the root [SECURITY.md](../SECURITY.md), which defines the reporting and disclosure process and the supported versions; it does not restate them.

## Assets and trust boundaries

```mermaid
flowchart LR
    Visitor[Visitor Browser]
    App[NuciCraft Info Process]
    Key[(NuciCraftApi:ApiKey)]
    API[NuciCraft API]
    CDNs[Third-party CDNs]

    Visitor -->|unauthenticated GET| App
    App -->|bearer token| Key
    App -->|authenticated HTTPS| API
    Visitor -->|browser direct| CDNs
```

| Asset | Where it lives | Exposure |
|-------|----------------|----------|
| `NuciCraftApi:ApiKey` | Server configuration | Never sent to a browser; used only as the outbound bearer token. |
| Server information and player count | Public | Intended to be public; served through the cached endpoint. |
| Visitor IP address and user agent | Observed by the web host and by CDNs | Disclosed in the root `PRIVACY.md`. |

## Implemented mitigations

| Control | Where | Effect |
|---------|-------|--------|
| HTTPS redirection | `UseHttpsRedirection()` in `Program`, always | Redirects HTTP requests to HTTPS. |
| HSTS | `UseHsts()`, outside Development | Instructs browsers to require HTTPS for the host. |
| Exception suppression | `UseExceptionHandler("/Error")`, outside Development | Prevents stack traces and exception detail reaching a visitor; shows a request identifier instead. |
| Server-side secret | `NuciCraftService` reads the key from configuration | The key is never rendered into HTML or returned by any endpoint. |
| Trusted markup rendering | `info.js` assigns `onlinePlayersCount` with `textContent` | A string from the API cannot inject markup into the DOM through the player-count element. |
| Static rendering | No interactive Blazor circuit | No SignalR endpoint, no interactive component state, and no client-controlled server-side state to desynchronise. |
| Framework hardening | `MapStaticAssets`, `UseAntiforgery` | Standard static-asset and antiforgery middleware are active. |

## Attack-surface analysis

### Inbound HTTP

| Surface | Input | Assessment |
|---------|-------|------------|
| `/` and other pages | None | No query or form input is read. The pages are static. |
| `/api/nucicraft/server` | None | The handler reads no request data; there is no parameter, header, or body to inject through. |
| `/links/*` | None | The destination is hard-coded in the component; no open-redirect input is accepted. |

Because no endpoint consumes client input, the classic injection classes (SQL, command, template, path traversal, SSRF via a client-supplied URL, open redirect) have no vector here. The `/links/*` pages redirect to fixed URLs, not to a value derived from the request.

### Outbound HTTP

The single outbound request targets a fixed resource (`Server`) at a configured base address. The resource name and verb are constants, so a visitor cannot influence the outbound URL — there is no SSRF surface reachable from a request.

### Denial of service

| Vector | Assessment |
|--------|------------|
| Request flooding of `/api/nucicraft/server` | No inbound rate limiting, but the output cache absorbs repeated requests for the expiry window. The upstream is shielded rather than the process. |
| Cache-busting to force upstream calls | No request-controlled cache key, tag, or vary-by is configured, so a visitor cannot force a miss by varying a parameter. Each request targets the same cache entry. |
| Large upstream response | The upstream is trusted; a very large content payload would be deserialised and re-cached, but the endpoint path is fixed and the upstream is a first-party service. |
| Connection exhaustion | A single shared `HttpClient` with a 30-second timeout bounds outbound connections. |

### Information disclosure

| Vector | Assessment |
|--------|------------|
| API key leakage | The key is used only in the outbound `Authorization` header. It is not logged by this code (no application logging exists) and not returned. |
| Exception detail | Suppressed outside Development. In Development, the developer exception page is intentionally verbose. |
| Debug or internal endpoints | None are mapped. The only route is the one proxy endpoint, plus the component routes. |
| Response headers | Framework defaults only; no custom headers expose server internals. |

## Supply chain

- Two runtime packages (`NuciAPI.Client`, `NuciWeb.HTTP`), both from the same maintainer.
- The [`.github/dependabot.yml`](../.github/dependabot.yml) configuration opens weekly grouped pull requests to keep the NuGet references current, each validated by the [`.NET` workflow](../.github/workflows/dotnet.yml).
- The `security.yml` workflow restores dependencies, runs `dotnet list package --vulnerable --include-transitive`, and performs CodeQL analysis for C# on every push and pull request to `master`, plus a weekly schedule.
- Browser assets load from third-party CDNs. Those CDNs are outside the repository's control; a compromised CDN would affect the presentation. The Bootstrap, Animate.css, jQuery, jQuery Easing, WOW.js, and Font Awesome URLs include pinned versions, which limits accidental drift, but no sub-resource-integrity hashes are declared, so a modified file at a pinned URL would execute. Pinning a version does not by itself guarantee integrity.

## Gaps and residual risk

| Gap | Risk | Mitigation status |
|-----|------|-------------------|
| No sub-resource integrity on CDN scripts | A modified CDN asset executes in the visitor's browser. | None. |
| No inbound rate limiting | The process, not the upstream, is exposed to flood load. | Partial (output cache). |
| No `Content-Security-Policy` | Third-party script and style execution is unrestricted. | None. |
| Placeholder API key in the tracked file | An operator who forgets to override gets `503`, not a security break, since the placeholder is not a valid credential. | Acceptable. |
| No application logging | A security-relevant event would not be recorded by this code. | Acceptable, because no security-relevant event exists. |

## Related documents

- [integrations.md](./integrations.md)
- [error-handling.md](./error-handling.md)
- [dependencies.md](./dependencies.md)
- [logging.md](./logging.md)
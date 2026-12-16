# Error Pages

Behaviour of the error and not-found surfaces.

## Routes

| Component | Route | Purpose |
|-----------|-------|---------|
| `Error` | `/Error` | Rendered by the exception-handler middleware when an unhandled exception occurs outside the Development environment. |
| `NotFound` | `/not-found` | Rendered by the router when no page matches the requested path. |

## `Error.razor`

The page renders a fixed message (`Error.` heading and an explanatory sub-heading). It conditionally displays a **Request ID** when one is available:

```csharp
RequestId = Activity.Current?.Id ?? HttpContext?.TraceIdentifier;
```

`Activity.Current?.Id` takes precedence, so under an active distributed-tracing activity the trace identifier is shown; otherwise the ASP.NET Core `HttpContext.TraceIdentifier` is used, which is injected as a cascading parameter.

The page also carries the boilerplate **Development Mode** guidance reminding operators not to enable the Development environment in production, because it can surface exception detail to end users.

### When it is reached

`Program` registers `app.UseExceptionHandler("/Error")` only when the environment is not Development. In the Development environment, the developer exception page (supplied by the framework default in this configuration) is used instead.

### Verification

`ErrorTests` covers three cases: an HTTP context carrying a trace identifier, neither an activity nor an HTTP context (no identifier shown), and an active `Activity` taking precedence over the context identifier.

## `NotFound.razor`

Renders the heading `Not Found` and the sentence `Sorry, the content you are looking for does not exist.` It declares `@layout MainLayout` explicitly, so it renders without the informational page's navigation bar. The router is configured through `NotFoundPage="typeof(Pages.NotFound)"` in `Routes.razor`, which routes unmatched paths to this component.

## Interaction with the informational page

The informational page's masthead and navigation bar are part of `Home.razor`, not of a layout. `MainLayout` is a pass-through (`@Body`). Consequently only `Home` shows the NuciCraft chrome; the error, not-found, and redirect pages render bare content. This is intentional but should be kept in mind when adding pages: a new page that must carry the site chrome needs its own markup or a shared layout.

## Related documents

- [components/presentation.md](../components/presentation.md)
- [error-handling.md](../error-handling.md)
- [invariants.md](../invariants.md)
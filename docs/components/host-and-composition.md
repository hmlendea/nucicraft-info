# Host and Composition

`NuciCraftInfo/Program.cs` is the composition root. It validates configuration, registers services, builds the middleware pipeline, and maps endpoints and components.

## Entry point

```csharp
public static void Main(string[] args)
```

A static `Main` on a static, non-sealed `Program` class. The architecture rules exempt `Program` from the "every non-static class is sealed" rule because it is the entry point; the class is `public static`.

## Configuration validation

Two checks run during startup and each throws on failure:

| Setting | Condition | Exception |
|---------|-----------|-----------|
| `NuciCraftApi:CacheDurationInMinutes` | `< 30` | `ArgumentOutOfRangeException("NuciCraftApi:CacheDurationInMinutes", "NuciCraft API cache duration must be at least 30 minutes.")` |
| `NuciCraftApi:BaseUrl` | `IsNullOrWhiteSpace` | `ArgumentException("The 'NuciCraftApi:BaseUrl' setting must contain the base address of the NuciCraft API.", nameof(baseUrl))` |

The cache duration is read with `GetValue<int>(key, 30)`, so the default is 30 when the key is absent. The `BaseUrl` check occurs inside the `INuciApiClient` factory, so it fires while the container resolves that singleton.

## Service registration

| Registration | Lifetime | Notes |
|--------------|----------|-------|
| `AddRazorComponents()` | — | Registers the component services and the endpoint pipeline used by `MapRazorComponents`. |
| `AddOutputCache(options => …)` | — | Adds the `NuciCraft` policy with `Expire(TimeSpan.FromMinutes(cacheDurationInMinutes))`. |
| `AddSingleton<HttpClient>(…)` | Singleton | `HttpClientCreator.Create()` with `Timeout = TimeSpan.FromSeconds(30)`. |
| `AddSingleton<INuciApiClient>(…)` | Singleton | `new NuciApiClient(baseUrl, client)`. |
| `AddSingleton<INuciCraftService, NuciCraftService>()` | Singleton | The concrete service. |

`HttpClientCreator.Create()` is used rather than `new HttpClient()`. `DependencyBoundaryTests` asserts that `HttpClientCreator` is the only construction path for HTTP clients in the production assembly and that `NuciWeb.HTTP` is referenced.

## Middleware pipeline

Registered in this order:

1. `UseExceptionHandler("/Error")` — only when the environment is not Development.
2. `UseHsts()` — only when the environment is not Development.
3. `UseHttpsRedirection()` — always.
4. `UseStaticFiles()` — always.
5. `UseAntiforgery()` — always.
6. `UseOutputCache()` — always.
7. `MapNuciCraftEndpoints()` — the `/api/nucicraft/server` endpoint.
8. `MapStaticAssets()` — the static web assets.
9. `MapRazorComponents<App>()` — the component tree.

### Why the conditional exception handler

In Development the framework's developer exception page is preferable because it shows the stack trace. In any other environment `UseExceptionHandler("/Error")` routes the exception to the `Error` component, which shows a request identifier instead of detail. `UseHsts` is likewise omitted in Development to avoid pinning `localhost` to HTTPS in the browser.

### Why `UseAntiforgery` with no forms

The Blazor endpoint pipeline expects antiforgery to be registered. The application exposes no forms, so the middleware is inert, but removing it could break a future interactive feature and is guarded by the framework's expectations.

## Related documents

- [flows/startup-and-rendering.md](../flows/startup-and-rendering.md)
- [configuration.md](../configuration.md)
- [components/application-services.md](./application-services.md)
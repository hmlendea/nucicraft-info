# Logging

## Framework

Logging uses the ASP.NET Core `ILogger` abstraction with the default providers configured by `WebApplication.CreateBuilder`. No third-party logging library (Serilog, NLog, log4net) is referenced, and no custom log sink or formatter is configured.

## Configured levels

| Configuration key | Value | Effect |
|-------------------|-------|--------|
| `Logging:LogLevel:Default` | `Information` | Default minimum level. |
| `Logging:LogLevel:Microsoft.AspNetCore` | `Warning` | Suppresses framework request and startup chatter below warnings. |

The same two keys are restated in `appsettings.Development.json`, so behaviour is identical in Development and other environments apart from the configuration file that supplies them.

## What the application logs itself

`Program`, `NuciCraftEndpoints`, and `NuciCraftService` contain **no explicit `ILogger` calls**. There is no `ILogger<T>` injected and no `logger.Log…` statement. The application therefore emits only what the framework emits:

- Host startup and shutdown messages.
- Unhandled-exception logging by the exception-handler middleware in non-Development environments.
- Framework warnings and errors.

## Structured fields and correlation

No custom structured fields, no correlation identifier, and no trace or span identifier are attached to any application log entry, because the application writes none. The `Error` component displays `Activity.Current?.Id` or `HttpContext.TraceIdentifier`, so a diagnostic identifier is *visible to the operator in the error page* even though it is not emitted in a structured log entry by this code.

## Sinks and destinations

Whatever the default provider writes: the console, under `dotnet run` and most process managers. There is no file sink, no database sink, and no external logging service.

## Redaction and masking

No application log statement exists, so no redaction is implemented. The API key never appears in a response or a log because the only use of the key is the bearer token on the outbound request. Any future logging that touches `NuciCraftApi:ApiKey` must treat it as sensitive and must not write its value.

## Retention, sampling, performance

Retention is whatever the host's console capture retains. No rotation, no sampling, and no asynchronous logging configuration exist. Logging overhead is therefore the framework default.

## Error logging

An unhandled exception in a non-Development environment is logged by the framework's exception-handler middleware and routed to `/Error`, which displays the request identifier rather than exception detail. In Development, the developer exception page is used.

## Audit logging

None. The application has no authenticated users, no write operations, and no security-relevant events to audit.

## Configuration changes at runtime

Because `Logging:LogLevel` is supplied through configuration, a reloading provider can change the levels without a restart, subject to the standard ASP.NET Core configuration providers and whatever log filter reload support the host supplies.

## Related documents

- [components/host-and-composition.md](./components/host-and-composition.md)
- [error-handling.md](./error-handling.md)
- [security.md](./security.md)
# Testing

## Strategy

The suite is organised into three projects with distinct intent: architecture tests assert that the code obeys the repository's structural and style conventions, unit tests assert rendered component output and navigation, and integration tests host the application in memory and assert the endpoint and startup behaviour. No test contacts the live NuciCraft API.

## Projects

| Project | Framework | Purpose |
|---------|-----------|---------|
| `NuciCraftInfo.ArchitectureTests` | ArchUnit.NET + Roslyn + NUnit | Structural and style conformance. |
| `NuciCraftInfo.UnitTests` | bUnit + NUnit | Component rendering and navigation. |
| `NuciCraftInfo.IntegrationTests` | `WebApplicationFactory` + NUnit | HTTP endpoint and startup behaviour. |

## Architecture tests

The architecture project loads the compiled production assembly with ArchUnit.NET and embeds every production, unit-test, integration-test, and architecture-test source plus every `.csproj` and the `.slnx` as manifest resources. `ArchitectureResources.ReadResource` returns them, and `SourceSyntax` parses them into a shared Roslyn compilation.

### ArchUnit.NET rules

- `ProductionArchitecture` builds the model from `typeof(Program).Assembly`.
- `LayerDependencyTests` asserts that each documented namespace exists and that namespace slices are free of cycles.
- `DependencyBoundaryTests` asserts the assembly references: only the production assembly is loaded, forbidden assemblies (EF Core, DynamoDB, Dapper, MediatR, NUnit, Moq, ArchUnit, xUnit) are absent, `NuciWeb.HTTP` is present, test assemblies are absent, no `InternalsVisibleTo` exists, and `HttpClientCreator` is the only HTTP-client creation path.

### Roslyn source rules

A large set of source-convention fixtures. Representative rules:

| Area | Example rules |
|------|---------------|
| Files and namespaces | One type per file matching its name; block namespaces matching the folder; no file-scoped namespaces; no nested types; no top-level statements; a single trailing line feed; no BOM or carriage returns. |
| Types | Non-static classes sealed; explicit accessibility on every type and member; interfaces prefixed `I`; no record types; no marker interfaces; no partial declarations; auto-properties for contracts and models. |
| Members | Expression-bodied single-statement methods and getters; no `init` accessors; no `const`; no `ref`/`out`/optional parameters; at most seven parameters; overloads adjacent and ordered by parameter count; member kind and accessibility ordering; attributes on their own lines. |
| Style | Four-space indentation; no tabs or trailing whitespace; no consecutive blank lines; exactly one blank line between methods and before the namespace; continuation lines indented by four; continuation operators at line end. |
| Control flow | Braces on all bodies; blank lines surrounding block statements; no ternaries; no null-conditional coalescing; no statements after a terminal statement; explicit switch sections. |
| Collections | Enumerable abstractions for fields, parameters, and returns; collection expressions for initialisation. |
| Logging and security | NuciLog calls declare an `Operation` and pass exceptions through the dedicated parameter; sensitive keys registered as sensitive; sensitive identifiers not embedded in log text. |
| Tests | Test fixtures sealed, attributed, and suffixed `Tests`; `Given..._When..._Then...` naming; at least two `[TestCase]` cases for a parameterised test; at least one assertion per test; the NUnit constraint model (no `Assert.AreEqual` and similar). |
| Serialisation | Date-and-time parsing and formatting receive an explicit format provider; `JsonSerializerOptions` cached in static read-only fields. |

These rules are why the codebase's strict shape (sealed classes, expression bodies, no ternaries, one type per file) must be reproduced by any new file; a convention violation fails the build rather than a review.

## Unit tests (bUnit)

| Fixture | Coverage |
|---------|----------|
| `HomeTests` | Navigation brand, masthead, Info heading, seven rows, unresolved placeholder, modal reachability and titling, Discord dialog link target. |
| `MainLayoutTests` | The layout renders supplied body content unchanged. |
| `ErrorTests` | Request identifier from an HTTP context, absence when neither source exists, precedence of an active `Activity`. |
| `DiscordInvitationPageTests` | Navigation URI and the `Redirecting` placeholder. |

The four voting redirect pages are structurally identical to the Discord page but untested. See [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md).

## Integration tests

`NuciCraftInfoFactory` derives from `WebApplicationFactory<App>`, uses the environment name `IntegrationTesting`, clears logging providers, injects the in-memory configuration (`NuciCraftApi:ApiKey` of `integration-tests-api-key` and `NuciCraftApi:BaseUrl` of `https://test.url.ro/`), and replaces the `HttpClient` singleton with one backed by `StubHttpMessageHandler`.

`StubHttpMessageHandler` records every requested resource, authorisation header, and request message, and serves queued responses keyed by resource. It supports a JSON response, an error response with an arbitrary status, a plain status, and a simulated transport failure (`HttpRequestException`).

| Fixture | Coverage |
|---------|----------|
| `ServerEndpointTests` | Content proxying without the upstream envelope; the bearer token; the `X-Client-ID`, `X-Request-ID`, `X-Timestamp` headers; `NOT_FOUND` to empty `200`; non-content response to empty `200`; `InternalServerError`/`Forbidden`/`Unauthorized` to `503`; transport failure to `503`; two requests query the upstream once. |
| `StartupConfigurationTests` | The application refuses to start when `CacheDurationInMinutes` is `29`, `0`, or `-30`, with the expected parameter name. |

`StartupConfigurationTests` calls `Program.Main(args)` directly with a command-line override, so the configuration validation is exercised without a running host.

## Running the suite

```bash
dotnet test NuciCraftInfo.slnx
```

CI runs `dotnet build --no-restore` then `dotnet test --no-build` in the [`.NET` workflow](../.github/workflows/dotnet.yml).

## Coverage

```bash
dotnet test NuciCraftInfo.slnx --collect:"XPlat Code Coverage" --results-directory TestResults
```

Coverage collection is configured for the unit and integration projects through `coverlet.collector`; a convention test asserts that executable test projects configure coverage collection. The architecture and test projects set `ExcludeFromCodeCoverage`.

## Verification status of this documentation

The suite could **not** be executed in the environment where this documentation was produced: the required .NET 10 SDK is absent (the installed SDK reports a missing `Microsoft.NET.Sdk.Common.targets` under `10.0.114`). Every behavioural statement in this knowledge base is derived from source and configuration inspection. Treat the statements as evidence-based but not run-verified, and execute `dotnet test` before relying on them for a release decision.

## Related documents

- [invariants.md](./invariants.md)
- [components/host-and-composition.md](./components/host-and-composition.md)
- [build-and-deployment.md](./build-and-deployment.md)
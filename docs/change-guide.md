# Change guide

How to modify common areas safely. Read [invariants.md](./invariants.md) first; the architecture test suite will reject a change that violates a convention.

## Before any change

1. Establish the baseline with `dotnet test NuciCraftInfo.slnx`.
2. Identify whether the change touches a contract: the endpoint JSON field names, the `/links/*` route paths, or a configuration key. If so, plan the corresponding test and documentation update.

## Common changes

### Change the informational page content

- **Files:** `NuciCraftInfo/Components/Pages/Home.razor`, and `wwwroot/css/hori.css` for styling.
- **Watch out:** `HomeTests` asserts exactly seven Info rows and the three modal identifiers. Adding a row requires updating `HomeTests.GivenTheHomePage_WhenRendering_ThenEveryInformationRowIsListed`; adding a modal requires updating `ModalIdentifiers`.
- The player count element must keep the id `server-players`, which `info.js` depends on.

### Add or change a short-link redirect

- **Files:** a new component under `Components/Pages/Links/`.
- **Pattern:** two `@page` templates (extensionless and `.html`), inject `NavigationManager`, override `OnAfterRender`, guard on `firstRender`, and call `NavigateTo(url, forceLoad: true)`.
- **Watch out:** keep existing route paths stable. External bookmarks and voting sites depend on them. Add a unit test mirroring `DiscordInvitationPageTests`.

### Add a proxied API endpoint

1. Define the contracts in `Requests/` and `Responses/` following `GetServerRequest` and `GetServerResponse`.
2. Add a method to `INuciCraftService` and implement it in `NuciCraftService`, preserving the classification order (content, then `NOT_FOUND`, then throw).
3. Map the route in `Endpoints/NuciCraftEndpoints.cs` and attach `CacheOutput(CachePolicyName)`. Add a new cache policy in `Program` if a different expiry is required.
4. Add integration tests to the `Endpoints/` folder and reuse `StubHttpMessageHandler`.

### Change configuration

- **Files:** `Program.cs` for validation, `appsettings.json` for defaults.
- **Watch out:** `StartupConfigurationTests` asserts the cache-duration minimum. A new validated setting should follow the same fail-fast pattern with an exception naming the key, and should be covered by a startup test.
- **Documentation:** update [configuration.md](./configuration.md) and the README configuration tables.

### Change the JSON returned to the browser

- **Files:** `Responses/GetServerResponse.cs`, and `wwwroot/js/info.js` if the consumed field changes.
- **Watch out:** the `[JsonPropertyName]` names are the wire contract. Renaming requires updating `info.js`, `ServerEndpointTests`, [data-model.md](./data-model.md), and the README usage table. Additive fields are safe.

### Update a dependency

- **Files:** the `.csproj` files.
- **Watch out:** `DependencyBoundaryTests` asserts the absence of forbidden assemblies and the presence of `NuciWeb.HTTP`. A new package must not violate those rules. Re-run the suite.

### Add a new top-level namespace

- **Watch out:** `LayerDependencyTests.DocumentedNamespaces` enumerates the expected namespaces. A new one must be added there or the test fails.

## Convention rules that most often bite

| Rule | Practical consequence |
|------|----------------------|
| Every non-static class is sealed | Add `sealed` to every new class except `Program` and Razor component classes. |
| One type per file, named after the file | Do not nest types or place two classes in one file. |
| Block namespaces matching the folder path | Use `namespace X.Y { }`, never a file-scoped namespace, and match the folder. |
| Single-statement methods and getters are expression-bodied | Use `=>` for one-liners. |
| No ternaries, no `const`, no `init`, no records, no `ref`/`out`/optional parameters | Use the permitted alternatives (`switch` sections, `static readonly`, plain auto-properties, classes). |
| Explicit accessibility everywhere | Write `public`/`private` on every type and member. |
| Test naming `Given..._When..._Then...` and the NUnit constraint model | Name new tests accordingly and use `Assert.That(...)`. |

## When the architecture tests fail

Read the failing test's message: each assertion names the offending source file and the rule. The message usually states the exact remedy (for example "must declare `[TestFixture]`", "must be sealed", "must use block namespaces").

## Related documents

- [invariants.md](./invariants.md)
- [testing.md](./testing.md)
- [documentation-maintenance.md](./documentation-maintenance.md)
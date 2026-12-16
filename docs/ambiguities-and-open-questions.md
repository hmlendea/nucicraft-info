# Ambiguities and open questions

Unresolved questions, gaps, and traps discovered while reconstructing the repository's behaviour. Each records the evidence and the current best interpretation.

## 1. Origin of the unresolved configuration placeholders

**Observation:** `NuciCraftInfo/appsettings.json` contains `[[NUCICRAFT_API_BASE_URL]]` and `[[NUCICRAFT_API_KEY]]` as literal values. No templating script, substitution tool, or deployment step in the repository replaces them.

**Implication:** An operator who copies the repository and runs it without supplying the environment variables will start successfully (the `BaseUrl` check rejects it only if empty or whitespace — a placeholder string is neither), then receive `503` from the count endpoint because `[[NUCICRAFT_API_BASE_URL]]` is not a resolvable host and `[[NUCICRAFT_API_KEY]]` is not an accepted token.

**Open question:** Whether an external deployment pipeline performs the substitution. Nothing in the repository evidences one.

## 2. `BaseUrl` placeholder is not caught by startup validation

**Observation:** `Program` validates `BaseUrl` only for empty or whitespace. The placeholder is a non-empty string, so startup proceeds.

**Consequence:** Misconfiguration is discoverable only by calling the endpoint and observing `503`. A future hardening could reject a value that still contains the placeholder delimiters.

## 3. Divergent `Microsoft.NET.Test.Sdk` versions

**Observation:** The unit and integration projects pin 18.11.0, the architecture project pins 18.12.0.

**Open question:** Whether the divergence is intentional. No comment or commit evidence in the repository states a reason. A future bump should unify or document it.

## 4. Cache behaviour for the empty and `503` responses

**Observation:** `NuciCraftEndpoints` applies `CacheOutput(CachePolicyName)` to every outcome, and the `NuciCraft` policy sets only an expiry, with no predicate that excludes unsuccessful responses.

**Interpretation:** The default ASP.NET Core output-cache policy does not cache responses that are not `200` and does not cache responses with no body, so the `503` and empty outcomes are likely not held for the full window. This is not asserted by any test. The only cache assertion, `..._WhenRequestingItTwice_ThenTheApiIsQueriedOnce`, covers the `200` path.

**Open question:** Whether an empty `200` is cached, which would pin the `—` placeholder for the whole window after a transient upstream `NOT_FOUND`. The test enqueues a single response and asserts only the two status codes, not the second upstream call count for that path.

## 5. Four redirect pages are untested

**Observation:** `NuciCraftInfo.UnitTests` contains a test for `DiscordInvitationPage` only. The four voting pages have identical structure but no test.

**Implication:** A regression in one voting page's destination URL would be caught by neither the unit nor the integration suite.

## 6. The `#blazor-error-ui` styles have no markup

**Observation:** `Components/Layout/MainLayout.razor.css` styles `#blazor-error-ui` and its `.dismiss` child, but `MainLayout.razor` renders only `@Body`, and no component emits that element.

**Interpretation:** The styles are a remnant of the standard Blazor template. With static rendering and no interactive circuit, the banner cannot appear. They are inert.

## 7. The player count has no configuration for its placeholder

**Observation:** The `—` placeholder is hard-coded in `Home.razor` and in `info.js` behaviour (the script returns early without writing when the count is absent). There is no "unavailable" state distinct from "not yet loaded".

**Implication:** A visitor cannot distinguish a slow request from a permanently unavailable API.

## 8. Romanian-only player-facing content

**Observation:** Most user-visible text inside `Home.razor` (labels, dialogs, instructions) is Romanian. Some structural text is English (`Info`, `Close Window`, `Server`). No localisation directory or resource file exists.

**Implication:** There is no translation mechanism; the content is authored in place. See the README's `Known Limitations`.

## 9. The documented namespace set versus the actual set

**Observation:** `LayerDependencyTests.DocumentedNamespaces` lists `NuciCraftInfo`, `NuciCraftInfo.Components`, `NuciCraftInfo.Endpoints`, `NuciCraftInfo.Requests`, `NuciCraftInfo.Responses`, and `NuciCraftInfo.Service`. Adding a new top-level namespace requires updating that list, or the test fails.

## 10. No `ROADMAP.md`

**Observation:** The README does not carry a Roadmap section and no `ROADMAP.md` exists. This is consistent, but a future addition must update both.

## 11. Test verification status in this environment

**Observation:** The documenting environment lacks a usable .NET 10 SDK, so the suite could not be executed. Every behavioural statement in this knowledge base derives from source inspection, not from an observed run. See [testing.md](./testing.md).

## Related documents

- [design-decisions.md](./design-decisions.md)
- [testing.md](./testing.md)
- [configuration.md](./configuration.md)
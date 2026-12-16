# Frequently asked questions

Answers are drawn from the repository and its configuration.

## What is NuciCraft Info Website?

The public player-information site for the NuciCraft Minecraft server: one informational page, a few short-link redirects, and a cached proxy of the server-status API. See [repository-overview.md](./repository-overview.md).

## Does it need a database?

No. It holds no durable state. The only state is an in-process output-cache entry for the server-information endpoint. See [state-and-persistence.md](./state-and-persistence.md).

## How often is the player count refreshed?

At most once per `NuciCraftApi:CacheDurationInMinutes`, which defaults to 30 and cannot be lower. The browser fetches on each page load, but a cached response is returned until the window expires. See [configuration.md](./configuration.md).

## Why does the count sometimes show `—`?

Either the request has not completed or resolved, or the API is unavailable, the key was rejected, or the response carried no count. The script fails silently. See [flows/player-count-retrieval.md](./flows/player-count-retrieval.md) and [troubleshooting.md](./troubleshooting.md).

## Where is the API key stored?

In configuration, under `NuciCraftApi:ApiKey`. The committed `appsettings.json` contains a placeholder, not a real key. Supply the real value through the environment or a command-line argument. See [configuration.md](./configuration.md).

## Why does `/api/nucicraft/server` return `200` with an empty body instead of `404`?

A `NOT_FOUND` from the upstream is treated as "no data" rather than a client error, and the endpoint serialises `null` to an empty body. See [error-handling.md](./error-handling.md).

## Why do the pages look unstyled or miss icons?

The theme, icons, and fonts load from third-party CDNs. An outage degrades presentation but not content. See [integrations.md](./integrations.md).

## Why is the content in Romanian?

The site targets a Romanian-speaking community and the player-facing text is authored in Romanian in place. There is no localisation mechanism. See [ambiguities-and-open-questions.md](./ambiguities-and-open-questions.md).

## Is there an interactive Blazor circuit?

No. Pages render statically, and the dynamic behaviour (the count, the animations, the redirects) is delivered by plain JavaScript and by client-side component lifecycle calls. See [architecture.md](./architecture.md).

## How do the `/links/*` pages work?

Each is a Razor page that renders `Redirecting...` and then navigates the browser to a fixed external URL on first render. Both an extensionless and a `.html` route are declared. See [behaviour/legacy-link-redirection.md](./behaviour/legacy-link-redirection.md).

## Why do the tests fail with a missing SDK file?

The required .NET 10 SDK is not installed or its installation is incomplete. Install the matching SDK. See [troubleshooting.md](./troubleshooting.md).

## How do I add a page or an endpoint?

Follow [change-guide.md](./change-guide.md). The architecture suite enforces the file, namespace, and style conventions, so reproduce the shape of an existing file.

## Related documents

- [INDEX.md](./INDEX.md)
- [troubleshooting.md](./troubleshooting.md)
- [quick-start.md](./quick-start.md)
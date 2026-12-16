# Integrations

## Server-side integration: NuciCraft API

| Aspect | Detail |
|--------|--------|
| Direction | Outbound HTTPS from `NuciCraftService`. |
| Base address | `NuciCraftApi:BaseUrl`. |
| Resource used | `Server`, requested with `GET`. |
| Authentication | Bearer token from `NuciCraftApi:ApiKey`, plus `X-Client-ID` (`NuciCraftInfo`), `X-Request-ID`, and `X-Timestamp`. |
| Client library | `NuciAPI.Client` 1.2.4 over a shared `HttpClient`. |
| Response handling | Unwrap `NuciApiContentResponse<GetServerResponse>`; map `NOT_FOUND` to `null`; map all other adverse outcomes to `HttpRequestException`, which the endpoint converts to `503`. |
| Failure isolation | The upstream is never contacted by the browser; only the server calls it. A failed call degrades the player count to `—` and returns `503` from the endpoint. |

### Upstream contract expectations

The response must be a JSON envelope whose `content` field deserialises to the `GetServerResponse` shape (see [components/integration-models.md](./components/integration-models.md)). If the upstream changes a `content` field name, that property silently keeps its default value rather than failing, so a contract change can manifest as a zeroed field rather than an error. Any `onlinePlayersCount` sent as a non-integer would surface as `0` for an `int` target if the deserialiser tolerates it, or as a deserialisation failure otherwise.

## Browser-side integrations

These requests are made by the visitor's browser directly to third-party hosts; the server does not proxy them.

| Host | Assets | Consequence |
|------|--------|-------------|
| `cdn.jsdelivr.net` | Bootstrap CSS and JS bundle | Layout and components. |
| `cdnjs.cloudflare.com` | jQuery, jQuery Easing, Animate.css, WOW.js | Scripts and animations. |
| `startbootstrap.github.io` | Freelancer theme CSS and JS | Theme styling and scroll behaviour. |
| `use.fontawesome.com` | Font Awesome 6.4 script | Icons. |
| `fonts.googleapis.com`, `fonts.gstatic.com` | Montserrat, Lato | Typography. |
| `i.imgur.com` | Favicon and modal illustrations | Icon and instructional screenshots. |
| `raw.githubusercontent.com` | Coat-of-arms SVG | Masthead artwork. |

Because the browser contacts these hosts, they observe the visitor's IP address and user agent. The application itself sets no cookie and runs no analytics. This is disclosed in the root [PRIVACY.md](../PRIVACY.md).

## Outbound browser navigation

The `/links/*` redirect pages navigate the browser to Discord and to four Minecraft server-list voting sites. These are navigations, not data exchanges with the application.

## Related projects

- **NuciCraft API** (`hmlendea/nucicraft-api`): the service that supplies the server information and player count.
- **Minecraft Server Raspberry Pi** (`hmlendea/minecraft-server-raspberrypi`): provisioning tooling for the host that runs the server.
- **NuciLandia** (`hmlendea/nucilandia`): the source of the coat-of-arms artwork.

## Related documents

- [components/application-services.md](./components/application-services.md)
- [security.md](./security.md)
- [dependencies.md](./dependencies.md)
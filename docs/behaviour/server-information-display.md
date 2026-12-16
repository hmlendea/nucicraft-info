# Servers Information Display

Behaviour of the informational landing page rendered at `/`.

## What the visitor sees

`Home.razor` renders one scrolling document composed of a navigation bar, a masthead, and an **Info** section.

### Navigation bar

A fixed top bar whose brand `NuciCraft` links to `#page-top`. It is styled by Bootstrap classes from the imported theme.

### Masthead

- The NuciCraft coat of arms, loaded from `raw.githubusercontent.com`, with a `bounceIn` animation.
- A typewriter element that cycles through the phrases declared in `data-type`: `Minecraft server`, `Definitely not a cult`, `Trolls`, `We love buckets`, `In Ciupitu we trust!`, `Poți fugi dar nu te poți ascunde`, `Am descoperit Găletida!`. The cycling is performed by `wwwroot/js/typewriter.js`, which reads `data-period` (`2000`) to time each phrase.

### Info section

Seven rows, each a Bootstrap `.row` with a label in an icon-prefixed left column and a value in a right column. The values are static except the player count.

| Row | Label | Value or behaviour |
|-----|-------|--------------------|
| 1 | Server | `mc.nucilandia.ro` |
| 2 | Jucători online | The `#server-players` element, starting at `—` and replaced by the live count (see [flows/player-count-retrieval.md](../flows/player-count-retrieval.md)). |
| 3 | Discord | A trigger that opens the `#modalDiscord` dialog. |
| 4 | Harta Lumii | A link to `https://mc.nucilandia.ro/nucicraft/webmap/` opening in a new tab. |
| 5 | Donații | A link to `https://hmlendea.go.ro/funding` opening in a new tab. |
| 6 | Minecraft Launcher | A trigger that opens the `#modalMinecraftLauncher` dialog. |
| 7 | Skins | A trigger that opens the `#modalSkins` dialog. |

Every row's columns carry `wow animate__animated animate__slideInLeft` and `...slideInRight` classes, so they slide in when scrolled into view. The reveal is driven by `wwwroot/js/hori.js`, which constructs a `WOW` instance.

## Dialogs

Three Bootstrap portfolio modals are declared as siblings of the Info section. Each is opened by a `data-toggle="modal" data-target="#…"` trigger in the Info section and dismissed by a `data-dismiss="modal"` button.

### `#modalDiscord`

Explains that in-game chat is bridged to Discord, then gives the account-linking steps: run `/discordsrv link` in Minecraft, note the numeric code, join the `#nucicraft` channel, open a private chat with the `NuciCraft` bot, and send only the code. Illustrative screenshots are embedded from `i.imgur.com`. A closing button links to `/links/discord-invitation`, which is the redirect page rather than the Discord URL directly, so the destination is centralised in one place (see [behaviour/legacy-link-redirection.md](./legacy-link-redirection.md)).

### `#modalMinecraftLauncher`

Distinguishes players who purchased the game (any launcher; Prism Launcher recommended) from those who have not (TLauncher instructions), and lists the recommended Fabric mod loader and the Bobby mod.

### `#modalSkins`

Gives the server-side skin-setting procedure: find a skin, copy the image link, run `/skins set [ImageLink]` in Minecraft, reconnect, and verify with `F5`. Notes that purchased-game players may also use the official method, and that TLauncher users must untick `Use skins TLauncher`.

## Page metadata

`Home.razor` supplies `PageTitle` `NuciCraft` and a `HeadContent` block with description `NuciCraft Info Website`, author `Horațiu Mlendea`, and keywords `NuciCraft,NuciLandia,Hori`.

## Degradation

- If `info.js` fails to fetch the count, the `—` placeholder remains.
- If a CDN is unreachable, the theme, icons, fonts, and animations degrade, but the content remains readable because it is server-rendered HTML.

## Verification

`HomeTests` asserts the navigation brand, the masthead, the Info heading, the presence of seven rows, the unresolved placeholder, the reachability and titling of all three dialogs, and the Discord dialog's link target.

## Related documents

- [flows/player-count-retrieval.md](../flows/player-count-retrieval.md)
- [components/presentation.md](../components/presentation.md)
- [components/client-assets.md](../components/client-assets.md)
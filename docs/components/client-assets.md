# Client Assets

The browser-facing files under `NuciCraftInfo/wwwroot/`, plus the assets loaded from CDNs by `App.razor`.

## Local files

### `css/hori.css`

Overrides theme dimensions: masthead top padding, page-section vertical padding, and the typewriter font size. It also contains a selector for `#contact`, which is not present in the current `Home.razor` markup and therefore has no visible effect.

### `js/info.js`

A strict-mode IIFE that looks for `#server-players`. If absent, it stops immediately. Otherwise it fetches `/api/nucicraft/server`, parses JSON only for an `ok` response, and writes `onlinePlayersCount` as `textContent` when that field is neither null nor undefined. A rejected status, missing field, network error, or JSON parse failure leaves `—` unchanged. The `catch` body is intentionally empty: the count is best-effort, and the UI has no separate error surface.

The value is assigned using `textContent`, not `innerHTML`, so a response string cannot inject markup into the DOM. The endpoint currently declares the field as an integer, but this is a useful safety property if the contract evolves.

### `js/typewriter.js`

Defines a global `TxtType` constructor and prototype `tick` method. On `window.onload`, it finds `.typewrite` elements, parses the `data-type` JSON, reads `data-period` (default 2000 ms), then cycles through each phrase by adding or deleting one character per timer tick. It injects a style rule that draws the cursor border. This script uses `innerHTML` to render the phrase, so the phrase list in `Home.razor` is trusted source text; do not make that list user-controlled without changing the rendering method.

### `js/hori.js`

A jQuery wrapper that creates `new WOW().init()`, enabling the `wow` CSS classes used throughout the home page to reveal elements as they enter the viewport. It assumes jQuery and WOW.js have loaded before it; `App.razor` places both CDN scripts before the local script.

### `robots.txt`

Contains `User-agent: *` and `Allow: /`, permitting all crawlers. It does not declare a sitemap URL.

## CDN assets

`App.razor` loads CSS and JavaScript for Bootstrap 4.6, Start Bootstrap Freelancer, Animate.css 4.1.1, Font Awesome 6.4, jQuery 3.6.3, jQuery Easing 1.12.1, WOW.js 1.1.2, and Google Fonts (Montserrat and Lato). It preconnects to cdnjs, jsDelivr, and Google Fonts. The coat-of-arms image and modal illustrations are also remote.

See [integrations.md](../integrations.md) for all external hosts and the browser-side privacy consequence.

## Related documents

- [behaviour/server-information-display.md](../behaviour/server-information-display.md)
- [integrations.md](../integrations.md)
- [security.md](../security.md)
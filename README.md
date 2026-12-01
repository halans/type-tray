# Type Tray

A dependency-free, single-page app for a glyph collector. 
It demonstrates search → drag into Favourites → tap to copy. It is not a complete Unicode catalogue.

## Run or deploy

There is no build step. Serve this directory on a static HTTPS host; `index.html` is the entry point. For local development, run `python3 -m http.server 8000` in this directory and visit `http://localhost:8000`. Use HTTPS, not a LAN HTTP URL, when testing automatic clipboard access from a physical phone. No backend, accounts, or API.

Favourites are an ordered array of literal strings stored under `type-tray.prototype.v1` on the current origin. If the browser blocks storage (as the embedded preview did), the board still works until reload and the footer reports the limitation. If automatic copy fails, the app surfaces a selectable text field.

## Extend

Add a `[text, name, group, aliases]` record to `catalog` inside `index.html`. `text` is the literal copied string; IDs use that exact string. The search index includes the string, name, group, aliases and generated code points. Compatibility normalization is used for searching, never for clipboard output. `°C` is the suggested Celsius spelling; its record also matches `℃` and `U+2103`. The Apple logo is U+F8FF and rendering is font/platform dependent.

## Browser verification on the published preview

- Opening the library reported `49 shown`.
- Queries `celsius` and `℃` each returned `°C`; `U+2192` returned `→`; `tick` returned `✓`; `star` returned `★`, `☆`, `✦`.
- Synthetic touch pointer events dropped `°C` after the seeded `→`, `★`, `⌘` items. `+` added ``, which was dragged to the first position, then removed through Edit. These events exercise the drag logic, not a physical iPhone gesture.
- A browser click on the saved `→` showed `Copied →`.
- The embedded preview reported `This preview cannot save Favourites across reloads.` Device testing and standalone persistence testing remain to be done.



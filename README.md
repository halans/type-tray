# Type Tray

A dependency-free, single-page interaction prototype for an iPhone-first glyph collector. It demonstrates search → drag into Favourites → tap to copy. It is not a native iOS app or a complete Unicode catalogue.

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

## Recreate the package

From the parent folder: `python3 -m zipfile -c type-tray-source.zip type-tray/index.html type-tray/README.md`. Verify with `python3 -m zipfile -t type-tray-source.zip`.

## Duo layout study

Run `python3 type-tray/build-duo.py` from the parent directory to regenerate `type-tray/duo.html` from `index.html`; do not edit the generated file. Serve `duo.html` the same way as the base page. Both use the same local storage key on the same origin. The browser pose controls simulate layout changes, not native APIs or exact device dimensions.

Browser verification: `centigrade` returned `°C`. Synthetic touch pointer events dropped `∞` from the open library into the tray. After switching to Closed and then Tabletop, `∞` remained in the tray and `infinity` remained in the search field. A browser click on saved `∞` showed it in the Tabletop Last Copy stamp. Physical gesture, system bars and safe areas still need iPhone Duo testing.

Recreate this package from the parent folder with `python3 -m zipfile -c type-tray-duo-source.zip type-tray/index.html type-tray/build-duo.py type-tray/duo.html type-tray/README.md`.

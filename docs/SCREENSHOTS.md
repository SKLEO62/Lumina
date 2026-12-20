# Lumina screenshots and visual assets

![Lumina visual identity — Neon Glass](assets/lumina-banner.svg)


## Visual identity

The current repository banner is original Neon Glass project artwork stored at `docs/assets/lumina-banner.svg`. It illustrates the browser concept and AI panel; it is **not** a screenshot of the running app.

## Existing image assets

The repository contains legacy assets under `public/assets/aistudio/`, including files named as app screenshots and concept images. Their presence does not establish that they match the current `main` build. Verify each capture on a current build and remove private information before moving any into the README gallery.

## Recommended current screenshots

Capture the app from a real Android device or emulator and save optimized images under `docs/screenshots/`:

1. `home.png` — start screen and search/address field.
2. `browser.png` — a loaded web page and browser controls.
3. `tabs.png` — regular/incognito tab switcher.
4. `ai-chat.png` — Gemini assistant, using a public non-sensitive page.
5. `reader.png` — reader mode.
6. `settings.png` — theme and wallpaper settings.

## Capture rules

- Use the current public build.
- Do not fabricate screenshots or present design mockups as real UI.
- Hide API keys, passwords, private browsing history, account names, personal notifications and private page contents.
- Keep the original capture available; crop or compress only copies.
- Add a date/build identifier to the capture notes.

## Add screenshots to the README

After the captures have been verified, link them with relative Markdown paths, for example:

```md
![Lumina start screen](docs/screenshots/home.png)
```

# Lumina Browser — feature status

This page is based on the source currently present on the public `main` branch. It distinguishes visible UI and code paths from behavior that has not been verified end to end.

## Browser and navigation

- Android WebView-based page rendering.
- Address/search field and navigation controls.
- Back, forward, reload and URL loading.
- Multiple regular and incognito tabs.
- Tab switcher, tab spaces, pinned-tab and recently-closed-tab state.
- Find-in-page.
- Desktop user-agent mode and text zoom controls.
- Download listener that receives download requests from WebView.

## Start screen and personalization

- Neon Glass dark visual direction.
- Five Material 3 palettes: Obsidian, Neon, Deep Space, Emerald and Light.
- Bundled cosmic/abstract wallpapers.
- Custom wallpaper path selection.
- Wallpaper blur and dimming controls.
- Welcome/onboarding screen.

## Lumina Intellect — Gemini cloud AI

The current AI service uses Firebase AI Logic and the Gemini model configured in `LuminaAiService.kt`.

Available AI action types in the source:
- Summarize page content.
- Find key facts.
- Explain content in simpler language.
- Translate the main content into Russian.
- Draft a message.
- Compare the page subject with alternatives.
- Fact-check/review claims.
- Chat about the active page.
- Extract actionable tasks into structured items.

Page text is limited to 15,000 characters before it is added to the Gemini prompt. Task extraction requests structured JSON and displays extracted items in the task UI.

This is cloud inference. Local/offline model execution is not present in the public source tree reviewed for this update.

## Reading and utilities

- Reader-mode view.
- Text-to-speech helper.
- QR code screen/tools.
- Domain-linked notes UI.
- Bookmarks and history panels.
- Downloads panel.
- Password-manager interface.

## Important implementation status

| Feature | What source review confirms | What is not confirmed |
|---|---|---|
| Ad blocker | An on/off preference is shown and stored | Request interception, filter lists and actual blocking |
| Password manager | Add/list/delete UI and password generator | Encrypted storage, durable persistence, safe autofill and production security |
| Bookmarks/history/notes/downloads | UI and ViewModel state exist | Reliable persistence across process death |
| Incognito | Incognito tab state, reduced WebView storage/cache settings, history exclusion | Complete cookie, service-worker and session isolation |
| Gemini AI | Firebase AI Logic integration and page-context prompts | Explicit per-action consent flow and complete privacy controls |
| Downloads | WebView download callback and UI panel | End-to-end download reliability across devices |

## Theme and visual system

- Dark space surfaces and glass-like panels.
- Cyan accent `#00D9FF`.
- Violet accent `#9B5CFF`.
- Rounded Material 3 controls.
- Responsive Compose layouts.

## Not currently listed as shipped

The following should not be presented as working features until code is merged and tested:
- Offline/local GGUF or LiteRT model inference.
- A production-grade encrypted password vault.
- A verified ad/tracker request-filtering engine.
- Fully isolated incognito cookie storage.
- A verified Play Store/release build.

Feature presence in source does not guarantee production readiness. See [Privacy & Security](PRIVACY_SECURITY.md) and the [roadmap](PRODUCT_ROADMAP_RU_EN.md).

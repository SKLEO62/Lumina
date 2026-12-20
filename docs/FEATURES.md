# Lumina Browser — feature status

![Lumina Browser — feature map](assets/lumina-feature-map.svg)


This page is based on the source currently present on the public `main` branch, with a separate note about the local-AI prototype found in the supplied ZIP archive. It distinguishes visible UI and code paths from behavior that has not been verified end to end.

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

The current public AI service uses Firebase AI Logic and Gemini.

Available action types in the source:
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

**This is cloud inference.** Local/offline model execution is not present in the reviewed public source tree.

## Local AI — prototype in supplied ZIP, not integrated in public main

The supplied ZIP contains source files for a local model subsystem:

- LiteRT-LM engine wrapper for `.litertlm` files.
- llama.cpp engine wrapper for `.gguf` files.
- Model catalogue with Qwen model entries.
- Model download/import repository and file-header detection.
- Local AI model-management UI.

The archive documents GPU/CPU selection, model integrity checks and local/cloud selection. Those are archive-level implementation claims, not a verified build or runtime result. The corresponding source files were not found in the public `main` branch during this review.

Status: **prototype available in archive; porting and verification required**. Details: [Local AI status](LOCAL_AI_STATUS.md).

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
| Local AI | Engine/catalogue/download code exists in supplied archive | Presence in public main, clean build, device inference, offline behavior and no-cloud fallback |

## Theme and visual system

- Dark space surfaces and glass-like panels.
- Cyan accent `#00D9FF`.
- Violet accent `#9B5CFF`.
- Rounded Material 3 controls.
- Responsive Compose layouts.

Feature presence in source does not guarantee production readiness. See [Privacy & Security](PRIVACY_SECURITY.md), [AI architecture](AI.md) and the [roadmap](PRODUCT_ROADMAP_RU_EN.md).

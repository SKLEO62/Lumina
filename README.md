<!-- LUMINA BROWSER · NEON GLASS -->
<p align="center">
  <img src="docs/assets/lumina-banner.svg" alt="Lumina Browser — a focused Android browser with contextual Gemini AI" width="100%" />
</p>

<h1 align="center">LUMINA BROWSER</h1>
<p align="center"><strong>Explore the web. Understand more. Stay in control.</strong></p>
<p align="center">Android · Kotlin · Jetpack Compose · Material 3 · Android WebView · Gemini AI</p>

<p align="center">
  <a href="docs/FEATURES.md">Features</a> ·
  <a href="docs/AI.md">AI &amp; Models</a> ·
  <a href="docs/PRIVACY_SECURITY.md">Privacy &amp; Security</a> ·
  <a href="docs/BUILDING.md">Build</a> ·
  <a href="docs/PRODUCT_ROADMAP_RU_EN.md">Roadmap</a> ·
  <a href="docs/OVERVIEW_RU.md">Русский</a>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white" />
  <img alt="Language" src="https://img.shields.io/badge/language-Kotlin-7F52FF?logo=kotlin&logoColor=white" />
  <img alt="UI" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4" />
  <img alt="AI" src="https://img.shields.io/badge/AI-Gemini%20Cloud-8B5CF6" />
  <img alt="Status" src="https://img.shields.io/badge/status-active%20development-00B8D9" />
</p>

---

## What is Lumina?

**Lumina** is an Android browser project built around a dark, glass-inspired interface and contextual AI tools. It combines everyday browsing with a Gemini-powered assistant that can work with text extracted from the currently open page.

The project is under active development. This repository describes the code currently present on the public `main` branch. A menu item, setting, mock entry, or roadmap item is not automatically proof of a complete production-ready feature.

## Highlights

| Area | What is present in the current source |
|---|---|
| **Browser** | Android WebView, address/search bar, back and forward navigation, reload, multiple tabs |
| **Tab workflow** | Regular and incognito tabs, tab switcher, tab spaces, pinned-tab and recently-closed-tab state |
| **Personalization** | Neon Glass styling, five theme palettes, bundled wallpapers, custom wallpaper selection, blur and dimming controls |
| **Lumina Intellect** | Gemini cloud chat with page context, streaming responses, summaries, key facts, explanations, translation, comparisons, fact-check prompts and custom questions |
| **Smart tasks** | Gemini-based extraction of actionable items from page text into a task list |
| **Reading** | Reader mode, text zoom, text-to-speech helper |
| **Utilities** | QR code tools, find-in-page, domain-linked notes |
| **Browser panels** | Bookmarks, history, downloads and password-manager interface |

For a capability-by-capability status and important caveats, read [Features](docs/FEATURES.md).

## Lumina Intellect: contextual AI

The public `main` branch currently integrates **Firebase AI Logic with Gemini**. Lumina extracts readable page text and can pass up to 15,000 characters of that text to Gemini for the selected action.

The current AI actions include:
- Summarize a page and extract key points.
- Explain content in simpler language.
- Find key facts.
- Translate the main content into Russian.
- Compare a product, service or idea with alternatives.
- Review claims for possible inaccuracies or manipulation.
- Draft a message based on page content.
- Answer a question using the page as context.
- Extract tasks and steps into a structured list.

**Important:** this is cloud AI, not offline inference. Page text is sent to the configured Gemini service when an AI action is run. Read [AI & Models](docs/AI.md) and [Privacy & Security](docs/PRIVACY_SECURITY.md) before using sensitive pages.

Local GGUF/LiteRT model execution is **not currently confirmed in the public `main` source tree**. It is not presented here as a shipped feature.

## Design direction

Lumina uses a restrained **Neon Glass** visual language:
- Deep space backgrounds: `#05060A` and blue-black surfaces.
- Electric cyan: `#00D9FF`.
- Violet: `#9B5CFF`.
- Translucent panels, soft orbital lighting and rounded controls.
- A mobile-first layout designed around Android touch interaction.

The repository banner is project artwork, not a screenshot of the running application.

## Technology

- **Language:** Kotlin
- **UI:** Jetpack Compose, Material 3
- **Browser engine:** Android WebView
- **AI integration:** Firebase AI Logic / Gemini
- **Asynchronous work:** Kotlin coroutines and Flow
- **Architecture:** ViewModel-driven UI state; project documentation describes an MVVM-oriented structure
- **Build:** Gradle Kotlin DSL

### Android configuration

Values read from `app/build.gradle.kts`:

| Setting | Current value |
|---|---|
| Application ID | `com.aistudio.luminabrowser.vxrqt` |
| Namespace | `com.example` |
| minSdk | 24 |
| compileSdk | 36 (minor API level 1) |
| targetSdk | 36 |
| versionCode | 1 |
| versionName | 1.0 |
| Java source/target compatibility | 11 |

These are configuration values. They do not prove that the latest source has been built, signed, installed or tested on a device.

## Get started

1. Clone or download this repository.
2. Open the project root in Android Studio.
3. Install the Android SDK components requested by Gradle sync.
4. Review the Firebase/Gemini configuration and local secrets setup.
5. Build and run a debug variant on an emulator or Android device.

See [the build guide](docs/BUILDING.md) for details.

## Current limitations to know about

This section is deliberately direct. A polished README is not a substitute for working software.

- **Ad blocking:** the current source contains a saved on/off preference for an ad-block setting, but the reviewed public source does not contain a verified request-filtering implementation. Do not assume ads or trackers are actually blocked.
- **Password manager:** the current screen and ViewModel expose password-entry UI, but the reviewed state is in memory and includes sample/demo entries. Encryption and durable secure storage are not verified. Do not store real credentials in this build.
- **Persistence:** theme, search engine and the ad-block preference use SharedPreferences. Several other collections are held in ViewModel state; durable persistence across process death is not established by the reviewed source.
- **WebView security:** the current manifest permits cleartext traffic and the WebView uses mixed-content compatibility mode. This needs a security pass before public production use.
- **Incognito:** the browser avoids adding incognito navigations to the normal history and applies reduced WebView storage/cache settings, but complete cookie/session isolation has not been independently verified.
- **Quality assurance:** documentation and source inspection are not equivalent to a successful Gradle build or real-device test.

See [Privacy & Security](docs/PRIVACY_SECURITY.md) for the details and release blockers.

## Screenshots

The repository contains legacy visual assets under `public/assets/aistudio/`. They should be checked against the current build before being presented as up-to-date product screenshots. The banner above is illustrative artwork. See [the screenshot guide](docs/SCREENSHOTS.md).

## Roadmap

The next priorities are:
1. Fix security and privacy fundamentals.
2. Replace demo password data with a properly designed encrypted vault, or remove the password feature until it is ready.
3. Implement and test real ad/tracker filtering, or remove the misleading control.
4. Add durable storage and regression tests.
5. Improve AI provider controls, disclosure and page-content consent.
6. Evaluate local model support as a separate, clearly labeled offline capability.

The [roadmap document](docs/PRODUCT_ROADMAP_RU_EN.md) separates current implementation from planned work.

## Contributing

Issues and focused pull requests are welcome. Include:
- Device model and Android version.
- Steps to reproduce.
- Expected and actual behavior.
- Relevant logs with tokens, passwords, private URLs and personal data removed.

Never commit API keys, Firebase service credentials, signing keys, real passwords or private user data.

## License

No root-level `LICENSE` file was confirmed during this repository review. Until a license is added, do not assume the project is open-source or that reuse and redistribution are permitted.

---

<p align="center"><sub>Made for curious minds, calmer browsing, and a little cosmic glow.</sub></p>

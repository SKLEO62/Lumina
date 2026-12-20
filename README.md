<!-- LUMINA BROWSER · NEON GLASS -->
<p align="center">
  <img src="docs/assets/lumina-banner.svg" alt="Lumina Browser — Android browser with contextual AI" width="100%" />
</p>

<h1 align="center">LUMINA BROWSER</h1>
<p align="center"><strong>Explore the web. Understand more. Stay in control.</strong></p>
<p align="center">Android · Kotlin · Jetpack Compose · Material 3 · WebView · Gemini AI</p>

<p align="center">
  <a href="docs/FEATURES.md">Features</a> ·
  <a href="docs/AI.md">AI architecture</a> ·
  <a href="docs/LOCAL_AI_STATUS.md">Local AI status</a> ·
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

**Lumina** is an Android browser project built with Kotlin, Jetpack Compose and Android WebView. Its visual direction is **Neon Glass**: deep space surfaces, translucent panels, electric cyan and violet accents.

The public `main` branch currently includes browser navigation and tab workflows, personalization, reading utilities and a Gemini-powered assistant for working with the active page. The project is under active development; source presence does not automatically mean a feature is production-ready.

## Current highlights

| Area | Current public source |
|---|---|
| Browser | Android WebView, address/search field, navigation controls and multiple tabs |
| Tab workflow | Regular/incognito tab state, tab spaces, pinned and recently closed tab state |
| Personalization | Five theme palettes, bundled/custom wallpapers, blur and dimming controls |
| Lumina Intellect | Firebase AI Logic / Gemini cloud chat with page context and streaming responses |
| Smart tasks | Gemini-based extraction of actionable items into a structured task list |
| Reading | Reader mode, text zoom and text-to-speech helper |
| Utilities | QR tools, find-in-page and domain-linked notes |
| Browser panels | Bookmarks, history, downloads and password-manager interface |

See [Features](docs/FEATURES.md) for implementation notes and limitations.

## AI: cloud today, local direction next

### Current public implementation: Gemini cloud

The public `main` branch integrates Firebase AI Logic with Gemini. Lumina can summarize a page, extract key facts and tasks, explain or translate content, compare information, review claims and answer questions using the active page as context.

For page-based requests, the current service can include up to 15,000 characters of extracted page text in the prompt. **That content is sent to the configured cloud AI service.** This is not offline inference. Review [AI architecture](docs/AI.md) and [Privacy & Security](docs/PRIVACY_SECURITY.md) before using sensitive pages.

### Local AI: prototype found in the project archive

A separate project ZIP supplied for review contains an on-device AI implementation prototype:
- LiteRT-LM model loading for `.litertlm` files.
- llama.cpp inference for `.gguf` files.
- Model catalogue and model-file import/download management.
- Qwen model entries, including small quantized variants.
- A local AI interface and engine-selection code.

Those files are **not present in the public `main` branch reviewed for this update**. Their integration, build compatibility and runtime behavior have not been verified against the current public project. They are therefore documented as a prototype and planned integration, not as a feature users can currently download from this repository. See [Local AI status](docs/LOCAL_AI_STATUS.md).

## Design direction — Neon Glass

- Deep space backgrounds: `#05060A`.
- Electric cyan: `#00D9FF`.
- Violet: `#9B5CFF`.
- Translucent panels, soft orbital lighting and rounded controls.
- Mobile-first Android touch interaction.

The repository banner is illustrative project artwork, not a screenshot of the running application.

## Technology

- Kotlin
- Jetpack Compose and Material 3
- Android WebView
- Firebase AI Logic / Gemini cloud integration
- Kotlin coroutines and Flow
- Gradle Kotlin DSL

### Android configuration

Values read from `app/build.gradle.kts`:

| Setting | Value |
|---|---|
| Application ID | `com.aistudio.luminabrowser.vxrqt` |
| Namespace | `com.example` |
| minSdk | 24 |
| compileSdk | 36 (minor API level 1) |
| targetSdk | 36 |
| versionCode | 1 |
| versionName | 1.0 |
| Java compatibility | 11 |

These are configuration values, not proof of a successful build, signed release or device test.

## Getting started

1. Clone or download this repository.
2. Open the project root in Android Studio.
3. Install the Android SDK components requested by Gradle sync.
4. Configure Firebase/Gemini as described in the build documentation.
5. Build and run a debug variant on an emulator or Android device.

See [Build guide](docs/BUILDING.md).

## Current limitations

- **Cloud AI privacy:** page text is sent to Gemini when a page-context action runs. A complete explicit consent gate is not established by the reviewed source.
- **Password manager:** the current interface includes demo/sample entries and in-memory state. It is not a verified encrypted vault. Do not store real credentials in this build.
- **Ad blocking:** an on/off preference exists, but real request filtering is not verified in the reviewed public source.
- **Persistence:** durable storage for several browser collections is not established.
- **WebView transport security:** the manifest currently permits cleartext traffic and WebView uses mixed-content compatibility mode. This needs a security pass.
- **Incognito:** reduced storage/cache behavior and history exclusion exist, but complete cookie/session isolation is not verified.
- **Quality assurance:** documentation and source inspection are not a substitute for a clean build and device-level regression tests.

See [Privacy & Security](docs/PRIVACY_SECURITY.md) for findings and release blockers.

## Roadmap

1. Fix privacy and WebView security fundamentals.
2. Make password handling safe or disable it until ready.
3. Implement and test real ad/tracker filtering, or remove the misleading control.
4. Add durable storage and regression tests.
5. Improve transparency and consent for cloud AI.
6. Port and verify the local AI prototype as a separate offline provider.

The [roadmap](docs/PRODUCT_ROADMAP_RU_EN.md) separates current implementation from planned work.

## Contributing

Issues and focused pull requests are welcome. Include device/Android version, reproduction steps, expected and actual behavior, and relevant logs with secrets and personal data removed.

Never commit API keys, Firebase service credentials, signing keys, real passwords or private user data.

## License

A root-level `LICENSE` file was not confirmed during this review. Until a license is added, do not assume that reuse or redistribution is permitted.

---

<p align="center"><sub>Made for curious minds, calmer browsing, and a little cosmic glow.</sub></p>

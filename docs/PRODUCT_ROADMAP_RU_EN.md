# Lumina — Product Roadmap

![Lumina — product and AI roadmap](assets/lumina-feature-map.svg)


This is a planning document based on the public `main` source tree and a separate ZIP snapshot supplied for review. It separates current public implementation, prototype code in the archive and proposed work. A roadmap item is not a shipped feature.

## Current public baseline

The current public branch contains:
- Kotlin + Jetpack Compose + Material 3 UI.
- Android WebView browser surface and navigation controls.
- Tabs, incognito tab state, tab spaces and recently closed tab state.
- Bookmarks, history, downloads, reader mode, text-to-speech, QR tools and notes UI.
- Theme and wallpaper customization.
- Firebase AI Logic / Gemini contextual assistant and structured task extraction.

Important caveats:
- Local GGUF/LiteRT inference files are present in the supplied ZIP snapshot, but not in the reviewed public branch.
- The ad-block preference exists, but real request filtering is not verified.
- Password-manager UI exists, but the current ViewModel includes demo entries and in-memory state. It is not ready for real credentials.
- Global cleartext traffic and mixed-content compatibility are currently enabled.
- Durable persistence for several browser collections is not established.

## P0 — Security and trust

1. Remove seeded demo passwords and any credential-like sample values.
2. Either implement a reviewed Android Keystore-backed password vault or disable password saving until ready.
3. Set cleartext traffic off by default and review WebView mixed-content behavior.
4. Add explicit consent before sending page content to Gemini.
5. Provide a visible Cloud AI indicator and a no-page-context mode.
6. Test incognito cookie/session isolation and data deletion.
7. Review backup rules and sensitive-data retention.

**Acceptance:** no seeded credentials; no global cleartext; no silent page-context transfer; incognito tests pass; sensitive state is protected or not stored.

## P1 — Reliable browser foundation

1. Add durable storage for bookmarks, history, notes and browser preferences.
2. Define what happens to open tabs after process death and app restart.
3. Add download progress, failure, retry and deletion tests.
4. Implement request interception and a maintained filter source if ad blocking remains a product promise.
5. Add regression tests for navigation, tabs, search, clear-data and WebView lifecycle.
6. Verify accessibility, touch targets, system insets and smaller-screen layouts.

## P2 — AI experience

1. Add explicit provider status: cloud vs local.
2. Add page-context consent, per-request visibility and a no-context chat mode.
3. Add robust cancellation, retry, timeout and error states.
4. Test JSON task extraction and malformed model responses.
5. Add source-aware summaries and clear limits around fact-checking.
6. Add provider abstraction only when more than one real provider is implemented.

## P3 — Port the local AI prototype

The supplied ZIP contains a local AI subsystem that is not in public `main`. It includes LiteRT-LM and llama.cpp engine wrappers, model catalogue/download/import code, format detection and a local-model UI.

Porting sequence:
1. Compare package names, ViewModel contracts and UI state with current public main.
2. Bring in the model repository and format detection, then resolve dependencies.
3. Integrate LiteRT-LM and verify GPU initialization plus CPU fallback.
4. Integrate llama.cpp only after verifying the native library, ABI packaging and licensing.
5. Verify model URLs, sizes, SHA-256 values and upstream licenses. The archive has pinned hashes for some entries but not all.
6. Add model storage, free-space checks, cancellation, import validation and safe deletion.
7. Add explicit Local/Cloud provider selection without removing Gemini.
8. Ensure incognito is local-only and never falls back to cloud.
9. Test offline inference, low-memory behavior, cancellation, unload and restart on real devices.

**Acceptance:** clean build; model integrity tests; successful inference on supported devices; airplane-mode operation; no cloud requests from local/incognito mode; accurate model-license notices.

Until these checks pass, local AI remains a prototype from the archive, not a shipped public feature.

## P4 — Product presentation

1. Add verified current screenshots.
2. Keep the README feature matrix synchronized with the source.
3. Publish reproducible debug/release build instructions.
4. Add a release checklist and versioned changelog.
5. Stabilize the application ID and namespace only with a deliberate migration plan.

## Release acceptance checklist

- [ ] Debug build succeeds from a clean checkout.
- [ ] Unit tests pass.
- [ ] App installs and launches on supported Android versions.
- [ ] Navigation and tab workflows pass regression tests.
- [ ] Bookmarks/history/notes persistence behaves as documented.
- [ ] Incognito data is isolated and cleared as promised.
- [ ] Password feature is secure or disabled.
- [ ] Ad-block claims match verified behavior.
- [ ] Gemini transfer is disclosed and consent-controlled.
- [ ] No secrets or demo credentials remain.
- [ ] Local AI is either clearly labeled prototype or passes the P3 acceptance criteria.
- [ ] Current screenshots match the tested build.
- [ ] Release artifact is signed and installation-tested.

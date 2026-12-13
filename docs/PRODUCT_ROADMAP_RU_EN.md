# Lumina — Product Roadmap

This is a planning document based on the public `main` source tree. It separates existing code from proposed work. A roadmap item is not a shipped feature.

## Current baseline

The current public branch contains:
- Kotlin + Jetpack Compose + Material 3 UI.
- Android WebView browser surface and navigation controls.
- Tabs, incognito tab state, tab spaces and recently closed tab state.
- Bookmarks, history, downloads, reader mode, text-to-speech, QR tools and notes UI.
- Theme and wallpaper customization.
- Firebase AI Logic / Gemini contextual assistant and structured task extraction.

Important caveats:
- Local GGUF/LiteRT inference is not present in the reviewed public branch.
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

## P3 — Local AI (planned, not shipped in public main)

Evaluate local model support as a separate offline capability:
- Android-compatible runtime and ABI coverage.
- GGUF/LiteRT model support with verified exact model licenses.
- Model catalogue with size, language, context length, quantization and device requirements.
- Pinned SHA-256 checksums for every downloadable model.
- Memory/storage checks and graceful low-memory behavior.
- Strict no-cloud fallback in incognito and offline mode.
- Device benchmarks on representative Android hardware.

Do not advertise local inference until the runtime and model management code are merged and tested.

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
- [ ] Current screenshots match the tested build.
- [ ] Release artifact is signed and installation-tested.

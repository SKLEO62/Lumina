# Privacy and security review

This document records issues visible in the public source reviewed for this documentation update. It is not a penetration test or a certification.

## Current findings

### 1. Gemini receives page context

The AI service builds prompts from the active page title, URL and extracted text. Page text is limited to 15,000 characters and is sent to Firebase AI Logic / Gemini when a page action is run.

**Required before release**
- Explain the transfer before the first page-context request.
- Ask for consent before sending page content.
- Provide a no-page-context mode.
- Show the active provider and whether the request is cloud-based.
- Avoid logging page content, prompts, tokens or sensitive data.

### 2. Password manager is not ready for real credentials

The current password manager has UI and ViewModel actions, but the reviewed implementation stores entries in in-memory UI state. The initial ViewModel state also contains sample/demo password entries.

**Do not store real passwords in the current build.**

Before release, remove all seeded demo credentials and implement a security-reviewed storage design, for example Android Keystore-backed encryption with authenticated encryption, explicit unlock/lock behavior, backup exclusions and tests. Do not describe the current screen as an encrypted vault.

### 3. Ad-block setting is not proof of ad blocking

The current source persists an `isAdBlockEnabled` preference. The reviewed public source tree does not contain a verified request-interception/filtering implementation.

Either implement and test actual request filtering or clearly label the setting as unavailable/in development.

### 4. Cleartext traffic and mixed content

The current Android manifest sets `android:usesCleartextTraffic="true"`. The WebView config uses `MIXED_CONTENT_COMPATIBILITY_MODE`.

These settings weaken the default transport-security posture. Review all network use and migrate to HTTPS-only behavior where possible. If a narrowly scoped exception is genuinely required, document and constrain it rather than enabling cleartext globally.

### 5. Incognito isolation needs stronger verification

The current implementation:
- Avoids adding incognito navigations to the regular history list.
- Disables WebView DOM storage and database storage for incognito tabs.
- Uses `LOAD_NO_CACHE` for incognito tabs.
- Clears cache and history when an incognito WebView is disposed.

This is useful privacy behavior, but it does not by itself prove full isolation of cookies, service workers, downloads, process memory or all WebView state. Add tests and use a dedicated isolation strategy before promising complete private-session isolation.

### 6. Persistence is inconsistent

Theme, search engine and the ad-block preference use SharedPreferences. Several browser collections, including passwords, are held in ViewModel state in the reviewed implementation. Their survival after process death is not established.

Document exactly what is stored, where it is stored, how long it remains, and how the user can delete it.

## Release blockers

- [ ] Remove all seeded demo credentials and sample secrets from source.
- [ ] Implement a secure vault or remove password storage until it is ready.
- [ ] Disable global cleartext traffic and review mixed-content handling.
- [ ] Add explicit Gemini page-context consent.
- [ ] Implement and test actual ad blocking or remove the claim.
- [ ] Verify cookie and incognito isolation.
- [ ] Add durable storage tests and clear-data regression tests.
- [ ] Review backup rules for private browsing and credentials.
- [ ] Run static analysis, dependency checks and device-level regression tests.

## Reporting a vulnerability

Please do not publish working exploits, tokens, passwords or private user data in an issue. Use a private reporting channel if one is configured for this repository. Until then, report only a high-level description and request a private contact route.

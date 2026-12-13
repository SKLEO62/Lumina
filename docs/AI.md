# Lumina Intellect — AI architecture and model status

## Current public implementation

The public `main` branch integrates **Firebase AI Logic with Gemini** through:

- `app/src/main/java/com/example/data/ai/LuminaAiService.kt`
- `app/src/main/java/com/example/ui/components/AiChatScreen.kt`
- `app/src/main/java/com/example/data/model/BrowserModels.kt`
- `app/src/main/java/com/example/ui/viewmodel/BrowserViewModel.kt`

The service streams generated responses and requests structured JSON for task extraction. The model identifier is configured in the source as `gemini-3.8-flash`; availability and naming should be checked against the Firebase AI configuration used for the build.

## Context passed to AI

For page actions, Lumina reads the active tab's title, URL and extracted page text. The service truncates page text to a maximum of 15,000 characters before building the prompt.

The current actions include:
- Summarization.
- Key-fact extraction.
- Simplified explanation.
- Translation into Russian.
- Drafting a message.
- Comparison.
- Fact-checking prompts.
- Contextual Q&A.
- Structured task extraction.

Task extraction asks Gemini for JSON containing task text and category fields. Streaming generation and task extraction use a 60-second timeout in the current service.

## Network and privacy

This is **cloud inference**, not local inference. Page text and the selected prompt are sent to the Firebase AI Logic / Gemini service when the corresponding AI action runs. Do not send confidential, personal, financial, medical or authentication-related page content unless the user understands and accepts the data transfer.

The reviewed UI/source does not establish a complete, explicit consent gate before every page-context transmission. Adding a clear disclosure, per-action confirmation and a setting to disable page context is a priority.

## Local models

Local GGUF/LiteRT inference is **not currently part of the public `main` source tree reviewed for this documentation update**. The project should not claim offline AI, local model downloads, on-device privacy guarantees or Apache-2.0 model availability until:
1. The engine and runtime are committed to this repository.
2. Supported formats and Android ABIs are documented.
3. Model names, exact source repositories and licenses are verified.
4. Model downloads have pinned checksums and integrity checks.
5. Memory, storage and performance are tested on representative devices.
6. Incognito mode is guaranteed never to fall back to cloud inference.

## Planned provider architecture

A future provider layer may support:
- Gemini cloud.
- Other compatible cloud providers.
- Local models with a separately installed runtime and downloaded model files.

Provider selection must be explicit. The UI should always show whether a response is generated locally or sent to a cloud provider, and what page data will be transmitted.

## Testing checklist

- [ ] Verify configured Gemini model availability.
- [ ] Verify streaming, cancellation, timeout and error handling.
- [ ] Verify task JSON parsing for empty and malformed responses.
- [ ] Add tests for page text limits and prompt construction.
- [ ] Add explicit page-context consent and a no-context mode.
- [ ] Ensure secrets are not stored in source control or logs.
- [ ] Add a provider indicator to every AI conversation.
- [ ] If local inference is introduced, test airplane-mode operation and ensure no network fallback.

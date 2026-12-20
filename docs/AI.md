# Lumina Intellect — AI architecture and model status

![Lumina Intellect — contextual AI architecture](assets/lumina-ai.svg)


## Current public implementation

The public `main` branch integrates **Firebase AI Logic with Gemini** through:

- `app/src/main/java/com/example/data/ai/LuminaAiService.kt`
- `app/src/main/java/com/example/ui/components/AiChatScreen.kt`
- `app/src/main/java/com/example/data/model/BrowserModels.kt`
- `app/src/main/java/com/example/ui/viewmodel/BrowserViewModel.kt`

The service streams generated responses and requests structured JSON for task extraction. The model identifier is configured in source as `gemini-3.8-flash`; availability and naming must be checked against the Firebase AI configuration used for a build.

## Context passed to AI

For page actions, Lumina reads the active tab's title, URL and extracted page text. The service truncates page text to a maximum of 15,000 characters before building the prompt.

Current actions include summarization, key-fact extraction, simplified explanation, Russian translation, message drafting, comparison, fact-checking prompts, contextual Q&A and structured task extraction.

Task extraction asks Gemini for JSON containing task text and category fields. Streaming generation and task extraction use a 60-second timeout in the current service.

## Network and privacy

This is **cloud inference**, not local inference. Page text and the selected prompt are sent to Firebase AI Logic / Gemini when the corresponding AI action runs. Do not send confidential, personal, financial, medical or authentication-related page content unless the user understands and accepts the data transfer.

The reviewed UI/source does not establish a complete explicit consent gate before every page-context transmission. Adding clear disclosure, per-action confirmation and a setting to disable page context is a priority.

## Local AI prototype from the supplied project archive

A separate ZIP snapshot reviewed alongside the public repository contains a local-inference implementation that is **not currently present in public `main`**. The archive includes these source areas:

- `data/local/LocalAiEngine.kt`: LiteRT-LM engine wrapper, with GPU-first initialization and CPU fallback logic.
- `data/local/GgufEngine.kt`: llama.cpp wrapper for GGUF models through a native `ai-chat` library.
- `data/local/LocalModelRepository.kt`: model download, import, storage, cancellation and integrity-checking code.
- `data/local/LocalModelCatalog.kt`: model catalogue entries, including Qwen variants.
- `data/local/ModelFileFormat.kt`: file-header detection for LiteRT-LM and GGUF.
- `ui/components/LocalAiSheet.kt`: local-model management interface.

This establishes that the archive contains implementation code, not that the implementation is integrated into the current public branch or successfully builds. The archive's README and feature guide describe intended behavior, but they are not independent test evidence.

### Prototype design described by the archive

- LiteRT-LM runtime for `.litertlm` models.
- llama.cpp runtime for `.gguf` models.
- Model import and download into app-private storage.
- File-format detection by model header rather than extension alone.
- A model catalogue containing small Qwen models.
- SHA-256 values are present for some catalogue entries; some GGUF entries have no pinned checksum in the archive.
- Local/cloud selection and incognito-local behavior are described in the archive documentation.

### What must happen before this can be called a shipped feature

1. Port the relevant files and dependencies into the current public branch without replacing the existing Gemini path.
2. Resolve package, API and Gradle dependency differences.
3. Verify that native libraries are packaged for the intended Android ABIs.
4. Verify model download URLs, exact file sizes, checksums and upstream licenses.
5. Build from a clean checkout and run on representative devices.
6. Verify memory use, cancellation, model unload and recovery after process death.
7. Prove airplane-mode inference and ensure there is no silent cloud fallback.
8. Ensure incognito requests cannot reach a cloud provider.
9. Add tests for malformed files, interrupted downloads and low-storage/low-memory conditions.

See [Local AI status](LOCAL_AI_STATUS.md) for the archive/public-branch comparison.

## Future provider architecture

The intended direction is a user-visible provider choice:

- **Gemini cloud:** current public implementation.
- **Local model:** planned integration based on the prototype in the supplied archive.
- **Other compatible cloud providers:** possible future work, not currently claimed as implemented in public `main`.

Provider selection must be explicit. The UI should always show whether a response is generated locally or sent to a cloud provider, and what page data will be transmitted.

## Testing checklist

- [ ] Verify configured Gemini model availability.
- [ ] Verify streaming, cancellation, timeout and error handling.
- [ ] Verify task JSON parsing for empty and malformed responses.
- [ ] Add tests for page text limits and prompt construction.
- [ ] Add explicit page-context consent and a no-context mode.
- [ ] Ensure secrets are not stored in source control or logs.
- [ ] Add a provider indicator to every AI conversation.
- [ ] Port and integrate the local AI prototype.
- [ ] Verify local inference with network disabled and no cloud fallback.

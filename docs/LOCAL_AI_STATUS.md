# Local AI — status of the archive prototype

![Lumina Local AI — prototype runtimes](assets/lumina-local-ai.svg)


## Summary

The supplied `Lumina-github.zip` contains source code for a local model subsystem. The reviewed public GitHub `main` branch did not contain these same local-AI source paths at the time of this documentation update.

**Status: prototype present in supplied archive; not integrated or build-verified in public main.**

This document records what was found without claiming that the feature is available in the public APK or that the prototype works on every Android device.

## Files found in the archive

- `data/local/LocalAiEngine.kt` — LiteRT-LM engine wrapper, including GPU-first initialization and a CPU fallback path.
- `data/local/GgufEngine.kt` — llama.cpp wrapper for GGUF files using a native `ai-chat` library.
- `data/local/LocalModelRepository.kt` — app-private model storage, download/import flow, cancellation and checksum/header checks.
- `data/local/LocalModelCatalog.kt` — model catalogue entries.
- `data/local/ModelFileFormat.kt` — file-header detection for `LITERTLM` and `GGUF`.
- `ui/components/LocalAiSheet.kt` — model-management UI.

The archive also contains a native inference implementation under `com/arm/aichat/internal`.

## Model catalogue declared in the archive

The archive's catalogue includes these entries:

| Model entry | Format | Approximate size declared in archive | License declared in archive |
|---|---|---:|---|
| Qwen3 0.6B INT4 | LiteRT-LM | 343 MB | Apache-2.0 |
| Qwen3 0.6B INT8 | LiteRT-LM | 614 MB | Apache-2.0 |
| Qwen3.5 0.8B INT8 | LiteRT-LM | 965 MB | Apache-2.0 |
| Qwen3 0.6B Q4 | GGUF | 397 MB | Apache-2.0 |
| Qwen3 1.7B Q4 | GGUF | 1.11 GB | Apache-2.0 |

These are values and license labels declared in the archive's `LocalModelCatalog.kt`, not independently revalidated Hugging Face metadata. Verify the exact model card, file revision, license and download availability before shipping or redistributing any model.

The archive contains SHA-256 values for the three LiteRT-LM entries. Its two GGUF catalogue entries have empty checksum fields, so they do not have pinned SHA-256 values in that snapshot.

## Intended design described by the prototype

- Model files are stored in app-private `filesDir/models`.
- The file header, rather than the filename extension alone, selects the runtime.
- LiteRT-LM attempts GPU initialization and can fall back to CPU.
- GGUF is handled by llama.cpp through a native library.
- Users can download catalogue models or import model files.
- Downloads can be cancelled; the repository contains integrity and free-space checks.
- The archive documentation describes local/cloud source selection and local-only incognito behavior.

These behaviors require integration and device testing before they can be advertised as available.

## Integration checklist

- [ ] Port prototype source into the current public branch.
- [ ] Reconcile package names, ViewModel interfaces and UI state.
- [ ] Reconcile Gradle dependencies and LiteRT-LM versions.
- [ ] Verify the native `ai-chat` library exists, is correctly packaged and matches supported ABIs.
- [ ] Build from a clean checkout.
- [ ] Verify each model URL, exact file size, checksum and upstream license.
- [ ] Add checksums for GGUF downloads or document a stronger verified integrity strategy.
- [ ] Test import of malformed, truncated and incorrectly renamed files.
- [ ] Test cancellation, low storage, low memory, unload and reload.
- [ ] Test inference with network disabled.
- [ ] Prove that local mode and incognito never silently send prompts or page text to Gemini.
- [ ] Measure memory use and response speed on representative Android phones.

## Related documents

- [AI architecture](AI.md)
- [Feature status](FEATURES.md)
- [Product roadmap](PRODUCT_ROADMAP_RU_EN.md)
- [Privacy and security](PRIVACY_SECURITY.md)

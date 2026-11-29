# Sheng models

Speech and language models for [Sheng](https://sheng.live), kept in one place so the app never depends on an upstream that might disappear. Each archive keeps its original licence; the app pins every file by SHA-256.

| Release | What | Licence |
| --- | --- | --- |
| typhoon-2026-11-29 | Thai: [typhoon-ai/typhoon-asr-streaming-nemotron-0.6b](https://huggingface.co/typhoon-ai/typhoon-asr-streaming-nemotron-0.6b), converted for sherpa-onnx | OpenMDW-1.1 |
| mirror-2026-11-29 | Exact copies: NVIDIA Nemotron 3.5 streaming, Chinese streaming Zipformer, CT-Transformer punctuation (all from [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases)), Qwen3 1.7B GGUF (Q4_K_M from [unsloth](https://huggingface.co/unsloth/Qwen3-1.7B-GGUF)) | Each model's own |
| sea-asr-2026-11-30 | Indonesian and Malay: [PixelML/sea-asr-id](https://huggingface.co/PixelML/sea-asr-id), [PixelML/sea-asr-ms](https://huggingface.co/PixelML/sea-asr-ms) on [google/embeddinggemma-2](https://huggingface.co/google/embeddinggemma-2), converted to ONNX (4 s, int8) | Apache-2.0 |
| runtime-2026-11-30 | ONNX Runtime 1.32.0 (Microsoft NuGet build) and sherpa-onnx 2.0.1 shared libraries, bundled with the app | MIT / Apache-2.0 |
| voxlingua-2026-11-30 | Language identification: [speechbrain/lang-id-voxlingua107-ecapa](https://huggingface.co/speechbrain/lang-id-voxlingua107-ecapa), converted to ONNX | Apache-2.0 |

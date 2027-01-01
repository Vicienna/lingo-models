# lingo-models

Model files for the xLingo offline language tutor, served from the asset URLs of
the GitHub Release `models-v1` of this repository. The application repository is
private; this one is public so that the app can download without signing in.

Every file is an unmodified copy of the publisher's file. Each model stays under
its publisher's licence; the licence texts are attached to the release
(`LICENSE-*.txt`).

| Asset | Publisher | Licence |
|---|---|---|
| Qwen3.5-0.8B-Q4_0.gguf | ggml-org/Qwen3.5-0.8B-GGUF (Qwen) | Apache-2.0 |
| gemma-3-1b-it-Q4_K_M.gguf | ggml-org/gemma-3-1b-it-GGUF (Google) | Gemma Terms of Use |
| LFM2-1.2B-Q4_0.gguf | LiquidAI/LFM2-1.2B-GGUF | LFM Open License v1.0 |
| gemma-3-270m-it-Q4_K_M.gguf | unsloth/gemma-3-270m-it-GGUF (Google) | Gemma Terms of Use |
| ggml-tiny-q5_1.bin | ggerganov/whisper.cpp (OpenAI Whisper) | MIT |
| ggml-small-q5_1.bin | ggerganov/whisper.cpp (OpenAI Whisper) | MIT |

The SHA-256 of every asset is listed in the application's `models/manifest.json`;
the app checks it after a download.

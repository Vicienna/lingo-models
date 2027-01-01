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
| supertonic-3-models.tar | Supertone/supertonic-3 (Supertone) | OpenRAIL-M |

The SHA-256 of every asset is listed in the application's `models/manifest.json`;
the app checks it after a download.

## What each file is for

- The four `.gguf` files are the conversation models (llama.cpp format). The
  app picks one by device memory and by the language being studied; the user
  can override the choice.
- `ggml-small-q5_1.bin` is the default speech-to-text model (whisper.cpp
  format, multilingual "small", 5-bit weights). `ggml-tiny-q5_1.bin` is the
  selectable low-memory option. Both recognise all six languages of the app:
  Arabic, English, Indonesian, Japanese, Korean and Mandarin.
- `supertonic-3-models.tar` is the speech synthesis model (ONNX, run with
  ONNX Runtime). The archive is an uncompressed tar with the four model files
  (`duration_predictor.onnx`, `text_encoder.onnx`, `vector_estimator.onnx`,
  `vocoder.onnx`), the text index `unicode_indexer.json`, ten voice styles
  under `voice_styles/` (`F1`-`F5` female, `M1`-`M5` male; the archive also
  repeats them as hard-link entries, which standard tar tools and the app
  both handle), the licence and `tts.json` (which the app uses as the marker
  of a complete unpack). The model has voices for Arabic, English,
  Indonesian, Japanese and Korean. It has no Mandarin voice: the app keeps
  Mandarin replies as text.

## Size

| Asset | Bytes |
|---|---|
| Qwen3.5-0.8B-Q4_0.gguf | 563,036,064 |
| gemma-3-1b-it-Q4_K_M.gguf | 806,058,240 |
| LFM2-1.2B-Q4_0.gguf | 695,749,568 |
| gemma-3-270m-it-Q4_K_M.gguf | 253,115,424 |
| ggml-small-q5_1.bin | 190,085,487 |
| ggml-tiny-q5_1.bin | 32,152,673 |
| supertonic-3-models.tar | 401,315,840 |

The exact sizes and hashes are in the application's manifest; the numbers
above are for orientation.

# tela-sm75-build

GitHub Actions workflow that builds [sfumato-ai/tela](https://github.com/sfumato-ai/tela) v0.5.24
for **Turing GPUs (sm_75)** on Windows x64 — e.g. Quadro RTX 5000 — using CUDA 12.8 + MSVC 2022.

Official releases ship sm_86/89/120 fatbins only; this workflow compiles `-DCMAKE_CUDA_ARCHITECTURES=75`
from source so older Turing cards are supported.

## Usage

1. Actions tab → latest run → download the `tela-windows-sm75-cu128` artifact.
2. Unzip, put `ffmpeg.exe` / `ffprobe.exe` on PATH, run `bin\tela.exe doctor`.

# Hardware and Setup

## What you need

| Phase | Needs | Verdict |
| :-- | :-- | :-- |
| 1. Foundations | Any modern laptop, 8 GB RAM | Local |
| 2. Classical ML | 8 GB RAM (16 GB comfortable) | Local |
| 3. Deep learning | Small models on CPU are fine; real training wants a GPU | Local for tiny models, free cloud GPU for the rest |
| 4. Transformers | Inference on CPU is fine; training needs a GPU | Mostly cloud GPU |
| 5. LLM fine-tuning | A GPU with ~12–16 GB VRAM for QLoRA on 7B models | Cloud GPU (Colab, Kaggle) |
| 6. MLOps | Docker, a few GB of disk | Local |

Rule of thumb: **do everything you can locally, and use a free cloud GPU only when training.** See [free-compute.md](free-compute.md).

## Minimum local specs

- 64-bit CPU with 4+ cores
- 8 GB RAM minimum, 16 GB recommended
- 30+ GB free disk (datasets and models add up)
- Linux, macOS or Windows (WSL2 recommended on Windows)
- A GPU is **not** required to start. NVIDIA GPUs have the best support (CUDA); Apple Silicon works via the MPS backend.

## Check your machine (Linux)

```bash
lscpu | grep -E "Model name|^CPU\(s\)"   # CPU
free -h                                   # RAM
df -h ~                                   # disk
lspci | grep -iE "vga|3d"                 # GPU
nvidia-smi                                # NVIDIA GPU, if present
```

## Python setup

Use a virtual environment per project. Prefer a Python version that PyTorch and friends already support (3.11 or 3.12 is a safe choice; the very newest release may lack wheels for some libraries).

```bash
# with uv (fast; https://docs.astral.sh/uv/)
uv venv --python 3.12
source .venv/bin/activate
uv pip install numpy pandas matplotlib seaborn scikit-learn jupyterlab

# CPU-only PyTorch (small download)
uv pip install torch --index-url https://download.pytorch.org/whl/cpu
```

Or with plain `venv`: `python3 -m venv .venv && source .venv/bin/activate && pip install ...`

Verify:

```python
import torch
print(torch.__version__, torch.cuda.is_available())
```

## Run small LLMs locally

[Ollama](https://ollama.com) runs small open models (1B–8B parameters, quantized) on CPU. It is slow but fine for experimenting and building apps around a local model.

## Tips for modest hardware

- Close heavy apps (browsers, IDE extensions) before training.
- Use small datasets and small models while learning.
- Plug in the charger. Training drains batteries quickly.
- Save work often; push notebooks to GitHub.

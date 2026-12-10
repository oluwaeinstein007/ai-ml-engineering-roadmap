# Free Compute

You don't need a GPU workstation to start.

| Platform | Notes |
| :-- | :-- |
| [Google Colab](https://colab.research.google.com) | Browser Python, free GPU/TPU tiers, saves to Drive. A good first choice. |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Free GPU weekly quota, direct dataset access, good for competitions. |
| [Lightning AI](https://lightning.ai) | Cloud dev and training environment. Check current free-tier limits. |

**Caveats:** GPU availability, quotas and session length are not guaranteed and change over time.

## Tips

- Download datasets *inside* Colab or Kaggle rather than your own machine or metered connection. Their servers are fast and it saves bandwidth.
- Checkpoint often. Free sessions disconnect.
- Start small and scale up. Colab and Kaggle cover most beginner and intermediate training.
- Learn the vocabulary early: CUDA, VRAM, batch size, mixed precision, checkpointing.

# Phase 5: LLM Engineering (Weeks 17–20)

**Goal:** adapt existing models to your own data and run them efficiently.

## Ways to "train" a model

| Approach | What happens | Example |
| :-- | :-- | :-- |
| Training from scratch | Learn weights from random init | Small PyTorch network |
| Pretraining | Learn from huge general data | Base language model |
| Transfer learning | Adapt a pretrained model to a new task | Image classifier |
| Fine-tuning | Further train on specialized data | Domain-tuned LLM |
| LoRA / QLoRA | Train a small set of added parameters, often on a quantized base | Customize an open LLM on a free GPU |
| Inference | Use a trained model | Generate text |

Suggested order: small model from scratch → PyTorch networks → pretrained models → transfer learning → fine-tuning → LoRA/QLoRA → (optionally) pretrain a small language model.

## Topics

- Fine-tuning with Hugging Face Transformers and PEFT
- LoRA and QLoRA
- Retrieval-augmented generation (RAG) and embeddings
- Evaluating LLM outputs (benchmarks, task-specific evals, human review)
- Quantization and inference optimization

## Resources

- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course): fine-tuning chapters
- [Hugging Face Transformers.js](https://huggingface.co/docs/transformers.js): run models in Node or browser
- [Kaggle Notebooks](https://www.kaggle.com/code) / [Google Colab](https://colab.research.google.com): free GPUs for small open models

## Projects

- Fine-tune a small open model on your own text with LoRA
- Build a RAG app over a document set and measure answer quality
- Quantize a model and compare speed, memory and quality

## Cautions

- Don't start by training a large LLM from scratch; it is extremely expensive.
- Don't rush into fine-tuning before understanding basic neural networks.
- Check dataset licences and privacy constraints before training.

## Done when

- [ ] You've fine-tuned a model and shown a before/after eval.
- [ ] You can explain why LoRA is cheaper than full fine-tuning.
- [ ] You can choose between prompting, RAG and fine-tuning for a given problem.

---
Stuck on a term? See the [glossary](glossary.md). Prefer video? See [beginner-friendly videos](videos.md).

# AI/ML Engineering Roadmap

A free, project-driven, 24-week path from **software engineer who calls AI APIs** to **ML engineer who can train, fine-tune, evaluate and deploy models**.

It is built for developers who already know TypeScript/JavaScript. The roadmap keeps that skill and adds Python for the model side. It was compiled and cross-checked from several AI assistants' answers and then edited into one guide.

> **Everything here is free**: courses, books, datasets and compute. Where a paid certificate exists, the course can be audited for free.

---

## The short answer: Python or TypeScript?

**Use both, for different layers.**

| Layer | Language | Why |
| :-- | :-- | :-- |
| Training, experiments, data work | **Python** | PyTorch, scikit-learn, pandas, Hugging Face and almost all tutorials and papers are Python-first. |
| Products, backends, UIs | **TypeScript** | Keep using it for apps, APIs and orchestration. |
| Model serving bridge | FastAPI, ONNX Runtime, Transformers.js | Train in Python, serve from Python or Node/browser. |

TypeScript can *run* models (TensorFlow.js, ONNX Runtime, Transformers.js), but it is a poor place to learn or train them. If you know TS, Python takes about 1–2 weeks to pick up.

---

## Roadmap at a glance

| Phase | Weeks | Focus | Detail |
| :-: | :-: | :-- | :-- |
| 1 | 1–3 | Python, NumPy, pandas, math intuition | [docs/01-foundations.md](docs/01-foundations.md) |
| 2 | 4–7 | Classical machine learning | [docs/02-classical-ml.md](docs/02-classical-ml.md) |
| 3 | 8–12 | Deep learning with PyTorch | [docs/03-deep-learning.md](docs/03-deep-learning.md) |
| 4 | 13–16 | NLP and transformers | [docs/04-nlp-transformers.md](docs/04-nlp-transformers.md) |
| 5 | 17–20 | LLM engineering: fine-tuning, LoRA/QLoRA, RAG, quantization | [docs/05-llm-engineering.md](docs/05-llm-engineering.md) |
| 6 | 21–24 | MLOps and deployment | [docs/06-mlops-deployment.md](docs/06-mlops-deployment.md) |

Assumes **10–15 hours per week**. Stretch it if you have less time. The order matters more than the speed.

Supporting guides:

- [Glossary](docs/glossary.md): plain-English definitions of every term you'll meet
- [Beginner-friendly videos](docs/videos.md): checked YouTube links, ordered by phase
- [Hardware and setup](docs/hardware-and-setup.md): what your computer needs and how to set up Python
- [Free compute](docs/free-compute.md): Colab, Kaggle, Lightning AI and how to get the most from them
- [Datasets](docs/datasets.md): where to find data, starter datasets, and licensing cautions
- [Projects](docs/projects.md): a portfolio ladder from beginner to production
- [First 30 days](docs/first-30-days.md): a concrete checklist so you start today
- [Resource library](docs/resources.md): every link in one place

---

## Core principles

1. **Build while you learn.** Don't binge videos. Pair every course with a project.
2. **Don't front-load math.** You need linear algebra, probability, and calculus *intuition* (gradients, chain rule). Learn it alongside implementations.
3. **Understand before abstracting.** Build one small neural network from scratch in NumPy before relying on PyTorch.
4. **Fine-tune, don't pretrain.** You will almost never train large models from scratch. Learn transfer learning, then LoRA/QLoRA on small open models.
5. **Evaluate honestly.** Always hold out test data. Watch for leakage and overfitting.
6. **Ship it.** A model nobody can call is a notebook. Deploy at least one behind an API.

---

## Recommended stack

| Purpose | Tool |
| :-- | :-- |
| Numerical computing | NumPy |
| Data wrangling | pandas |
| Visualization | Matplotlib, Seaborn |
| Classical ML | scikit-learn |
| Deep learning | PyTorch |
| Pretrained models, datasets, fine-tuning | Hugging Face (Transformers, Datasets, PEFT) |
| Experiments | Jupyter, MLflow, Weights & Biases |
| Data/model versioning | DVC |
| Serving | FastAPI, ONNX Runtime, BentoML |
| Packaging and infra | Docker, any cloud provider (AWS, DigitalOcean, etc.) |
| Monitoring | Prometheus, Grafana |

---

## Where the end result sits

```
TypeScript / Next.js app        UI and product experience
        │
Node.js / TypeScript API        auth, business logic, orchestration
        │
Python / FastAPI model service  preprocessing, inference
        │
PyTorch / ONNX model            trained weights
        │
PostgreSQL / S3                 data and artifacts
```

Training pipeline: `dataset → preprocessing → training → evaluation → model registry → deployment → monitoring`

The goal: take a dataset, frame an ML problem, choose an architecture, train, evaluate, optimize and deploy it yourself, without depending on an external AI API for the intelligence.

---

## Repository layout

```
ai-ml-engineering-roadmap/
├── README.md        you are here
├── LICENSE          MIT
└── docs/            phase guides, glossary, videos, setup, compute, datasets, projects
```

## Communities

- [Deep Learning Indaba](https://deeplearningindaba.com)
- [Masakhane](https://www.masakhane.io) (African-language NLP)
- [Zindi](https://zindi.africa) (datasets and competitions)
- [Hugging Face Discord and forums](https://huggingface.co/join/discord)
- [Kaggle discussions](https://www.kaggle.com/discussions)

## Contributing

Spotted a dead link or a better resource? Open an issue or a pull request. Keep resources **free** and note any caveats (audit-only, limited quotas, etc.).

## Notes on sources

Source answers differed in places (scope, time estimates). This repo merges them and prefers the more detailed version. YouTube links in [docs/videos.md](docs/videos.md) were checked to exist when written; other links may move, so please report dead ones.

## License

[MIT](LICENSE)

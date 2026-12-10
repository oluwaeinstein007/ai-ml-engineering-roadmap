# Phase 6: MLOps and Deployment (Weeks 21–24)

**Goal:** package, deploy, monitor and update models.

## Tools

| Tool | Purpose |
| :-- | :-- |
| MLflow | Experiment tracking, model registry |
| Weights & Biases | Training metrics and run comparison |
| DVC | Dataset and model versioning |
| Docker | Packaging |
| FastAPI | Python inference APIs |
| ONNX / ONNX Runtime | Portable model format; serve from Node or browser |
| BentoML | Model serving |
| Airflow | Workflow orchestration |
| Kubernetes | Orchestrating model services |
| Prometheus + Grafana | Monitoring |

## Resources

- [DataTalksClub MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp): best free structured MLOps course
- [MLflow docs](https://mlflow.org/docs/latest/)
- [Weights & Biases](https://wandb.ai/site)
- [FastAPI](https://fastapi.tiangolo.com/)
- [ONNX Runtime](https://onnxruntime.ai): train in PyTorch, export to ONNX, serve from Node

## Reference architecture

```
Next.js app → Node/TS API → Python FastAPI model service → PyTorch/ONNX model
                                         │
                              PostgreSQL / S3 (data, artifacts)
```

Host on any cloud provider. GPUs are only needed when the workload requires it; small models run fine on CPU.

## Capstone: production ML system

1. Train a model and track runs in MLflow.
2. Export it (PyTorch → ONNX if useful).
3. Wrap it in FastAPI and containerize with Docker.
4. Deploy to a cloud provider.
5. Call it from a backend service (Node/TypeScript, for example).
6. Add logging, monitoring and model versioning.

## Done when

- [ ] A model you trained answers requests over HTTP in a container.
- [ ] You can roll back to a previous model version.
- [ ] You have basic latency and error-rate monitoring.

---
Stuck on a term? See the [glossary](glossary.md). Prefer video? See [beginner-friendly videos](videos.md).

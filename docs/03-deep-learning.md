# Phase 3: Deep Learning with PyTorch (Weeks 8–12)

**Goal:** understand how neural networks learn, and train your own.

## Concepts

- Perceptrons and multilayer networks; neurons, weights, biases
- Forward propagation and **backpropagation**
- Activation functions (ReLU, sigmoid, softmax)
- Loss functions
- Gradient descent and optimizers (SGD, Adam)
- Batch normalization, dropout, regularization
- CNNs (images), RNNs/LSTMs/GRUs (sequences)
- Attention (bridge to Phase 4)

## Resources

- **[Karpathy: Neural Networks, Zero to Hero](https://karpathy.ai/zero-to-hero.html)**: the best way to really understand. Build alongside the videos.
- [3Blue1Brown: Neural Networks](https://www.3blue1brown.com/topics/neural-networks): intuition
- [fast.ai: Practical Deep Learning](https://course.fast.ai): hands-on, top-down
- [PyTorch tutorials](https://pytorch.org/tutorials): tensors, autograd, DataLoaders, saving models
- [Dive into Deep Learning](https://d2l.ai): free book with code
- [Stanford CS231n](https://cs231n.stanford.edu): computer vision

## Important exercise

**Build a small neural network from scratch in NumPy** (forward pass, backprop, training loop) before leaning on PyTorch. Karpathy's micrograd video covers exactly this.

## Projects

- MNIST digit classifier (PyTorch)
- Image classifier on CIFAR-10
- Sentiment classifier
- Neural network for numeric regression

## Practical skills

CUDA basics, GPU memory/VRAM, batch sizes, mixed precision, checkpointing. Distributed training can wait.

## Done when

- [ ] You can explain what happens to weights during one training step.
- [ ] You can explain what a loss function measures.
- [ ] You've trained a CNN on a free GPU and diagnosed an overfitting run.

---
Stuck on a term? See the [glossary](glossary.md). Prefer video? See [beginner-friendly videos](videos.md).

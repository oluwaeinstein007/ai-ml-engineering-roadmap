# Phase 1: Foundations (Weeks 1–3)

**Goal:** be comfortable in Python and able to load, clean, explore and visualize data, with enough math intuition to know *why* models learn.

## Python for TypeScript developers

Syntax is quick to learn. Spend your time on: lists/dicts/comprehensions, functions, classes, virtual environments (`venv` or `uv`), `pip`, and Jupyter notebooks.

- [Kaggle Learn: Python](https://www.kaggle.com/learn/python)
- [Official Python tutorial](https://docs.python.org/3/tutorial/)
- [freeCodeCamp Python courses (YouTube)](https://www.youtube.com/@freecodecamp)

## Core libraries

| Library | Learn it for |
| :-- | :-- |
| NumPy | Arrays, vectors, matrices, broadcasting |
| pandas | Loading, cleaning, grouping, joining tabular data |
| Matplotlib | Basic charts |
| Seaborn | Statistical visualization |
| Jupyter | Interactive experimentation |

Resources: [Kaggle Pandas](https://www.kaggle.com/learn/pandas), [NumPy learn](https://numpy.org/learn/), [pandas docs](https://pandas.pydata.org/docs/).

## Math you actually need

| Topic | Understand |
| :-- | :-- |
| Linear algebra | Vectors, matrices, tensors, matrix multiplication |
| Calculus | Derivatives, partial derivatives, chain rule, gradients |
| Probability | Distributions, conditional probability, Bayes' theorem |
| Statistics | Mean, variance, standard deviation, sampling, correlation |
| Optimization | Gradient descent, loss functions, learning rate |

Free resources:

- [3Blue1Brown: Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra)
- [3Blue1Brown: Calculus](https://www.3blue1brown.com/topics/calculus)
- [StatQuest](https://www.youtube.com/@statquest) (stats, probability, ML concepts)
- [Mathematics for Machine Learning](https://mml-book.github.io/) (free book, use as reference)

> Don't spend months on math before touching ML. 3Blue1Brown and Karpathy's lectures cover most of the intuition.

## Practical assignment

Download a CSV dataset (e.g. Titanic from Kaggle). In a notebook:

1. Load with pandas and inspect shape, dtypes and missing values.
2. Clean the data (impute or drop, fix types).
3. Compute summary statistics and group-bys.
4. Produce at least five visualizations.
5. Write a short markdown summary of what you found.

## Done when

- [ ] You can load, clean and summarize an unfamiliar CSV without a tutorial.
- [ ] You can explain what a gradient is in one sentence.
- [ ] You can do matrix multiplication in NumPy and explain the shapes.

---
Stuck on a term? See the [glossary](glossary.md). Prefer video? See [beginner-friendly videos](videos.md).

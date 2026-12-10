# Glossary

Plain-English definitions. Terms are grouped, then alphabetical within each group.

## The big picture

- **AI (artificial intelligence):** software that does tasks normally needing human intelligence. The broadest term.
- **Machine learning (ML):** a subset of AI where the program *learns patterns from data* instead of following hand-written rules.
- **Deep learning (DL):** ML using neural networks with many layers.
- **Generative AI:** models that create new content (text, images, audio, code).
- **LLM (large language model):** a very large neural network trained on lots of text to predict and generate language (GPT, Claude, Llama).
- **Model:** the learned result of training: a file of numbers (weights) plus an architecture that turns inputs into outputs.
- **Algorithm vs model:** the algorithm is the learning *method*; the model is what it *produces* after seeing data.

## Data

- **Dataset:** a collection of examples used to train or test a model.
- **Feature:** an input variable (e.g. house size, number of rooms).
- **Label / target:** the correct answer you want the model to predict (e.g. price).
- **Sample / example / row:** one data point.
- **Feature engineering:** creating or transforming features so the model learns better.
- **Normalization / scaling:** rescaling numbers to a common range so no feature dominates.
- **Missing values:** blanks in data. Fill, estimate or drop them.
- **Outlier:** a value far from the rest.
- **Data leakage:** information from outside the training data (often from the test set or the future) sneaking into training. Gives falsely great scores.
- **Train / validation / test split:** training data teaches the model; validation data tunes choices; test data is touched once at the end to estimate real performance.
- **Embedding:** a list of numbers representing the meaning of text, images, etc. Similar things get similar numbers.
- **Token:** a chunk of text (word, part of a word, or character) that a language model reads. **Tokenization** is splitting text into tokens.

## Kinds of learning

- **Supervised learning:** learn from labelled examples.
- **Unsupervised learning:** find structure without labels.
- **Self-supervised learning:** the labels come from the data itself (e.g. predict the next word). How LLMs are pretrained.
- **Reinforcement learning (RL):** learn by trial and error from rewards. **RLHF** uses human feedback as the reward.
- **Regression:** predict a number.
- **Classification:** predict a category.
- **Clustering:** group similar items.
- **Anomaly detection:** spot unusual items.
- **Recommendation system:** suggest items a user may like.

## Classical ML

- **Linear regression:** fit a straight line (or plane) to predict a number.
- **Logistic regression:** despite the name, a classifier giving probabilities.
- **Decision tree:** a flowchart of yes/no questions.
- **Random forest:** many decision trees voting together.
- **Gradient boosting (XGBoost, LightGBM):** trees built one after another, each fixing the previous one's mistakes. Strong on tabular data.
- **k-means:** a clustering method that groups points around k centres.
- **Baseline:** a simple model to beat. Always build one first.

## Training and evaluation

- **Training:** adjusting a model's parameters so it makes fewer mistakes.
- **Parameters / weights:** the numbers inside a model that training adjusts. **Bias** (the term) is an extra adjustable number per neuron.
- **Hyperparameter:** a setting *you* choose before training (learning rate, tree depth, batch size).
- **Loss function:** a score of how wrong the model is. Training tries to lower it.
- **Gradient:** the direction and size of change that would most reduce the loss.
- **Gradient descent:** repeatedly nudging parameters in the direction that lowers the loss.
- **Learning rate:** how big each nudge is. Too large: unstable. Too small: slow.
- **Optimizer:** the algorithm that applies gradient updates (SGD, Adam).
- **Backpropagation:** the method that computes gradients through every layer using the chain rule.
- **Epoch:** one full pass over the training data.
- **Batch / batch size:** a small group of examples processed together in one step.
- **Overfitting:** the model memorizes training data and does badly on new data.
- **Underfitting:** the model is too simple to capture the pattern.
- **Bias-variance tradeoff:** simple models err by being too rigid (bias); flexible ones by being too sensitive to the training set (variance).
- **Regularization:** techniques that discourage overfitting (L1/L2 penalties, dropout).
- **Cross-validation:** rotating which slice of data is held out, to get a steadier performance estimate.
- **Hyperparameter tuning:** searching for better hyperparameters.
- **Checkpoint:** a saved snapshot of a model during training.
- **Accuracy:** share of correct predictions. Misleading when classes are imbalanced.
- **Precision:** of items predicted positive, how many really were.
- **Recall:** of real positives, how many were found.
- **F1 score:** a balance of precision and recall.
- **ROC-AUC:** how well a classifier separates classes across all thresholds (1.0 perfect, 0.5 random).
- **Confusion matrix:** table of correct and incorrect predictions per class.
- **MSE / RMSE / MAE:** common regression error measures.
- **Benchmark:** a standard test used to compare models.

## Neural networks

- **Neural network:** layers of simple connected units ("neurons") that transform inputs into outputs.
- **Neuron:** computes a weighted sum of inputs, then applies an activation function.
- **Layer:** a group of neurons. Input, hidden and output layers.
- **Activation function:** adds non-linearity (ReLU, sigmoid, softmax). **Softmax** turns scores into probabilities that sum to 1.
- **Forward pass:** feeding input through the network to get output.
- **Tensor:** a multi-dimensional array of numbers (scalar, vector, matrix, and higher).
- **CNN (convolutional neural network):** a network suited to images.
- **RNN / LSTM / GRU:** networks for sequences. Largely replaced by transformers.
- **Dropout:** randomly switching off neurons during training to reduce overfitting.
- **Batch normalization:** stabilizes training by normalizing layer inputs.
- **Autograd:** a framework feature (PyTorch) that computes gradients automatically.

## Transformers and LLMs

- **Attention:** a mechanism that lets the model weigh which parts of the input matter for each output.
- **Self-attention:** attention where a sequence attends to itself.
- **Transformer:** the architecture based on attention that powers modern LLMs.
- **Encoder / decoder:** encoders (BERT) understand text; decoders (GPT) generate it.
- **Context window:** how much text a model can consider at once.
- **Pretraining:** training on huge general data to learn broad patterns.
- **Fine-tuning:** further training a pretrained model on specialized data.
- **Transfer learning:** reusing what a model learned on one task for another.
- **LoRA:** fine-tuning by training small added matrices instead of all weights. Cheap.
- **QLoRA:** LoRA on top of a quantized (compressed) base model. Fits on small GPUs.
- **PEFT:** parameter-efficient fine-tuning; the family LoRA belongs to.
- **Quantization:** storing weights with fewer bits (e.g. 4-bit) to save memory and speed up inference.
- **Inference:** using a trained model to make predictions.
- **Prompt:** the input text you give an LLM.
- **RAG (retrieval-augmented generation):** fetch relevant documents first, then give them to the LLM so it answers from them.
- **Vector database:** a store that finds items by embedding similarity.
- **Hallucination:** a confident but false model output.
- **Temperature:** a sampling setting; higher gives more varied output.
- **Open-weights model:** a model whose weights you can download and run (e.g. Llama, Mistral, Qwen).

## Tools and hardware

- **Python / Jupyter notebook:** the main language, and an interactive document mixing code, output and notes.
- **NumPy / pandas:** libraries for numeric arrays and tables.
- **scikit-learn:** classical ML library.
- **PyTorch / TensorFlow:** deep learning frameworks.
- **Hugging Face:** hub of models, datasets and libraries (Transformers, Datasets, PEFT).
- **CPU / GPU / TPU:** general processor; massively parallel processor that trains neural nets far faster; Google's AI-specific chip.
- **CUDA:** NVIDIA's GPU computing platform. PyTorch uses it for NVIDIA GPUs.
- **VRAM:** memory on the GPU. Often the limiting factor for model size.
- **Mixed precision:** using lower-precision numbers (FP16/BF16) to train faster with less memory.

## MLOps and deployment

- **MLOps:** practices for running ML in production (like DevOps for models).
- **Experiment tracking:** logging runs, settings and metrics so results are reproducible (MLflow, W&B).
- **Model registry:** a versioned catalogue of trained models.
- **ONNX:** a portable model format that runs across frameworks and languages.
- **API / endpoint:** a URL your app calls to get predictions.
- **Docker / container:** a package bundling code and dependencies so it runs anywhere.
- **CI/CD:** automated testing and deployment.
- **Drift:** model performance decaying because real-world data changes.
- **Monitoring:** watching latency, errors and quality in production.
- **Latency / throughput:** time per request / requests per second.

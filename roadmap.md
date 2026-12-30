# ShopSense: ML Roadmap

One project, an ML platform for an online store, used to learn every major ML concept well enough to explain it clearly.

- **Pace:** 1-2 hours a day (about 10 hours a week)
- **Total:** about 25 weeks. The core is done by week 12.
- **Priority:** understand and explain first, production depth later

## How to use this

For each module:

1. **Learn** the concepts: intuition first, then the math.
2. **Build** the ShopSense piece. Write the core code yourself.
3. **Explain** each concept aloud in about a minute: what it is, why it is used, when it fails.
4. **Tick** the module off once you can explain its concepts without notes: put the cursor on its line in the overview and press `Alt+C`.

Keep a `notes.md` with your own short explanations. Spend the first 10 minutes of each session on old concepts, and one session a week only on revision.

**Depth labels**

- **[Deep]** Explain the math, and code it or work through it by hand
- **[Solid]** Explain how it works, its trade-offs and when to use it
- **[Aware]** Explain the idea in a few sentences

## Overview

**Part 1: Core ML**

- [ ] Module 0: Setup, Python and SQL refresh
- [ ] Module 1: Math and statistics
- [ ] Module 2: Data preparation and EDA
- [ ] Module 3: Regression
- [ ] Module 4: Classification and evaluation
- [ ] Module 5: Trees and ensembles
- [ ] Module 6: Unsupervised learning
- [ ] Module 7: Deployment basics
- [ ] Milestone A: core ML ready (by week 12)

**Part 2: Deep learning and GenAI**

- [ ] Module 8: Neural networks
- [ ] Module 9: Computer vision
- [ ] Module 10: NLP and transformers
- [ ] Module 11: LLMs and generative AI
- [ ] Milestone B: deep learning and GenAI ready (by week 19)

**Part 3: Applied ML**

- [ ] Module 12: Time series
- [ ] Module 13: Recommender systems
- [ ] Module 14: Experiments, causality and RL
- [ ] Module 15: MLOps
- [ ] Module 16: ML system design and final review
- [ ] Milestone C: full coverage (by week 25)

**If time is short:** do modules 0-7, then 8, 10 and 11, then the rest.

## Data

- **Olist Brazilian E-Commerce (Kaggle):** orders, customers, products, payments and reviews. Main dataset for modules 0-7, and for review text and demand later.
- **H&M Personalized Fashion Recommendations (Kaggle):** transactions, product text and images. Use a small sample, for modules 9, 11 and 13. Check the competition's data rules before publishing any of it.
- **Simulated customers:** for module 14, because past data cannot show how customers would have reacted to a different offer.

---

# Part 1: Core ML

## Module 0: Setup, Python and SQL refresh

**Concepts**
- [ ] Python refresh: comprehensions, functions, classes, generators, decorators **[Solid]**
- [ ] NumPy: arrays, broadcasting, vectorization **[Solid]**
- [ ] pandas: filtering, groupby, merge, missing values **[Solid]**
- [ ] SQL: joins, GROUP BY, HAVING, subqueries, window functions **[Deep]**
- [ ] Git basics and virtual environments **[Solid]**

**Build:** load the Olist tables into SQLite and answer 10 business questions in both SQL and pandas.

## Module 1: Math and statistics

**Concepts**
- [ ] Vectors, matrices, dot product, matrix multiplication **[Deep]**
- [ ] Eigenvalues and eigenvectors **[Solid]**
- [ ] Derivatives, partial derivatives, chain rule, gradients **[Deep]**
- [ ] Conditional probability and Bayes' theorem **[Deep]**
- [ ] Distributions: normal, binomial, Bernoulli, Poisson, uniform **[Solid]**
- [ ] Mean, variance, covariance, correlation **[Deep]**
- [ ] Central limit theorem, confidence intervals **[Solid]**
- [ ] Hypothesis tests, p-values, Type I and II errors, t-test, chi-square **[Solid]**
- [ ] Maximum likelihood estimation **[Solid]**

**Build:** describe the distributions of price and delivery time, demonstrate the central limit theorem on them, and test whether late orders get lower review scores.

## Module 2: Data preparation and EDA

**Concepts**
- [ ] Types of ML: supervised, unsupervised, self-supervised, reinforcement **[Solid]**
- [ ] Train, validation and test sets **[Deep]**
- [ ] Data leakage **[Deep]**
- [ ] Missing data and outliers **[Solid]**
- [ ] Encoding: one-hot, ordinal, target **[Solid]**
- [ ] Scaling: standardization and normalization **[Deep]**
- [ ] Feature engineering and feature selection **[Solid]**
- [ ] Visualization: histogram, box plot, scatter plot, heatmap **[Solid]**

**Build:** an EDA notebook and a reusable preprocessing pipeline that uses only information known when the order is placed.

## Module 3: Regression

**Concepts**
- [ ] Linear regression and its assumptions **[Deep]**
- [ ] Cost functions: MSE, MAE, Huber **[Deep]**
- [ ] Gradient descent: batch, stochastic, mini-batch **[Deep]**
- [ ] Normal equation **[Solid]**
- [ ] Polynomial regression **[Solid]**
- [ ] Bias-variance trade-off, overfitting, underfitting **[Deep]**
- [ ] Regularization: L1, L2, Elastic Net **[Deep]**
- [ ] Metrics: RMSE, MAE, R², adjusted R² **[Deep]**
- [ ] Cross-validation **[Deep]**
- [ ] Multicollinearity and VIF **[Solid]**

**Build:** linear regression from scratch in NumPy to predict delivery days, then compare it with scikit-learn, Ridge and Lasso.

## Module 4: Classification and evaluation

**Concepts**
- [ ] Logistic regression, sigmoid, log loss **[Deep]**
- [ ] Softmax and multiclass classification **[Solid]**
- [ ] K-nearest neighbours, curse of dimensionality **[Deep]**
- [ ] Naive Bayes **[Solid]**
- [ ] Support vector machines: margin, kernels **[Solid]**
- [ ] Confusion matrix, accuracy, precision, recall, F1 **[Deep]**
- [ ] ROC-AUC and precision-recall curves **[Deep]**
- [ ] Threshold selection **[Solid]**
- [ ] Class imbalance: class weights, resampling, SMOTE **[Deep]**
- [ ] Probability calibration **[Aware]**

**Build:** logistic regression from scratch to predict late deliveries, then compare it with KNN, Naive Bayes and SVM. Choose a threshold based on business cost.

## Module 5: Trees and ensembles

**Concepts**
- [ ] Decision trees: entropy, information gain, Gini, pruning **[Deep]**
- [ ] Bagging and random forests, out-of-bag error **[Deep]**
- [ ] Boosting: AdaBoost, gradient boosting **[Deep]**
- [ ] XGBoost, LightGBM, CatBoost **[Solid]**
- [ ] Stacking and voting **[Solid]**
- [ ] Hyperparameter tuning: grid, random, Bayesian **[Solid]**
- [ ] Feature importance and SHAP **[Solid]**

**Build:** improve the late delivery model with a random forest and XGBoost, tune it, and explain its predictions with SHAP.

## Module 6: Unsupervised learning

**Concepts**
- [ ] K-means, K-means++, elbow method, silhouette score **[Deep]**
- [ ] Hierarchical clustering **[Solid]**
- [ ] DBSCAN **[Solid]**
- [ ] Gaussian mixture models and EM **[Aware]**
- [ ] PCA **[Deep]**
- [ ] t-SNE and UMAP **[Aware]**
- [ ] Anomaly detection: Isolation Forest **[Solid]**
- [ ] Association rules: support, confidence, lift **[Solid]**

**Build:** K-means from scratch, customer segments with names and descriptions, and a list of unusual orders.

## Module 7: Deployment basics

**Concepts**
- [ ] Saving and loading models **[Solid]**
- [ ] REST APIs with FastAPI **[Solid]**
- [ ] Docker basics **[Solid]**
- [ ] Batch and real-time prediction **[Solid]**

**Build:** serve the late delivery model through an API with a small Streamlit page, then deploy it.

### Milestone A check
- [ ] Explain every Part 1 concept without notes
- [ ] Give a 2-minute explanation of the project
- [ ] Put the code on GitHub with a clear README
- [ ] Add the project to your resume

---

# Part 2: Deep learning and GenAI

## Module 8: Neural networks

**Concepts**
- [ ] Perceptron, layers, forward pass **[Deep]**
- [ ] Backpropagation **[Deep]**
- [ ] Activations: sigmoid, tanh, ReLU, GELU, softmax **[Deep]**
- [ ] Vanishing and exploding gradients **[Deep]**
- [ ] Weight initialization: Xavier, He **[Solid]**
- [ ] Optimizers: SGD, momentum, RMSprop, Adam **[Deep]**
- [ ] Batch norm, layer norm, dropout, early stopping **[Deep]**
- [ ] Learning rate schedules, batch size **[Solid]**
- [ ] PyTorch: tensors, autograd, training loop **[Solid]**

**Build:** a two-layer network in NumPy with backpropagation, then the same network in PyTorch.

## Module 9: Computer vision

**Concepts**
- [ ] Convolution, filters, stride, padding, pooling **[Deep]**
- [ ] Output size and parameter count **[Deep]**
- [ ] CNN architectures: LeNet, VGG, ResNet **[Solid]**
- [ ] Skip connections **[Solid]**
- [ ] Transfer learning and data augmentation **[Deep]**
- [ ] Object detection and segmentation: YOLO, IoU, U-Net **[Aware]**
- [ ] Vision transformers **[Aware]**

**Build:** classify product images with a small CNN, then with a pretrained ResNet, and compare.

## Module 10: NLP and transformers

**Concepts**
- [ ] Tokenization, stemming, lemmatization, stop words **[Solid]**
- [ ] Bag of words, TF-IDF **[Deep]**
- [ ] Word embeddings: Word2Vec, GloVe **[Solid]**
- [ ] RNN, LSTM, GRU **[Solid]**
- [ ] Attention and self-attention: query, key, value **[Deep]**
- [ ] Transformer: multi-head attention, positional encoding **[Deep]**
- [ ] BERT and GPT: encoder and decoder models **[Deep]**
- [ ] Fine-tuning with Hugging Face **[Solid]**
- [ ] Metrics: BLEU, ROUGE, perplexity **[Aware]**

**Build:** predict review sentiment with TF-IDF plus logistic regression, then with a fine-tuned multilingual transformer. Code self-attention from scratch and add semantic search over the reviews.

## Module 11: LLMs and generative AI

**Concepts**
- [ ] How LLMs are trained: pretraining, instruction tuning, RLHF, DPO **[Solid]**
- [ ] Context window, temperature, top-k, top-p **[Solid]**
- [ ] Prompting: zero-shot, few-shot, chain of thought **[Solid]**
- [ ] Embeddings and vector databases **[Deep]**
- [ ] RAG: chunking, retrieval, reranking **[Deep]**
- [ ] LoRA, QLoRA, quantization **[Solid]**
- [ ] Agents and tool use **[Solid]**
- [ ] Hallucination, evaluation, prompt injection **[Solid]**
- [ ] Autoencoders, VAEs, GANs, diffusion models **[Aware]**

**Build:** a shopping assistant that uses RAG over products and reviews, with a small test set to measure answer quality.

### Milestone B check
- [ ] Explain every Part 2 concept without notes
- [ ] Explain a transformer on a whiteboard
- [ ] Add the assistant to the live demo

---

# Part 3: Applied ML

## Module 12: Time series

**Concepts**
- [ ] Trend, seasonality, stationarity, autocorrelation **[Solid]**
- [ ] Moving averages, exponential smoothing **[Solid]**
- [ ] ARIMA and SARIMA **[Solid]**
- [ ] Lag features with boosted trees **[Solid]**
- [ ] Time-based validation, MAPE **[Deep]**

**Build:** forecast weekly demand and compare it with a naive forecast.

## Module 13: Recommender systems

**Concepts**
- [ ] Content-based and collaborative filtering **[Deep]**
- [ ] Matrix factorization **[Solid]**
- [ ] Cold start **[Deep]**
- [ ] Implicit and explicit feedback **[Solid]**
- [ ] Two-stage systems: retrieval and ranking **[Solid]**
- [ ] Metrics: Precision@K, Recall@K, MAP, NDCG **[Solid]**

**Build:** a popularity baseline, then collaborative filtering, evaluated on later purchases.

## Module 14: Experiments, causality and RL

**Concepts**
- [ ] A/B testing: sample size, power, significance **[Deep]**
- [ ] Correlation, causation, confounding **[Solid]**
- [ ] Simpson's paradox, selection bias **[Solid]**
- [ ] Multi-armed bandits: epsilon-greedy, Thompson sampling **[Solid]**
- [ ] RL basics: agent, state, reward, policy, Q-learning **[Aware]**

**Build:** simulate customers, then compare an A/B test with a bandit for choosing offers.

## Module 15: MLOps

**Concepts**
- [ ] Experiment tracking and model registry: MLflow **[Solid]**
- [ ] Data and model versioning **[Aware]**
- [ ] CI/CD and testing for ML **[Solid]**
- [ ] Data drift and concept drift **[Deep]**
- [ ] Monitoring and retraining **[Solid]**
- [ ] Shadow, canary and A/B releases **[Solid]**
- [ ] Feature stores, orchestration, Kubernetes **[Aware]**
- [ ] Fairness, privacy and responsible AI **[Solid]**

**Build:** add MLflow tracking, automated tests with GitHub Actions, and a simple drift report.

## Module 16: ML system design and final review

**System design framework:** clarify the goal, frame the ML problem, choose metrics, plan the data and features, pick a baseline then a model, evaluate, serve, monitor.

**Practise designing**
- [ ] A recommendation system
- [ ] Fraud detection
- [ ] Search ranking
- [ ] Spam detection
- [ ] A customer support chatbot

**Final review**
- [ ] Revise every concept in this file
- [ ] Code from memory: linear regression, logistic regression, K-means, KNN, self-attention
- [ ] Prepare a 2-minute and a 10-minute project explanation
- [ ] Write up a hard bug, a failed approach and a trade-off you made

### Milestone C check
- [ ] Every module ticked
- [ ] Live demo, clean README and resume updated

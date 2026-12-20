from pathlib import Path

content = """# AI Engineering Roadmap — Essential Skills (2026)

> **Goal:** Become job-ready for Junior AI Engineer / Generative AI Engineer roles.
> **Focus:** Learn the core skills, build projects, and deploy them. This is a concise checklist—not an exhaustive syllabus.

## Roadmap at a Glance

```mermaid
flowchart TD
    A[Python & Software Engineering] --> B[Math & Data]
    B --> C[Machine Learning]
    C --> D[Deep Learning with PyTorch]
    D --> E[LLMs & Generative AI]
    E --> F[RAG & AI Agents]
    F --> G[AI APIs & Backend]
    G --> H[MLOps, Docker & Cloud]
    H --> I[Portfolio & Interview Prep]
```

## 1. Python & Software Engineering

- [] Python fundamentals: data types, loops, functions, collections
- [ ] OOP, modules, exceptions, file handling, type hints
- [ ] Intermediate Python: iterators, generators, decorators
- [ ] Testing with `pytest`, logging, clean code
- [ ] Git, GitHub, branches, pull requests
- [ ] Linux/terminal basics, HTTP, REST APIs
- [ ] Data structures, algorithms, Big-O basics
- [ ] Virtual environments and package management

**Key tools:** Python, VS Code, Git, GitHub, pytest

## 2. Mathematics & Data Skills

- [ ] Linear algebra: vectors, matrices, dot product
- [ ] Statistics: mean, variance, distributions, correlation
- [ ] Probability: conditional probability, Bayes' theorem
- [ ] Calculus basics: derivatives, gradients, chain rule
- [ ] NumPy: arrays, broadcasting, vectorization
- [ ] Pandas: cleaning, filtering, joins, grouping
- [ ] Data visualization: Matplotlib / Seaborn
- [ ] SQL: SELECT, JOIN, GROUP BY, CTEs, window functions
- [ ] Data preprocessing, missing values, feature engineering

**Key tools:** NumPy, Pandas, Matplotlib, SQL, PostgreSQL

## 3. Machine Learning

- [ ] Supervised vs. unsupervised learning
- [ ] Regression: Linear, Ridge, Lasso, tree-based models
- [ ] Classification: Logistic Regression, KNN, SVM, Random Forest
- [ ] Clustering: K-Means, DBSCAN
- [ ] Boosting: XGBoost / LightGBM (know at least one)
- [ ] Train/validation/test split and cross-validation
- [ ] Overfitting, underfitting, bias-variance
- [ ] Metrics: MAE, RMSE, R², Precision, Recall, F1, ROC-AUC
- [ ] Pipelines, feature scaling, encoding, hyperparameter tuning
- [ ] Data leakage and model explainability basics (SHAP)

**Key tool:** Scikit-learn

## 4. Deep Learning

- [ ] Neural networks, forward pass, backpropagation
- [ ] Activation and loss functions
- [ ] Optimizers: SGD, Adam, AdamW
- [ ] Training loops, epochs, batches, learning rate
- [ ] CNN fundamentals and transfer learning
- [ ] Attention and Transformer fundamentals
- [ ] GPU training and model saving/loading
- [ ] Regularization: dropout, weight decay, early stopping

**Primary framework:** PyTorch  
**Secondary familiarity:** TensorFlow/Keras

## 5. LLMs & Generative AI

- [ ] LLM and Transformer fundamentals
- [ ] Tokens, tokenization, embeddings, context window
- [ ] Prompt design and context engineering
- [ ] Use LLM APIs; handle streaming, errors, rate limits, and cost
- [ ] Structured outputs (JSON) and tool/function calling
- [ ] Hugging Face Transformers basics
- [ ] Model inference and generation parameters
- [ ] Fine-tuning concepts: SFT, LoRA, QLoRA (learn after fundamentals)
- [ ] Hallucinations, evaluation, and responsible AI basics

**Key tools:** Hugging Face, one LLM API provider

## 6. RAG (Retrieval-Augmented Generation)

- [ ] Document ingestion and text extraction
- [ ] Chunking and metadata
- [ ] Embedding models and vector similarity
- [ ] Vector database: learn one (FAISS, Chroma, Qdrant, or pgvector)
- [ ] Semantic and hybrid search basics
- [ ] Retrieval, prompt context, grounded generation
- [ ] Reranking and query rewriting basics
- [ ] RAG evaluation, citations, and retrieval quality

**Framework:** Learn LangChain or LlamaIndex; avoid learning both at once initially.

## 7. AI Agents

- [ ] Agent vs. workflow fundamentals
- [ ] Tool/function calling
- [ ] State, memory, routing, and checkpoints
- [ ] Human-in-the-loop controls
- [ ] Error handling and agent evaluation
- [ ] Agent safety and tool permissions
- [ ] MCP fundamentals: clients, servers, tools

**Recommended framework:** LangGraph

## 8. AI Application Engineering

- [ ] FastAPI: routes, request/response models, validation
- [ ] Pydantic and API documentation
- [ ] Integrate ML models, LLMs, RAG, and agents into APIs
- [ ] PostgreSQL and basic ORM usage
- [ ] Authentication, authorization, and rate limiting basics
- [ ] Async/streaming responses and background tasks
- [ ] Basic UI with Streamlit or Gradio

**Key tools:** FastAPI, Pydantic, PostgreSQL, Streamlit/Gradio

## 9. Deployment, MLOps & LLMOps

- [ ] Docker: images, containers, Dockerfile, Compose
- [ ] Testing and CI/CD (GitHub Actions or Azure Pipelines)
- [ ] ML experiment tracking and model versioning (MLflow)
- [ ] Logging, monitoring, latency, token usage, and cost
- [ ] Model / RAG / agent evaluation
- [ ] Data drift and model monitoring concepts
- [ ] Deploy an API or AI application to one cloud platform
- [ ] Secrets management and basic AI application security

**Cloud:** Choose one—Azure, AWS, or Google Cloud.  
**Suggested tools:** Docker, MLflow, GitHub Actions, Azure (if relevant to your work)

## 10. Portfolio — Build These 4 Projects

- [ ] **ML Prediction API:** train a model, evaluate it, serve it with FastAPI
- [ ] **Computer Vision Project:** YOLO detection/tracking with OpenCV
- [ ] **RAG Chatbot:** chat with PDFs/documents, provide source citations, evaluate retrieval
- [ ] **AI Agent:** data analysis or research agent with tools, controlled permissions, and evaluation

For every project:
- [ ] Clear README, architecture diagram, and setup instructions
- [ ] Clean code, requirements/dependency file, and Git history
- [ ] Tests and evaluation results
- [ ] Dockerized application
- [ ] Demo or deployment link (when practical)

## Suggested Learning Order

1. Python + Git + CS basics
2. Math + NumPy/Pandas + SQL
3. Machine Learning + Scikit-learn
4. Deep Learning + PyTorch
5. LLMs + APIs + Hugging Face
6. RAG + vector database
7. AI Agents + LangGraph
8. FastAPI + PostgreSQL
9. Docker + MLOps/LLMOps + cloud
10. Portfolio projects + interview preparation

## Job-Ready Checklist

- [ ] Comfortable with Python, SQL, Git, and APIs
- [ ] Can train, evaluate, and explain ML models
- [ ] Can use PyTorch and pretrained models
- [ ] Can build an LLM application with structured outputs and tool calling
- [ ] Can build and evaluate a RAG system
- [ ] Can build a controlled AI agent workflow
- [ ] Can expose AI features through FastAPI
- [ ] Can Dockerize and deploy an application
- [ ] Have 3–4 documented portfolio projects
- [ ] Can explain design choices, limitations, evaluation, security, and costs

> **Priority advice:** Focus on Python, ML fundamentals, PyTorch, LLM APIs, RAG, FastAPI, Docker, and evaluation. Treat advanced topics (multi-agent systems, Kubernetes, deep fine-tuning, and multiple cloud platforms) as later additions.
"""

path = Path("/mnt/data/AI_Engineering_Roadmap_Essential_Skills.md")
path.write_text(content, encoding="utf-8")
print(f"Created: {path}")

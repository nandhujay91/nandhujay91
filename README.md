# Nandini Arjunan
### Data Scientist | Machine Learning | Real-Time Systems

<div align="center">
  <img src="./nandini_arjunan_photo.jpeg" alt="Nandini Arjunan" width="600"/>
</div>

---

## 🧠 My Journey: From Curiosity to Creation

My interest in technology began with a simple question: how can data be used to solve real-world problems?

This curiosity led me into Data Science and Machine Learning, where I started building systems that not only process data but also extract meaningful insights. Over time, I developed a strong interest in designing end-to-end pipelines that combine data processing, model development, and real-time deployment.

I focus on building intelligent, real-time systems that transform data into actionable insights and support effective decision-making.

---

## 🚀 Explore My Projects

Quick navigation for hiring managers and technical recruiters.

### 🤖 AI & Generative AI
- [AI Data Analyst Agent](#ai-data-analyst-agent)
- [Enterprise RAG Platform](#enterprise-rag-platform)

### 🧠 Machine Learning & MLOps
- [Real-Time Fraud Detection & MLOps](#fraud-detection)
- [Diabetes 30-Day Hospital Readmission Prediction](#diabetes-readmission)
- [Customer Churn Prediction](#customer-churn)
- [Housing Price Prediction](#housing-ml)
- [Stroke Risk Prediction System](#stroke-prediction)

### ⚡ Real-Time Systems & Edge AI
- [Biosignal Classification System](#biosignal-classification)

### 📊 Data Engineering & Analytics
- [Sales Analytics – dbt & Power BI](#sales-analytics)
- [Inventory ABC-XYZ Intelligence](#inventory-intelligence)

### 🔬 Deep Learning & Software Engineering
- [AI-Driven Blood Cancer Detection](#blood-cancer)
- [Metro Navigation System](#metro-navigation)

---

## 💼 Professional Experience

### Applied AI Intern | Manitty, Lyon, France

*May 2025 – November 2025*

- Developed Python-based data processing and machine learning workflows to support applied AI solutions.
- Contributed to feature engineering, data quality assessment and model inference workflows.
- Supported model integration and deployment activities using TensorFlow Lite, FastAPI and Docker.
- Collaborated with data science and engineering teams to troubleshoot technical issues, integrate pipeline components and improve workflow reliability.
- Contributed across the machine learning lifecycle, from data preparation and model development to inference and evaluation.

- 🌱 Currently exploring **MLOps and scalable AI systems**
- 🚀 Building **real-time data and machine learning pipelines**
- 🎯 Interested in **Data Scientist and Machine Learning roles**
- 📫 Reach me at: [nandhujay91@gmail.com](mailto:nandhujay91@gmail.com)

---

## 📊 GitHub Statistics

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=nandhujay91&show_icons=true&theme=tokyonight" alt="GitHub Statistics"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nandhujay91&layout=compact&theme=tokyonight" alt="Most Used Languages"/>
</div>

---

## 🛠️ Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,tensorflow,fastapi,docker,postgres,mongodb,redis,git" alt="Technical Skills"/>
</div>

---

# 🚀 Featured Projects

<a id="ai-data-analyst-agent"></a>
## 🤖 1. AI Data Analyst Agent | LLM, Natural Language to SQL

**[Explore the Project on GitHub](https://github.com/nandhujay91/ai-data-analyst-agent)**

An AI-powered data analyst that allows users to ask questions about business data in natural language and receive answers based on SQL queries. The application uses a locally running Ollama model (Qwen 2.5) and a SQLite database containing approximately 14.3 million e-commerce records across seven related tables.

### What It Solves

- Enables users to explore structured e-commerce data without writing SQL manually.
- Converts natural-language business questions into SQL queries.
- Executes analytical queries against a relational SQLite database.
- Returns query results as readable natural-language answers.

### My Role

- Built a single-agent AI Data Analyst application using Python, Ollama and Qwen 2.5.
- Integrated LLM tool calling with a SQL execution tool.
- Loaded and validated a 14.3-million-record Hugging Face e-commerce dataset across seven related tables.
- Implemented read-only SQL execution to prevent database modification operations.
- Added SQL error handling and validation of generated answers against query results.
- Tested analytical queries involving filtering, aggregation, sorting and multi-table JOINs.

### Key Features

- Natural Language to SQL
- Local LLM Integration with Ollama
- Qwen 2.5
- Single-Agent Architecture
- LLM Tool Calling
- SQLite Database
- Read-Only SQL Execution
- SQL Error Handling
- Query Result Validation
- Multi-Table JOINs and Aggregations

### Key Results

- **14,328,942** records across seven related tables.
- **7** relational e-commerce tables loaded into SQLite.
- **1** AI agent connected to a SQL execution tool.
- Successfully tested customer, order and spending analysis queries.

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Qwen2.5-6E56CF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyArrow-3775A9?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/uv-6C47FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

---

<a id="enterprise-rag-platform"></a>
## 🤖 2. Enterprise RAG Platform | AI Engineering

**[Explore the Project on GitHub](https://github.com/nandhujay91/enterprise-rag-platform)**

An end-to-end Retrieval-Augmented Generation (RAG) platform that uses hybrid search, vector databases and Large Language Models to answer questions from business documents. The initial use case focuses on Amazon UK customer support, with an architecture designed for reuse across business domains.

### What It Solves

- Finds relevant information across customer support documents.
- Answers questions about refunds, returns, delivery, orders and payments.
- Reduces manual document searching.
- Provides answers grounded in retrieved document content.
- Supports measurable retrieval quality evaluation.

### My Role

- Designed and developed the end-to-end RAG pipeline using Python.
- Implemented document ingestion, text extraction and metadata preservation.
- Developed configurable text chunking and embedding generation.
- Integrated PostgreSQL and pgvector for vector storage.
- Implemented hybrid retrieval using semantic search and PostgreSQL full-text search.
- Applied Reciprocal Rank Fusion (RRF) and relevance filtering.
- Integrated a local LLM using Ollama and Qwen2.5.
- Developed a FastAPI service for question answering.
- Implemented retrieval evaluation using Precision@K and Recall@K.
- Added automated testing and structured logging.

### Key Features

- Document Ingestion and Processing
- Recursive Text Chunking
- Semantic Embeddings
- PostgreSQL and pgvector
- Hybrid Search
- Reciprocal Rank Fusion (RRF)
- Intent-Based Retrieval
- Relevance Filtering
- LLM-Powered Question Answering
- FastAPI REST API
- Retrieval Evaluation
- Automated Testing with Pytest

### Key Results

- **7** Amazon UK customer-support documents ingested.
- **25** document chunks generated and indexed.
- **76.67%** Precision@5.
- **93.33%** Recall@5.
- **6** manually labelled evaluation questions.
- Complete automated test suite passed.

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Sentence_Transformers-FFB000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Qwen2.5-6E56CF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/BeautifulSoup-4B8BBE?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/Structlog-444444?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/uv-6C47FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

---

<a id="fraud-detection"></a>
## 💳 3. Real-Time Fraud Detection & MLOps Pipeline

**[Explore the Project on GitHub](https://github.com/nandhujay91/real-time-fraud-detection-mlops)**

An end-to-end fraud detection system that identifies potentially fraudulent credit card transactions using machine learning, real-time API inference, continuous monitoring and controlled model retraining workflows.

### What It Solves

- Detects potentially fraudulent transactions using machine learning.
- Generates fraud risk scores for incoming transactions.
- Identifies changes in transaction data using PSI-based drift detection.
- Tracks model performance using confirmed transaction outcomes.
- Evaluates retraining eligibility and supports controlled candidate model training.

### My Role

- Developed and compared Logistic Regression, Random Forest and XGBoost classification models.
- Selected a balanced Random Forest model based on precision, recall and PR-AUC.
- Built a FastAPI prediction service with PostgreSQL transaction and prediction persistence.
- Implemented PSI-based data drift detection and model performance monitoring.
- Developed retraining eligibility checks and candidate model evaluation workflows.
- Containerised the application using Docker Compose.
- Integrated Prometheus metrics and Grafana monitoring.
- Implemented automated testing using Pytest.

### Key Features

- Imbalanced Fraud Classification
- Random Forest, Logistic Regression and XGBoost
- Fraud Risk Scoring
- Chronological Train, Validation and Test Splitting
- FastAPI REST API
- PostgreSQL Data Persistence
- PSI-Based Data Drift Detection
- Model Performance Monitoring
- Transaction Feedback Collection
- Retraining Eligibility Assessment
- Candidate Model Training and Evaluation
- Prometheus Metrics
- Grafana Monitoring
- Docker Compose Deployment
- Automated Testing with Pytest

### Key Results

- **284,807** transactions analysed.
- **75%** fraud recall on the chronological hold-out test set.
- **78%** precision on the chronological hold-out test set.
- **0.7647** F1-score on the chronological hold-out test set.
- **0.7787** PR-AUC on the chronological hold-out test set.

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-2E8B57?style=for-the-badge&logo=xgboost&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/uv-6C47FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

---

<a id="diabetes-readmission"></a>
## 🏥 4. Diabetes 30-Day Hospital Readmission Prediction

**[Explore the Project on GitHub](https://github.com/nandhujay91/diabetes-30-day-readmission-prediction)**

An end-to-end healthcare machine learning project that predicts the probability of hospital readmission within 30 days for patients with diabetes using historical hospital encounter data.

### What It Solves

- Identifies patients with a higher likelihood of hospital readmission.
- Supports data-driven discharge planning and follow-up prioritization.
- Analyses clinical, medication, diagnosis, admission and hospital-stay information.
- Evaluates model performance, calibration and fairness across patient groups.

### My Role

- Developed an end-to-end machine learning pipeline using Python.
- Performed data cleaning, quality assessment and exploratory data analysis.
- Engineered 27 features for healthcare readmission prediction.
- Implemented patient-level train/test splitting to prevent data leakage.
- Evaluated Logistic Regression, Random Forest, XGBoost and LightGBM.
- Performed hyperparameter tuning and selected the LightGBM model.
- Implemented SHAP-based model explainability and fairness evaluation.
- Evaluated prediction calibration and classification performance.
- Developed a FastAPI REST API for model inference.
- Implemented automated testing and code quality checks.

### Key Features

- Healthcare Data Quality Assessment
- Exploratory Data Analysis
- Patient-Level Data Splitting
- Clinical Feature Engineering
- Logistic Regression, Random Forest, XGBoost and LightGBM
- Group-Aware Cross-Validation
- Hyperparameter Optimization
- SHAP Explainability
- Model Calibration
- Fairness Evaluation
- FastAPI Prediction Service
- Automated Testing with Pytest
- Code Quality with Ruff

### Key Results

- **100,114** eligible hospital encounters.
- **71,518** unique patients in the original dataset.
- **25** final model predictors.
- **0.6708** ROC-AUC.
- **0.2145** PR-AUC.
- **0.3935** recall at the analytical threshold of 0.15.

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/LightGBM-2E8B57?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SHAP-6A5ACD?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/uv-6C47FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

---

<a id="customer-churn"></a>
## 📉 5. Customer Churn Prediction | Cost-Optimized MLOps Pipeline

**[Explore the Project on GitHub](https://github.com/nandhujay91/customer-churn-prediction)**

A production-style ML system that predicts telecom customer churn using cost-based decision thresholds tied to real business economics, not just accuracy.

### What It Solves

- Predicts which customers are likely to churn, so retention teams can act before it's too late.
- Optimizes the decision threshold based on the actual cost of a missed churner versus an unnecessary retention offer.
- Detects data drift automatically, flagging when incoming customer data no longer matches training data.

### My Role

- Built the full pipeline: data cleaning, feature engineering, model training and inference.
- Implemented cost-based threshold optimization comparing Logistic Regression and XGBoost.
- Added MLflow experiment tracking, input validation and statistical drift monitoring.
- Developed a FastAPI serving layer with interactive docs and structured error handling.
- Containerized with a 3-stage, test-gated Docker build using a Chainguard minimal-CVE base image.
- Set up GitHub Actions CI/CD and pre-commit hooks.

### Key Features

- Cost-Optimal Threshold Tuning
- Logistic Regression & XGBoost Comparison
- MLflow Experiment Tracking
- FastAPI REST API
- Statistical Drift Detection
- Input Data Validation
- 3-Stage Docker Build
- GitHub Actions CI/CD

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-2E8B57?style=for-the-badge&logo=xgboost&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
</p>

---

<a id="sales-analytics"></a>
## 📊 6. Sales Analytics | dbt & Power BI

**[Explore the Project on GitHub](https://github.com/nandhujay91/sales-analytics-dbt-powerbi)**

An end-to-end analytics engineering project that transforms raw e-commerce data into business insights using PostgreSQL, dbt and Power BI with automated testing and CI/CD.

### What It Solves

- Converts raw sales data into analytics-ready datasets.
- Tracks revenue, orders, sellers and product performance.
- Provides interactive dashboards for business decision-making.
- Ensures reliable and maintainable data pipelines.

### My Role

- Designed PostgreSQL schemas and SQL transformations.
- Built dbt staging and mart models with macros, tests, snapshots and incremental models.
- Developed Power BI dashboards for KPI monitoring and sales analysis.
- Integrated GitHub Actions CI/CD and generated dbt documentation.

### Key Features

- PostgreSQL Data Warehouse
- SQL Transformations
- dbt Models
- Generic Tests
- Macros
- Incremental Models
- Snapshots
- Exposures
- dbt Documentation & Lineage
- Power BI Dashboard
- GitHub Actions CI/CD

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white"/>
  <img src="https://img.shields.io/badge/CI/CD-239120?style=for-the-badge"/>
</p>

---

<a id="housing-ml"></a>
## 🏠 7. Housing Price Prediction | End-to-End ML Project

**[Explore the Project on GitHub](https://github.com/nandhujay91/Regression_ML_EndtoEnd)**

A production-ready machine learning system for housing price prediction built with modular pipelines, APIs, dashboards, Docker and cloud deployment.

### What It Solves

- Predicts housing prices using machine learning.
- Provides both API and dashboard interfaces.
- Supports reproducible training and inference.
- Enables scalable deployment.

### My Role

- Designed modular ML pipelines.
- Built feature engineering and training pipelines.
- Implemented Optuna hyperparameter tuning.
- Added MLflow experiment tracking.
- Developed FastAPI backend.
- Built Streamlit dashboard.
- Containerized services using Docker.
- Integrated CI/CD workflow and AWS deployment.

### Key Features

- XGBoost Regression
- Feature Engineering Pipeline
- Hyperparameter Tuning (Optuna)
- MLflow Experiment Tracking
- FastAPI REST API
- Streamlit Dashboard
- Docker Containers
- AWS Deployment
- GitHub Actions CI/CD

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-FF6600?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Optuna-5C4EE5?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white"/>
</p>

---

<a id="biosignal-classification"></a>
## 🔬 8. Biosignal Classification System | Edge AI

**[Explore the Project on GitHub](https://github.com/nandhujay91/biosignal-classification-edge-ai)**

A real-time biosignal processing system designed to classify patient conditions using machine learning and Edge AI.

### What It Solves

- Enables real-time health signal analysis.
- Detects anomalies using dynamic baselines and ML models.
- Supports continuous learning through retraining.

### My Role

- Designed the end-to-end pipeline (.bin → CSV → features → inference).
- Implemented dynamic baselines and feature engineering.
- Built the inference system using TensorFlow Lite.
- Integrated drift detection and retraining pipeline.

### Key Features

- Real-Time Inference Pipeline
- Drift Detection and Automated Retraining
- Edge Deployment Using TensorFlow Lite
- Robust Handling of Edge-Case Scenarios

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/TFLite-FF6F00?style=for-the-badge"/>
</p>

---

<a id="stroke-prediction"></a>
## 🚑 9. Production-Grade Real-Time Stroke Risk Prediction System | MLOps, Airflow & Monitoring

**[Explore the Project on GitHub](https://github.com/nandhujay91/Production-Grade-Real-Time-Stroke-Risk-Prediction-System-with-MLOps-Airflow-and-Monitoring)**

An end-to-end ML system for predicting stroke risk using real-time APIs, scheduling, validation and monitoring.

### What It Solves

- Predicts stroke risk based on health metrics.
- Enables real-time and batch predictions.
- Ensures data quality via validation pipelines.
- Supports scalable ML deployment.

### My Role

- Built the end-to-end pipeline (input → API → model → DB → monitoring).
- Developed FastAPI backend and Streamlit UI.
- Implemented Airflow pipelines and data validation.
- Integrated monitoring dashboards.

### Key Features

- Real-Time Prediction API
- Batch Prediction via CSV
- Airflow Orchestration
- Data Validation (Great Expectations)
- PostgreSQL Storage
- Grafana Monitoring

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
</p>

---

<a id="metro-navigation"></a>
## 🚇 10. Metro Navigation System

**[Explore the Project on GitHub](https://github.com/nandhujay91/Metro_navigation_system)**

A multi-database system designed to efficiently manage metro navigation and route optimization.

### What It Solves

- Finds the shortest path between stations.
- Provides structured metro navigation data.
- Enables fast and efficient route queries.

### My Role

- Designed the system using multiple NoSQL databases.
- Implemented graph-based route computation.
- Built APIs for data handling and queries.

### Key Features

- MongoDB for structured station data.
- Neo4j for graph-based traversal.
- Redis for caching and fast lookup.
- Real-Time Route Computation.

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
</p>

---

<a id="blood-cancer"></a>
## 🧬 11. AI-Driven Blood Cancer Detection

**[Explore the Project on GitHub](https://github.com/nandhujay91/Blood_cancer_CNN)**

A deep learning-based system for classifying blood cell images using Convolutional Neural Networks.

### What It Solves

- Automates medical image classification.
- Assists in early detection through image analysis.
- Reduces manual diagnostic effort.

### My Role

- Built a CNN model for classification.
- Performed preprocessing and augmentation.
- Evaluated and improved model performance.

### Key Features

- CNN-Based Image Classification
- Image Preprocessing Pipeline
- Model Evaluation and Optimization
- Scalable ML Approach

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Keras-FF0000?style=for-the-badge&logo=keras&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
</p>

---

<a id="inventory-intelligence"></a>
## 📦 12. Inventory ABC-XYZ Intelligence

**[Explore the Project on GitHub](https://github.com/nandhujay91/Inventory-ABCXYZ-Intelligence)**

An end-to-end supply chain analytics and inventory decision-support system that transforms transactional data into SKU-level inventory intelligence using ABC classification, XYZ demand variability analysis, inventory risk assessment, replenishment strategies, safety stock, reorder points and interactive analytics.

### What It Solves

- Identifies high-value and high-priority inventory.
- Classifies SKUs using ABC revenue contribution.
- Classifies demand variability using XYZ analysis.
- Combines ABC and XYZ into a 9-segment inventory matrix.
- Calculates safety stock and reorder points.
- Identifies Critical and High-risk SKUs.
- Generates actionable inventory strategies.
- Provides interactive filtering and business insights.

### My Role

- Designed the end-to-end inventory analytics pipeline.
- Implemented SKU-level revenue and demand analysis.
- Developed ABC and XYZ classification logic.
- Built ABC-XYZ segmentation and inventory strategies.
- Implemented inventory risk scoring.
- Developed safety-stock and reorder-point calculations.
- Built interactive analytics and visualization layers.
- Developed the Streamlit inventory dashboard.
- Added automated validation with Pytest.
- Created business insights and segment-level recommendations.

### Key Features

- ABC Classification
- XYZ Classification
- ABC-XYZ Matrix
- Inventory Risk Assessment
- Safety Stock Calculation
- Reorder Point Calculation
- Inventory Strategy Engine
- Interactive Inventory Filtering
- KPI and Summary Layer
- Priority SKU Analysis
- Segment Recommendations
- CSV Export
- Streamlit Dashboard
- Automated Testing

### Key Results

- **3,941** analyzed SKUs.
- **996** Critical/High-risk SKUs.
- **272** Critical-risk SKUs.
- **724** High-risk SKUs.
- **746,483.96 units** calculated safety-stock exposure.
- **218** automated tests passed.

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/uv-6C47FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

---

## 📫 Let's Connect

- **GitHub:** [github.com/nandhujay91](https://github.com/nandhujay91)
- **Email:** [nandhujay91@gmail.com](mailto:nandhujay91@gmail.com)
- **LinkedIn:** Add your LinkedIn profile URL here.

---

<div align="center">
  <i>Building intelligent systems through Data Science, Machine Learning and AI.</i>
</div>

# 🧠 AI-Powered Complaint Classification System
### Bilingual (English/French) NLP for complaint routing and prioritisation in retail banking

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Transformers](https://img.shields.io/badge/Hugging%20Face-DistilBERT-yellow)
![FastAPI](https://img.shields.io/badge/FastAPI-Serving-009688)
![Docker](https://img.shields.io/badge/Docker-Containerised-2496ED)
![MLflow](https://img.shields.io/badge/MLflow-Tracking-0194E2)

---

## 📌 TL;DR

United Bank for Africa (UBA) in Douala, Cameroon, receives complaints in English, French and a mix of both. They come in through CRM logs, emails and call transcripts, and each one used to be read and routed by hand. I built an NLP system that classifies each complaint, flags urgent cases, and serves predictions through an API connected to the bank's CRM workflow.

- **Data:** 120,000+ bilingual complaints from three channels
- **Best model:** fine-tuned **DistilBERT**, with **89% accuracy** and **86% macro recall**. That's 11 points more accurate than the TF-IDF + Logistic Regression baseline, and 14 points better on macro recall.
- **Business impact:** complaint routing time went from **48 hours to under 2 hours**, and SLA compliance rose by **35%**.
- **Delivery:** Great Expectations data validation, MLflow experiment tracking, and a Dockerised FastAPI service

---

## 💼 Business Problem

A bank's complaint queue is both an operational cost and a risk signal. At UBA Cameroon:

| Pain point | Business consequence |
|---|---|
| Complaints arrive in English, French and mixed language | Rule-based or monolingual tools miss or misroute a large share |
| Manual triage of high volumes of free text | Up to 48 hours before a complaint reaches the right team |
| No consistent prioritisation | Urgent and high-risk cases (fraud, blocked funds) wait in the same queue as routine requests |
| No structured view of recurring issues | Management can't see which products or processes generate the most dissatisfaction |

The result was missed SLAs, slower handling of high-risk complaints, and lower customer satisfaction.

## ✅ Solution

One pipeline that turns raw complaints into three things:

1. **Routing:** which product or issue category the complaint belongs to, so it goes straight to the right team
2. **Priority:** an urgency flag, so high-risk complaints jump the queue
3. **Insight:** recurring complaint themes (topic modelling) and dissatisfaction levels (sentiment), for management reporting

```
Raw complaints (CRM · Email · Call transcripts)
        ↓
Data validation (Great Expectations)
        ↓
Text pipeline: cleaning · tokenisation · lemmatisation · language normalisation
        ↓
Classification (fine-tuned DistilBERT)   →   urgency flag
        ↓
Topic modelling (LDA) + sentiment analysis   →   insight reporting
        ↓
FastAPI endpoint (Docker)   →   CRM integration
```

---

## 📊 Results

**Model comparison on the held-out test set**

| Model | Features | Accuracy | Macro recall |
|---|---|---|---|
| Logistic Regression | TF-IDF | 78% | 72% |
| SVM | TF-IDF | 81% | 76% |
| BiLSTM | Word embeddings | 83% | 79% |
| **DistilBERT (fine-tuned)** | Contextual transformer embeddings | **89%** | **86%** |

**Why macro recall is the deciding metric:** complaint categories are imbalanced, and the rare categories (such as fraud or account blocking) are often the most critical. Accuracy can look strong while rare classes are missed. Macro recall weights every category equally, so it shows whether the model catches the important minority cases.

**Business impact**

| KPI | Before | After |
|---|---|---|
| Complaint routing time | ~48 hours | **< 2 hours** |
| SLA compliance | Baseline | **+35%** |

## 🔍 Key Findings

1. **Context beats keywords in bilingual text.** Each step up in language understanding improved results: TF-IDF, then static embeddings, then transformer embeddings. The biggest jump (+6 accuracy points from BiLSTM to DistilBERT) came from contextual embeddings, which handle code-switching and different phrasings of the same issue.
2. **Most of the gain was on the hard classes.** Macro recall rose 14 points from the baseline, more than the 11-point rise in accuracy. The transformer mainly improved the rare, high-stakes categories that simple models miss.
3. **A strong baseline still matters.** TF-IDF + Logistic Regression reached 78% at a fraction of the cost. It's a credible fallback, and it sets the bar that justifies the extra cost of a transformer.
4. **Data quality was as important as the model.** Noisy transcripts, inconsistent historical labels and class imbalance needed validation, cleaning and resampling or class weighting before any model could be trusted.
5. **Classification alone isn't enough.** Routing saves time, but topic modelling and sentiment show *why* customers complain. That turns a cost-saving tool into a source of product and process insight.

## 💡 Business Recommendations

- **Automate first-line routing, but keep a human in the loop.** Send low-confidence predictions and urgent flags to a reviewer, and feed their corrections back as new training labels.
- **Run a weekly complaint-theme report.** Share LDA topics and sentiment trends with product and operations owners, so recurring problems are fixed at the source and not just handled faster.
- **Track SLAs by category.** Fast routing only matters if downstream teams keep up. Watch resolution times for the highest-risk categories.
- **Monitor for drift.** New products, fee changes or incidents change how customers write complaints. Retrain on a schedule and alert when the category mix or model confidence shifts.

---

## 🧠 Methodology

### Data engineering
- Ingested 120,000+ complaints from CRM logs, emails and call transcripts
- Fields: complaint narrative, product and issue category, timestamp, channel
- Validated incoming data with Great Expectations (schema, missing values, allowed categories) before training and inference

### Text preprocessing
- Cleaning, tokenisation, stop-word removal and lemmatisation for the classical models (NLTK / spaCy)
- Language normalisation for English, French and mixed-language text
- Raw text with the transformer's own tokeniser for DistilBERT

### Modelling
- **Baselines:** Logistic Regression, Naive Bayes, SVM and Random Forest on TF-IDF features
- **Deep learning:** a BiLSTM on word embeddings, and DistilBERT fine-tuned with Hugging Face Transformers (PyTorch)
- **Class imbalance:** resampling and class weighting
- **Tracking:** experiments, parameters and metrics logged in MLflow

### Insight layer
- **Topic modelling:** LDA to surface hidden complaint themes
- **Sentiment analysis:** TextBlob polarity to measure dissatisfaction and support urgency scoring

### Serving
- FastAPI inference endpoint, containerised with Docker, connected to the CRM workflow

## ⚠️ Challenges & How They Were Handled

| Challenge | Approach |
|---|---|
| English, French and code-switched text | Transformer embeddings and language normalisation |
| Noisy call transcripts and emails | Preprocessing pipeline and Great Expectations checks |
| Imbalanced categories | Resampling, class weighting, macro recall as the main metric |
| Inconsistent historical labels | Label cleaning and consolidation before training |

## 🚧 Limitations & Next Steps

- **Sentiment in French:** TextBlob is built for English, so sentiment scores on French text are less reliable. Next step: a multilingual sentiment model (for example, XLM-RoBERTa).
- **Base model:** compare DistilBERT with multilingual encoders (mBERT, XLM-R, CamemBERT for French) on the same test set
- **Explainability:** add token-level SHAP explanations to the API response, so agents can see why a complaint was flagged
- **Monitoring:** automated drift detection on input text and prediction confidence, with retraining triggers

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data | Python, pandas, NumPy, Great Expectations |
| NLP | NLTK, spaCy, scikit-learn (TF-IDF), Hugging Face Transformers, PyTorch |
| Insight | Gensim / scikit-learn LDA, TextBlob |
| MLOps & serving | MLflow, FastAPI, Docker |

> **Note on code and data:** the complaint data belongs to the client and is confidential, so it is not included in this repository. This repository documents the system design, methodology and results.

---

## 👤 Author

**Langsi Ambe Revelation** · Data Scientist · MSc Statistics & Data Science (Hasselt University)
[LinkedIn](https://www.linkedin.com/in/langsi-ambe97) · [GitHub](https://github.com/Langsi97)

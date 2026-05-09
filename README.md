# 🏷️ Custom NER System — Job Posting Entity Extractor

> A domain-specific Named Entity Recognition system trained on job postings to extract Skills, Job Titles, and Companies — fine-tuned BERT vs. spaCy baseline, deployed on HuggingFace Spaces.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-yellow)
![spaCy](https://img.shields.io/badge/NLP-spaCy-09A3D5)
![Gradio](https://img.shields.io/badge/Demo-Gradio-orange)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

---

## 📌 Project Overview

This project builds a custom Named Entity Recognition (NER) pipeline that identifies domain-specific entities in job posting text — a domain where general-purpose NER models struggle significantly.

The goal is to demonstrate:
- How to annotate your own training data from scratch
- The difference between rule-based, statistical, and transformer-based NER
- Domain adaptation — fine-tuning models for a specific industry
- A fully interactive public demo deployed on HuggingFace Spaces

**Domain:** Job Postings

**Entities Extracted:**

| Entity | Description | Example |
|---|---|---|
| `SKILL` | Technical or soft skills | Python, Machine Learning, Communication |
| `JOB_TITLE` | Role or position names | Data Scientist, NLP Engineer, ML Lead |
| `COMPANY` | Organization names | Google, OpenAI, Microsoft |

---

## 🏗️ Project Structure

```
nlp-ner-system/
├── data/
│   ├── raw/              ← raw job postings text
│   └── annotated/        ← labeled data from Label Studio
├── notebooks/
│   ├── 01_eda.ipynb      ← data exploration
│   ├── 02_spacy_baseline.ipynb   ← spaCy NER baseline
│   └── 03_bert_finetuning.ipynb  ← BERT token classification
├── src/
│   ├── __init__.py
│   ├── preprocess.py     ← text cleaning & data preparation
│   ├── train_spacy.py    ← spaCy baseline training
│   ├── train_bert.py     ← BERT fine-tuning
│   └── evaluate.py       ← metrics & evaluation utilities
├── api/
│   └── app.py            ← Gradio demo for HuggingFace Spaces
├── models/               ← saved model checkpoints (gitignored)
├── requirements.txt
└── README.md
```

---

## 🔬 Approach

### Step 1 — Data Collection & Annotation
Collect real job posting text and manually annotate ~300 examples using **Label Studio** — a free open-source annotation tool. This teaches where real-world NLP training data comes from.

### Step 2 — spaCy Baseline
Train a spaCy NER model using both rule-based matching and statistical learning. Fast, lightweight, and production-friendly.

### Step 3 — BERT Fine-tuning
Fine-tune `bert-base-uncased` for token classification using HuggingFace `transformers`. Treats NER as a per-token classification problem using the **BIO tagging scheme**.

### Step 4 — Deployment
Deploy an interactive demo on **HuggingFace Spaces** using Gradio — anyone can paste a job posting and see entities highlighted in real time.

---

## 📊 Results

| Model | Precision | Recall | F1 Score |
|---|---|---|---|
| spaCy Baseline | — | — | — |
| BERT (fine-tuned) | — | — | — |

> Results will be updated as experiments are completed.

---

## 🚀 Quickstart

### 1. Clone the repo
```bash
git clone https://github.com/AbrhamTesf/nlp-ner-system.git
cd nlp-ner-system
```

### 2. Set up environment
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m spacy download en_core_web_trf
```

### 3. Run spaCy baseline
```bash
python src/train_spacy.py
```

### 4. Fine-tune BERT
```bash
python src/train_bert.py
```

### 5. Launch Gradio demo locally
```bash
python api/app.py
```

---

## 🌐 Live Demo

> Live demo will be available when I finish 
<!-- 👉 [Try it on HuggingFace Spaces](https://huggingface.co/spaces/AbrhamTesf/nlp-ner-system) -->

Paste any job posting text and see entities extracted in real time!

---

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Language | Python 3.11 |
| NER Baseline | spaCy |
| Transformer | BERT (HuggingFace) |
| Annotation | Label Studio |
| Demo | Gradio |
| Deployment | HuggingFace Spaces |
| Experiment Tracking | Weights & Biases |

---

## 💡 Why Job Postings?

General-purpose NER models (trained on news articles) perform poorly on job postings because:
- Technical skills like `PyTorch` or `RAG` are not in standard NER training data
- Job titles vary wildly (`Senior MLOps Engineer` vs `ML Lead`)
- Company names in job postings are often abbreviated or informal

This makes it a perfect domain adaptation challenge.

---

## 📚 Key Learnings

> This section will be filled in as the project progresses.

- How BIO tagging works for token-level classification
- Why domain adaptation matters in real NLP systems
- Trade-offs between spaCy (fast) and BERT (accurate)
- How to build and annotate your own NLP dataset

---

## 🗺️ Roadmap

- [x] Project setup & structure
- [ ] Data collection & exploration
- [ ] Data annotation with Label Studio
- [ ] spaCy baseline NER model
- [ ] BERT fine-tuning for token classification
- [ ] Gradio demo deployment on HuggingFace Spaces
- [ ] Final results & write-up

---

## 👤 Author

**Your Name**
[GitHub](https://github.com/AbrhamTesf) • [LinkedIn](https://linkedin.com/in/abrham-tadesse-1663771bb)

---

## 📄 License

MIT License — feel free to use this as a reference for your own projects.

# 🛍️ Amazon Electronics Recommendation System

---

## 🎯 Overview

The system processes 6.7 million Amazon Electronics reviews and converts them into smart product profiles for 31,100 products. Each profile contains an AI-generated summary of what reviewers are saying, an overall sentiment score, and aspect-level scores like battery life, sound quality, and durability.
When a user searches for a product, the system runs a hybrid search that combines keyword matching and semantic understanding to find the most relevant products. A cross-encoder reranker then fine-tunes the ranking. The user sees the top products along with their summaries, sentiment scores, and aspect breakdowns — essentially distilling thousands of reviews into actionable insights in seconds.

---

## ✨ Features

### 🔍 **Smart Search**
- **Hybrid retrieval** combining keyword (BM25) and semantic (dense embeddings) search
- **BGE-Reranker** for optimal result ranking
- **Multi-level caching** for sub-second response times

### 📊 **Rich Product Insights**
- **Sentiment analysis** on aggregated reviews
- **Aspect-based** feature extraction (battery, sound quality, durability, etc.)
- **Abstractive summaries** generated via Pegasus transformer

### ⚡ **Performance**
- **NDCG@10**: 0.854
- **Recall@10**: 1.0
- **Average latency**: <500ms (cached), <3s (uncached)

### 📈 **Monitoring**
- Real-time query analytics
- Latency breakdown visualization
- Cache hit rate tracking

---

## 🏗️ Architecture

```
User Query
    ↓
Streamlit UI (Cloud Run / Streamlit Cloud)
    ↓
FastAPI Backend (VM / Cloud Run)
    ↓
┌─────────────┬──────────────┬───────────────┐
│ BM25 Search │ Dense Search │ Cache Layer   │
│  (Keyword)  │  (Semantic)  │  (In-Memory)  │
└─────────────┴──────────────┴───────────────┘
    ↓
Hybrid Fusion (α=0.65)
    ↓
BGE Cross-Encoder Reranker
    ↓
Ranked Results (Top-K)
```

**Data Pipeline:**
```
Raw Reviews (6.7M)
    ↓
Preprocessing & Grouping
    ↓
Abstractive Summarization (Pegasus + SageMaker)
    ↓
Sentiment Analysis (RoBERTa)
    ↓
Aspect Extraction (Zero-shot NLI)
    ↓
Vector Embeddings (BGE-small-en-v1.5)
    ↓
Qdrant Vector Database
```

---

## 📊 Dataset

### **Source**
- **Amazon Electronics Reviews Dataset**
- **6,739,590** total reviews
- **31,100** products (filtered: ≥5 reviews each)
- **Time range**: 1999-2017

### **Processing Pipeline**

1. **Preprocessing**
   - Text cleaning (lowercasing, HTML removal, special chars)
   - Review grouping by product_id
   - Filtering products with <5 reviews

2. **Abstractive Summarization**
   - Model: `google/pegasus-cnn_dailymail`
   - Hardware: AWS SageMaker `ml.g5.12xlarge` (4x A10G GPUs)
   - Chunking strategy: 300 tokens per chunk
   - Batch size: 40 products, 12 chunks per batch

3. **Sentiment Analysis**
   - Model: `cardiffnlp/twitter-roberta-base-sentiment`
   - 3-class classification: Negative, Neutral, Positive
   - Sentiment scores normalized 0-1

4. **Aspect Extraction**
   - Zero-shot classification for 10+ aspects
   - Per-aspect sentiment scoring
   - Top 5 aspects per product

5. **Metadata Integration**
   - Product titles, brands, categories
   - Sales rank, pricing
   - Related products
--- 

## 🛠️ Tech Stack

### **Backend**
- **FastAPI** - REST API framework
- **Qdrant** - Vector database (cloud-hosted)
- **BM25-Okapi** - Keyword search
- **FastEmbed** - BGE embeddings
- **Sentence Transformers** - BGE reranker

### **Frontend**
- **Streamlit** - Interactive UI

### **ML Models**
- **BGE-small-en-v1.5** - Dense embeddings (384 dim)
- **BGE-reranker-base** - Cross-encoder reranking
- **Pegasus** - Abstractive summarization
- **RoBERTa** - Sentiment analysis

### **Infrastructure**
- **Google Cloud VM** - API hosting (e2-medium)
- **Qdrant Cloud** - Vector database
- **Google Cloud Storage** - Cache files (BM25 index, mappings)
- **AWS SageMaker** - GPU processing jobs

### **Data Processing**
- **Polars** - High-performance dataframes
- **PyTorch** - Deep learning framework
- **Accelerate** - Multi-GPU training

---


## 📂 Project Structure

```
├── api/              # FastAPI backend
├── ui/               # Streamlit frontend
├── monitoring/       # Analytics dashboard
├── models/           # Search engine & ML models
├── scripts/          # Utility scripts
├── data/             # Evaluation data
├── notebooks/        # Data processing (Jupyter)
├── sagemaker/        # AWS processing jobs
├── src/              # Core functions
└── deployment/       # Deployment configs
```

---


## 📸 Screenshots

### Search Interface
![Search UI](docs/screenshots/search_ui.png)


---


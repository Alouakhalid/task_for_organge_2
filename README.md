<p align="center">
  <img src="https://img.shields.io/badge/Hackathon-AI%20Clinical%20Decision%20Support-6366f1?style=for-the-badge&logo=medscape&logoColor=white" alt="Hackathon">
  <img src="https://img.shields.io/badge/Day%201%20%26%202-Complete-10b981?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Status">
  <img src="https://img.shields.io/badge/Python-3.10+-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/LangChain-0.2+-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/ChromaDB-Vector%20Store-FF6F00?style=for-the-badge" alt="ChromaDB">
  <img src="https://img.shields.io/badge/Embeddings-MiniLM--L6--v2-blueviolet?style=for-the-badge" alt="Embeddings">
</p>

<h1 align="center">🏥 Clinical RAG Retrieval Engine & Optimization Pipeline</h1>

<p align="center">
  <strong>A Production-Grade, Citation-Anchored Clinical Retrieval System for WHO Hypertension Guidelines</strong><br>
  Built for the <em>AI Clinical Decision Support Lite Hackathon</em> (Days 1 & 2)
</p>

<p align="center">
  <a href="#-key-results--ablation-benchmarks">View Benchmarks</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-evaluation-framework">Evaluation Suite</a> •
  <a href="#-interactive-dashboard">HTML Dashboard</a>
</p>

---

## 📖 Executive Summary

In high-stakes clinical decision support, large language models cannot be trusted to generate medical recommendations from parametric memory alone due to the risk of halluciantions. This repository implements an end-to-end **Retrieval-Augmented Generation (RAG) engine** engineered specifically for WHO clinical practice guidelines.

### Day 1 & Day 2 Milestone Accomplishments:
* **PDF Ingestion & Metadata Stamping (`ingest.py`)**: Structure-preserving PDF loading that locks document provenance (`document_name`, `page_number`, `chunk_id`) to every chunk.
* **Vector Indexing (`chroma_db`)**: Local, high-performance ChromaDB vector store backed by HuggingFace sentence transformer embeddings.
* **Ablation & Model Benchmarking**: Systematic comparison across 3 embedding models (`all-MiniLM-L6-v2`, `BAAI/bge-small-en-v1.5`, `all-mpnet-base-v2`) and 3 chunking configurations (Small, Balanced, Large).
* **Clinical Evaluation Suite (`eval/Day2_Evaluation_Test_Set.csv`)**: 15 clinical questions (14 scored + 1 out-of-scope control question) measuring `Precision@k`.
* **Interactive Results Dashboard (`eval/results_dashboard.html`)**: A dark-mode, glassmorphism visual dashboard rendering benchmark matrices, precision distribution charts, and question-level retrieval hits.

---

## 🏗 System Architecture

```mermaid
flowchart TD
    subgraph INGESTION["1. Document Ingestion Pipeline (ingest.py)"]
        PDF1["WHO Hypertension Guideline (61 pgs)"]
        PDF2["WHO Summary Guideline (13 pgs)"]
        PARSE["PyPDFLoader<br/>Metadata Stamping<br/>(doc_name, page_num)"]
        CHUNK["Section-Aware Chunking<br/>RecursiveCharacterTextSplitter<br/>(300 tokens / 50 overlap)"]
        
        PDF1 --> PARSE
        PDF2 --> PARSE
        PARSE --> CHUNK
    end

    subgraph VECTORSTORE["2. Vector Store & Embeddings (config.py)"]
        EMBED["HuggingFace Embeddings<br/>(all-MiniLM-L6-v2 / 384-dim)"]
        CHROMA[("ChromaDB Persistent Store<br/>(chroma_db/)")]
        
        CHUNK --> EMBED --> CHROMA
    end

    subgraph RETRIEVAL["3. Clinical Query Engine (query.py)"]
        Q_IN["Clinical Question"]
        SEARCH["similarity_search_with_relevance_scores(k=3)"]
        RANKED["Ranked Chunks + Cosine Scores + Page Provenance"]
        
        Q_IN --> SEARCH
        CHROMA --> SEARCH
        SEARCH --> RANKED
    end

    subgraph EVALUATION["4. Evaluation & Dashboard (eval/)"]
        CSV["15 Clinical Test Questions"]
        METRICS["Precision@k Metric Calculator"]
        DASHBOARD["Interactive HTML Dashboard<br/>(results_dashboard.html)"]
        
        RANKED --> METRICS
        CSV --> METRICS
        METRICS --> DASHBOARD
    end
```

---

## 📊 Key Results & Ablation Benchmarks

We conducted extensive ablation testing across multiple embedding models and chunk sizes to identify the configuration that maximizes retrieval accuracy on exact clinical thresholds (e.g., blood pressure cutoffs, drug contraindications).

### 1. Embedding Model & Chunk Size Ablation Matrix

| Model | Chunk Strategy | Target Size (chars) | Overlap | Index Build Time | Precision@3 | Perfect Hits (14 Scored) | Key Outcome / Finding |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---|
| **`all-MiniLM-L6-v2`** 🏆 | **Small (Winner)** | **1,200** (300 tok) | **200** | **1.2s** | **0.50** | **7 / 14** | **Best balance of exact medical keyword matching and speed.** |
| `all-MiniLM-L6-v2` | Large | 4,000 (1000 tok) | 800 | 1.0s | 0.35 | 4 / 14 | Context dilution; missed specific dosage numbers. |
| `BAAI/bge-small-en-v1.5` | Balanced | 1,600 (400 tok) | 200 | 2.4s | 0.38 | 3 / 14 | Overly semantic; drifted from exact threshold queries. |
| `BAAI/bge-small-en-v1.5` | Large | 6,400 (1600 tok) | 800 | 2.1s | 0.24 | 0 / 14 | Chunk length exceeded model token context window. |
| `all-mpnet-base-v2` | Medium | 1,200 (300 tok) | 200 | 4.8s | 0.31 | 2 / 14 | Slower embedding inference with semantic drift. |

> **Key Takeaway:** In clinical guideline RAG, smaller, focused chunks combined with lexically balanced embedding models outperform larger models. `all-MiniLM-L6-v2` preserved exact numerical cutoffs (e.g., `SBP >= 140 mmHg`) far better than heavy semantic models.

---

## 📁 Project Directory Structure

```
Day Two/Task/
├── 📄 config.py                              # Central pipeline hyperparameters & model definitions
├── 📄 ingest.py                              # PDF parsing, metadata stamping, & ChromaDB indexing
├── 📄 query.py                               # Query execution wrapper with similarity score ranking
├── 📓 Day1_Task1_Document_Ingestion.ipynb    # Executed Day 1 Notebook (Ingestion & Provenance)
├── 📦 requirements.txt                       # Python dependencies
├── 📖 README.md                              # Technical documentation
│
├── Data/                                     # Clinical source guidelines
│   ├── WHO_Hypertension_Guideline_2021.pdf   # 13-page summary guideline
│   └── Guideline for the pharmacological...pdf# 61-page full treatment guideline
│
├── chroma_db/                                # Persistent ChromaDB vector store directory
│
├── eval/                                     # Evaluation framework & benchmarking output
│   ├── Day2_Evaluation_Test_Set.csv          # 15 clinical question test set
│   ├── results_dashboard.html                # Interactive dark-mode HTML dashboard
│   ├── results.json                          # Raw evaluation outputs & precision metrics
│   └── benchmark_experiments.json            # Model ablation experiment logs
│
└── notebooks/                                # Day 2 Notebook suite
    └── Day2_Retrieval_Optimization.ipynb     # Executed Day 2 Notebook (Top-K, Ablation & P@k)
```

---

## ⚡ Quick Start

### 1. Prerequisites & Environment Setup

Ensure Python **3.10+** is installed:

```bash
# Navigate to the project folder
cd "Day Two/Task"

# Create a virtual environment
python3 -m venv venv
source venv/bin/activate  # On macOS/Linux

# Install dependencies
pip install -r requirements.txt
```

### 2. Run Document Ingestion

To build the vector database from the clinical guidelines in `Data/`:

```bash
python ingest.py
```

*Output:*
```
Loading Guideline for the pharmacological treatment of hypertension in adults.pdf ...
  -> 61 pages loaded
Loading WHO_Hypertension_Guideline_2021.pdf ...
  -> 13 pages loaded
Embedding 217 chunks using 'all-MiniLM-L6-v2' provider ...
Done. Index saved to chroma_db/
```

### 3. Query the Retrieval Engine

Execute test queries programmatically:

```bash
python query.py
```

Or via Python script:

```python
from query import load_index, retrieve

vectordb = load_index()
results = retrieve(vectordb, "What is the target blood pressure for a patient with CVD?", k=3)

for doc, score in results:
    print(f"Score: {score:.3f} | Page: {doc.metadata['page_number']} | Text: {doc.page_content[:100]}...")
```

---

## 🎨 Interactive Evaluation Dashboard

Launch the interactive results visualizer in any web browser:

```bash
open eval/results_dashboard.html
```

### Dashboard Features:
* **KPI Header**: Real-time display of Average Precision@3, Perfect Hits, Total Chunks, and Scored Questions.
* **Model Ablation Matrix**: Visual comparisons of `MiniLM` vs. `BGE` vs. `MPNet`.
* **Precision Distribution Chart**: Color-coded bar graph (Hit / Partial / Miss / Out-of-Scope) for all 15 clinical questions.
* **Question-Level Inspection Table**: Shows query, expected guideline page, retrieved score, and matched page.

---

## 🧪 Evaluation Methodology

Retrieval quality is quantified using **Precision@k** calculated over the 15-question clinical test suite:

$$\text{Precision@k} = \frac{\sum_{i=1}^{k} \mathbb{I}(\text{Retrieved Chunk } i \text{ Page} == \text{Expected Page})}{k}$$

### Test Set Breakdown (`eval/Day2_Evaluation_Test_Set.csv`):
* **14 Scored Questions**: Core clinical queries (e.g., first-line drug classes, pregnancy contraindications, follow-up intervals, task-sharing with nurses/pharmacists).
* **1 Out-of-Scope Control Question**: A non-hypertension query ("colorectal cancer screening interval") used to verify that the retrieval engine scores non-relevant content with low similarity (< 0.20).

---

## ⚙️ Hyperparameter Configuration (`config.py`)

All system settings are managed centrally in `config.py`:

```python
from pathlib import Path

DATA_DIR = Path(__file__).parent / "Data"
CHROMA_DIR = Path(__file__).parent / "chroma_db"

# Optimal parameters determined via Day 2 ablation experiments
CHUNK_SIZE = 300            # Target token chunk size (1200 characters)
CHUNK_OVERLAP = 50          # Overlap token count (200 characters)
EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"
```

---

## 🚀 Roadmap: Day 3 & Beyond

With a benchmarked and citation-anchored retrieval foundation established, the next stages will focus on **Constrained Clinical Generation**:

- [ ] **Prompt Engineering & System Constraints**: Restrict LLM answers strictly to retrieved context.
- [ ] **Citation Enforcement**: Require the LLM to output inline page citations `[Doc Name, Page X]`.
- [ ] **Refusal Protocol**: Force the LLM to return *"Information not available in guidelines"* when handling out-of-scope questions.
- [ ] **RAG Hallucination Guardrails**: Evaluate generation faithfulness using automated factual consistency checks.

---

<p align="center">
  <sub>Developed for the <strong>AI Clinical Decision Support Lite Hackathon</strong></sub><br>
  <sub>Clinical Guidelines Source: <em>WHO Guideline for the Pharmacological Treatment of Hypertension in Adults (2021)</em></sub>
</p>

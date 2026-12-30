<div align="center">

# Embedding Intelligence Workbench
### Embedding Model & Retrieval Evaluation Platform

Compare models. Evaluate retrieval. Optimize performance.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Retrieval](https://img.shields.io/badge/Information_Retrieval-6D28D9?style=for-the-badge)

</div>

---

## Overview
Embedding Intelligence Workbench is an evaluation project designed to compare text embedding models, retrieval strategies and ranking configurations across datasets. Its objective is to help engineers make informed decisions about semantic search systems by examining retrieval quality alongside computational efficiency.

## Problem Statement
Selecting an embedding model involves trade-offs between relevance, inference latency, memory consumption and vector storage requirements. A model that performs well on one dataset may not generalize to a different application. The workbench aims to provide a consistent experimental environment for comparing these trade-offs rather than relying on a single model score.

## Objectives
- Compare embedding models using identical datasets and evaluation protocols.
- Evaluate dense, sparse and hybrid retrieval strategies.
- Assess ranking improvements from reranking methods.
- Analyze quality, latency, throughput and storage trade-offs.
- Produce reproducible, exportable benchmark reports.

## Product Design
| Module | Purpose |
|---|---|
| 🧠 Embedding Model Registry | Configure and compare embedding models |
| 📐 Vector Configuration | Compare supported dimensions and numerical precision formats |
| 📁 Dataset Management | Select benchmark datasets or custom labeled data |
| 🔍 Dense Retrieval | Retrieve relevant documents through vector similarity |
| 🔤 Sparse Retrieval | Evaluate keyword-based ranking with BM25 |
| 🔀 Hybrid Retrieval | Combine dense and sparse retrieval rankings |
| 🎯 Reranking | Refine candidate document order using relevance scoring |
| 📊 Quality Evaluation | Measure Recall@K, Precision@K, MRR, MAP and NDCG |
| ⚡ Performance Benchmarking | Analyze latency, throughput, memory and storage |
| 📄 Benchmark Reporting | Compare experiments and export metric summaries |

## System Architecture
The proposed architecture combines a Streamlit interface and Python evaluation engine. Model adapters generate vector representations, retrieval components rank documents, and the evaluation layer compares predicted rankings against ground-truth relevance labels. Performance statistics and experiment configurations are aggregated for analysis and reporting.

```mermaid
flowchart TD
    U[ML Engineer or Researcher] --> I[Benchmark Dashboard]
    I --> C[Experiment Configuration]
    C --> D[Dataset and Relevance Labels]
    C --> M[Embedding Model Selection]
    M --> E[Embedding Generation]
    D --> R[Retrieval Engine]
    E --> R
    R --> H[Dense / BM25 / Hybrid Ranking]
    H --> RR[Optional Reranker]
    RR --> Q[Quality Evaluation]
    D --> Q
    R --> P[Performance Measurement]
    Q --> B[Benchmark Report]
    P --> B
    B --> I
```

## Benchmark Workflow
1. Select a dataset containing queries, documents and relevance labels.
2. Choose two or more embedding models and supported configurations.
3. Generate embeddings using consistent model-specific preprocessing.
4. Rank documents for each query using the selected retrieval strategy.
5. Evaluate rankings against the dataset's relevance labels.
6. Measure latency, throughput, memory and vector storage under comparable conditions.
7. Compare results, examine retrieval failures and export experiment reports.

## Evaluation Metrics
| Metric | Meaning |
|---|---|
| Recall@K | Proportion of relevant documents retrieved within the top K results |
| Precision@K | Proportion of the top K retrieved documents that are relevant |
| MRR | Mean reciprocal rank of the first relevant retrieved result |
| MAP | Mean average precision across queries |
| NDCG@K | Ranking quality with greater weight given to relevant results near the top |
| Latency | Time required for an operation such as query encoding or retrieval |
| Throughput | Number of queries or documents processed per unit time |
| Memory and storage | Computational memory and vector index storage requirements |

## Practical Use Case
An engineering team developing a document search system needs to choose a retrieval configuration. The workbench design allows the team to compare two embedding models on the same labeled dataset, evaluate BM25 and hybrid retrieval, and analyze whether improved ranking quality justifies additional latency or storage requirements.

## Technology Stack
- **Interface:** Streamlit, Plotly
- **Evaluation engine:** Python, NumPy, pandas
- **Embedding models:** Sentence Transformers, PyTorch, Hugging Face
- **Inference formats:** ONNX, GGUF and supported model backends
- **Retrieval design:** Cosine similarity, BM25, hybrid ranking and reranking
- **Benchmarking:** Retrieval metrics, latency measurement and memory profiling

## Design Principles
- Consistent datasets and evaluation conditions
- Model-specific preprocessing and documented configurations
- Reproducible experiments with explicit relevance labels
- Transparent reporting of retrieval failures
- Separate quality and performance measurements

## Target Users
Machine learning engineers, AI researchers, information retrieval specialists and developers building semantic search or retrieval-augmented generation systems.

---

## Source Attribution & License
Foundation: [Embedding Bench](https://github.com/AmrYassinAbdelaal/embedding-bench), by Amr Yassin Abdelaal. Original copyright notices and MIT license are retained. Refer to the upstream repository for starter setup and documentation.

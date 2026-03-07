# Layer10 Organizational Memory Graph Pipeline

This project implements an end-to-end system that converts unstructured organizational artifacts into a structured and grounded memory graph. The pipeline extracts entities and relationships from a public corpus (such as GitHub issues and pull requests), performs deduplication and canonicalization, and stores the results in a queryable knowledge graph with strong evidence grounding.

The system demonstrates how scattered organizational knowledge can be transformed into a structured long-term memory system where every claim can be traced back to its supporting evidence.

## System Overview

The system processes unstructured artifacts through several stages to produce a structured memory graph. Each stage of the pipeline is implemented as a separate module.
```mermaid
graph TD
    A[Unstructured Corpus] -->|ingest.py| B[LLM Extraction]
    B -->|extractor.py| C[Entity & Claim Deduplication]
    C -->|dedup.py| D[Memory Graph Storage]
    D -->|graph_store.py| E[Retrieval API]
    E -->|retriever.py| F[Visualization Dashboard]
    F -.->|app.py| E
```

## Project Structure

```text
layer10_submission/
├── code/
│   ├── app.py
│   ├── ingest.py
│   ├── extractor.py
│   ├── dedup.py
│   ├── graph_store.py
│   ├── retriever.py
│   └── requirements.txt
├── data/
│   └── graph.db
├── screenshots/
│   ├── dashboard.png
│   ├── graph.png
│   ├── query.png
│   └── evidence.png
├── README.md
└── WRITEUP.md
```
## Pipeline Components

### Phase 1: Ingestion (`ingest.py`)
Downloads issues and pull requests from a selected GitHub repository and converts them into an unstructured JSONL corpus. This stage removes duplicate artifacts and prepares the dataset for extraction.
* **Output file:** `data/corpus.jsonl`

### Phase 2: Structured Extraction (`extractor.py`)
Uses LiteLLM and Instructor to convert unstructured text into structured objects. Each claim must include a supporting evidence excerpt that exactly matches the original source text. The extraction produces three types of objects:
* Entities
* Claims
* Evidence
* **Output file:** `data/extracted.jsonl`

### Phase 3: Deduplication and Canonicalization (`dedup.py`)
Reconciles duplicate entities and relationships. Deduplication techniques include fuzzy string matching using `thefuzz` and semantic similarity using `sentence-transformers` embeddings. Merge operations are recorded in an audit log to maintain transparency and allow reversibility.
* **Output file:** `data/canonical.json`

### Phase 4: Memory Graph Storage (`graph_store.py`)
Loads canonicalized entities and claims into an SQLite database. The system also constructs a graph representation using NetworkX. The SQLite database acts as the serialized memory graph.
* **Generated outputs:** `data/graph.db`, `data/graph_export.json`

### Phase 5: Retrieval API (`retriever.py`)
Implements a FastAPI backend that supports semantic retrieval from the memory graph. The API returns context packs containing relevant entities, claims, and supporting evidence.
* **Server address:** `http://localhost:8000`
* **Endpoint:** `POST /retrieve`

### Phase 6: Visualization (`app.py`)
Provides a Streamlit-based interactive dashboard that allows users to explore the graph. The interface allows users to visualize the global knowledge graph (implemented using PyVis), explore relationships between entities, execute queries, and inspect supporting evidence.

---

## Setup Instructions

**1. Create and activate a virtual environment:**
2. Install dependencies:

Bash
pip install -r requirements.txt
3. Configure LLM: The extraction phase requires a large language model. By default, the system uses Gemini Flash through LiteLLM. Set the API key before running extraction:

Bash
export GEMINI_API_KEY="your_api_key"
Running the Pipeline
Execute the following steps sequentially from the code/ directory:

Phase 1 – Data Ingestion

Bash
python ingest.py --repo "tiangolo/fastapi" --limit 100
Output: data/corpus.jsonl

Phase 2 – Entity and Claim Extraction

Bash
python extractor.py --limit 10
Output: data/extracted.jsonl

Phase 3 – Deduplication

Bash
python dedup.py
Output: data/canonical.json

Phase 4 – Build Memory Graph

Bash
python graph_store.py
Outputs: data/graph.db, data/graph_export.json

Running the Interfaces
Retrieval API

Bash
python retriever.py
Visualization Dashboard

Bash
streamlit run app.py
The dashboard allows users to explore the knowledge graph, inspect relationships, run queries, and examine evidence grounding.

Example Queries
Which entities are related to repository X?

What claims mention component Y?

What evidence supports relationship Z?

Reproducibility
To reproduce the project from scratch, follow these steps:

Install dependencies.

Configure the LLM API key.

Run ingestion.

Run extraction.

Run deduplication.

Build the graph.

Start the retrieval API.

Launch the Streamlit visualization.

Following these steps recreates the complete memory graph pipeline.

Outputs Included
This submission includes the following outputs:

Serialized memory graph stored in data/graph.db

Graph export file

Screenshots demonstrating the visualization interface

Instructions for reproducing the pipeline

These outputs demonstrate that the system runs end to end.
```bash

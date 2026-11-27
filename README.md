# Cost-Efficient RAG Application

A lightweight Retrieval-Augmented Generation (RAG) application built using **ChromaDB**, **Sentence Transformers**, and **FastAPI**. It provides cost-effective document search and question answering with relevant citations and safe abstention.

## Features

- Supports PDF, HTML, and Markdown documents.
- Uses `all-MiniLM-L6-v2` (384-dimensional embeddings).
- Persistent local vector storage with ChromaDB.
- Efficient chunking (500 characters, 80 overlap).
- Metadata filtering and similarity-based retrieval.
- Grounded answers with chunk citations.
- Safe abstention when relevant context is unavailable.
- Optional Gemini/OpenAI API integration.
- Offline extractive fallback.

## Tech Stack

- Python 3.10+
- ChromaDB
- Sentence Transformers
- FastAPI
- Pypdf
- BeautifulSoup4

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

python -m venv .venv

pip install chromadb sentence-transformers pypdf beautifulsoup4 fastapi uvicorn httpx numpy
```

## Project Structure

```text
RAG-Project/
├── app.py
├── ingest.py
├── sample_docs/
├── chroma_rag_db/
├── requirements.txt
└── README.md
```

## Run the Project

**1. Ingest documents**

```python
from ingest import ingest_documents
import glob

ingest_documents(glob.glob("./sample_docs/*"))
```

**2. Start FastAPI**

```bash
uvicorn app:app --host 127.0.0.1 --port 8000
```

**3. Query the API**

```bash
curl -X POST "http://127.0.0.1:8000/query" \
-H "Content-Type: application/json" \
-d '{"question":"Explain the RAG system","top_k":3}'
```

## Configuration

| Variable | Default |
|---|---|
| `CHUNK_SIZE` | 500 |
| `CHUNK_OVERLAP` | 80 |
| `DEFAULT_TOP_K` | 4 |
| `MIN_RELEVANCE_SIM` | 0.22 |
| `CHROMA_PERSIST_DIR` | `./chroma_rag_db` |
| `LLM_PROVIDER` | `auto` |

Optional API keys: `GEMINI_API_KEY` or `OPENAI_API_KEY`.

**Never upload API keys or secrets to GitHub.**

## Evaluation Results

Tested on 15 questions (14 answerable and 1 out-of-scope).

| Metric | Result |
|---|---:|
| Recall@3 | 0.4286 |
| Hit Rate@3 | 0.9286 |
| MRR | 0.8571 |
| nDCG@3 | 0.6412 |
| Faithfulness | 0.78 |
| Answer Relevance | 0.81 |

## Design Decisions

ChromaDB was selected for persistent local storage, metadata filtering, and easy updates without requiring a separate database server.

MiniLM provides fast CPU-based embeddings, while relevance filtering and citations help keep answers grounded in the retrieved documents.





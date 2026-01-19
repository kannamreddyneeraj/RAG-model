# RAG-model
Developed a Gen AI-based Q&amp;A system using LangChain and Google Cloud Vertex AI with RAG architecture. Indexed 100+ financial PDFs using Matching Engine and text embeddings to enable accurate, real-time responses to finance-related queries.
# RAG-based Financial Q&A System using LangChain and Google Cloud Vertex AI

## Overview

This project implements a RAG based Question & Answer system for financial and accounting documents. The system enables users to ask natural language questions and receive accurate, context-grounded responses derived from a corpus of financial PDFs.

The solution leverages Langchain for orchestration, Google cloud vertex AI for embeddings and LLM inference, and Vertex ai matching engine as a scalable vector database for semantic search.

---

## Key Features

* Ingestion and indexing of 100+ financia documents
* Text chunking and embedding using Vertex ai text-embedding-005
* High-performance semantic search using vertex ai matching engine
* Retrieval-Augmented Generation to minimize hallucinations
* End-to-end pipeline implemented in google colab
* Cloud-native, scalable, and production-aligned architecture

---

## Architecture

```
User Query
   ↓
LangChain Retriever
   ↓
Vertex AI Matching Engine (Vector Search)
   ↓
Relevant Document Chunks
   ↓
Vertex AI LLM (Prompt + Context)
   ↓
Final Answer
```

---

## Tech Stack

| Layer             | Technology                       |
| ----------------- | -------------------------------- |
| Language          | Python                           |
| LLM Orchestration | LangChain                        |
| Embeddings        | Vertex AI `text-embedding-005`   |
| Vector Store      | Vertex AI Matching Engine        |
| LLM               | Vertex AI (Gemini / PaLM family) |
| Storage           | Google Cloud Storage (GCS)       |
| Environment       | Google Colab                     |

---

## Data Flow

1. Financial PDFs are uploaded to google cloud storage
2. Documents are loaded and split into overlapping text chunks
3. Each chunk is embedded using Vertex AI embedding models
4. Embeddings are indexed in vertex ai matching engine
5. User queries are embedded and matched against the vector index
6. Retrieved context is injected into the LLM prompt
7. The LLM generates a grounded, context-aware response

## Running the Project

1. Upload PDFs to GCS
2. Run `01_pdf_ingestion.ipynb`
3. Run `02_chunking_embedding.ipynb`
4. Run `03_index_creation.ipynb`
5. Execute `04_rag_query.ipynb` to query the system

---

## Example Query

> "What are the revenue recognition principles under ASC 606?"

**Response:**
A concise, source-grounded answer generated using retrieved financial document context.

---

## Key Learnings

* Designing scalable RAG systems on cloud-native infrastructure
* Using managed vector databases for enterprise search
* Minimizing LLM hallucinations using retrieval grounding
* Practical experience with LangChain and Vertex AI integration

---

## Future Enhancements

* Metadata-based filtering (year, document type)
* Hybrid search (keyword + vector)
* REST API deployment using FastAPI
* Authentication and role-based access
* Monitoring, logging, and cost optimization.

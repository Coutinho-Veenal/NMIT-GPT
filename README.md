# NMIT-GPT

NMIT-GPT is a Retrieval-Augmented Generation (RAG) based AI chatbot developed for Nitte Meenakshi Institute of Technology (NMIT). It provides students and faculty with instant access to academic information through natural language queries.

The system combines SQL retrieval for structured data and vector search for semantic queries, allowing users to obtain accurate and context-aware responses from institutional data.

---

## Features

- Natural language question answering
- Faculty information retrieval
- Subject information lookup
- Timetable queries
- Academic calendar retrieval
- Lab infrastructure information
- Semantic search using vector embeddings
- SQL retrieval for structured data
- REST API backend using FastAPI

---

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- FastAPI
- Python

### Database
- Supabase (PostgreSQL)
- pgvector

### AI & RAG
- Llama 3.1
- Groq API
- Sentence Transformers (all-mpnet-base-v2)
- Retrieval-Augmented Generation (RAG)

---

## Architecture

```
User
  │
  ▼
Frontend
  │
  ▼
FastAPI Backend
  │
  ▼
Query Parser
  │
 ├────────► SQL Retrieval
 │
 └────────► Vector Retrieval
              │
              ▼
         Supabase Database
              │
              ▼
      Prompt Construction
              │
              ▼
      Llama 3.1 (Groq)
              │
              ▼
      Generated Response
              │
              ▼
          Frontend
```

---

## Database

The system stores structured institutional data using PostgreSQL.

Main tables include:

- faculty_biodata
- subjects
- timetable
- lab_infrastructure
- academic_calendar
- unified_embeddings

---

## Project Workflow

1. User submits a question.
2. FastAPI receives the request.
3. Query Parser identifies the user's intent.
4. SQL or Vector Retrieval is selected.
5. Relevant information is retrieved from Supabase.
6. Retrieved context is combined with the user query.
7. Llama 3.1 generates a context-aware response.
8. The response is returned to the frontend.

---

## Key Concepts

- Retrieval-Augmented Generation (RAG)
- SQL Retrieval
- Semantic Search
- Vector Embeddings
- Prompt Engineering
- REST APIs

---


## Contributors

Developed as part of the NMIT-GPT project by the project team.

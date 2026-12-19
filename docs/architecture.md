# Architecture — AI StudyMate

```mermaid
flowchart TD
    A[Student / Streamlit UI] --> B[PDF Upload & Validation]
    B --> C[PyMuPDF Page-wise Extraction]
    C --> D[Text Cleaning & Chunking]
    D --> E[Gemini Embedding 2]
    E --> F[(ChromaDB - Local Persistent)]
    G[Student Question] --> H[Query Embedding]
    H --> I[Retriever]
    F --> I
    I --> J[Retrieved Evidence + Metadata]
    J --> K[Gemini 4 Hydrogen]
    K --> L[Grounding & Citation Validation]
    L --> M[Answer with Source Filename & Page]
    J --> N[Learning Features]
    N --> O[(SQLite)]
    O --> P[Weak-topic Insights]
```

## Critical grounding rule

The LLM must not invent page numbers. It returns references to retrieved chunk IDs; the application validates those IDs and resolves the filename and physical page from stored metadata. If no adequate evidence is retrieved, the application returns an explicit “not found in the uploaded document” response.

# AI StudyMate — Document Q&A & Learning Companion

AI StudyMate is a document-grounded learning companion that turns uploaded study PDFs into searchable knowledge, source-backed answers, explanations, revision notes, quizzes, flashcards, and learning-progress insights.

> **Project status:** Planning / pre-implementation. The first mentor review is scheduled for 19 December 2026. Application code will be added after the review and approval of the proposed architecture.

## Problem statement

Students often spend significant time searching long study PDFs, revising topics, and identifying weak areas. AI StudyMate aims to make those materials easier to study while keeping answers traceable to the uploaded documents.

## Planned modules

1. **PDF processing** — extract text page by page, preserve page numbers, split text into chunks, and make it searchable.
2. **Source-backed Q&A** — retrieve relevant passages and answer with the exact source filename and PDF page number.
3. **Learning support** — explain concepts in simple language, generate topic summaries, and create revision notes.
4. **Practice tools** — generate MCQs, short-answer questions, answer explanations, and flashcards.
5. **Progress tracking** — save quiz scores in SQLite, map mistakes to topics, and identify weak areas.
6. **Strict document grounding** — answer only from uploaded PDF evidence; clearly say when the document does not contain the answer.

## Proposed technology stack

| Layer | Proposed technology | Purpose |
|---|---|---|
| User interface | Streamlit | Python-based web interface |
| Language | Python 3.11/3.12 | Core application |
| PDF extraction | PyMuPDF | Page-wise PDF text extraction |
| LLM | Google Gemini API — Gemini 4 Hydrogen | Grounded answers and learning content |
| Embeddings | Gemini Embedding 2 | Embed document chunks and questions |
| Vector database | ChromaDB (local persistent mode) | Store and retrieve embedded chunks with metadata |
| Progress database | SQLite | Quiz attempts, answers, and topic performance |
| Validation/testing | Pydantic, pytest | Structured output validation and tests |

The model and service choices are proposed and should be confirmed with the mentor before implementation. API keys must never be committed to this repository.

## Proposed RAG workflow

1. User uploads a PDF through Streamlit.
2. PyMuPDF extracts text separately for each physical PDF page.
3. Text is cleaned conservatively and divided into overlapping chunks.
4. Each chunk retains metadata such as document ID, original filename, page number, and chunk index.
5. Gemini Embedding 2 creates embeddings for document chunks and user queries.
6. ChromaDB stores the vectors, chunk text, and metadata locally.
7. The retriever selects relevant chunks for the question.
8. Gemini receives only the question and retrieved evidence.
9. The application validates returned chunk references and resolves citations from stored metadata.
10. If sufficient evidence is unavailable, the application abstains instead of guessing.
11. Learning features use source-linked content; quiz outcomes are stored in SQLite.

## Architecture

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
    I --> J[Evidence + Metadata]
    J --> K[Gemini 4 Hydrogen]
    K --> L[Grounding & Citation Validation]
    L --> M[Answer with Filename & Page]
    J --> N[Summaries / Explanations / Quizzes / Flashcards]
    N --> O[(SQLite - Learning Progress)]
    O --> P[Weak-topic Insights]
```

## Proposed 30-day implementation plan

| Phase | Planned work |
|---|---|
| Days 1–2 | Confirm requirements, repository setup, environment baseline |
| Days 3–6 | PDF upload, extraction, page metadata, chunking |
| Days 7–10 | Embeddings, ChromaDB persistence, retrieval |
| Days 11–14 | Grounded Q&A, citations, abstention |
| Days 15–18 | Explanations, summaries, revision notes |
| Days 19–22 | MCQs, short-answer quizzes, flashcards |
| Days 23–25 | SQLite progress tracking and weak-topic insights |
| Days 26–28 | Integration, evaluation, bug fixing |
| Days 29–30 | Documentation, final report, demo recording |

Dates and ownership should be finalized with the mentor and team.

## Initial setup

This planning-only commit does not yet contain an executable application. After mentor approval, setup instructions and dependencies will be added alongside the first working module.

## Security

- Never commit `.env`, API keys, tokens, passwords, or private student documents.
- Use `.env.example` only for variable names and placeholder values.
- Use public, self-authored, or mentor-approved PDFs for testing.
- Keep local vector-store and SQLite data out of Git.
- Confirm Gemini API data-handling terms before processing sensitive documents.

## Team

Add team members and responsibilities after confirming the final team roster.

## License

No license has been selected yet. Add one only after the project owner/team decides how the source code may be reused.

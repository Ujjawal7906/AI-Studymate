# AI StudyMate — Project Planning Document

## 1. Problem and scope

AI StudyMate is intended to help students study from uploaded PDFs. It will support document search and source-backed Q&A, simple explanations, topic summaries, revision notes, quizzes, flashcards, and progress tracking.

### In scope
- PDF text extraction with physical page numbers.
- Searchable chunk creation.
- Retrieval-augmented, document-grounded question answering.
- Filename/page citations.
- Explanations, summaries, revision notes, MCQs, short-answer questions, and flashcards.
- SQLite-based quiz progress and weak-topic identification.
- Explicit abstention when the uploaded source does not contain enough evidence.

### Initial limitations / decisions to confirm
- Scanned PDFs and OCR are not assumed to be in the first version.
- Confirm single-user versus multiple-student accounts.
- Confirm approved LLM model and API data-handling approach.
- Confirm local persistent ChromaDB is acceptable.
- Confirm review cadence: the project brief says every two days, while the mentor message says two review sessions per week.

## 2. Proposed tools and rationale

- Python: primary implementation language.
- Streamlit: lightweight interface for a Python-first student project.
- PyMuPDF: page-wise PDF extraction.
- Gemini 4 Hydrogen: proposed generation model for answers and learning material.
- Gemini Embedding 2: proposed embedding model for document chunks and queries.
- ChromaDB local persistent mode: vector search with text and metadata stored together.
- SQLite: quiz history and performance records.
- Pydantic: validate structured model responses.
- pytest: automated tests.

These are proposals pending mentor approval. Do not place API keys in source control.

## 3. Technical approach

1. Validate uploaded PDFs and compute a stable document hash.
2. Extract each page separately and retain its 1-based physical page number.
3. Clean text conservatively; split by headings/paragraphs where possible.
4. Start experiments with approximately 500–800-token chunks and 75–100-token overlap; tune based on retrieval evaluation.
5. Attach document ID, filename, page number, chunk index, and chunk ID to every chunk.
6. Embed chunks and questions using the same embedding model and compatible dimensions.
7. Store vectors, text, and metadata in local persistent ChromaDB.
8. Retrieve a small set of relevant chunks; begin with top 5–8 and tune using test questions.
9. Pass only retrieved evidence and the user's question to the LLM.
10. Require the model to return chunk IDs for its supporting evidence. Validate IDs against the retrieved set and derive page citations from stored metadata—not from model-generated page numbers.
11. Abstain when evidence is missing, weak, or contradictory.
12. Store quiz attempts and question-level results in SQLite; calculate topic accuracy from recorded outcomes.

## 4. Data and testing plan

Use a small, approved collection of text-based study PDFs. Candidate subjects may include Computer Organization, Operating Systems, DBMS, and Computer Networks; the team must choose and record the actual documents.

Prepare a manually checked evaluation set containing:
- Questions whose answers appear on one known page.
- Paraphrased questions.
- Questions requiring evidence from more than one passage.
- Questions whose answers are absent from the PDF.
- Questions with ambiguous or conflicting source passages.

Suggested initial evaluation measures:
- Retrieval Recall@5 on the curated question set.
- Citation correctness (filename and physical page).
- Correct abstention for unanswerable questions.
- Human review of answer support, summary fidelity, quiz answer keys, explanations, and flashcards.
- SQLite persistence and correctness of score/weak-topic calculations.

Proposed targets such as Recall@5 ≥ 0.85 and 100% citation correctness/abstention on the curated set are goals to evaluate, not claims of achieved performance.

## 5. Proposed timeline

| Days | Milestone |
|---|---|
| 1–2 | Confirm scope, create repository, environment baseline |
| 3–6 | PDF ingestion and page metadata |
| 7–10 | Chunking, embeddings, vector storage, retrieval |
| 11–14 | Grounded Q&A and citation validation |
| 15–18 | Explanations, summaries, revision notes |
| 19–22 | Quizzes and flashcards |
| 23–25 | SQLite progress and weak-topic insights |
| 26–28 | Integration and QA |
| 29–30 | Documentation, report, demo |

## 6. Mentor decisions required

- Approve or revise Gemini 4 Hydrogen and Gemini Embedding 2.
- Confirm API tier and data privacy requirements.
- Approve local persistent ChromaDB.
- Confirm OCR requirement for scanned PDFs.
- Confirm single-user or multi-user scope.
- Resolve review schedule: every two days versus twice weekly.
- Confirm project start date and team responsibilities.

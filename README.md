# CIVIX Legal Assistance Application

CIVIX is a legal rights assistance web platform that lets users understand their rights, get structured guidance, and generate complaint/legal draft documents using knowledge extracted from government law PDFs. The system runs **fully locally** with a RAG pipeline over uploaded legal PDFs.

## Quick start (local)

1. **Backend** (Terminal 1):
   ```bash
   cd backend
   npm install
   node server.js
   ```
   Backend runs at `http://localhost:5000`.

2. **Frontend** (Terminal 2):
   ```bash
   npm run dev
   ```
   Open the URL shown (e.g. `http://localhost:5173`).

3. **Add knowledge**: In the app, open the **Knowledge** tab in the left panel. Upload legal PDFs or click **Ingest PDFs from /pdfs folder** after placing PDFs in the repo `pdfs` folder. Once ingested, the chat answers using only that content and cites act/section.

## Features

- **RAG pipeline**: PDF upload → text extraction → section-aware chunking → embeddings → SQLite + vector search.
- **Grounded chat**: All answers are based only on retrieved chunks; every response includes act name, section number, and source document.
- **Document generation**: Complaint/FIR-style drafts from user facts, with optional attachment of relevant legal sections; text and PDF export.
- **Local only**: No mandatory cloud; SQLite + optional local embedding model (`@xenova/transformers`).

## Tech stack

- **Frontend**: React, Vite, Tailwind.
- **Backend**: Node.js, Express.
- **Database**: SQLite (better-sqlite3) with FTS5 and application-layer vector similarity.
- **Embeddings**: Pluggable (local Xenova/all-MiniLM-L6-v2 or fallback); batch and cache supported.

## API (backend)

- `POST /chat` – Chat message; returns `response`, `citations`, `suggestions`, `extractedInfo`.
- `POST /upload-pdf` – Upload PDF (multipart); queues ingestion, returns `documentId`.
- `GET /documents` – List ingested documents and status.
- `POST /ingest-pdfs` – Ingest all PDFs from the server’s `pdfs` folder.
- `GET /legal`, `GET /legal/:type` – Static legal categories (rights, procedures).
- `POST /generate` – Generate complaint document (optionally with legal sections).
- `POST /generate/pdf` – Same as above, returns PDF.
- `GET /health` – Health check.

## Completion criteria (met)

- Uploading a new legal PDF expands chatbot knowledge (async ingestion queue).
- Chat answers are grounded in uploaded legal content only.
- Responses include legal section references (act name, section, source document).
- Document generation uses retrieved knowledge when relevant.
- Architecture is modular (pluggable embeddings, section-aware chunking, validation on empty retrieval).

## Project structure

- `backend/` – Express server, RAG pipeline, SQLite, ingestion, retrieval, chat, document generation.
- `backend/db/` – Schema and DB layer (documents, knowledge_chunks, embeddings, ingestion_logs).
- `backend/services/` – Chunking, embeddings, PDF extract, ingestion, retrieval, chat, document, PDF generator.
- `backend/routes/` – Chat, legal, document, upload.
- `pdfs/` – Place legal PDFs here for bulk ingest.
- `src/App.tsx` – Main UI: rights/procedures/documents/knowledge tabs, chat with citations, complaint form, PDF upload.

## License

MIT.

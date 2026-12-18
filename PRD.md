# Product Requirements Document (PRD) — RankForge

## 1. Problem Statement & Background

Personal notes, PDFs, Office decks, and screenshots scatter across local folders where OS filename search fails on semantic queries ("the document about how heat browns meat") and cloud AI tools require uploading private files or paying per-query API fees.

**RankForge** is a local-first desktop multimodal search engine and personal knowledge graph that indexes `.txt`, `.md`, `.markdown`, `.pdf`, `.docx`, `.pptx`, and image files (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`) using local CPU `CLIP-ViT-B/32` 512-dimensional embeddings, PostgreSQL `pgvector` + FTS, PageRank link authority, Reciprocal Rank Fusion (RRF), and cross-encoder reranking—operating strictly on free-tier infrastructure with zero paid inference APIs.

## 2. Target Users & Core Use Cases

| Persona | Primary Use Cases |
|---|---|
| **Researcher / Student / Engineer** | Drop or paste documents and images into a desktop library, search across text and images by meaning or exact keywords, inspect per-signal score breakdowns, and link related items into a knowledge graph. |
| **Privacy-Conscious Knowledge Worker** | Run all text extraction, OCR (`RapidOCR`), CLIP embedding, and `bge-reranker-v2-m3` cross-encoder inference locally on CPU without sending file contents to paid LLM endpoints. |

## 3. Functional Requirements

- **FR-1 — Multimodal File Ingestion & Clipboard Paste:** Support drag-and-drop, file-picker, and clipboard image paste (`POST /content/ingest`, `POST /content/paste`) up to `50 MB` per file enforced at the Electron IPC boundary (`src/main/files.ts`).
- **FR-2 — Text Extraction, OCR & Image Thumbnails:** Extract text from `.txt`/`.md`/`.markdown`, `.pdf` (`pypdf` with automatic fallback to `RapidOCR` + `PyMuPDF` when empty), `.docx` (`python-docx`), and `.pptx` (`python-pptx`); embed images directly with `CLIP` and generate `256 px` JPEG thumbnails.
- **FR-3 — Chunked Indexing for Long Documents:** Split text bodies into overlapping chunks (`256`-char window, `32`-char overlap) so `CLIP`'s 77-token truncation limit does not drop content past the opening paragraph, while storing image embeddings on the parent row.
- **FR-4 — Four-Signal Hybrid Search + Cross-Encoder Rerank:** Execute a single-query SQL CTE (`hybrid_candidates`) combining chunk and parent semantic cosine distance (`pgvector` HNSW) and full-text search (`tsvector` GIN), fuse semantic + FTS + PageRank + 30-day freshness via Reciprocal Rank Fusion (`k = 60`), and reorder the top-15 with `BAAI/bge-reranker-v2-m3`.
- **FR-5 — Personal Knowledge Graph & PageRank:** Allow users to create directed links between content items (`POST /links`), inspect the graph (`GET /graph`), and recompute PageRank authority scores (`POST /jobs/pagerank`).

## 4. Non-Functional Requirements

- **NFR-1 — Free-Tier-Only Execution:** All ML inference runs locally on CPU; persistence uses Neon Postgres free tier (`0.5 GB` storage, `5 GB` transfer) with `pgvector` HNSW and Postgres GIN FTS.
- **NFR-2 — Electron Process Isolation:** Renderer runs sandboxed (`contextIsolation: true`, `sandbox: true`, `nodeIntegration: false`, `webviewTag: false`) and cannot access the filesystem or Python sidecar port directly; all calls traverse `window.api` (`src/preload`) and Main IPC (`src/main`).
- **NFR-3 — Graceful Reranker Degradation:** If cross-encoder reranking fails at query time, log `rerank_failed` and serve the RRF-ordered results without surfacing an error to the user.

## 5. Out of Scope / Non-Goals

- Multi-user authentication, team workspaces, or cloud blob storage for original files (stored locally in `userData/files/`).
- Paid third-party embedding or LLM API dependencies.
- Full offline database sync (single Neon Postgres source of truth in v0.4.0).

## 6. Acceptance & Success Criteria

- Dropping text, PDF (digital or scanned), DOCX, PPTX, or image files persists normalized content, chunks/embeddings, and thumbnails, and returns them in `GET /content`.
- `GET /content/search?q=...` returns top-10 `SearchResult` items with per-signal display scores, `matched_chunk` snippet, and `final_score` using 4-signal RRF + top-15 cross-encoder reranking.
- `POST /jobs/pagerank` updates `content_rank` scores across linked items and affects subsequent hybrid search rankings.

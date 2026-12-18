# Low-Level Design (LLD) — RankForge

## 1. Codebase / Module Structure

```text
src/
  main/
    index.ts, config.ts       Electron window lifecycle, CSP, app config
    files.ts                  50 MB cap, filename sanitization, userData/files/ storage
    python.ts                 Dynamic-port FastAPI sidecar spawn & stdout forwarding
    ipc.ts                    ipcMain handlers bridging Renderer -> FastAPI
    updater.ts                electron-updater GitHub Releases integration
  preload/index.ts            contextBridge exposing typed window.api.*
  shared/types.ts             Shared IpcApi, ContentItem, SearchResult types
  renderer/src/App.tsx        React 19 SPA (library, SearchBar, ResultCard, ReactFlow)
backend/
  main.py, run.py, settings.py  FastAPI app, lifespan init_db(), env settings
  db/
    schema.sql, init_db.py    Consolidated schema reference + Alembic startup runner
    client.py                 psycopg connection pool
  routes/
    content.py                /content/ingest, /content/paste, /content, /content/search, /{id}
    graph.py                  /links, /graph
    jobs.py                   /jobs/pagerank, /ranked-results
  services/
    extractors.py             .txt/.md/.pdf/.docx/.pptx extractors
    ocr.py                    RapidOCR + PyMuPDF fallback for scanned PDFs
    chunker.py                256-char sliding window with 32-char overlap
    embeddings.py             CLIP-ViT-B/32 512-dim text & image embeddings (NFKC norm)
    thumbnails.py             256 px JPEG thumbnail generator (Pillow)
    repository.py             SQL persistence + 4-way CTE hybrid_candidates query
    ranking.py                cosine_distance_to_similarity, fts_rank_to_score, freshness_boost, rrf_score
    reranker.py               BAAI/bge-reranker-v2-m3 (top-15, max_length=512)
    pagerank.py               Power-iteration PageRank (d=0.85, 30 iterations)
  jobs/recompute_pagerank.py  Background/triggered PageRank persistence job
  scripts/diag.py, seed_demo.py  Diagnostic signal-isolation script & demo seeder
```

## 2. Data Models & Schema Design (`backend/db/schema.sql`)

| Table | Key Columns | Indexes & Constraints |
|---|---|---|
| `content` | `id UUID PK`, `title TEXT NOT NULL`, `body TEXT`, `content_type TEXT DEFAULT 'text'`, `source_path`, `mime_type`, `file_size BIGINT`, `thumbnail_path`, `embedding VECTOR(512)`, `tsv TSVECTOR GENERATED ALWAYS ... STORED`, `created_at TIMESTAMPTZ` | `content_embedding_hnsw` (`hnsw vector_cosine_ops`), `content_tsv_gin` (`gin`), `content_type_idx` |
| `content_chunks` | `id UUID PK`, `content_id UUID FK -> content(id) ON DELETE CASCADE`, `ord INT`, `body TEXT NOT NULL`, `embedding VECTOR(512)`, `tsv TSVECTOR GENERATED ALWAYS ... STORED`, `created_at TIMESTAMPTZ` | `UNIQUE(content_id, ord)`, `content_chunks_embedding_hnsw` (`hnsw vector_cosine_ops`), `content_chunks_tsv_gin` (`gin`), `content_chunks_content_id_idx` |
| `content_links` | `from_id UUID FK -> content(id) ON DELETE CASCADE`, `to_id UUID FK -> content(id) ON DELETE CASCADE` | `content_links_from_idx`, `content_links_to_idx` |
| `content_rank` | `content_id UUID FK -> content(id) ON DELETE CASCADE`, `pagerank FLOAT NOT NULL` | `UNIQUE content_rank_content_id_uniq` |

## 3. Interface Contracts

### FastAPI Loopback Endpoints (`backend/routes/`)
- `POST /content/ingest` -> `{source_path, title, description?}` -> `ContentResponse` (`400` unsupported type, `422` empty extracted text)
- `POST /content/paste` -> `{text/image payload}` -> `ContentResponse`
- `GET /content` -> `list[ContentResponse]` (supports type filtering)
- `GET /content/search?q=...` -> `list[SearchResult]` (top-10 with `matched_chunk`, per-signal scores, `final_score`)
- `GET /content/{content_id}`, `DELETE /content/{content_id}`
- `POST /links` -> creates edge `(from_id, to_id)` in `content_links`; `GET /graph` -> nodes + edges
- `POST /jobs/pagerank` -> recomputes PageRank into `content_rank`; `GET /ranked-results`

## 4. Core Algorithms & Processing Pipelines

1. **Chunking (`services/chunker.py:split`):**
   - `256`-char sliding window with `32`-char overlap; prefers sentence/newline/space boundaries (`". "`, `"\n"`, `" "`). Keeps segments under CLIP's 77-BPE-token truncation limit.
2. **4-Way Candidate Retrieval (`services/repository.py:hybrid_candidates`):**
   - Single SQL CTE `UNION`ing top-K from `chunk_sem` (`MIN(cc.embedding <=> vec)`), `chunk_fts` (`MAX(ts_rank_cd(cc.tsv, ...))`), `parent_sem` (`c.embedding IS NOT NULL`), and `parent_fts` (`c.tsv`), merged by `content_id` via `MIN(distance)` and `MAX(rank)` so weak hits in another lane never penalize a strong hit.
3. **Signals & RRF (`services/ranking.py`):**
   - `semantic`: `clamp01(1 - cosine_distance)`
   - `fts`: normalized `rank / max_rank`
   - `freshness`: `exp(-age_days / 30.0)` clamped `[0, 1]`
   - `pagerank`: damping `d = 0.85`, `30` iterations, uniform redistribution of dangling-node mass (`services/pagerank.py`)
   - `RRF`: $\sum_{\text{signal}} \frac{w_{\text{signal}}}{60 + \text{rank}_{\text{signal}}}$ (default config weights `0.5` semantic, `0.2` keyword, `0.2` pagerank, `0.1` freshness).
4. **Cross-Encoder Rerank (`services/reranker.py`):**
   - Top `15` (`RERANKER_TOP_N`) RRF results paired with `matched_chunk` (or `title + body[:512]`) scored jointly by `BAAI/bge-reranker-v2-m3` (`max_length=512`), reordered, then sliced to `SEARCH_LIMIT = 10`.

## 5. Edge Cases & Error Handling

- **Scanned PDFs:** `_pypdf_extract` returning empty triggers `ocr.ocr_pdf` (`RapidOCR` + `PyMuPDF`); if still empty, returns HTTP `422`.
- **Reranker Failure:** Catches inference/load failures, logs `rerank_failed`, and returns the intact RRF ranking.
- **Sidecar Startup Race:** `ELECTRON_RUN_AS_NODE=1` environment interference is documented; Main supervises sidecar readiness before serving IPC requests.

## 6. Verification & Testing Strategy

- **Diagnostic Verification (`backend/scripts/diag.py`):** Read-only check verifying `pgvector` HNSW and GIN FTS indexes, row counts, PageRank distribution, endpoint payload shapes, and 6 signal-isolation queries confirming each signal carries its expected matches.
- **Seed & Integration Workflow:** `python -m backend.scripts.seed_demo` + `npm run dev` end-to-end validation across ingest, search, graph linking, and PageRank recomputation.

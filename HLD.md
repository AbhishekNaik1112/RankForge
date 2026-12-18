# High-Level Design (HLD) — RankForge

## 1. System Architecture Overview

```text
+-----------------------------------+      +------------------------------------+
|  Renderer (React 19 + Tailwind)   |      |  Python Sidecar (backend/main.py)  |
|  src/renderer/src/App.tsx         |      |  FastAPI on 127.0.0.1:<dyn_port>   |
|  ReactFlow graph, SearchBar       |      |  CLIP-ViT-B/32, bge-reranker-v2-m3 |
+-----------------+-----------------+      |  pypdf, RapidOCR, PyMuPDF, Pillow  |
                  | window.api.*           +-----------------^------------------+
                  v                                          | HTTP (loopback)
+-----------------------------------+                        |
|  Preload (contextBridge sandbox)  |      +-----------------+------------------+
|  src/preload/index.ts             |----->|  Electron Main Process (src/main)  |
+-----------------------------------+ IPC  |  files.ts (50MB cap, userData/)    |
                                           |  python.ts (sidecar lifecycle)     |
                                           |  updater.ts (GitHub Releases)      |
                                           +-----------------+------------------+
                                                             | SQL (psycopg)
                                                             v
                                           +------------------------------------+
                                           |  Neon PostgreSQL + pgvector        |
                                           |  content, content_chunks,          |
                                           |  content_links, content_rank       |
                                           +------------------------------------+
```

## 2. Core Components & Responsibilities

- **Electron Main Process (`src/main/`):** Manages application window lifecycle, CSP, `50 MB` file persistence under `userData/files/{uuid}-{name}` (`files.ts`), dynamic-port FastAPI sidecar supervision and stdout log forwarding (`python.ts`), IPC handlers (`ipc.ts`), and `electron-updater` GitHub Release checks (`updater.ts`).
- **Preload Bridge (`src/preload/index.ts`):** Exposes ~20 typed `window.api.*` methods defined in `src/shared/types.ts` via `contextBridge`, preventing direct Node or backend port access from the renderer.
- **Renderer (`src/renderer/`):** React 19 SPA with Tailwind v4, Lucide icons, and ReactFlow graph visualization; triggers ingest gating (prompting optional description on single-image drops), search queries, and graph linking.
- **Python FastAPI Sidecar (`backend/`):** Runs text/PDF/Office extraction (`extractors.py`, `ocr.py`), 256-char sliding-window chunking (`chunker.py`), `clip-ViT-B-32` 512-dim text/image embedding (`embeddings.py`), 256px thumbnailing (`thumbnails.py`), 4-signal CTE + RRF + cross-encoder search (`repository.py`, `ranking.py`, `reranker.py`), and PageRank (`pagerank.py`).

## 3. Primary Data Flows

### Ingest Flow (`POST /content/ingest`)
1. Renderer reads file bytes (`ArrayBuffer`) and invokes `window.api.ingestFile`.
2. Main enforces the `50 MB` limit, sanitizes filename, writes to `userData/files/`, and posts `{source_path, title, description}` to the loopback FastAPI sidecar.
3. Images are embedded directly (`VECTOR(512)` on `content`) with a `256 px` JPEG thumbnail; optional user descriptions are chunked and embedded into `content_chunks`.
4. Text-bearing files are extracted (`pypdf` -> `RapidOCR` + `PyMuPDF` fallback for empty PDFs; HTTP `422` if still empty), split into 256-char/32-overlap chunks, batch-embedded, and written transactionally.

### Search Flow (`GET /content/search`)
1. Sidecar normalizes query (`NFKC` + whitespace collapse) and embeds into a 512-dim CLIP vector.
2. `repository.py:hybrid_candidates` executes one SQL CTE combining `chunk_sem`, `chunk_fts`, `parent_sem`, and `parent_fts` (`GROUP BY content_id`, `MIN(distance)`, `MAX(rank)`).
3. `ranking.py` computes per-signal 1-based ranks across semantic, FTS, PageRank, and 30-day exponential freshness, fuses via RRF (`k=60`), and `reranker.py` reorders the top-15 with `BAAI/bge-reranker-v2-m3` before returning top-10.

## 4. Technology Stack & Trade-offs

| Choice | Rationale | Trade-off |
|---|---|---|
| **Electron + Python FastAPI Sidecar** | Combines native OS file dialogs/clipboard buffers with Python's ML/OCR ecosystem (`sentence-transformers`, `RapidOCR`, `PyMuPDF`, `psycopg`), packaged via PyInstaller `--onedir`. | Larger bundle (~70 MB Python sidecar) compared to pure Node. |
| **`CLIP-ViT-B/32` (`512-dim`)** | Places images and text in a single shared vector space so natural-language queries match photos directly. | 77-BPE-token truncation window; mitigated via 256-char chunking (`chunker.py`). |
| **RRF (`k=60`) + Cross-Encoder** | Rank-based fusion avoids manual calibration across incompatible score scales; cross-encoder captures negation and phrasing lost in bi-encoder pooling. | Top-15 CPU rerank adds ~500–750 ms latency (~30–50 ms/pair). |
| **Neon Postgres + `pgvector` HNSW** | Single source of truth unifying HNSW vector search, generated `tsvector` GIN FTS, and PageRank graph tables. | Requires network access to Neon rather than pure offline storage. |

## 5. Security, Auth & Trust Boundaries

- **Renderer Sandboxing:** `contextIsolation: true`, `sandbox: true`, `nodeIntegration: false`, `webviewTag: false` ensure untrusted DOM code cannot touch disk or sockets.
- **Sidecar Port Isolation:** FastAPI binds only `127.0.0.1:<port>` known only to Electron Main; Renderer never communicates with FastAPI directly.
- **Input Caps:** `50 MB` per-file cap enforced at IPC boundary before disk write or Python extraction.

## 6. Deployment, Observability & Failure Modes

- **Packaging & Updates:** Built with `electron-builder.yml` + `backend/build_pyinstaller.spec`; auto-updates via `electron-updater` polling GitHub Releases (`latest.yml`).
- **Observability:** Structured logging (`structlog` in `backend/services/logging.py`), including `embed_text_long_input` warnings (>280 chars) and `backend/scripts/diag.py` signal-isolation diagnostics.
- **Failure Modes:** Reranker exceptions log `rerank_failed` and fail open to RRF order; empty scanned PDFs after OCR return HTTP `422` cleanly.

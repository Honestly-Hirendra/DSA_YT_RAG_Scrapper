# YT Lecture RAG

Ask a DSA question in English or Hinglish and jump to the moment in a YouTube lecture where it is explained.

The repo ships with 126 transcripts and a prebuilt index of 2,933 chunks, so you can search without a GPU or any API key.

## How it works

```
Playlist → yt-dlp → faster-whisper → time-window chunks → MiniLM embeddings → Qdrant
Question → embed → vector search → title re-rank → timestamps (+ optional LLM summary)
```

- **Search** returns ranked timestamps without calling an LLM.
- **Ask** adds a short answer with citations, using Gemini or Groq.
- Chunks follow segment boundaries, so each result keeps its timestamp.
- Lecture titles boost ranking when they match words in the question.

## Quick start

Requires Python 3.11 or 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run ytrag load     # load the prebuilt index
uv run ytrag serve    # http://127.0.0.1:8000
```

The first run downloads the embedding model (about 87 MB).

## Configuration

All settings are optional environment variables, and can go in a `.env` file. The full list is in `ytrag/config.py`.

| Variable | Default | Purpose |
|---|---|---|
| `GEMINI_API_KEY` / `GROQ_API_KEY` | none | Enables Ask; Gemini is preferred if both are set |
| `YTRAG_LLM_BACKEND` | auto | `gemini`, `groq` or `none` |
| `YTRAG_GEMINI_MODEL` | `gemini-2.0-flash` | Check that the model is still available |
| `YTRAG_GROQ_MODEL` | `openai/gpt-oss-120b` | Groq model |
| `QDRANT_URL`, `QDRANT_API_KEY` | none | Hosted Qdrant instead of local storage |
| `YTRAG_ROOT` | `~/.ytrag` | Audio, transcripts and local index |
| `YTRAG_EMBED_MODEL` | `all-MiniLM-L6-v2` | Reindex after changing |
| `YTRAG_TOP_K` | 6 | Results returned |
| `YTRAG_MAX_DISTANCE` | 0.60 | Cosine distance cutoff |
| `YTRAG_WHISPER_MODEL` | `large-v3` | Transcription model |

## Commands

Prefix each with `uv run`.

| Command | What it does |
|---|---|
| `ytrag ingest --playlist <URL>` | Download, transcribe and index; safe to re-run |
| `ytrag reindex [--replace]` | Rebuild from saved transcripts |
| `ytrag search "question"` | Retrieval only |
| `ytrag ask "question"` | Cited answer |
| `ytrag stats` / `ytrag progress` | Index contents / ingest status |
| `ytrag langtest <URL>` | Compare transcription languages |
| `ytrag preflight` | Check setup before a long run (expects Groq and hosted Qdrant) |
| `ytrag load` / `ytrag export-vectors-cmd` | Import / export the prebuilt index |
| `ytrag export-transcripts` | Copy transcripts into the repo |
| `ytrag clean-audio` | Delete downloaded audio |

For GPU transcription, run `uv sync --extra cuda`. If YouTube asks you to sign in, set `YTRAG_COOKIES_FILE`.

## API

| Endpoint | Description |
|---|---|
| `POST /search` | `{"question": "...", "top_k": 6}` → ranked timestamps |
| `POST /ask` | Same body → answer and citations (rate limited: 20 per 60 s) |
| `GET /health`, `/stats`, `/meta` | Status and counts |

## Project layout

```
ytrag/        pipeline, retrieval and CLI
api/          FastAPI app and web UI
transcripts/  transcripts (JSON)
index/        prebuilt vectors
```

## Known limitations

- `ytrag eval` needs `eval/golden.json`, which is not included.
- The front page counts lectures from `~/.ytrag/transcripts`, so it can show 0 after only running `load`.
- Transcripts are machine-generated and may contain errors.

See [PLAN.md](PLAN.md) for planned fixes.

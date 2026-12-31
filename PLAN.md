# Plan

## Current state

Ingestion, indexing, retrieval, cited answers, CLI, API and web UI are implemented. The index covers 126 lectures (2,933 chunks). The work left is mainly correctness, evaluation and deployment.

## Phase 1: Fix known problems

- [ ] **Chunk length.** `chunk.py` includes the segment that crosses the 75 s limit. In the shipped index the median chunk is 85 s and 95% exceed 75 s. Fix, then `reindex --replace` and re-export vectors.
- [ ] **Lecture count.** Make `/meta` read from the index or bundled transcripts.
- [ ] **Gemini errors.** `/ask` handles only Groq API errors, although Gemini is preferred. Return clear 429/502 responses for both.
- [ ] **Gemini model.** Confirm `gemini-2.0-flash` is still served; update the default if not.
- [ ] **Preflight.** Treat Groq and Qdrant Cloud as optional.
- [ ] **Path crash.** `parents[3]` in `config.py` raises `IndexError` in shallow paths such as `/app/ytrag`.
- [ ] **Stale comments.** Some still describe bge-m3 (1024-dim) as the default.

**Done when:** a fresh clone can load, search and ask with only a Gemini key.

## Phase 2: Measure retrieval

- [ ] Write `eval/golden.json`: 30 or more in-syllabus questions (English and Hinglish) with video ID and time, plus 10 off-topic ones.
- [ ] Record a baseline with `ytrag eval`.
- [ ] Add MRR and top-1 accuracy (the current report only has hit rate at k).
- [ ] Re-test the accuracy figures quoted in code comments, since no test set ships to reproduce them.

**Done when:** every retrieval change can be compared with a saved baseline.

## Phase 3: Improve retrieval

Change one thing at a time and keep it only if the scores improve.

- [ ] Chunk size and overlap
- [ ] MiniLM vs. bge-m3
- [ ] Hybrid search (BM25 + dense) for exact terms such as "Kadane"
- [ ] Cross-encoder re-ranking, compared with the title boost
- [ ] Merge adjacent results from the same lecture

## Phase 4: Test and deploy

- [ ] Unit tests for chunking, timestamps, citation renumbering and title overlap
- [ ] API tests with a mocked LLM
- [ ] CI, `.env.example`, `.gitignore` and a Dockerfile
- [ ] Rate limiting that works behind a proxy
- [ ] Request logging (latency, top distance, no-result queries)
- [ ] Deploy a public demo

## Before publishing

- Confirm you have the lecturer's permission to share the transcripts and index.
- Add a license.

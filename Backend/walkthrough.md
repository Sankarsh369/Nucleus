# Walkthrough - Backend Features & Architecture Notes (Nucleus Engine)

Overview of the current backend implementation on `main` (updated to match actual code).

---

## 🛠️ Key Implementation Details

### 1. Appwrite TablesDB Persistence & Size-Capped Eviction
- Persists `compression_cache`, `metrics_history`, `conversation_sessions`, and `run_traces` via **Appwrite TablesDB** (`appwrite>=23.0.0`) in `app/database.py`, alongside a row-security-protected `user_chat_history` table used directly by the Next.js frontend.
- Provision schema with `python scripts/setup_appwrite.py`.
- Size-capped eviction compares Appwrite's `result.total` against `max_size` (default `100`) and deletes the oldest rows when exceeded.

### 2. Incremental Conversation History Compression
- `/compress/conversation` stores and reuses `compressed_older_context` inside the session record.
- When new turns slide out of the 3-turn verbatim window, the backend runs compression only on `compressed_older_context` combined with the newly aged-out turns, keeping the working context bounded by `older_budget`.

### 3. Concurrency Safety Locks
- `asyncio.Lock()` (`db_lock`, `limiter_lock`) in `app/main.py` protects Appwrite writes and the in-memory rate limiter.
- `threading.Lock()` (`_cache_lock`) in `app/compressor.py` protects the disk-backed embedding cache with atomic `os.replace` writes.

### 4. API Authentication Security (`X-API-Key`)
- When `NUCLEUS_API_KEY` is configured, incoming endpoints validate requests against the `X-API-Key` header, raising `401 Unauthorized` on mismatch.

### 5. Correlation Request ID Logging
- Structured request logging attaches a Request ID (from `X-Request-ID` or generated UUID prefix) across compression and validation traces.

### 6. Embedding Fallback & Honest Metrics
- Local/Docker deployments load `all-MiniLM-L6-v2` (reported as `stage2_provider: "all-MiniLM-L6-v2"`). On memory-constrained hosts like Render's 512 MB free tier, `NUCLEUS_FORCE_MOCK_EMBEDDINGS=true` switches Stage 2 deduplication to the weighted Bag-of-Words fallback (`stage2_provider: "stage1-only"`).
- When `qa_pairs` is omitted on `/compress`, validation metrics (`accuracy_retained`, `latency_speedup_ratio`) return `null` instead of fabricated estimates.

### 7. Test Execution
- Unit, API, boundary, concurrency, and validator tests live under `Backend/tests/` and are executed locally with `python -m pytest` (no GitHub Actions workflow is currently configured on this repo).

---

## 📊 Verification Output Notes

Previous live Groq (`llama-3.3-70b-versatile`) verification on the 127-line synthetic `sample_data/long_codebase.txt` fixture (3 QA pairs):
```yaml
Accuracy Retained:   100.0%
Validation Provider: groq
Latency Speedup:     1.03x
```
*(In contrast, the `1.85x` figure in earlier mock runs comes from simulated `time.sleep` delay inside `_generate_mock_answer()` when API keys are unset.)*

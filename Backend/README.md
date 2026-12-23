# Nucleus Backend - Context Compression Engine

Nucleus is a lightweight context compression engine designed to shrink repetitive LLM prompts (logs, boilerplate-heavy code, and prose) while preserving key technical details, enabling lower-cost inference through downstream models.

---

## 📋 Prerequisites
Ensure you have Python 3.10+ installed on your machine.

---

## ⚙️ 1. Environment Setup

If you haven't already set up the virtual environment, run the following commands:

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\activate

# Install minimalist local dependencies
pip install -r requirements.txt
```

---

## 💾 2. Offline Mode Cache Download (Optional)

To enable 100% offline local token counting without fetching tiktoken files from Azure at request time:

```powershell
# Download cl100k_base.tiktoken vocab file to cache/ folder
python scripts/download_cache.py
```
*Note: If this download fails or times out due to a slow network, the engine automatically degrades gracefully to a character-length token estimator fallback, preventing server crashes.*

---

## 🧪 3. Running Unit Tests

Execute the test suite using `pytest`. This verifies chunking boundaries, semantic deduplication, comment stripping, floor protection, concurrency safety, and API responses.

```powershell
# Run the test suite
python -m pytest
```

---

## 📊 4. Running the Verification Pipeline

To test context compression on the sample datasets (`sample_data/long_codebase.txt`, `sample_data/sample_logs.txt`, `sample_data/sample_prose.txt`) and print metrics:

```powershell
python verify_pipeline.py
```

Example output on the synthetic 127-line `sample_data/long_codebase.txt` fixture **without API keys** (mock QA provider — simulated delay):
```
Compression Results:
Raw Tokens:          1274
Compressed Tokens:   302
Compression Ratio:   76.3% reduction
Stage 2 Provider:    stage1-only
Cost Saved (Sonnet): $0.002916
------------------------------------------------------------
Running QA answer validation...
Accuracy Retained:   100.0%
Validation Provider: mock
Latency Speedup:     1.85x   # Simulated delay (0.1s + 0.0003s/char)
```

> **Benchmark note:** The `1.85x` latency speedup above comes from the local `mock` provider's simulated sleep (`app/llm_client.py`). Against live Groq (`llama-3.3-70b-versatile`) on the same 1,274-token sample (see `walkthrough.md`), QA match was `100.0%` on 3 test questions and real end-to-end latency speedup was `1.03x` because network/TTFT overhead dominates short prompts. On Render's 512 MB free tier, `NUCLEUS_FORCE_MOCK_EMBEDDINGS=true` is enabled, so Stage 2 uses a weighted Bag-of-Words fallback instead of `all-MiniLM-L6-v2`.

---

## 🌐 5. Running the FastAPI Server

To start the local REST API server:

```powershell
# Run the API server
uvicorn app.main:app --reload
```

The API will be available at:
- **Base URL**: `http://127.0.0.1:8000`
- **Interactive Documentation (Swagger)**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **Health Check**: `http://127.0.0.1:8000/health`

---

## 📡 6. Testing API Endpoints

You can verify the `/compress` endpoint using a client (like `curl` or Postman):

```bash
curl -X POST "http://127.0.0.1:8000/compress" \
     -H "Content-Type: application/json" \
     -d '{
       "text": "def calculate(x):\n    # boilerplate comment\n    return x * 42",
       "qa_pairs": [
         {
           "question": "What number is the input multiplied by?"
         }
       ]
     }'
```

When `qa_pairs` is omitted, `accuracy_retained` and `latency_speedup_ratio` are returned as `null` rather than estimated/placeholder numbers.

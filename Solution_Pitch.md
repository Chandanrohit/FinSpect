# FinSpect — Solution Pitch

**Gnani AI Great Indian AI Internship Challenge 2026**

---

## Problem

Retail investors researching US companies must manually open 100+ page SEC 10-K filings, locate revenue, operating income, and margin figures across different fiscal years, and compute growth rates by hand. This is tedious, error-prone, and inaccessible to investors who prefer voice interaction or lack financial training.

## Solution

**FinSpect** is a voice-enabled financial research assistant. Users ask a question by text or voice in English — for example, *"Calculate NVIDIA's revenue growth from FY2024 to FY2025"* — and FinSpect returns the answer with the formula, input values, fiscal periods, and clickable evidence cards linking directly to the source SEC filing.

**Gnani AI technology used:**
- **Gnani Prisma v3** — speech-to-text for voice questions (English, en-IN)
- **Gnani Timbre v2.5** — text-to-speech for spoken answer summaries (English, en-IN)

## Architecture

```
Text question ─────────────────┐
                                ├──→ Local Qwen model (interpretation only)
Voice audio → Gnani Prisma STT ─┘            │
                                              ▼
                                    Structured query plan
                                              │
                                              ▼
                                    SEC EDGAR retrieval
                                    (XBRL facts, 10-K filings)
                                              │
                                              ▼
                                    Deterministic Python calculator
                                    (all arithmetic — no LLM math)
                                              │
                                              ▼
                                    Answer + evidence + SEC source links
                                              │
                                              ▼
                                    Gnani Timbre TTS (spoken summary)
```

## Key design decision

**The LLM interprets. The calculator calculates.** The local Qwen model (qwen2.5-coder:3b via Ollama) turns a natural-language question into a structured plan — company, fiscal period, metric, and operation. It does **not** perform arithmetic, produce financial figures, or retrieve data. All calculations are handled by deterministic Python. This ensures financial results are reproducible, verifiable, and never hallucinated.

## Technology stack

| Component | Technology |
|---|---|
| Voice STT | Gnani Prisma v3 |
| Voice TTS | Gnani Timbre v2.5 |
| Question interpretation | qwen2.5-coder:3b via Ollama (local) |
| Financial data | SEC EDGAR (XBRL facts, 10-K filings) |
| Calculations | Deterministic Python (no LLM arithmetic) |
| Voice service | FastAPI (local, port 8000) |
| UI | Streamlit (port 8501) |
| Language | Python 3.11+ |

## Current status

- **328 backend tests pass** (schema, calculator, planner, SEC retrieval, voice API)
- **126/126 fixture-backed reference cases pass** across 20 question archetypes (Q01–Q20)
- **Benchmark: 20 PARTIAL, 0 PASS** — offline reference coverage verified; live end-to-end accuracy not yet measured
- **Reliably working live questions:** annual revenue growth (Q01), operating margin change (Q03) for NVIDIA, Microsoft, Apple
- **English only** — Gnani STT/TTS configured for en-IN

## Limitations (honest)

1. English-only input and output
2. One question per submission (no multi-part questions)
3. LLM for interpretation only — does not perform calculations
4. Live planner accuracy not verified across all 20 question types (qwen2.5-coder:3b produces schema-valid plans for 15/20)
5. Latency: 10–60 seconds per question (Ollama inference + SEC retrieval)
6. Voice requires localhost or HTTPS for microphone capture


## Links

- **GitHub:** [https://github.com/Chandanrohit/FinSpect](https://github.com/Chandanrohit/FinSpect)
- **Demo video:** posted on LinkedIn with `#GnaniAI #GreatIndianAIInternshipChallenge`
- **Run instructions:** see `README.md` → "Run locally" section

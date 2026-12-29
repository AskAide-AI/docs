---
title: "AI Service Architecture"
description: "How the FastAPI RAG service is layered: entry point, service layer, Qdrant database layer, LLM and embedding layers, and pipelines."
sidebar_position: 480
---

# AI Service Architecture

## Entry Point

`main.py` → FastAPI app with lifespan keep-alive task. Warms MongoDB + the live LLM (saved admin choice, else env default) on start. Qdrant, embeddings, and RAGSystem are built once per process in a background task right after startup (so the first question-generation request after a restart is not slow and readiness is not delayed); if that fails they stay lazy and are built on first use. `WARM_HEAVY_SINGLETONS=false` turns the background warm-up off.

## Service Layer

Every capability lives in `services/` as a singleton service class. Instances are managed by `services/shared.py` (the authoritative singleton registry).

### Service Classes

| Service | File | Dependencies |
|---------|------|-------------|
| UploadService | `services/upload_service.py` | RAGSystem |
| QueryService | `services/query_service.py` | RAGSystem, LLMService, Redis |
| GenerateQuestionService | `services/generate_question_service.py` | RAGSystem, LLMService, MongoDB |
| LLMInsightsService | `services/llm_insights.py` | MongoDB, LLMService |
| EducationAIAgent | `services/education_ai_agent.py` | RAGSystem, LLMService, MongoDB, Redis |
| TopicSyncService | `services/topic_sync_service.py` | MongoDB, QdrantDB, LLMService |

## Database Layer

| Client | File | Purpose |
|--------|------|---------|
| QdrantDB | `db/qdrant_db.py` | Vector storage (collections, upsert, search) |
| MongoDB | `db/mongo_db.py` | Structured data (chapters, topics) |
| Redis | `db/redis_db.py` | Teacher-agent clarification sessions, pub/sub |

## LLM Layer

Provider factory in `services/llm_service.py` (`get_llm_service_class()`). Implementations:

| Provider | File | Env Var |
|----------|------|---------|
| OpenRouter | `llm/llm_open_router.py` | `OPENROUTER_API_KEY` |
| Gemini | `llm/llm_gemini.py` | `GEMINI_API_KEY` |
| OpenAI | `llm/llm_open_ai.py` | `OPENAI_API_KEY` |
| Anthropic | `llm/llm_anthropic.py` | `ANTHROPIC_API_KEY` |

**Live switching:** `get_llm_service()` (`services/shared.py`) returns one `SwitchableLLM` (`services/active_llm.py`) that forwards every call to the active provider client. Every service holds that wrapper, so a SuperAdmin switch from /admin → AI System (`/v1/admin/llm/*`, logic in `services/llm_admin.py`) swaps the client inside it and the whole app follows instantly — no restart; in-flight calls finish on the old client. The choice is saved in MongoDB `llm_settings` (scoped per deployment) and read once at startup; with none, `LLM_PROVIDER` + `<PROVIDER>_MODEL` is the default. API keys stay in env — a provider is usable only if its key is set. There is no cross-provider fallback.

**Model per feature:** each AI feature (chapter PDF processing, practice questions, teacher-assistant chat, teacher-assistant content, learning insights) gets its LLM from `get_llm_service(<feature>)` (`services/feature_llm.py`). It follows the live model unless a SuperAdmin gave that feature its own provider/model or temperature (saved in MongoDB `llm_settings`, tested before saving, reset with one call). With nothing saved, every feature behaves exactly like the live model.

**Key rules:**
- All LLM methods return **generators** — iterate with `for`
- Use `ResponseSchema` + `JsonSchema` for all structured output
- Never parse raw strings

## Embedding Layer

`utils/embedding.py` supports fallback chain via `EMBEDDING_PROVIDERS` env var:
`ollama, external, openai, google` — tried left to right. When `EMBEDDING_PROVIDERS` is unset the chain is `ollama,google`.

All embeddings auto-normalize to `QDRANT_VECTOR_SIZE` (default 384).

## Processing Pipelines

### Document Upload
```
Upload → Extract text (TXT/PDF/DOCX)
  → Chunk (summary: 1000 words)
  → LLM summarize → Extract topics
  → Re-chunk (search: 512 words, overlap 50)
  → Embed → Store in Qdrant
  → Return { success, metadata, topics, summary }
```

### Question Generation
```
Topics from MongoDB → Filter Qdrant by topic
  → Sample chunks (QG_CANDIDATE_SAMPLE=12 from QG_CANDIDATE_POOL=200)
  → Build a trimmed LLM context (chunk text + this chapter's topic names)
  → Generate (first round asks for a few extra) → Validate
  → Strip A./B. option letters → Return questions
```

### RAG Query
```
Query → Embed → Vector search (Qdrant)
  → Context retrieval → LLM generate → Response
```

## Memory Management

The service runs on a 512 MB Render free tier:
- Lazy singletons via `services/shared.py` — never instantiate heavy objects in `__init__`
- `del raw_text` after chunking — raw text and chunks must not coexist
- Heavy objects: `RAGSystem`, `Embedding`, `MongoDB`, `QdrantDB`, `LLMService`

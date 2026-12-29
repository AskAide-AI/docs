---
title: "RAG System API"
description: "Set up the AI service locally: prerequisites, environment variables, Qdrant setup, running the FastAPI server, and configuration options."
sidebar_position: 520
---

# RAG System API

:::info Full-stack setup lives in Getting Started
For the end-to-end local setup (infrastructure + Backend + AI Service + Frontend), follow the canonical [Getting Started](/docs/reference/getting-started) guide. This page covers **AI-service-specific** details only.
:::

A Retrieval-Augmented Generation (RAG) system with FastAPI, Qdrant, and advanced AI capabilities for educational platforms.

## Quick Start

```bash
# Start Qdrant (set QDRANT_HOST=http://localhost; without a scheme, https is assumed)
docker run -p 6333:6333 qdrant/qdrant

# Start server
uvicorn main:app --reload --port 8000
```

Then visit http://localhost:8000/docs for the API documentation.

---

## Features

### Basic RAG
- Document upload (PDF, DOCX, TXT)
- Semantic search with Qdrant
- Multi-format document support

### Advanced AI (services/ai/)

These modules are not used by the running service and do not run as-is (they call an LLM `generate()` method the current providers do not have).

| Feature | Purpose |
|---------|---------|
| **Query Expansion** | Better search with synonyms, concepts |
| **Multi-hop RAG** | Complex reasoning across documents |
| **Concept Graph** | Learning paths & prerequisites |
| **Socratic Questions** | Critical thinking exercises |
| **Adaptive Questions** | Personalized practice quizzes |
| **Semantic Chunking** | Intelligent document splitting |

---

## Usage Examples

### Basic Search
```python
import httpx

response = httpx.post(
    "http://localhost:8000/v1/query",
    headers={"x-api-key": "<AI_SERVICE_API_KEY>"},  # if the key is set
    json={
        "query": "What is photosynthesis?",
        "class_id": "<24-hex class id>",
        "subject_id": "<24-hex subject id>",
        "chapter_ids": ["<chapter id>"],
        "stream": False,
    },
)
print(response.json())
```

### Enhanced Search (via AI Orchestrator — Internal Python API)
```python
from services.ai import get_ai_orchestrator

orchestrator = get_ai_orchestrator()

# Enhanced search with query expansion
result = orchestrator.enhanced_search(
    query="Explain the water cycle",
    use_expansion=True,
    filters={"subject_id": "science"}
)

# Learning path generation
path = orchestrator.get_learning_path(
    target_concept="Neural Networks",
    student_id="student_123",
    known_concepts=["Python", "Statistics"]
)

# Adaptive practice
quiz = orchestrator.generate_practice(
    topic="Biology",
    student_id="student_123",
    question_count=10
)
```

> **Note:** The AIOrchestrator and all `services/ai/` modules are present in the code but **not exposed as HTTP API endpoints** and not runnable as-is — the [AI features quick reference](../features/ai-features-quickref.md) catalogs what exists and the intended calls.

---

## API Endpoints

### Core RAG
- `POST /v1/upload-document` - Upload document (PDF, DOCX, TXT)
- `GET /v1/upload-status/{task_id}` - Poll document ingestion status
- `POST /v1/query` - Search documents with RAG
- `POST /v1/search-document` - Check if document exists in vector store
- `POST /v1/generate-questions` - Generate AI-powered questions from chapter content
- `POST /v1/delete-document` - Delete document and its embeddings
- `POST /v1/regenerate-topics` - Regenerate topics from uploaded documents
- `POST /v1/sync-chapter-topics` - Sync chapter topics with MongoDB

### AI Agent
- `POST /v1/ai-agent` - Non-streaming AI agent response
- `POST /v1/ai-agent/stream` - Streaming AI agent response (SSE)
- `GET /v1/ai-agent/classes` - List classes for agent context
- `GET /v1/ai-agent/chapters` - List chapters for agent context
- `GET /v1/ai-agent/tasks` - List the task types the agent supports
- `GET /v1/ai-agent/health` - Agent subsystem health
- `POST /v1/ai-agent/modify` - Modify agent generation parameters
- `GET /v1/ai-agent/history` - Get agent generation history
- `GET /v1/ai-agent/generation/{generation_id}` - Get specific generation details

### Conversations
- `POST /v1/conversations` - Create a new conversation
- `GET /v1/conversations` - List conversations
- `GET /v1/conversations/{conversation_id}/messages` - Get conversation messages
- `POST /v1/conversations/{conversation_id}/messages` - Add message to conversation
- `DELETE /v1/conversations/{conversation_id}` - Delete a conversation

### AI Insights
- `GET /v1/ai-insights/subject` - Subject-level learning insights
- `GET /v1/ai-insights/chapter` - Chapter-level learning insights
- `GET /v1/ai-insights/teacher/class` - Teacher class insights

### Monitoring
- `GET /health` - Health summary
- `GET /health/live` - Kubernetes liveness probe
- `GET /health/ready` - Kubernetes readiness probe
- `GET /metrics` - In-process metrics (JSON)

---

## AI Capabilities

See [AI Features Guide](../features/ai-features-quickref) for detailed usage.

### Example: Student Learning Path
```python
from services.ai import ConceptDependencyGraph, CurriculumBuilder

# Extract concepts from documents
graph = ConceptDependencyGraph()
concepts = graph.extract_concepts_from_document(
    text=chapter_text,
    subject_id="physics",
    chapter_id="mechanics"
)

# Find learning path
path = graph.find_learning_path(
    target_concept="Quantum Physics",
    current_knowledge=["Classical Mechanics", "Waves"]
)

print(f"Learn in order: {[c.name for c in path.concepts]}")
print(f"Time needed: {path.total_duration_minutes} min")
```

### Example: Adaptive Practice
```python
from services.ai import AdaptiveQuestionGenerator
from services.ai.adaptive_questions import DifficultyLevel

gen = AdaptiveQuestionGenerator()

# Generate questions at right difficulty
questions = gen.generate_for_concept(
    concept="Photosynthesis",
    difficulty=DifficultyLevel.INTERMEDIATE,
    count=10
)

# Track student progress
gen.update_mastery(
    student_id="student_123",
    concept="Photosynthesis",
    correct=True,
    response_time=20.0
)

# Get recommendations
recs = gen.generate_practice_recommendations("student_123")
print(f"Focus on: {recs['focus_areas']}")
```

### Example: Socratic Discussion
```python
from services.ai import SocraticQuestionGenerator

socratic = SocraticQuestionGenerator()

# Generate critical thinking questions
discussion = socratic.generate_questions(
    topic="Climate Change",
    count=7
)

for q in discussion.questions:
    print(f"[{q.question_type.value}] {q.question}")
```

---

## Configuration

Set these environment variables (in `.env`). MongoDB, the topic collection and an LLM key are needed; most others have defaults:

```bash
# MongoDB
MONGO_URI=mongodb://localhost:27017
MONGO_DB_NAME=...
MONGO_TOPIC_COLLECTION=chaptertopics

# Qdrant
QDRANT_HOST=http://localhost
QDRANT_PORT=6333
QDRANT_VECTOR_SIZE=384

# LLM Provider
LLM_PROVIDER=openrouter  # default only (or: openai, gemini, anthropic); a SuperAdmin can switch the live model from /admin → AI System
OPENROUTER_API_KEY=sk_...  # a provider is only selectable if its key is set
OPENROUTER_URL=https://openrouter.ai/api/v1/chat/completions  # no default
LLM_TEST_TIMEOUT=90      # cap (s) for admin model test / activate checks
# LLM_SETTINGS_SCOPE=... # optional; scope of the saved LLM choice (default: per deployment / local-<ENVIRONMENT>)

# Embeddings
EMBEDDING_PROVIDERS=ollama,google
OLLAMA_BASE_URL=http://localhost:11434

# Processing
QDRANT_CHUNK_SIZE=512
QDRANT_CHUNK_OVERLAP=50
BATCH_SIZE=16            # ingestion embed + upsert batch size

# Question Generation — Context Rotation
QG_CANDIDATE_POOL=200    # Chapter chunks to consider per generation
QG_CANDIDATE_SAMPLE=12   # Chunks randomly sampled and fed to the LLM
```

---

## Project Structure

```
ai-service/
├── main.py                    # FastAPI app
├── config.py                  # Settings (Pydantic)
│
├── services/
│   ├── rag.py                 # Core RAG system
│   ├── upload_service.py       # Document ingestion
│   ├── query_service.py       # Search service
│   ├── generate_question_service.py
│   ├── llm_insights.py
│   └── ai/                    # AI enhancements
│       ├── __init__.py
│       ├── orchestrator.py     # Unified AI API
│       ├── query_expansion.py  # Query enhancement
│       ├── multi_hop_rag.py    # Complex reasoning
│       ├── concept_graph.py    # Learning paths
│       ├── socratic.py         # Critical thinking
│       ├── adaptive_questions.py
│       └── semantic_chunking.py
│
├── db/
│   ├── qdrant_db.py          # Vector DB
│   ├── mongo_db.py           # Metadata
│   └── redis_db.py           # Cache & pub/sub
│
├── utils/
│   ├── embedding.py           # Embedding providers
│   ├── chunker.py            # Text splitting
│   ├── prompt.py             # LLM prompts
│   └── metrics.py            # Monitoring
│
├── eval/                      # RAG evaluation & benchmarking suite
│
└── tests/                     # pytest suite
```

---

## Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/ -v

# Lint
ruff check . --fix

# Type check
mypy . --ignore-missing-imports

# Start server
uvicorn main:app --reload --port 8000
```

---

## Troubleshooting

### Qdrant connection fails
```bash
docker run -p 6333:6333 qdrant/qdrant
```

### Import errors
```bash
pip install -r requirements.txt
```

### Slow embedding generation
```bash
# Use Ollama locally
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_EMBEDDING_MODEL=nomic-embed-text
```

---

## Documentation

- [AI Features Guide](../features/ai-features-quickref) - Detailed AI usage
- An internal improvement guide with best practices lives in the team's own repositories
- [Cross-repo Integration](../features/cross-repo-map) - Backend integration

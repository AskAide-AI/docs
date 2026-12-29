---
title: "AI Service Testing Strategy"
description: "The AI service testing strategy: current coverage, how to run the pytest suite, coverage gaps, and the patterns new tests should follow."
sidebar_position: 550
---

# AI Service Testing Strategy

Current status and recommended approach for testing the AskAideAI AI Service.

## Current Status

**31 test files exist:**

Integration tests (`tests/`):
- `tests/test_api_endpoints.py` — smoke calls to old unversioned insight paths, with no assertions
- `tests/test_progress.py` — manual script with no `test_` functions (needs live MongoDB and an LLM)
- `tests/test_feature_llm.py` — Per-feature LLM selection tests
- `tests/test_active_llm.py` — Live LLM switching tests
- `tests/test_llm_admin.py` — Admin LLM management tests
- `tests/test_teacher_agent.py` — Teacher AI agent tests
- `tests/test_teacher_agent_scenarios.py` — Teacher agent conversation scenarios and policies
- `tests/test_agent_request_trace.py` — Per-request agent trace line

Unit tests (`tests/unit/`):
- `tests/unit/test_chunker.py` — Text chunker unit tests
- `tests/unit/test_language_question_prompt.py` — English and Hindi chapter question rules
- `tests/unit/test_topic_search.py` — Topic matching
- `tools/board_sprint/tests/` — 8 files covering the offline board-paper answer tool
- `tests/unit/test_config.py` — Configuration tests
- `tests/unit/test_rag_filter.py` — RAG filter tests
- `tests/unit/test_generate_question_robustness.py` — Question generation robustness
- `tests/unit/test_document_cleaning.py` — Document cleaning tests
- `tests/unit/test_paper_questions.py` — Written paper question tests
- `tests/unit/test_question_context.py` — Trimmed question-generation context
- `tests/unit/test_question_overshoot.py` — First-round over-asking for questions
- `tests/unit/test_question_prompt.py` — Maths notation rules in the question prompt
- `tests/unit/test_option_letters.py` — Option-letter stripping on MCQ options
- `tests/unit/test_insight_prompts.py` — Second-person student insight prompts
- `tests/unit/test_warmup.py` — Background warm-up switch
- `tests/unit/test_rag_payload_batching.py` — Grouped topic payload writes

All tests use pytest. A bare `pytest` run collects only `tests/`.

## Running Tests

```bash
pytest tests/ -v                # All tests
pytest tests/test_api_endpoints.py -v  # Single file
pytest tests/unit/ -v           # Unit tests only
```

## Coverage Gaps

| Area | Tests Exist | Priority |
|------|-------------|----------|
| Chunker | Yes | — |
| Config | Yes | — |
| RAG filter | Yes | — |
| API endpoints | Smoke only | High |
| Teacher agent | Yes | — |
| **UploadService** | **No** | **High** |
| **QueryService** | **No** | **High** |
| GenerateQuestionService | Partial (context, over-asking, prompt, option letters, robustness) | Medium |
| LLMInsightsService | Partial (prompts only) | Medium |
| **TopicSyncService** | **No** | **Medium** |
| **Embedding** | **No** | **Medium** |
| **LLM providers** | **No** | **Low** |

## Recommended Test Expansion

### Phase 1
1. **UploadService** — Test document ingestion pipeline (chunking → embedding → Qdrant)
2. **QueryService** — Test semantic search and RAG response generation

### Phase 2
1. **GenerateQuestionService** — Test question generation with mocked LLM
2. **LLMInsightsService** — Test insight generation with mocked LLM

### Phase 3
1. Integration tests for full pipeline (upload → search → generate)
2. Provider-specific tests with mocked HTTP calls

## Testing Patterns

### Service with DI (singleton pattern from `services/shared.py`)
```python
# conftest.py
@pytest.fixture
def mock_llm_service(mocker):
    mock = mocker.MagicMock()
    mock.get_response.return_value = [{"response": {"summary": "test"}}]
    return mock

@pytest.fixture
def service(mocker, mock_llm_service):
    from services.query_service import QueryService
    return QueryService(
        rag_service=mocker.MagicMock(),
        llm_service=mock_llm_service,
        redis_db=mocker.MagicMock(),
    )
```

### FastAPI endpoint test
```python
def test_health_endpoint(client):
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "healthy"
```

### Mocking Qdrant/MongoDB
```python
@pytest.fixture
def mock_qdrant(mocker):
    mock = mocker.patch("db.qdrant_db.QdrantDB")
    mock.return_value.search_by_text.return_value = [...]
    return mock
```

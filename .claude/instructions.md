# Claude Code Instructions for RAG System Project

This file contains project-specific instructions and patterns for Claude Code when working in this repository.

## Architecture Overview

See `CLAUDE.md` in the root directory for complete architecture documentation. Key points:

- **Agentic RAG System**: Claude autonomously decides when to search the vector database
- **Tech Stack**: FastAPI backend, Vanilla JS frontend, ChromaDB vector store, Anthropic Claude Sonnet 4
- **Request Flow**: Frontend → FastAPI → RAG System → Session Manager → AI Generator → (optional) Search Tool → Vector Store → ChromaDB

## Development Patterns

### Running Commands

**ALWAYS use `uv run` prefix for Python commands:**
```bash
# Correct
uv run python backend/document_processor.py
cd backend && uv run uvicorn app:app --reload

# Incorrect (will use system Python, not venv)
python backend/document_processor.py
```

### Testing API Changes

After modifying backend code:
1. Restart the server (Ctrl+C and re-run, or use --reload)
2. Test via:
   - Web UI at http://localhost:8000
   - API docs at http://localhost:8000/docs (interactive)
   - curl commands from terminal

### Vector Store Modifications

When modifying vector store logic (`backend/vector_store.py`) or document processing (`backend/document_processor.py`):
1. Delete existing ChromaDB: `rm -rf backend/chroma_db`
2. Re-index documents: `cd backend && uv run python document_processor.py`
3. Restart server to load fresh data

### Configuration Changes

Changes to `backend/config.py` require server restart to take effect.

Key configuration values:
- `ANTHROPIC_MODEL`: Claude model version
- `CHUNK_SIZE` / `CHUNK_OVERLAP`: Text chunking strategy (requires re-indexing if changed)
- `MAX_RESULTS`: Number of vector search results
- `MAX_HISTORY`: Conversation context length

## Code Style Preferences

### Type Hints
Always add type hints for function parameters and return values:
```python
def search(self, query: str, course_name: Optional[str] = None) -> SearchResults:
    pass
```

### Docstrings
Add docstrings for public methods and classes:
```python
def query(self, query: str, session_id: Optional[str] = None) -> Tuple[str, List[str]]:
    """
    Process a user query using the RAG system.

    Args:
        query: User's question
        session_id: Optional session ID for conversation context

    Returns:
        Tuple of (answer, sources)
    """
```

### Function Organization
- Keep functions focused and modular (single responsibility)
- Extract complex logic into separate functions
- Use descriptive names that indicate purpose

## Common Workflows

### Adding New Course Materials
1. Place course files (PDF/DOCX/TXT) in `docs/` directory
2. Run: `cd backend && uv run python document_processor.py`
3. Verify indexing succeeded (check console output)
4. Restart server

### Modifying AI Behavior
1. System prompt: `backend/ai_generator.py` (lines 8-30)
2. Tool definitions: `backend/search_tools.py` (lines 27-50)
3. Test changes thoroughly - prompt changes can have unexpected effects

### Debugging Vector Search
```python
# Test search directly in Python shell
from backend.vector_store import VectorStore
store = VectorStore()
results = store.search("your query", course_name="MCP", limit=5)
print(results)
```

### Session Management
- Sessions are in-memory (lost on server restart)
- To persist sessions, modify `backend/session_manager.py` to use database
- Current limit: 2 exchanges (4 messages) - configurable via MAX_HISTORY

## Important Reminders

- **Never commit .env file** - contains API keys
- **ChromaDB is persistent** - stored in `backend/chroma_db/`, survives restarts
- **Course data is in docs/** - actual course material text files
- **Frontend is static** - served directly by FastAPI, no build step needed
- **API is CORS-enabled** - allows frontend to communicate from same origin

## File Locations Quick Reference

- Main entry point: `backend/app.py`
- RAG orchestrator: `backend/rag_system.py`
- Claude integration: `backend/ai_generator.py`
- Vector search: `backend/vector_store.py`
- Search tools: `backend/search_tools.py`
- Document processing: `backend/document_processor.py`
- Configuration: `backend/config.py`
- Frontend logic: `frontend/script.js`

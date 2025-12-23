# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Retrieval-Augmented Generation (RAG) system** for querying course materials. It uses **agentic RAG** where Claude autonomously decides whether to search the vector database based on the query type, making it more efficient than always-search approaches.

**Tech Stack:**
- Backend: FastAPI (Python 3.13+)
- Frontend: Vanilla JavaScript (no framework)
- AI: Anthropic Claude Sonnet 4 with tool calling
- Vector DB: ChromaDB with all-MiniLM-L6-v2 embeddings
- Package Manager: uv

## Running the Application

### Setup
```bash
# Create .env file with your Anthropic API key
echo "ANTHROPIC_API_KEY=your-key-here" > .env

# Install dependencies
uv sync
```

### Start Server
```bash
# Using run script (recommended)
./run.sh

# OR manually
cd backend && uv run uvicorn app:app --reload --port 8000
```

Access at: http://localhost:8000

### API Documentation
FastAPI auto-generates docs at: http://localhost:8000/docs

## Architecture Overview

### Request Flow
```
User Input (frontend/script.js)
  → POST /api/query {query, session_id}
  → FastAPI endpoint (backend/app.py)
  → RAG System orchestration (backend/rag_system.py)
  → Session Manager retrieves conversation history
  → AI Generator calls Claude API with tool definitions
  → Claude decides: Use search tool or answer directly?
     If search needed:
       → Search Tool (backend/search_tools.py)
       → Vector Store semantic search (backend/vector_store.py)
       → ChromaDB query with embeddings
       → Return top 5 relevant chunks
  → Claude generates final answer using search context
  → Response: {answer, sources, session_id}
  → Frontend displays answer with source citations
```

### Core Components

**backend/rag_system.py** - Central orchestrator
- Coordinates all components (session, AI, tools, vector store)
- Main entry point: `query(query, session_id)` returns `(answer, sources)`
- Manages conversation flow and session updates

**backend/ai_generator.py** - Claude API integration
- Model: claude-sonnet-4-20250514 (configured in backend/config.py)
- System prompt instructs Claude to use search tool ONLY for course-specific questions
- Handles tool calling loop: initial call → tool execution → final response
- Temperature: 0 for deterministic responses

**backend/search_tools.py** - Tool definitions for Claude
- `CourseSearchTool` provides semantic search capability
- Tool schema defines parameters: query (required), course_name (optional), lesson_number (optional)
- Claude autonomously decides when to invoke this tool
- Tracks sources from search results for citation

**backend/vector_store.py** - ChromaDB interface
- Two collections: `course_catalog` (metadata) and `course_content` (chunks)
- `search()` method handles:
  - Semantic course name resolution (partial matches work, e.g., "MCP" → full title)
  - Filter building for course/lesson combinations
  - ChromaDB querying with embeddings
- Default: returns top 5 results (MAX_RESULTS in config.py)

**backend/document_processor.py** - Document ingestion
- Processes course files from docs/ directory (PDF, DOCX, TXT)
- Extracts metadata: course title, link, instructor
- Identifies lessons with regex: `Lesson (\d+): (.+)`
- Chunks text by sentences (800 char chunks, 100 char overlap)
- Adds context to chunks: "Course [title] Lesson [N] content: [text]"
- Creates CourseChunk objects with metadata for filtering

**backend/session_manager.py** - Conversation context
- Maintains in-memory conversation history per session
- Limits: MAX_HISTORY (2 exchanges = 4 messages total)
- Format: "User: [msg]\nAssistant: [msg]\n..."
- Session IDs: UUID strings, created on first query if not provided

**backend/models.py** - Pydantic data models
- `QueryRequest`, `QueryResponse` for API contracts
- `CourseChunk` for document processing with course/lesson metadata
- `CourseMetadata` for course catalog information

**backend/app.py** - FastAPI server
- Endpoints: `/api/query` (main), `/api/courses` (stats)
- CORS enabled for frontend communication
- Serves static frontend files from `../frontend`
- Initializes RAG system on startup (singleton instance)

**backend/config.py** - Configuration
- Environment: loads from .env file
- Key settings: ANTHROPIC_API_KEY, ANTHROPIC_MODEL, CHUNK_SIZE, MAX_RESULTS, MAX_HISTORY
- ChromaDB path: ./chroma_db (persistent storage)

### Frontend Structure

**frontend/index.html** - Chat interface
- Input field: `<input id="chatInput">` captures user queries
- Event listeners: Enter key and send button both trigger `sendMessage()`

**frontend/script.js** - API communication
- `sendMessage()`: POSTs to `/api/query` with {query, session_id}
- Session persistence: maintains `currentSessionId` across requests
- Response handling: displays answer with clickable source tags
- `loadCourseStats()`: fetches course metadata for sidebar

**frontend/style.css** - UI styling

## Key Design Patterns

### Agentic RAG
Unlike traditional RAG that always searches, Claude decides whether search is needed:
- General questions: Claude answers directly without search
- Course-specific questions: Claude invokes search tool, receives results, synthesizes answer
- This reduces unnecessary vector searches and improves response quality

### Tool Calling Flow
1. First API call includes tool definitions with `tool_choice: auto`
2. Claude returns either text response OR tool_use blocks
3. If `stop_reason == "tool_use"`: execute tools, format results
4. Second API call with tool results in user message
5. Claude generates final response incorporating search context

### Session Management
- Frontend maintains session ID in JavaScript variable
- Backend creates new session if none provided
- Conversation history enables follow-up questions with context
- Limited history prevents token bloat (configurable via MAX_HISTORY)

### Vector Search with Metadata Filtering
- Course name resolution uses semantic search on course_catalog collection
- Supports partial matching: "MCP" matches "MCP: Build Rich-Context AI Apps"
- Filters combine: can search specific course + specific lesson
- ChromaDB filter format: `{"course_title": "...", "lesson_number": N}`

## Data Initialization

Course materials are stored as text files in `docs/` directory. To add new courses or re-index:

1. Add course files (PDF/DOCX/TXT) to `docs/` directory
2. Run document processor to rebuild ChromaDB:
   ```bash
   cd backend
   uv run python document_processor.py
   ```
3. Restart server to load new data

**Course file format expectations:**
- Metadata at start: Course title, link, instructor
- Lesson markers: "Lesson 1:", "Lesson 2:", etc.
- Plain text or extractable format (PDF/DOCX supported)

## Configuration

All settings in `backend/config.py`:
- **ANTHROPIC_MODEL**: Change Claude model version
- **CHUNK_SIZE/CHUNK_OVERLAP**: Adjust text chunking strategy
- **MAX_RESULTS**: Number of vector search results
- **MAX_HISTORY**: Conversation context length
- **EMBEDDING_MODEL**: Change embedding model (requires re-indexing)

## ChromaDB Persistence

ChromaDB data stored at `./chroma_db` (relative to backend directory):
- Persists between server restarts
- Delete directory to force re-indexing
- Collections: `course_catalog`, `course_content`

## Important Code Locations

### Request Processing
- API endpoint handler: `backend/app.py:56` (`query_documents()`)
- RAG orchestration: `backend/rag_system.py:102` (`query()`)
- Claude API call: `backend/ai_generator.py:43` (`generate_response()`)
- Tool execution: `backend/search_tools.py:52` (`execute()`)

### Vector Search
- Main search method: `backend/vector_store.py:61` (`search()`)
- Course name resolution: `backend/vector_store.py:102` (`_resolve_course_name()`)
- Filter building: `backend/vector_store.py:118` (`_build_filter()`)

### Document Processing
- Process documents: `backend/document_processor.py:97` (`process_course_document()`)
- Text chunking: `backend/document_processor.py:25` (`chunk_text()`)
- Context addition: `backend/document_processor.py:234` (chunk content formatting)

### Frontend
- User input capture: `frontend/script.js:45` (`sendMessage()`)
- API request: `frontend/script.js:63` (fetch to `/api/query`)
- Response display: `frontend/script.js:74` (response handling)

## Debugging Tips

### Check ChromaDB Contents
```python
# In Python shell from backend directory
from vector_store import VectorStore
store = VectorStore()
results = store.search("your query", limit=5)
print(results)
```

### Test Search Tool Directly
```python
from search_tools import CourseSearchTool
from vector_store import VectorStore
tool = CourseSearchTool(VectorStore())
result = tool.execute("query", course_name="MCP", lesson_number=1)
print(result)
```

### View Session History
Sessions are in-memory, lost on restart. To persist, modify `session_manager.py` to use database storage.

### API Logs
FastAPI outputs request logs to console. Check for:
- Query processing errors
- Claude API call failures (check ANTHROPIC_API_KEY)
- Vector store initialization issues (ChromaDB path permissions)

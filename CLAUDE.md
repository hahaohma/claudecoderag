# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Application

The server must be started from the `backend/` directory (startup code loads `../docs` and `../frontend` relative to it):

```bash
cd backend && uv run uvicorn app:app --reload --port 8000
```

Or via the convenience script from the project root:
```bash
./run.sh
```

**Prerequisite:** A `.env` file in the project root with:
```
ANTHROPIC_API_KEY=your-key-here
```

**Platform note (macOS Intel):** `uv sync` may fail due to `onnxruntime`/`torch` lacking wheels for `macosx_10_16_x86_64`. Always use `uv run` to start the server — do not invoke pip directly.

Once running:
- Web UI: `http://localhost:8000`
- API docs: `http://localhost:8000/docs`

## Architecture

This is a **tool-based RAG system** — Claude decides whether to search the vector store on each query, rather than retrieval being forced on every request.

### Request Flow

```
POST /api/query
  → RAGSystem.query()
    → AIGenerator.generate_response()   # First Claude call with tools offered
      → [if Claude calls tool] CourseSearchTool.execute()
        → VectorStore.search()          # ChromaDB semantic search
      → AIGenerator._handle_tool_execution()  # Second Claude call with search results
    → SessionManager.add_exchange()     # Persist conversation history
  → ToolManager.get_last_sources()      # Sources for UI attribution
```

### Component Responsibilities

| File | Role |
|---|---|
| `app.py` | FastAPI app, two endpoints (`POST /api/query`, `GET /api/courses`), startup document ingestion |
| `rag_system.py` | Orchestrator — wires all components together, handles document ingestion and query routing |
| `ai_generator.py` | Wraps Anthropic API; handles both direct responses and the two-turn tool-use pattern |
| `vector_store.py` | ChromaDB wrapper with two collections: `course_catalog` (one doc/course) and `course_content` (chunks) |
| `document_processor.py` | Parses course text files, splits into lessons, chunks text sentence-by-sentence |
| `search_tools.py` | `Tool` ABC + `CourseSearchTool` + `ToolManager`; tool definitions formatted for Anthropic's API |
| `session_manager.py` | In-memory conversation history, keyed by session ID, capped at `MAX_HISTORY * 2` messages |
| `config.py` | Single `Config` dataclass loaded from `.env`; imported as singleton `config` |
| `models.py` | Pydantic models: `Course`, `Lesson`, `CourseChunk` |

### Two ChromaDB Collections

- **`course_catalog`**: One document per course (course title text). Used for fuzzy course name resolution via semantic search. ID = course title. Lessons stored as JSON in metadata.
- **`course_content`**: One document per chunk. Used for actual semantic search. ID = `{course_title}_{chunk_index}`. Metadata includes `course_title`, `lesson_number`, `chunk_index`.

### Course Document Format

Documents in `docs/` must follow this structure:
```
Course Title: <title>
Course Link: <url>
Course Instructor: <name>
Lesson 0: <lesson title>
Lesson Link: <url>
<lesson content...>
Lesson 1: <next lesson title>
...
```
The course title is used as the unique ID in ChromaDB — duplicate titles are silently skipped on re-ingestion.

### Adding a New Tool

1. Create a class extending `Tool` in `search_tools.py` (implement `get_tool_definition()` and `execute()`)
2. Register it in `RAGSystem.__init__()` via `self.tool_manager.register_tool(your_tool)`

The `ToolManager` handles routing Claude's tool calls to the correct implementation and aggregating sources.

### Key Configuration (`config.py`)

| Setting | Default | Effect |
|---|---|---|
| `ANTHROPIC_MODEL` | `claude-sonnet-4-20250514` | Claude model for generation |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | Sentence-transformers model for ChromaDB |
| `CHUNK_SIZE` | `800` | Max characters per chunk |
| `CHUNK_OVERLAP` | `100` | Overlap between consecutive chunks |
| `MAX_RESULTS` | `5` | Max chunks returned per search |
| `MAX_HISTORY` | `2` | Conversation turns retained per session |
| `CHROMA_PATH` | `./chroma_db` | Persistent vector DB location (relative to `backend/`) |

Sessions are in-memory only — they reset on server restart. ChromaDB is persistent on disk.

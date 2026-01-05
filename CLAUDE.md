# CLAUDE.md - AI Assistant Guide

This document provides essential context for AI assistants working with this codebase.

## Project Overview

**Course Materials RAG System** - A full-stack web application that enables users to query course materials using semantic search and AI-powered responses. Built with FastAPI, ChromaDB, and Anthropic's Claude API.

## Quick Start

```bash
# Prerequisites: Python 3.13+, uv package manager, Anthropic API key

# Install dependencies
uv sync

# Set up environment
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY

# Run the application
./run.sh
# Or manually: cd backend && uv run uvicorn app:app --reload --port 8000

# Access at http://localhost:8000
```

## Project Structure

```
learning-cc-ragbot/
├── backend/                    # Python FastAPI backend
│   ├── app.py                 # FastAPI application entry point
│   ├── rag_system.py          # Main RAG orchestrator
│   ├── document_processor.py  # Document parsing & chunking
│   ├── vector_store.py        # ChromaDB integration
│   ├── ai_generator.py        # Claude API integration
│   ├── search_tools.py        # Tool definitions for Claude
│   ├── session_manager.py     # Conversation state management
│   ├── models.py              # Pydantic data models
│   └── config.py              # Configuration settings
├── frontend/                   # Vanilla JS web UI
│   ├── index.html             # HTML structure
│   ├── script.js              # Client-side logic
│   └── style.css              # Styling (dark theme)
├── docs/                       # Course material files (*.txt)
├── pyproject.toml             # Project dependencies
├── run.sh                     # Startup script
└── .env.example               # Environment template
```

## Technology Stack

### Backend
- **FastAPI 0.116.1** - REST API framework
- **Uvicorn 0.35.0** - ASGI server
- **ChromaDB 1.0.15** - Vector database for semantic search
- **Sentence-Transformers 5.0.0** - Embeddings (all-MiniLM-L6-v2)
- **Anthropic 0.58.2** - Claude API client
- **Python 3.13+** with uv package manager

### Frontend
- Vanilla JavaScript (no frameworks)
- HTML5 / CSS3 with CSS variables
- Marked.js for markdown rendering

## Architecture

### Data Flow
```
User Query → FastAPI → RAGSystem → AIGenerator (Claude)
                                        ↓
                                   Tool Call (search)
                                        ↓
                                   VectorStore (ChromaDB)
                                        ↓
                                   Search Results → Claude → Response
```

### Key Components

1. **RAGSystem** (`rag_system.py`) - Main orchestrator integrating all components
2. **DocumentProcessor** (`document_processor.py`) - Parses course files, extracts metadata, creates chunks
3. **VectorStore** (`vector_store.py`) - ChromaDB with two collections: `course_catalog` and `course_content`
4. **AIGenerator** (`ai_generator.py`) - Claude API with tool-use capability
5. **SearchTools** (`search_tools.py`) - Tool definitions for course content search
6. **SessionManager** (`session_manager.py`) - In-memory conversation history

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/query` | POST | Submit a query, get AI response with sources |
| `/api/courses` | GET | Get course statistics and titles |
| `/` | GET | Serve frontend application |
| `/docs` | GET | FastAPI Swagger documentation |

### Query Request/Response
```json
// POST /api/query
// Request
{ "query": "string", "session_id": "optional string" }

// Response
{ "answer": "string", "sources": ["string"], "session_id": "string" }
```

## Development Guidelines

### Code Style
- Python: Follow PEP 8 conventions
- Use type hints where appropriate
- Keep functions focused and modular
- Document complex logic with comments

### Configuration
Key settings in `config.py`:
- `ANTHROPIC_MODEL`: claude-sonnet-4-20250514
- `EMBEDDING_MODEL`: all-MiniLM-L6-v2
- `CHUNK_SIZE`: 800 characters
- `CHUNK_OVERLAP`: 100 characters
- `MAX_RESULTS`: 5 search results
- `MAX_HISTORY`: 2 conversation exchanges

### Adding New Course Files
1. Place `.txt` files in the `docs/` directory
2. Format: Course title on line 1, optional link on line 2, instructor on line 3
3. Mark lessons with `Lesson N: [Title]` pattern
4. Restart the server to load new content

### Modifying the RAG Pipeline
- Chunking strategy: `document_processor.py` → `_create_chunks()`
- Search behavior: `vector_store.py` → `search()`
- AI prompts: `ai_generator.py` → `SYSTEM_PROMPT`
- Tool definitions: `search_tools.py` → `CourseSearchTool`

## Common Tasks

### Running the Server
```bash
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Clearing the Vector Database
Delete the `backend/chroma_db/` directory and restart the server.

### Debugging
- FastAPI auto-generates API docs at `/docs`
- Server logs show query processing and tool calls
- Check browser console for frontend errors

## File Descriptions

| File | Purpose |
|------|---------|
| `app.py` | FastAPI app, routes, CORS, static files |
| `rag_system.py` | Coordinates document loading and query processing |
| `document_processor.py` | Parses text files, extracts metadata, chunks content |
| `vector_store.py` | ChromaDB operations, semantic search, course resolution |
| `ai_generator.py` | Claude API calls, tool handling, response generation |
| `search_tools.py` | Tool interface for Claude to search course content |
| `session_manager.py` | Tracks conversation history per session |
| `models.py` | Pydantic models: Course, Lesson, CourseChunk |
| `config.py` | Environment variables and default settings |

## Known Limitations

- **No persistence**: Sessions are in-memory only
- **No authentication**: Open access to all endpoints
- **Development CORS**: All origins allowed
- **No tests**: Test suite not yet implemented
- **Simple session IDs**: Sequential integers (not secure)

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | API key for Claude |

## Troubleshooting

### "Module not found" errors
Run `uv sync` to install dependencies.

### "API key not found" errors
Ensure `.env` file exists with valid `ANTHROPIC_API_KEY`.

### Empty search results
Check that course files exist in `docs/` and the server has loaded them on startup.

### ChromaDB errors
Delete `backend/chroma_db/` and restart to rebuild the vector store.

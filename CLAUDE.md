# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Application

### Quick Start
```bash
# Ensure .env file exists with ANTHROPIC_API_KEY
./run.sh
```

### Manual Start
```bash
# Install dependencies (uses uv package manager)
uv sync

# Start the server from backend directory
cd backend && uv run uvicorn app:app --reload --port 8000
```

Access at:
- Web Interface: `http://localhost:8000`
- API Documentation: `http://localhost:8000/docs`

## Architecture Overview

This is a **Retrieval-Augmented Generation (RAG) system** for course materials. The key architectural pattern is:

**Document → Chunks → Embeddings → Vector Store → Semantic Search → Tool-Based AI Generation**

### Core Flow Pattern

1. **Two-Phase Claude API Usage**: Every query makes TWO API calls:
   - **Call #1**: Claude decides whether to use the `search_course_content` tool
   - **Call #2**: Claude synthesizes final answer using search results

2. **Tool-Based Search**: Instead of directly passing context to Claude, the system gives Claude a tool that searches the vector database. Claude invokes this tool when needed.

3. **Agentic Pattern**: The AI Generator (`ai_generator.py`) orchestrates tool execution between Claude API calls, following the pattern:
   ```
   User Query → Claude (decides tool use) → Execute Tool → Claude (synthesize answer)
   ```

### Component Orchestration

**RAGSystem** (`rag_system.py`) is the main orchestrator that coordinates:
- **SessionManager**: Conversation history (keeps last 2 exchanges)
- **AIGenerator**: Claude API interaction with tool execution loop
- **ToolManager**: Registry and executor for search tools
- **VectorStore**: ChromaDB interface with semantic search
- **DocumentProcessor**: Processes course documents into chunks

### Key Architectural Decisions

1. **Dual Collection Strategy** (VectorStore):
   - `course_catalog`: Stores course metadata (titles, instructors) for course name resolution
   - `course_content`: Stores actual content chunks for semantic search
   - Allows fuzzy course name matching (e.g., "MCP" matches "Introduction to MCP")

2. **Sentence-Based Chunking** (DocumentProcessor):
   - 800 character chunks with 100 character overlap
   - Preserves sentence boundaries (won't split mid-sentence)
   - Each chunk prepended with course/lesson context for better retrieval

3. **Tool Execution Architecture** (AIGenerator):
   - `_handle_tool_execution()` manages the conversation state between tool calls
   - Messages array grows: `[user] → [user, assistant_with_tool] → [user, assistant_with_tool, user_with_results]`
   - Second API call excludes tools to force final answer generation

4. **Session Context Management**:
   - Maintains only last `MAX_HISTORY` (2) exchanges to avoid token bloat
   - Formatted as string and appended to system prompt (not as message history)
   - Enables follow-up questions without manual context passing

## Document Format Expected

Course documents in `docs/` folder must follow this structure:
```
Course Title: [title]
Course Link: [url]
Course Instructor: [instructor]

Lesson 0: [lesson title]
Lesson Link: [lesson url]
[lesson content...]

Lesson 1: [lesson title]
Lesson Link: [lesson url]
[lesson content...]
```

The system auto-loads all documents from `docs/` on startup and skips already-processed courses.

## Configuration

Key settings in `backend/config.py`:
- `ANTHROPIC_MODEL`: "claude-sonnet-4-20250514"
- `EMBEDDING_MODEL`: "all-MiniLM-L6-v2" (384-dim embeddings)
- `CHUNK_SIZE`: 800 (characters per chunk)
- `CHUNK_OVERLAP`: 100 (overlap between chunks)
- `MAX_RESULTS`: 5 (search results returned)
- `MAX_HISTORY`: 2 (conversation exchanges remembered)

## Critical Implementation Details

### Vector Search with Filters
The `VectorStore.search()` method supports optional filtering:
```python
search(query, course_name=None, lesson_number=None)
```
- If `course_name` provided: First resolves via semantic search on `course_catalog`, then filters content
- Filters use ChromaDB's `where` clause with `$and` for combined conditions
- Empty results return `SearchResults.empty()` with error message

### Tool Result Formatting
Search results are formatted with headers for context:
```
[Course Title - Lesson N]
Course Title Lesson N content: [actual chunk text]
```
This format helps Claude understand the source and structure of information.

### Session ID Lifecycle
- Frontend starts with `session_id: null`
- Backend creates session on first query
- Session ID returned and used for subsequent queries in same conversation
- Sessions stored in-memory (lost on server restart)

## Common Pitfalls

1. **Don't modify system prompt structure**: The static `SYSTEM_PROMPT` in `AIGenerator` is carefully tuned for single-search behavior. The instruction "One search per query maximum" prevents excessive API calls.

2. **ChromaDB collection persistence**: Collections are persistent at `./chroma_db`. To reset data, use `VectorStore.clear_all_data()` or delete the directory.

3. **Chunk context is critical**: When modifying `DocumentProcessor.chunk_text()`, ensure context prefixes are maintained. Without them, search results lack course/lesson information.

4. **Tool definitions must match execution**: The schema in `CourseSearchTool.get_tool_definition()` must exactly match the parameters in `execute()`. Claude uses this schema to generate tool calls.

5. **Frontend serves from backend**: FastAPI mounts `frontend/` as static files. Changes to HTML/CSS/JS require no rebuild but may need cache clearing.

## API Endpoints

- `POST /api/query`: Main query endpoint
  - Request: `{query: str, session_id: str | null}`
  - Response: `{answer: str, sources: list[str], session_id: str}`

- `GET /api/courses`: Course statistics
  - Response: `{total_courses: int, course_titles: list[str]}`

## Development Notes

### Adding New Tools
1. Create class inheriting from `Tool` (ABC in `search_tools.py`)
2. Implement `get_tool_definition()` and `execute()`
3. Register with `ToolManager` in `RAGSystem.__init__()`
4. Update system prompt in `AIGenerator` if tool behavior needs explanation

### Modifying Search Behavior
- **Increasing results**: Change `MAX_RESULTS` in config
- **Different embeddings**: Change `EMBEDDING_MODEL` and clear ChromaDB
- **Filtering logic**: Modify `VectorStore._build_filter()`
- **Result ranking**: Adjust in `VectorStore.search()` or post-process in `CourseSearchTool._format_results()`

### Debugging Tool Execution
The `_handle_tool_execution()` method prints tool results. To trace:
1. Check if `response.stop_reason == "tool_use"`
2. Inspect `content_block.input` for Claude's tool parameters
3. Verify `tool_result` matches expected format
4. Ensure final response synthesizes the tool results correctly

## Documentation
- `notes/query-flow.md`: Detailed step-by-step query processing flow
- `notes/sequence-diagram.md`: ASCII sequence diagram of component interactions
- `notes/flow-diagram.mmd`: Mermaid diagram (render at mermaid.live)

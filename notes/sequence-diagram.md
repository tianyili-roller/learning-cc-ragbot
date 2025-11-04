# Query Processing Sequence Diagram

This ASCII sequence diagram illustrates the temporal flow of interactions between all system components when processing a user query.

## Diagram

```
User    Frontend   FastAPI    RAGSystem  SessionMgr  AIGenerator  Claude   ToolMgr   VectorStore  ChromaDB
 |          |          |           |          |           |          |         |            |          |
 |--query-->|          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |      [show loading] |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |--POST--->|           |          |           |          |         |            |          |
 |          | /api/query           |          |           |          |         |            |          |
 |          | {query,              |          |           |          |         |            |          |
 |          |  session_id}         |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |      [create session if needed] |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |--query--->|          |           |          |         |            |          |
 |          |          | (text,    |          |           |          |         |            |          |
 |          |          | session_id)          |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |--get_history-------->|          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |<--last 2 exchanges---|          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |--generate_response-->|          |         |            |          |
 |          |          |           | (query, history,     |          |         |            |          |
 |          |          |           |  tools, tool_mgr)    |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |   ╔═══════════════════════════════════════════════════╗
 |          |          |           |          |   ║ CLAUDE API CALL #1 (Tool Decision)               ║
 |          |          |           |          |   ╚═══════════════════════════════════════════════════╝
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |--create->|         |            |          |
 |          |          |           |          |           | messages |         |            |          |
 |          |          |           |          |           | +system  |         |            |          |
 |          |          |           |          |           | +tools   |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |<-response|         |            |          |
 |          |          |           |          |           | tool_use:|         |            |          |
 |          |          |           |          |           | search_  |         |            |          |
 |          |          |           |          |           | course_  |         |            |          |
 |          |          |           |          |           | content  |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |   ╔═══════════════════════════════════════════════════╗
 |          |          |           |          |   ║ TOOL EXECUTION PHASE                              ║
 |          |          |           |          |   ╚═══════════════════════════════════════════════════╝
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |    [_handle_tool_execution()]  |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |--execute_tool----->|            |          |
 |          |          |           |          |           | ("search_          |            |          |
 |          |          |           |          |           |  course_content",  |            |          |
 |          |          |           |          |           |  query="...")      |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |---search(query)---->|          |
 |          |          |           |          |           |          |         | course_name|          |
 |          |          |           |          |           |          |         | lesson_num |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |      [embed query]  |          |
 |          |          |           |          |           |          |      [with Sentence |          |
 |          |          |           |          |           |          |       Transformer]  |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |--query---->|          |
 |          |          |           |          |           |          |         | (embeddings|          |
 |          |          |           |          |           |          |         |  n_results=5)         |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |      [vector search]  |
 |          |          |           |          |           |          |         |      [cosine similarity]
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |<-top 5-----|          |
 |          |          |           |          |           |          |         | chunks+    |          |
 |          |          |           |          |           |          |         | metadata   |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |<-SearchResults------|          |
 |          |          |           |          |           |          |  (documents,        |          |
 |          |          |           |          |           |          |   metadata,         |          |
 |          |          |           |          |           |          |   distances)        |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          | [format results]    |          |
 |          |          |           |          |           |          | [store sources]     |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |<-formatted results-|            |          |
 |          |          |           |          |           | "[Course-Lesson]\n |            |          |
 |          |          |           |          |           |  content..."       |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |   ╔═══════════════════════════════════════════════════╗
 |          |          |           |          |   ║ CLAUDE API CALL #2 (Final Answer)                ║
 |          |          |           |          |   ╚═══════════════════════════════════════════════════╝
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |--create->|         |            |          |
 |          |          |           |          |           | messages:|         |            |          |
 |          |          |           |          |           | [query,  |         |            |          |
 |          |          |           |          |           |  tool_use|         |            |          |
 |          |          |           |          |           |  results]|         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |<-response|         |            |          |
 |          |          |           |          |           | "This    |         |            |          |
 |          |          |           |          |           | course..." |       |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |<--generated response-|          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |--get_last_sources----------->   |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |<-sources array---------------|  |         |            |          |
 |          |          |           | ["Course-Lesson 0",...]      |  |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |--reset_sources--------------->  |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |--add_exchange------->|          |         |            |          |
 |          |          |           | (query, response)    |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |           |          | [store in history]   |         |            |          |
 |          |          |           |          | [keep last 2]        |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |          |<-(answer, sources)---|          |           |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |          |<-JSON----|           |          |           |          |         |            |          |
 |          | {answer, |           |          |           |          |         |            |          |
 |          |  sources,|           |          |           |          |         |            |          |
 |          |  session_id}         |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |   [remove loading]  |           |          |           |          |         |            |          |
 |   [marked.parse()]  |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
 |<-display-|          |           |          |           |          |         |            |          |
 | answer + |          |           |          |           |          |         |            |          |
 | sources  |          |           |          |           |          |         |            |          |
 |          |          |           |          |           |          |         |            |          |
```

## Component Descriptions

### Actors (Left to Right)

1. **User**: End user interacting with the web interface
2. **Frontend** (`script.js`): JavaScript client handling UI and API calls
3. **FastAPI** (`app.py`): Web server with REST API endpoints
4. **RAGSystem** (`rag_system.py`): Main orchestrator coordinating all components
5. **SessionMgr** (`session_manager.py`): Manages conversation history
6. **AIGenerator** (`ai_generator.py`): Handles Claude API interactions
7. **Claude**: Anthropic's Claude AI model (external service)
8. **ToolMgr** (`search_tools.py`): Tool registry and execution manager
9. **VectorStore** (`vector_store.py`): Vector database interface
10. **ChromaDB**: Vector database for semantic search (external library)

## Key Phases

### Phase 1: Tool Decision (Claude API Call #1)
- Claude receives user query with conversation history
- System prompt includes tool definitions
- Claude decides to use `search_course_content` tool
- Returns tool_use response with parameters

### Phase 2: Tool Execution
- AIGenerator extracts tool parameters
- ToolManager routes to CourseSearchTool
- VectorStore embeds query and searches ChromaDB
- Returns top 5 relevant chunks with metadata
- Results formatted with course/lesson context
- Sources tracked for UI display

### Phase 3: Final Answer (Claude API Call #2)
- AIGenerator sends conversation including tool results
- Claude synthesizes natural language answer
- No tools provided in this call
- Returns complete response text

### Phase 4: Post-Processing
- Sources retrieved from ToolManager
- Session history updated with new exchange
- Response returned to FastAPI
- Frontend displays markdown-rendered answer

## Notation Guide

- `|` : Vertical lifeline (actor exists but idle)
- `-->` : Synchronous message/call from one actor to another
- `<--` : Response/return value
- `[action]` : Internal processing within an actor
- `╔═══╗` : Important phase boundary marker

## Timing Characteristics

- **Total latency**: ~2-5 seconds (depends on Claude API)
- **Claude Call #1**: ~1-2 seconds
- **Vector search**: ~100-500ms
- **Claude Call #2**: ~1-2 seconds
- **Frontend rendering**: <100ms

## Related Files

- Query flow details: `query-flow.md`
- Mermaid diagram: `flow-diagram.mmd`
- Source code: `../backend/` and `../frontend/`

# Complete Query Flow: Frontend → Backend → Response

This document traces the complete flow of how a user query is processed from frontend input to displayed response.

## Overview

The system processes queries through a multi-stage pipeline involving semantic search, AI tool usage, and conversation context management. Each query typically results in **2 Claude API calls**: one for tool decision-making and another for answer synthesis.

---

## Detailed Flow

### **1. Frontend - User Input** (`script.js:45-96`)

**User Action**: User types a question and clicks send button

**Frontend Processing**:
- `sendMessage()` function captures query from input field
- Displays user message in chat interface (`addMessage(query, 'user')`)
- Shows animated loading indicator
- Makes POST request to backend API:
  ```javascript
  fetch('/api/query', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      query: "What is this course about?",
      session_id: currentSessionId  // null for first query
    })
  })
  ```

---

### **2. Backend - API Endpoint** (`app.py:56-74`)

**FastAPI Request Handler**:
- `query_documents()` async function receives the POST request
- Creates new session if `session_id` is null:
  ```python
  if not session_id:
      session_id = rag_system.session_manager.create_session()
  ```
- Delegates to RAG system:
  ```python
  answer, sources = rag_system.query(request.query, session_id)
  ```
- Returns JSON response with answer, sources, and session_id

---

### **3. RAG System Orchestration** (`rag_system.py:102-140`)

**Main Query Processing**:

1. **Builds prompt**:
   ```python
   prompt = f"Answer this question about course materials: {query}"
   ```

2. **Retrieves conversation history** from session manager:
   - Gets last 2 conversation exchanges (4 messages total)
   - Formatted as: `"User: ...\nAssistant: ...\nUser: ...\nAssistant: ..."`

3. **Calls AI Generator** with full context:
   ```python
   response = self.ai_generator.generate_response(
       query=prompt,
       conversation_history=history,
       tools=self.tool_manager.get_tool_definitions(),
       tool_manager=self.tool_manager
   )
   ```

4. **Post-processing**:
   - Retrieves sources from tool manager
   - Resets sources for next query
   - Updates session history with new exchange
   - Returns `(response, sources)` tuple

---

### **4. AI Generator - First API Call** (`ai_generator.py:43-87`)

**Claude Tool Decision Phase**:

1. **Constructs system prompt**:
   ```python
   system_content = (
       SYSTEM_PROMPT +  # Static instructions about tool usage
       "\n\nPrevious conversation:\n" + conversation_history
   )
   ```

2. **Makes first Claude API call**:
   ```python
   response = anthropic.messages.create(
       model="claude-sonnet-4-20250514",
       messages=[{"role": "user", "content": query}],
       system=system_content,
       tools=[search_tool_definition],
       tool_choice={"type": "auto"},
       max_tokens=800,
       temperature=0
   )
   ```

3. **Claude responds with tool_use**:
   ```json
   {
     "stop_reason": "tool_use",
     "content": [
       {
         "type": "tool_use",
         "id": "toolu_123",
         "name": "search_course_content",
         "input": {
           "query": "course overview introduction",
           "course_name": null,
           "lesson_number": null
         }
       }
     ]
   }
   ```

4. **Triggers tool execution** if `stop_reason == "tool_use"`

---

### **5. Tool Execution Phase** (`ai_generator.py:89-135`)

**Handling Tool Execution** (`_handle_tool_execution()`):

1. **Builds conversation history**:
   ```python
   messages = [
       {"role": "user", "content": original_query},
       {"role": "assistant", "content": initial_response.content}
   ]
   ```

2. **Executes all tool calls**:
   ```python
   for content_block in initial_response.content:
       if content_block.type == "tool_use":
           tool_result = tool_manager.execute_tool(
               content_block.name,
               **content_block.input
           )
   ```

3. **Collects tool results**:
   ```python
   tool_results.append({
       "type": "tool_result",
       "tool_use_id": content_block.id,
       "content": tool_result
   })
   ```

4. **Adds results to conversation**:
   ```python
   messages.append({"role": "user", "content": tool_results})
   ```

---

### **6. Tool Manager & Search Tool** (`search_tools.py:52-114`)

**CourseSearchTool Execution**:

1. **ToolManager routes the call**:
   ```python
   def execute_tool(self, tool_name: str, **kwargs) -> str:
       return self.tools[tool_name].execute(**kwargs)
   ```

2. **CourseSearchTool.execute()** receives parameters:
   - `query`: "course overview introduction"
   - `course_name`: None (optional)
   - `lesson_number`: None (optional)

3. **Delegates to VectorStore**:
   ```python
   results = self.store.search(
       query=query,
       course_name=course_name,
       lesson_number=lesson_number
   )
   ```

4. **Formats results** with context:
   ```
   [Introduction to MCP - Lesson 0]
   Course Introduction to MCP Lesson 0 content: This course covers...

   [Introduction to MCP - Lesson 1]
   Course Introduction to MCP Lesson 1 content: In this lesson...
   ```

5. **Stores sources** for UI display:
   ```python
   self.last_sources = ["Introduction to MCP - Lesson 0", "Introduction to MCP - Lesson 1", ...]
   ```

---

### **7. Vector Store Search** (`vector_store.py:61-100`)

**Semantic Search Process**:

1. **Resolves course name** (if provided):
   ```python
   if course_name:
       course_title = self._resolve_course_name(course_name)
       # Uses vector search to find best matching course
   ```

2. **Builds filter dictionary**:
   ```python
   filter_dict = self._build_filter(course_title, lesson_number)
   # Examples:
   # {"course_title": "Introduction to MCP"}
   # {"lesson_number": 1}
   # {"$and": [{"course_title": "..."}, {"lesson_number": 1}]}
   ```

3. **Embeds query** using SentenceTransformer:
   - Model: `all-MiniLM-L6-v2`
   - Converts text to 384-dimensional vector

4. **Queries ChromaDB**:
   ```python
   results = self.course_content.query(
       query_texts=[query],
       n_results=5,  # max_results from config
       where=filter_dict
   )
   ```

5. **Returns SearchResults**:
   ```python
   SearchResults(
       documents=[chunk1_text, chunk2_text, ...],
       metadata=[
           {"course_title": "...", "lesson_number": 0, "chunk_index": 0},
           ...
       ],
       distances=[0.23, 0.34, 0.45, ...]  # Cosine distances
   )
   ```

---

### **8. ChromaDB Vector Search** (`vector_store.py:40-52`)

**Database Operations**:

1. **Collection structure**:
   - `course_catalog`: Course metadata (titles, instructors, links)
   - `course_content`: Content chunks with embeddings

2. **Embedding function**:
   ```python
   embedding_function = SentenceTransformerEmbeddingFunction(
       model_name="all-MiniLM-L6-v2"
   )
   ```

3. **Similarity search**:
   - Compares query embedding against stored embeddings
   - Uses cosine similarity metric
   - Returns top-k results sorted by similarity

---

### **9. AI Generator - Second API Call** (`ai_generator.py:126-135`)

**Claude Answer Synthesis**:

1. **Prepares final API call** (no tools this time):
   ```python
   final_params = {
       "model": self.model,
       "messages": messages,  # Includes query, tool_use, and tool_results
       "system": system_content,
       "max_tokens": 800,
       "temperature": 0
   }
   ```

2. **Claude generates final answer**:
   - Analyzes search results from tool execution
   - Synthesizes coherent response
   - Follows system prompt instructions (brief, educational, clear)

3. **Returns response text**:
   ```python
   return final_response.content[0].text
   ```

---

### **10. Session Management** (`session_manager.py:37-56`)

**Conversation History Tracking**:

1. **Stores exchange**:
   ```python
   def add_exchange(self, session_id: str, user_message: str, assistant_message: str):
       self.add_message(session_id, "user", user_message)
       self.add_message(session_id, "assistant", assistant_message)
   ```

2. **Maintains history limit**:
   - Configured to keep last 2 exchanges (4 messages)
   - Older messages are automatically pruned:
     ```python
     if len(self.sessions[session_id]) > self.max_history * 2:
         self.sessions[session_id] = self.sessions[session_id][-self.max_history * 2:]
     ```

3. **Formats for context**:
   ```python
   def get_conversation_history(self, session_id: Optional[str]) -> Optional[str]:
       formatted_messages = []
       for msg in messages:
           formatted_messages.append(f"{msg.role.title()}: {msg.content}")
       return "\n".join(formatted_messages)
   ```

---

### **11. API Response** (`app.py:68-72`)

**FastAPI Returns JSON**:
```python
return QueryResponse(
    answer="This course covers Model Context Protocol (MCP) basics...",
    sources=["Introduction to MCP - Lesson 0", "Introduction to MCP - Lesson 1"],
    session_id="session_1"
)
```

**JSON Structure**:
```json
{
  "answer": "This course covers...",
  "sources": [
    "Introduction to MCP - Lesson 0",
    "Introduction to MCP - Lesson 1"
  ],
  "session_id": "session_1"
}
```

---

### **12. Frontend - Display Result** (`script.js:76-96`)

**Response Handling**:

1. **Receives JSON response**:
   ```javascript
   const data = await response.json();
   ```

2. **Updates session tracking**:
   ```javascript
   if (!currentSessionId) {
       currentSessionId = data.session_id;
   }
   ```

3. **Removes loading animation**:
   ```javascript
   loadingMessage.remove();
   ```

4. **Converts markdown to HTML**:
   ```javascript
   const displayContent = marked.parse(data.answer);
   ```

5. **Displays answer with sources**:
   ```javascript
   addMessage(data.answer, 'assistant', data.sources);
   ```

6. **Renders collapsible sources**:
   ```html
   <details class="sources-collapsible">
       <summary class="sources-header">Sources</summary>
       <div class="sources-content">
           Introduction to MCP - Lesson 0, Introduction to MCP - Lesson 1
       </div>
   </details>
   ```

7. **Re-enables input**:
   ```javascript
   chatInput.disabled = false;
   sendButton.disabled = false;
   chatInput.focus();
   ```

---

## Key Technical Details

### Two Claude API Calls Per Query

1. **Call #1 - Tool Decision**:
   - Input: User query + conversation history + tool definitions
   - Output: Decision to use `search_course_content` tool with parameters
   - Purpose: Let Claude intelligently decide when/how to search

2. **Call #2 - Answer Synthesis**:
   - Input: Original query + tool results (search findings)
   - Output: Final natural language answer
   - Purpose: Synthesize search results into coherent response

### Vector Search Process

1. **Query Embedding**: Text → 384-dim vector (SentenceTransformer)
2. **Similarity Search**: Compare against stored embeddings (ChromaDB)
3. **Top-K Retrieval**: Return 5 most similar chunks
4. **Context Enhancement**: Add course/lesson metadata to results

### Session Context Management

- **Storage**: In-memory dictionary `{session_id: [Message]}`
- **Limit**: Last 2 exchanges (configurable via `MAX_HISTORY`)
- **Format**: String concatenation of role-prefixed messages
- **Purpose**: Enable follow-up questions with context

### Chunking Strategy

- **Size**: 800 characters per chunk (configurable)
- **Overlap**: 100 characters between consecutive chunks
- **Method**: Sentence-based splitting (preserves semantic boundaries)
- **Enhancement**: Prepends course/lesson context to each chunk

---

## Configuration Parameters

From `config.py`:
```python
ANTHROPIC_MODEL: "claude-sonnet-4-20250514"
EMBEDDING_MODEL: "all-MiniLM-L6-v2"
CHUNK_SIZE: 800
CHUNK_OVERLAP: 100
MAX_RESULTS: 5  # Vector search results
MAX_HISTORY: 2  # Conversation exchanges to remember
```

---

## Error Handling

### Frontend
- Network errors: Display error message in chat
- API failures: Show error to user, re-enable input

### Backend
- Missing courses: Return error message via SearchResults
- Empty search results: Inform Claude "No relevant content found"
- Session errors: Create new session automatically

### Tool Execution
- Vector search errors: Return SearchResults with error message
- ChromaDB issues: Caught and logged, empty results returned

---

## Performance Considerations

1. **Parallel Processing**: Frontend can display UI while backend processes
2. **Caching**: ChromaDB uses persistent storage (no re-embedding on restart)
3. **Streaming**: Not implemented (responses sent as complete JSON)
4. **Token Limits**: Max 800 tokens per response (configurable)
5. **Session Pruning**: Automatic history trimming prevents memory bloat

---

## Summary Flow Diagram

```
User Input
    ↓
Frontend (POST /api/query)
    ↓
FastAPI (query_documents)
    ↓
RAGSystem.query()
    ↓
AIGenerator.generate_response()
    ↓
Claude API Call #1 → Tool Use Decision
    ↓
ToolManager.execute_tool()
    ↓
CourseSearchTool.execute()
    ↓
VectorStore.search()
    ↓
ChromaDB (semantic search)
    ↓
Format Results + Store Sources
    ↓
Claude API Call #2 → Synthesize Answer
    ↓
Update Session History
    ↓
Return (answer, sources)
    ↓
FastAPI JSON Response
    ↓
Frontend (markdown → HTML)
    ↓
Display to User
```

---

## Related Files

- **Frontend**: `frontend/script.js`, `frontend/index.html`
- **Backend API**: `backend/app.py`
- **RAG Core**: `backend/rag_system.py`
- **AI Integration**: `backend/ai_generator.py`
- **Search Tools**: `backend/search_tools.py`
- **Vector Store**: `backend/vector_store.py`
- **Session Management**: `backend/session_manager.py`
- **Data Models**: `backend/models.py`
- **Configuration**: `backend/config.py`

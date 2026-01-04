# Multi-Agent RAG System (MULRAG) - Corrected System Design

## System Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────────────┐
│                      MULRAG - Multi-Agent RAG System                       │
│                            (FastAPI Backend)                               │
└────────────────────────────────────────────────────────────────────────────┘
                                     │
                    ┌────────────────┴────────────────┐
                    │                                 │
                    ▼                                 ▼
        ┌─────────────────────┐           ┌─────────────────────┐
        │  Authentication &   │           │    Document Upload  │
        │  Session Management │           │    & Processing     │
        └─────────────────────┘           └─────────────────────┘
                    │                                 │
                    │                                 │
                    ▼                                 ▼
        ┌──────────────────────────────────────────────────────┐
        │              User Question Input                     │
        │            (via /api/v1/chat)                        │
        └──────────────────────────────────────────────────────┘
                              │
                              ▼
        ┌──────────────────────────────────────────────────────┐
        │         Multi-Agent RAG System Orchestrator          │
        │              (MultiAgentRAGSystem)                   │
        └──────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┴─────────────────────┐
        │    Sequential Agent Processing Flow       │
        │    (All 4 Agents Run in Order)           │
        └─────────────────────┬─────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
  ┌─────────┐         ┌─────────┐         ┌─────────┐         ┌─────────┐
  │ Agent 1 │   ──▶   │ Agent 2 │   ──▶   │ Agent 3 │   ──▶   │ Agent 4 │
  └─────────┘         └─────────┘         └─────────┘         └─────────┘
       │                   │                     │                   │
       │                   │                     │                   │
       ▼                   ▼                     ▼                   ▼
┌──────────────┐  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   Question   │  │   History    │   │   Context    │   │    Answer    │
│ Understanding│  │   Analysis   │   │  Retrieval   │   │  Generation  │
│    Agent     │  │    Agent     │   │    Agent     │   │    Agent     │
└──────────────┘  └──────────────┘   └──────────────┘   └──────────────┘
       │                   │                     │                   │
       │                   │                     │                   │
       ▼                   ▼                     ▼                   ▼
┌──────────────┐  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Analyze &   │  │  Retrieve    │   │  Retrieve &  │   │  Synthesize  │
│  Rephrase    │  │  Recent      │   │  Process     │   │ Comprehensive│
│  Question    │  │  Messages    │   │  Document    │   │    Answer    │
│              │  │  from        │   │  Context     │   │              │
│  Determine   │  │  MongoDB     │   │              │   │   Generate   │
│  Intent:     │  │              │   │  - Extract   │   │   Markdown   │
│  • factual   │  │  Analyze if  │   │    Text      │   │   Formatted  │
│  • follow_up │  │  Question    │   │  - Chunk     │   │   Response   │
│  • clarify   │  │  References  │   │    Text      │   │              │
│  • compare   │  │  Prior       │   │  - Generate  │   │              │
│  • summary   │  │  Context     │   │    Embeddings│   │              │
│  • etc.      │  │              │   │  - FAISS     │   │              │
│              │  │  Return      │   │    Search    │   │              │
│              │  │  Relevant    │   │  - Hybrid    │   │              │
│              │  │  History     │   │    Search    │   │              │
└──────────────┘  └──────────────┘   │  - Rerank    │   └──────────────┘
                                     └──────────────┘
       │                   │                     │                   │
       │                   │                     │                   │
       └───────────────────┴─────────────────────┴───────────────────┘
                                     │
                                     ▼
                        ┌─────────────────────────┐
                        │  Azure OpenAI LLM       │
                        │  (Used by All Agents)   │
                        │                         │
                        │  • LLM Calls            │
                        │  • Embeddings           │
                        │  • Completions          │
                        └─────────────────────────┘
                                     │
                                     ▼
                        ┌─────────────────────────┐
                        │   Save to MongoDB       │
                        │   • User Message        │
                        │   • Bot Response        │
                        │   • Metadata            │
                        │   • Processing Time     │
                        └─────────────────────────┘
                                     │
                                     ▼
                        ┌─────────────────────────┐
                        │    Return Final         │
                        │    Answer to User       │
                        └─────────────────────────┘
```

---

## Detailed Component Flow

### 1. **User Question Input**
- User submits question via `/api/v1/chat` endpoint
- Request includes: `question`, `session_id`
- System authenticates user via JWT
- Validates session belongs to user
- Saves user message to MongoDB

### 2. **Multi-Agent Orchestrator** (`MultiAgentRAGSystem`)
Coordinates all 4 agents sequentially:

#### **Agent 1: Question Understanding Agent**
- **Purpose**: Analyze and rephrase question, determine intent
- **Input**: Raw user question
- **Process**:
  - Calls Azure OpenAI LLM
  - Extracts JSON response with `understood_question` and `intent`
  - Supports intents: factual_query, follow_up, clarification, comparison, summarization, etc.
- **Output**: 
  - `understood_question`: Rephrased question
  - `intent`: Classified intent type
- **Processing Time**: ~0.5-1s

#### **Agent 2: History Analysis Agent**
- **Purpose**: Analyze chat history for relevant context
- **Input**: Question + Session ID
- **Process**:
  - Retrieves last N messages from MongoDB (configurable: MAX_HISTORY_MESSAGES)
  - Calls Azure OpenAI to determine if question references prior conversation
  - Checks for: pronouns (it/that/these), references to previous answers
- **Output**: 
  - Relevant history items (if applicable)
  - Empty list if no relevant history
- **Processing Time**: ~0.3-0.8s

#### **Agent 3: Context Retrieval Agent**
- **Purpose**: Retrieve relevant document chunks
- **Input**: Understood question + Document source
- **Process**:
  1. **Get/Process Document**:
     - Check if document is cached
     - If not cached: Extract text → Chunk text → Generate embeddings → Create FAISS index
     - Cache for future queries
  2. **Semantic Search**:
     - Expand question with synonyms
     - Generate embeddings for all question variations
     - Average embeddings
  3. **Hybrid Search**:
     - FAISS semantic search (70% weight)
     - Keyword matching (30% weight)
     - Combine results
  4. **Reranking**:
     - Rerank by keyword overlap
     - Return top K chunks (configurable: RETRIEVAL_TOP_K = 75)
- **Output**: List of relevant document chunks
- **Processing Time**: ~1-3s (first time), ~0.5-1s (cached)

#### **Agent 4: Answer Generation Agent**
- **Purpose**: Generate comprehensive final answer
- **Input**: 
  - Original question
  - Understood question
  - Intent
  - Document chunks
  - Chat history (if relevant)
- **Process**:
  - Constructs comprehensive prompt with:
    - Document context (joined chunks)
    - Previous conversation (if applicable)
    - Intent-specific instructions
    - Formatting guidelines (Markdown)
  - Calls Azure OpenAI with temperature=0.2
  - Enforces "document-only" rule (no external knowledge)
- **Output**: Markdown-formatted answer
- **Processing Time**: ~2-4s

### 3. **Data Storage & Response**
- Save bot message to MongoDB with:
  - Answer content
  - Processing time
  - Metadata (intent, chunks used, agent timings)
- Update session (message count, timestamp)
- Auto-name session on first question
- Return JSON response to user

---

## Key Technologies

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Backend Framework** | FastAPI | High-performance async API |
| **Database** | MongoDB | Store users, sessions, messages, logs |
| **LLM Provider** | Azure OpenAI | GPT-4 for generation, embeddings |
| **Vector Search** | FAISS | Fast similarity search (local, in-memory) |
| **Document Processing** | PyMuPDF (fitz) | PDF text extraction |
| **Authentication** | JWT + bcrypt | Secure auth & password hashing |
| **Text Processing** | Custom chunking | Paragraph-aware splitting |

---

## Major Differences from Original Diagram

### ❌ **Errors in Original Diagram:**

1. **NO AGENT 2 IN WORKFLOW**: 
   - Original showed: Agent 1 → Agent 3 (skipping Agent 2)
   - Reality: Agent 1 → Agent 2 → Agent 3 → Agent 4 (sequential)

2. **WRONG DATA FLOW**:
   - Original: Agent 1 talks to Agent 2, then Agent 2 feeds prompt to Azure OpenAI
   - Reality: ALL agents independently call Azure OpenAI directly (no inter-agent communication)

3. **MISSING AGENT 4**:
   - Original: Shows "Agent 4 Answer Generation" twice (steps 8 and 9)
   - Reality: Agent 4 runs ONCE after Agent 3 completes

4. **FAISS IS NOT CACHED SEPARATELY**:
   - Original: Shows "Cached FAISS Index" as separate component
   - Reality: FAISS index is cached TOGETHER with chunks in DocumentProcessor.document_cache

5. **NO DIRECT RETURN PATH**:
   - Original: Shows "Generated Response" → "Final Answer to User"
   - Reality: Response goes to MongoDB FIRST, then returns to user

6. **TIMING LABELS WRONG**:
   - Original: Shows timing numbers (1, 2, 4, 6, 7, 8, 9, 10) scattered
   - Reality: Simple sequential flow 1→2→3→4→Save→Return

7. **MONGODB NOT JUST FOR HISTORY**:
   - Original: Shows MongoDB only feeding Agent 2
   - Reality: MongoDB stores users, sessions, ALL messages, logs, and is accessed throughout

8. **PDF PROCESSING LOCATION WRONG**:
   - Original: Shows "PDF Processing" as bottom-right component
   - Reality: PDF processing is part of Agent 3's document retrieval, happens early

9. **NO "NO" PATH FROM AGENT 2**:
   - Original: Shows "NO" path from Agent 2 back to Agent 1
   - Reality: NO such feedback loop - all agents run sequentially regardless

---

## Correct Sequential Flow

```
User Question
     │
     ▼
[Auth & Session Validation]
     │
     ▼
[Save User Message to MongoDB]
     │
     ▼
┌────────────────────────────────┐
│  Multi-Agent RAG Orchestrator  │
└────────────────────────────────┘
     │
     ├─▶ [Agent 1: Question Understanding]  ──▶  Azure OpenAI
     │        └─▶ Output: understood_question + intent
     │
     ├─▶ [Agent 2: History Analysis]  ──▶  MongoDB (get history) + Azure OpenAI
     │        └─▶ Output: relevant_history[]
     │
     ├─▶ [Agent 3: Context Retrieval]  ──▶  Document Processing + FAISS + Azure OpenAI
     │        └─▶ Output: document_chunks[]
     │
     └─▶ [Agent 4: Answer Generation]  ──▶  Azure OpenAI
              └─▶ Output: final_answer
     │
     ▼
[Save Bot Message to MongoDB]
     │
     ▼
[Return Response to User]
```

---

## Data Storage Architecture

### MongoDB Collections:

1. **users**
   - User registration data
   - Hashed passwords
   - Created timestamps

2. **chat_sessions**
   - Session ID
   - User ID
   - Title (auto-generated from first question)
   - Document ID or URL
   - Message count
   - Created/Updated timestamps

3. **chat_messages**
   - Session ID
   - Type (user/bot)
   - Content (question/answer)
   - Processing time
   - Metadata (intent, chunks_used, agent_timings)
   - Timestamp

4. **CheckRequest** (logs)
   - Legacy logging collection
   - API request logs

---

## Caching Strategy

### Document Processing Cache:
```python
document_cache = {
    "doc_source": (chunks_list, faiss_index)
}
```
- **Key**: Document source (file path or URL)
- **Value**: Tuple of (text chunks, FAISS index)
- **Benefits**: Avoid re-processing same document
- **Scope**: In-memory, per-application-instance

---

## Configuration (Environment Variables)

### Azure OpenAI:
- `OPENAI_API_KEY`
- `OPENAI_API_BASE`
- `OPENAI_API_VERSION`
- `OPENAI_DEPLOYMENT` (default: gpt-4o-mini)
- `OPENAI_EMBEDDING_DEPLOYMENT` (default: text-embedding-3-large)

### MongoDB:
- `MONGO_URI`
- `DB_NAME` (default: hackrx_logs)

### RAG Parameters:
- `CHUNK_SIZE` (default: 800 characters)
- `MIN_CHUNK_WORDS` (default: 5)
- `RETRIEVAL_TOP_K` (default: 75 chunks)
- `MAX_HISTORY_MESSAGES` (default: 20)
- `MAX_HISTORY_EXCHANGES` (default: 5)

---

## Performance Metrics

### Typical Processing Times:
- **Agent 1 (Question Understanding)**: 0.5-1.0s
- **Agent 2 (History Analysis)**: 0.3-0.8s
- **Agent 3 (Context Retrieval)**: 1.0-3.0s (first time), 0.5-1.0s (cached)
- **Agent 4 (Answer Generation)**: 2.0-4.0s
- **Total End-to-End**: 4-9 seconds

### Optimization Techniques:
1. Document caching (chunks + FAISS index)
2. Batch embedding generation
3. Hybrid search (semantic + keyword)
4. Async/await throughout
5. Connection pooling for MongoDB

---

## Security Features

1. **JWT Authentication**: Token-based auth with configurable expiration
2. **Password Hashing**: bcrypt for secure password storage
3. **Session Validation**: Users can only access their own sessions
4. **File Upload Validation**: Max size limits, extension validation
5. **CORS Configuration**: Configurable cross-origin settings

---

## API Endpoints

### Authentication:
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Login and get JWT token
- `GET /api/v1/auth/me` - Get current user info
- `GET /api/v1/auth/health` - Health check

### Sessions:
- `POST /api/v1/sessions/create` - Create new chat session
- `GET /api/v1/sessions/list` - List user's sessions
- `GET /api/v1/sessions/{session_id}/messages` - Get session messages
- `DELETE /api/v1/sessions/{session_id}` - Delete session

### Document Upload:
- `POST /api/v1/upload` - Upload PDF file

### Chat:
- `POST /api/v1/chat` - Submit question and get answer
- `GET /api/v1/` - Render home page

### Legacy:
- `POST /api/v1/hackrx/run` - Original endpoint (backward compatibility)

---

## Summary

This is a **truly multi-agent system** where:
- ✅ All 4 agents run sequentially (1→2→3→4)
- ✅ Each agent has a specific, focused responsibility
- ✅ All agents use Azure OpenAI independently (no agent-to-agent communication)
- ✅ Results flow through the orchestrator to the next agent
- ✅ MongoDB stores all persistent data
- ✅ FAISS provides fast local vector search (in-memory, cached)
- ✅ FastAPI handles async operations efficiently

The system is designed for **intelligent document Q&A with conversational context**, combining semantic search, chat history awareness, and intent-based generation.

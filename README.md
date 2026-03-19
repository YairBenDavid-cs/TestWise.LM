# TestWise.LM

**Your AI-powered study partner.**
[![TestWise.LM website](https://img.shields.io/badge/Live_Demo-Try_TestWise.LM_Now-2ea44f?style=for-the-badge)](https://testwiselm.com)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?style=flat&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agent-FF6B35?style=flat)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL+pgvector-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-cache-DC382D?style=flat&logo=redis&logoColor=white)
![Google OAuth](https://img.shields.io/badge/Google_OAuth-2.0-4285F4?style=flat&logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?style=flat&logo=docker&logoColor=white)

> 🔒 **Note:** The source code for this backend system is currently kept private. This repository serves as an architectural overview, feature demonstration, and technical documentation of the project.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Authentication & Access Control](#2-authentication--access-control)
3. [User Flow & Course Management](#3-user-flow--course-management)
4. [AI Agent Capabilities](#4-ai-agent-capabilities)
5. [Agent Architecture (LangGraph)](#5-agent-architecture-langgraph)
6. [The XML Funnel — Context Assembly](#6-the-xml-funnel--context-assembly)
7. [RAG Implementation & Async Processing Pipeline](#7-rag-implementation--async-processing-pipeline)
8. [Database Schema & Data Integrity](#8-database-schema--data-integrity)
9. [Redis Caching Strategy](#9-redis-caching-strategy)
10. [Tech Stack Summary](#10-tech-stack-summary)
    

---

## 1. Overview

TestWise.LM is a backend system for an AI-powered study assistant. Students upload their course materials — lecture slides, assignment PDFs, exam prep docs — and get a conversational AI that knows exactly what they're looking at.



https://github.com/user-attachments/assets/6334e5b9-1325-4580-be99-62c5c731f1aa

🚀 **Experience it yourself!** Try the live application here: [TestWise.LM](https://testwiselm.com)

What sets it apart from generic chatbots:

- **Per-file chat sessions** — each uploaded document gets its own isolated conversation, with the agent holding a full understanding of that file's content.
- **Exact page vision** — the agent receives the raw extracted text of whichever page the user is currently viewing, without requiring screenshots.
- **Course-scoped RAG** — semantic search spans all files in the same course, so the agent can draw connections across lectures, assignments, and exams.
- **Multi-layer memory** — short-term-memory + long-term-memory combine to give the agent continuity across sessions.

The system is architected for correctness and resilience: every piece of state has a clear owner, every failure path is handled gracefully, and every write invalidates the right cache.

---

## 2. Authentication & Access Control

### Google OAuth Flow

Authentication is handled via Google OAuth 2.0. The client sends a Bearer token and the backend validates it against Google's userinfo API — no session cookies, no shared secrets stored client-side.

### Approval-Gated Signup

New users who authenticate for the first time land in `status="pending"`. They cannot access any protected resource until an administrator explicitly approves their account. This prevents unauthorized access  without requiring an invitation system.

```
New Google login → user created (status=pending) → Admin reviews → Approve / Reject
```

Admins manage users from a dedicated admin panel that exposes approve, reject, and delete operations. User deletion cascades through all associated data (courses, files, embeddings, chat history, memory) and purges upload artifacts from disk.


---

## 3. User Flow & Course Management

A user's workspace is organized as a strict hierarchy:

```
User
└── Course  (e.g., "Algorithms")
    ├── Lectures      (section)
    │   ├── week1.pdf  → Chat Session A
    │   │               Chat Session B
    │   └── week2.pdf  → Chat Session C
    ├── Recitations   (section)
    ├── Assignments   (section)
    └── Exams         (section)
```

When a user creates a Course, four sections are auto-provisioned: **Lectures**, **Recitations**, **Assignments**, and **Exams**. This structure is fixed and opinionated — it mirrors how university courses are actually organized.

Users upload PDFs to any section. Each file is processed asynchronously (see §7). Once ready, users can open one or more chat sessions per file. Each session is isolated: its own message history, its own Redis working memory, its own context window.

---

## 4. AI Agent Capabilities

### Full File Context
The agent receives an LLM-generated comprehensive summary of the entire file at the start of every turn. It always knows "what this document is about" before the user says a word.

### Exact Page Vision
The user's current page number is passed to the agent, which injects the raw extracted text of that page directly into the context block. The agent sees precisely what the student sees — no screenshot, no OCR at request time, no ambiguity.

### Course RAG — `search_course`
A tool available to the agent during reasoning. Given a query string, it performs a cosine-distance vector search (pgvector `<=>` operator) across all `PageContext` rows belonging to the same course. Returns top-5 results with filename, page number, and similarity score. The agent uses this to find relevant content across the entire course's uploaded material.

### Web Search — `web_search`
The agent can perform live web searches using DuckDuckGo (free tier) or Tavily (premium). Used when the question goes beyond the uploaded materials.

### Short-Term Memory
A rolling message window is stored in PostgreSQL and cached in Redis (7-day TTL)
- Retains up to the last 20 messages
- When the count exceeds 20: the old summary and the first 10  messages are compressed into a rolling summary, keeping the last 10 + the new summary
- The summary travels forward with the session, preserving narrative continuity without blowing up the context window

### Long-Term Memory
A persistent user profile is stored in PostgreSQL and cached in Redis (24-hour TTL):
- **Key-value profile**: structured facts about the user (study style, preferred depth, known weaknesses, etc.)
- **User facts**: freeform learned facts with importance scores
- The agent reads this on every turn and can update it during finalization
- Cache invalidation is immediate on every write — no stale reads

---

## 5. Agent Architecture (LangGraph)

The agent is a LangGraph state machine. Each node is an async function; routing functions determine which edge to follow based on node output.

### State Machine Diagram

```mermaid
flowchart TD
    %% Define START and END as pseudo-nodes for styling
    START([Start]):::startend --> load_context
    finalize --> END_NODE([END]):::startend
    iteration_limit --> END_NODE

    %% Node Definitions with shapes
    load_context[load_context]:::processing
    reasoning_node(reasoning_node):::reasoning
    tool_execution_node(tool_execution_node):::tool
    error_correction_node(error_correction_node):::error
    finalize[finalize]:::processing
    iteration_limit{{iteration_limit}}:::limit

    %% Flow/Basic Edges
    load_context --> reasoning_node

    %% Routing from reasoning_node (Conditional)
    reasoning_node -- "tool_call" --> tool_execution_node
    reasoning_node -- "final_answer" --> finalize
    reasoning_node -- "error" --> error_correction_node

    %% Routing from tool_execution_node (Conditional)
    tool_execution_node -- "continue" --> reasoning_node
    tool_execution_node -- "limit_reached" --> iteration_limit

    %% Routing from error_correction_node (Conditional)
    error_correction_node -- "retry" --> reasoning_node
    error_correction_node -- "limit_reached" --> iteration_limit

    %% ---------- STYLING DEFINITIONS ----------
    %% Setting overall layout preferences
    %%linkStyle default stroke:#555,stroke-width:1.5px,fill:none;

    %% Class Definitions
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px,color:#333,font-family:Arial;
    
    %% Brain/Core Intelligence (Vibrant Blue)
    classDef reasoning fill:#e1f5fe,stroke:#01579b,stroke-width:2.5px,color:#01579b,font-weight:bold;
    
    %% Action/Tools (Orange)
    classDef tool fill:#fff8e1,stroke:#f57f17,stroke-width:1.5px,color:#f57f17;
    
    %% Preparation and Cleanup (Teal)
    classDef processing fill:#e0f2f1,stroke:#00695c,stroke-width:1.5px,color:#00695c;

    %% Error Correction (Yellow/Amber)
    classDef error fill:#fffde7,stroke:#fbc02d,stroke-width:1.5px,color:#fbc02d;

    %% Limits and Stops (Soft Red)
    classDef limit fill:#ffebee,stroke:#b71c1c,stroke-width:2px,color:#b71c1c,stroke-dasharray: 5 5;

    %% Start/End Nodes (Calm Green)
    classDef startend fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#1b5e20,rx:15,ry:15;
```

### Node-by-Node Breakdown

**`node_load_context`**
Parallel async load at session start. Fetches Redis session state (chat messages + rolling summary) and PostgreSQL long-term user profile simultaneously. Falls back to PostgreSQL `get_session_fallback()` on Redis miss — returning the last 10 persisted messages and the stored session summary.

**`node_reasoning`**
The core LLM call. Assembles the full XML funnel system message (see §6), calls the LLM with a strict JSON output schema (`thought`, `action`, `input`, `final_answer`), then routes based on what the model returned. This is the only node that calls the LLM.

**`node_tool_execution`**
Deserializes the JSON action from `node_reasoning`. Dispatches to the matching entry in `AVAILABLE_TOOLS` dict. Appends the tool's observation to the message chain and returns control to `node_reasoning`.

**`node_error_correction`**
Invoked when `node_reasoning` produces malformed output. Classifies the error type — bad JSON, unknown tool name, conflicting fields (both `action` and `final_answer` set) — and injects a targeted correction hint before re-routing to `node_reasoning`. Increments an error counter per turn.

**`node_finalize`**
Extracts `final_answer` from the last reasoning output. Compresses message history if it has grown past 20 messages (rolling summary logic). Persists the updated session to Redis and PostgreSQL. Creates a turn trace for observability.

**`node_iteration_limit`**
Hard safety ceiling: triggers when `error_count ≥ 5` or `iteration_count ≥ 20`. Saves current session state before returning a graceful fallback response. Prevents runaway loops from burning tokens or hanging requests.


## 6. The XML Funnel — Context Assembly

Before every LLM call, `node_reasoning` builds a structured system message that layers context in a deliberate order. Each layer is wrapped in semantic XML tags:

```
1.  <system_prompt>        Identity, tone, output rules, JSON schema contract
2.  <available_tools>      Tool names, descriptions, input schemas
3.  <long_term_memory>     Formatted user profile + learned facts (from Redis cache fallback to postgres)
4.  <conversation_summary> Rolling summary and messages of earlier turns (from Redis cache fallback to postgres)
5.  <study_context>
        <course_hierarchy>     Course → Section → File tree
        <file_summary>         LLM-generated summary of the current file
        <current_page>         Raw extracted text of the page the user is viewing
        <relevant_chunks>      Top-5 RAG results from prior tool call (if any)
    </study_context>
```


**The page vision effect:** Because `<current_page>` contains the verbatim extracted text of whatever page the frontend reports as active, the agent always knows what the student is looking at — without any screenshot, OCR request, or image upload. This creates the experience of the AI "seeing exactly what you see" at near-zero additional latency.

---

## 7. RAG Implementation & Async Processing Pipeline

### Chunking Strategy

One chunk = one PDF page. Page boundaries are natural semantic units for academic materials and keep retrieval results directly actionable ("see page 7 of lecture 3").

### Async Processing Pipeline

File upload triggers a background task immediately. The pipeline runs entirely outside the request/response cycle:

### Async Processing Pipeline

File upload triggers a background task immediately. The pipeline runs entirely outside the request/response cycle:

1. Upload received → file uploaded to GCS → file record created (status=processing) → background task spawned
2. PyMuPDF extracts text page by page asynchronously
3. All page texts collected → sent in a single batch API call to generate embeddings (embed_batch)
4. Page contents are packed sequentially into a single prompt → sent in one LLM API call to generate a comprehensive file summary
5. PageContext rows bulk-inserted (file_id, page_number, text, embedding vector)
6. File status updated: processing → ready

**Batch embedding**: all pages are embedded in a single API call, rather than one call per page. For a 40-page lecture PDF, this is 40x fewer embedding API calls.


### Storage & Optimized Search

* **Vector Storage:** Page embeddings are stored directly in PostgreSQL using the `pgvector` extension.
* **Data Integrity:** A strict unique constraint on `(file_id, page_number)` prevents duplicate vector entries during async processing retries.
* **Metadata Filtering:** To avoid heavy full-database scans, we first filter the search space using an indexed `course_id`.
* **Fast & Accurate Retrieval:** Cosine distance (`<=>`) is calculated *only* on the filtered subset of course documents, ensuring lightning-fast search times and zero cross-course data leakage.
* **Results:**  Results are returned with filename, page number, and similarity score — enough for the agent to cite sources precisely.

---

## 8. Database Schema & Data Integrity

### Entity Hierarchy
```mermaid
erDiagram
    %% Core Entities
    USER ||--o{ SUBJECT : "Manages Courses (CASCADE)"
    USER ||--|| USER_PROFILE : "Key-Value Profile (CASCADE)"
    USER ||--o{ USER_FACT : "Long-Term Facts (CASCADE)"

    %% Course Hierarchy
    SUBJECT ||--o{ SECTION : "Contains (CASCADE)"
    SECTION ||--o{ STUDY_FILE : "Holds Files (CASCADE)"

    %% File Details & AI Context
    STUDY_FILE ||--o{ PAGE_CONTEXT : "pgvector Embeddings (CASCADE)"
    STUDY_FILE ||--o{ SESSION : "AI Chat Sessions (CASCADE)"

    %% Chat History
    SESSION ||--o{ MESSAGE : "Chat History (CASCADE)"
```
### Cascade Semantics

| Delete | Cascades to |
|---|---|
| User | All courses, sections, files, embeddings, sessions, messages, memory, disk uploads, Redis keys |
| Course | All sections, files, embeddings, sessions, messages |
| File | Its embeddings, sessions, all messages |
| Session | Its messages only; triggers Redis orphan cleanup |

All foreign keys are declared with `ondelete="CASCADE"` at the database level. SQLAlchemy ORM relationships use `cascade="all, delete-orphan"` for in-process deletes. The DB-level cascade ensures correctness even when rows are deleted outside the ORM.

**User deletion side effects** (handled in the admin endpoint, not just the DB):
- Upload directory removed from disk
- `session:{user_id}:*` keys batch-deleted from Redis

---

## 9. Redis Caching Strategy

### Key Patterns

| Key Pattern | TTL | Contents | Purpose |
|---|---|---|---|
| `session:{user_id}:{session_id}` | 7 days | `chat_messages` < 20, `rolling_summary`, `query_count`,| Short-Term-Memory : Avoid PostgreSQL round-trip on every prompt build  |
| `longterm_cache:{user_id}` | 24 hours | Formatted user profile string (profile + facts) |Long-Term-Memory : Avoid PostgreSQL round-trip on every prompt build |

### Fallback Behavior

**Session miss**: `get_session_fallback()` queries PostgreSQL for the last 10 messages and the stored `session_memory` column. Result is used directly; re-cached on next write.

**Long-term cache miss or error**: silently queries PostgreSQL. On success, result is re-cached with 24h TTL. On PostgreSQL error, agent proceeds with empty profile (no crash).

**Orphan cleanup**: when a session is deleted via the API, `purge_orphaned_sessions()` scans `session:{user_id}:*` and batch-deletes all stale keys for that user.

### Cache Invalidation

Every write to `user_profile` or `user_facts` immediately deletes `longterm_cache:{user_id}`. The next read re-builds and re-caches. No TTL-based staleness window for profile data.

---

## 10. Tech Stack Summary

| Layer | Technology |
|---|---|
| Backend Framework | FastAPI (async) |
| WSGI/ASGI Server | Uvicorn + Gunicorn |
| Reverse Proxy | Nginx |
| AI Orchestration | LangGraph |
| LLM | Google Gemini (primary), Ollama (self-hosted fallback) |
| Embeddings |  gemini-embedding-001 |
| Vector Database | PostgreSQL + pgvector |
| Cache / Working Memory | Redis (aioredis) |
| Auth | Google OAuth 2.0 + JWT |
| PDF Processing | PyMuPDF (fitz) |
| Web Search | DuckDuckGo / Tavily  |
| Containerization | Docker + Docker Compose |
| File Storage | Google Cloud Storage |
| Frontend | Next.js 15 · React 19 · TypeScript · Tailwind CSS 4 |s

---


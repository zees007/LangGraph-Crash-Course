# 🤖 LangGraph Masterclass: Building AI Workflows & Agents
> A step-by-step, comprehensive curriculum designed for beginners to master AI agent development using **LangGraph**, from simple chains to production-grade multi-agent systems.

---

## 📌 Course Overview
This repository contains the complete syllabus, module breakdowns, hands-on exercises, and capstone project specifications for building modern AI workflows and autonomous agents using **LangGraph** — the industry-standard framework for stateful, graph-based AI orchestration.

---

## 🎯 Learning Objectives
By the end of this course, students will be able to:
- Understand the fundamentals of Large Language Models (LLMs) and prompt engineering.
- Model AI logic as **directed graphs** using nodes, edges, and conditional routing.
- Implement **stateful workflows** with persistent memory and context management.
- Integrate external **tools and APIs** into agent workflows (web search, databases, code execution).
- Build **human-in-the-loop** systems with breakpoints, approvals, and state editing.
- Design **multi-agent architectures** with supervisor, hierarchical, and swarm patterns.
- Implement **Retrieval-Augmented Generation (RAG)** pipelines within agent workflows.
- Deploy and monitor production-grade AI agents with **LangGraph Platform** and **LangSmith**.

---

## 🗓️ Session Distribution (2-Hour Sessions)

> **Total Duration:** ~40 hours | **20 sessions** × 2 hours each

| Session | Module | Topics Covered | Focus |
|:-------:|--------|---------------|-------|
| **1** | Module 1 | 1.1 Introduction to AI Agents & Workflows, 1.2 LLM Fundamentals | Concepts & AI landscape |
| **2** | Module 1 → 2 | 1.3 Prompt Engineering, 1.4 LangChain Core Concepts | Hands-on prompts & LangChain setup |
| **3** | Module 2 | 2.1 What is LangGraph?, 2.2 Your First Graph | First graph-based workflow |
| **4** | Module 2 | 2.3 Conditional Routing, 2.4 Cycles & Loops | Decision trees & iterative agents |
| **5** | Module 3 | 3.1 Understanding Graph State, 3.2 Reducers & Message Handling | State schemas & reducers |
| **6** | Module 3 | 3.3 Checkpointing & Persistence, 3.4 Long-Term Memory | Memory systems & hands-on chatbot |
| **7** | Module 4 | 4.1 Defining Tools, 4.2 Binding Tools to LLMs | Tool creation & binding |
| **8** | Module 4 | 4.3 Built-in & Custom Tool Libraries, 4.4 The ReAct Agent Pattern | ReAct agent & research assistant |
| **9** | Module 5 | 5.1 Why Human-in-the-Loop?, 5.2 Breakpoints & Interrupts | HITL concepts & breakpoints |
| **10** | Module 5 | 5.3 State Editing & Correction, 5.4 Approval Workflows | Approval gates & hands-on project |
| **11** | Module 6 | 6.1 RAG Fundamentals, 6.2 Basic RAG Pipeline | Embeddings, vector stores & basic RAG |
| **12** | Module 6 | 6.3 Agentic RAG with LangGraph | Adaptive & corrective RAG |
| **13** | Module 6 | 6.4 Advanced RAG Patterns | Multi-hop reasoning & hands-on Q&A agent |
| **14** | Module 7 | 7.1 Why Multi-Agent?, 7.2 Supervisor Pattern | Multi-agent concepts & supervisor |
| **15** | Module 7 | 7.3 Hierarchical & Nested Agents | Sub-graphs & nested workflows |
| **16** | Module 7 | 7.4 Swarm & Collaborative Patterns | Agent handoffs & collaborative blog post project |
| **17** | Module 8 | 8.1 Streaming, 8.2 Observability with LangSmith | Real-time streaming & tracing |
| **18** | Module 8 → 9 | 8.3 Evaluation & Testing, 9.1 LangGraph Platform | Testing pipelines & platform deployment |
| **19** | Module 9 | 9.2 Self-Hosting & Infrastructure, 9.3 Security & Best Practices | Docker, scaling & security |
| **20** | Module 10 | 10.1 Capstone Project — Part 1: Architecture, Research & Writing Agents | Capstone kickoff & core agents |

> [!NOTE]
> **Session 20 covers the capstone kickoff.** The capstone project (Module 10) is estimated at **~6 hours total**, so plan for **3 additional self-paced sessions** (Sessions 21–23) to complete the full project including the Review Agent, Human Reviewer integration, testing, and documentation.

> [!TIP]
> **Recommended pace:** 2–3 sessions per week for a **7–10 week** completion timeline. Modules 6 (RAG) and 7 (Multi-Agent) are the most intensive — consider spacing them out with review days.

---

## 📚 Curriculum Breakdown

### 🔹 Module 1: Foundations — LLMs, Prompts & LangChain Basics
**Goal:** Understand the AI landscape, LLM fundamentals, and the LangChain ecosystem that LangGraph builds upon.

* **1.1 Introduction to AI Agents & Workflows**
  * What are AI agents? (Autonomous reasoning, planning, and action)
  * Chains vs. Agents vs. Workflows — understanding the spectrum
  * Why graph-based orchestration? (Limitations of linear chains)
* **1.2 LLM Fundamentals**
  * How Large Language Models work (tokens, context windows, temperature)
  * OpenAI, Anthropic, Google Gemini — choosing and configuring providers
  * API keys, rate limits, and cost management
* **1.3 Prompt Engineering Essentials**
  * System prompts, user prompts, and few-shot examples
  * Structured output with JSON mode and Pydantic models
  * Prompt templates with `ChatPromptTemplate`
* **1.4 LangChain Core Concepts**
  * Chat models (`ChatOpenAI`, `ChatAnthropic`, `ChatGoogleGenerativeAI`)
  * Messages: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`
  * Output parsers and the LCEL (LangChain Expression Language) basics

---

### 🔹 Module 2: LangGraph Fundamentals — Graphs, Nodes & Edges
**Goal:** Master the core building blocks of LangGraph and build your first graph-based workflow.

* **2.1 What is LangGraph?**
  * LangGraph vs. LangChain — when to use which
  * Architecture overview: `StateGraph`, nodes, edges, `START`, `END`
  * Installation and environment setup (`pip install langgraph`)
* **2.2 Your First Graph**
  * Defining a `StateGraph` with a typed state schema (`TypedDict`)
  * Creating nodes as Python functions
  * Connecting nodes with edges and compiling the graph
  * Running the graph with `.invoke()` and `.stream()`
* **2.3 Conditional Routing**
  * `add_conditional_edges()` — routing based on state values
  * Building decision trees within your graph
  * Handling multiple branches and fallback paths
* **2.4 Cycles & Loops**
  * Creating iterative reasoning loops (self-correction, refinement)
  * Loop termination strategies (max iterations, convergence checks)
  * Hands-on: Build a self-improving essay writer agent

---

### 🔹 Module 3: State Management & Memory
**Goal:** Master stateful workflows with persistent memory, reducers, and context management.

* **3.1 Understanding Graph State**
  * State schemas with `TypedDict` and `Annotated` types
  * How state flows between nodes
  * Immutable state updates and best practices
* **3.2 Reducers & Message Handling**
  * Built-in reducers: `add_messages`, `operator.add`
  * Custom reducer functions for complex state merging
  * Managing conversation history with `MessagesState`
* **3.3 Checkpointing & Persistence**
  * `MemorySaver` for development
  * `SqliteSaver` and `PostgresSaver` for production persistence
  * Resuming interrupted workflows from checkpoints
* **3.4 Long-Term Memory with LangGraph Store**
  * Difference between thread-level and cross-thread memory
  * Using the `Store` API for user profiles and preferences
  * Hands-on: Build a chatbot that remembers user preferences across sessions

---

### 🔹 Module 4: Tool Integration & Function Calling
**Goal:** Give agents the ability to interact with the real world through tools and APIs.

* **4.1 Defining Tools**
  * The `@tool` decorator and tool schemas
  * Input validation with Pydantic models
  * Docstrings as tool descriptions for LLM understanding
* **4.2 Binding Tools to LLMs**
  * `.bind_tools()` — attaching tools to chat models
  * Understanding the tool-calling flow: LLM → `ToolMessage` → Response
  * The prebuilt `ToolNode` for automatic tool execution
* **4.3 Built-in & Custom Tool Libraries**
  * Web search tools (Tavily, DuckDuckGo)
  * Code execution tools (Python REPL, sandboxed environments)
  * API integration tools (REST calls, database queries)
* **4.4 The ReAct Agent Pattern**
  * Reasoning + Acting: the ReAct loop explained
  * Building a ReAct agent from scratch with LangGraph
  * Using the prebuilt `create_react_agent()` for rapid prototyping
  * Hands-on: Build a research assistant that searches the web and summarizes findings

---

### 🔹 Module 5: Human-in-the-Loop (HITL) Workflows
**Goal:** Build production-safe agents with human oversight, approvals, and intervention capabilities.

* **5.1 Why Human-in-the-Loop?**
  * Trust, safety, and compliance in AI systems
  * When to require human approval vs. autonomous execution
* **5.2 Breakpoints & Interrupts**
  * `interrupt_before` and `interrupt_after` — pausing execution at specific nodes
  * Inspecting agent state during paused execution
  * Resuming execution after human review with `Command(resume=...)`
* **5.3 State Editing & Correction**
  * Modifying agent state before resuming (`graph.update_state()`)
  * Correcting tool calls, overriding decisions, and injecting context
  * Time-travel debugging: replaying from any checkpoint
* **5.4 Approval Workflows**
  * Building multi-step approval chains
  * Integrating with external approval systems (Slack, email, web UIs)
  * Hands-on: Build a content publishing agent with editor approval gates

---

### 🔹 Module 6: Retrieval-Augmented Generation (RAG) Agents
**Goal:** Combine document retrieval with agent reasoning for knowledge-grounded AI systems.

* **6.1 RAG Fundamentals**
  * Embeddings, vector stores, and similarity search
  * Document loaders and text splitters
  * Setting up a vector store (FAISS, Chroma, Pinecone)
* **6.2 Basic RAG Pipeline**
  * Retriever → Context Injection → LLM Response
  * Building a simple RAG chain with LangChain
  * Limitations of basic RAG (single retrieval, no reasoning)
* **6.3 Agentic RAG with LangGraph**
  * Adaptive retrieval: letting the agent decide when to search
  * Query rewriting and self-reflective RAG (Corrective RAG)
  * Multi-source retrieval: combining vector stores, web search, and APIs
* **6.4 Advanced RAG Patterns**
  * Graph-based document relationships
  * Multi-hop reasoning over retrieved documents
  * Hands-on: Build a documentation Q&A agent with adaptive retrieval and source citations

---

### 🔹 Module 7: Multi-Agent Systems
**Goal:** Design and implement complex systems where multiple specialized agents collaborate.

* **7.1 Why Multi-Agent?**
  * Single agent limitations and task decomposition
  * Communication patterns: sequential, parallel, hierarchical
* **7.2 Supervisor Pattern**
  * A central "supervisor" agent that routes tasks to specialized workers
  * Defining worker agents with distinct tools and instructions
  * The supervisor's routing logic and termination conditions
* **7.3 Hierarchical & Nested Agents**
  * Sub-graphs: embedding complete agent workflows as nodes
  * Multi-level hierarchies for complex task decomposition
  * Sharing state between parent and child graphs
* **7.4 Swarm & Collaborative Patterns**
  * Agent handoffs and dynamic routing
  * Parallel execution with `Send()` and map-reduce patterns
  * Hands-on: Build a team of agents (Researcher, Writer, Reviewer) that collaboratively produce a blog post

---

### 🔹 Module 8: Streaming, Observability & Debugging
**Goal:** Build real-time, observable, and debuggable agent applications.

* **8.1 Streaming**
  * Token-by-token streaming with `.astream()` and `.astream_events()`
  * Streaming specific node outputs and intermediate steps
  * Building responsive UIs with streaming agent responses
* **8.2 Observability with LangSmith**
  * Setting up LangSmith tracing
  * Analyzing traces: latency, token usage, and cost breakdowns
  * Debugging failed runs and unexpected agent behaviors
* **8.3 Evaluation & Testing**
  * Defining evaluation criteria for agent outputs
  * Automated testing with LangSmith datasets and evaluators
  * Regression testing and continuous evaluation pipelines

---

### 🔹 Module 9: Production Deployment
**Goal:** Deploy, scale, and manage AI agents in production environments.

* **9.1 LangGraph Platform**
  * Deploying agents as managed API endpoints
  * `langgraph.json` configuration and project structure
  * LangGraph Studio for visual debugging and testing
* **9.2 Self-Hosting & Infrastructure**
  * Dockerized deployments
  * Scaling considerations: async execution, task queues, and concurrency
  * Database setup for production checkpointing (PostgreSQL)
* **9.3 Security & Best Practices**
  * API key management and secrets handling
  * Input sanitization and prompt injection prevention
  * Rate limiting, cost controls, and usage monitoring

---

### 🔹 Module 10: Capstone Project
**Goal:** Integrate all modules by building a complete, production-grade AI agent system.

* **10.1 Project: AI-Powered Research & Report Generator**
  * **Domain:** Multi-source research, analysis, and report generation
  * **Architecture:** Multi-agent system with Supervisor orchestration
  * **Agents:**
    * 🔍 **Research Agent** — Web search, document retrieval (RAG), and data collection
    * 📝 **Writing Agent** — Drafting structured reports from research findings
    * ✅ **Review Agent** — Fact-checking, quality assessment, and revision suggestions
    * 👤 **Human Reviewer** — Approval gates for final publication
  * **Features:**
    * Full state persistence with PostgreSQL checkpointing
    * Human-in-the-loop approval before final report generation
    * Streaming output for real-time progress tracking
    * LangSmith observability for debugging and performance monitoring
  * **Deliverables:**
    * Complete working codebase with all agents
    * API endpoint for triggering research workflows
    * Test suite with evaluation metrics
    * Documentation and architecture diagram

---

## 🛠️ Prerequisites
- Basic understanding of **Python** (functions, classes, type hints, async/await).
- Familiarity with **APIs** and **JSON** data formats.
- An **OpenAI** or **Anthropic** API key (or any supported LLM provider).
- Python 3.11 or higher installed.
- A code editor (VS Code, PyCharm, or Cursor recommended).

---

## 🧰 Tech Stack
| Tool | Purpose |
|------|---------|
| **LangGraph** | Graph-based AI workflow orchestration |
| **LangChain** | LLM abstraction, tools, and chain utilities |
| **LangSmith** | Observability, tracing, and evaluation |
| **OpenAI / Anthropic / Gemini** | LLM providers |
| **FAISS / Chroma** | Vector stores for RAG |
| **PostgreSQL** | Production state persistence |
| **FastAPI** | API layer for agent deployment |
| **Docker** | Containerized deployment |

---

## 💻 How to Use This Course
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/langgraph-ai-agents-masterclass.git
   ```
2. Set up your Python environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Configure your API keys in a `.env` file:
   ```env
   OPENAI_API_KEY=your-key-here
   LANGSMITH_API_KEY=your-key-here
   TAVILY_API_KEY=your-key-here
   ```
4. Navigate to each module's folder to find source code examples and exercises.
5. Follow the hands-on instructions in each lesson directory.

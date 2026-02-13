    🧠 Financial Multi-Agent System
A2A Protocol + MCP Tool Servers + Agentic Finance Demo

A modular multi-agent financial system demonstrating:

🤝 Agent-to-Agent (A2A) structured communication

🔌 MCP-style tool servers (Model Context Protocol inspired)

🏦 Banking domain reasoning

💳 Card insurance domain reasoning

🛡️ Policy-aligned responses with compliance validation

🔎 Retrieval-Augmented Generation (RAG)

This project expands the ideas from the Banking Service Agent into a true multi-agent architecture where independent agents collaborate using structured protocols instead of direct function calls.

Built for educational and research purposes. All policies and data are fictitious.

🏗️ Architecture Overview
User
  │
  ▼
Orchestrator Agent
  │
  ├──► Banking Agent ──► MCP: Banking DB
  │                     └──► MCP: Banking Policy RAG
  │
  ├──► Insurance Agent ─► MCP: Insurance DB
  │                     └──► MCP: Insurance Policy RAG
  │
  └──► Compliance Agent (review & guardrails)
🧩 Core Concepts
1️⃣ Agent-to-Agent (A2A) Protocol

Agents communicate using structured envelopes:

{
  "message_id": "uuid",
  "thread_id": "uuid",
  "from_agent": "orchestrator",
  "to_agent": "banking_agent",
  "intent": "REQUEST",
  "payload": {...},
  "timestamp": "ISO8601"
}
Why A2A?

No tight coupling

Traceable execution

Extensible to distributed systems

Closer to real enterprise architectures

2️⃣ MCP (Model Context Protocol Inspired)

Agents do not access databases directly.

Instead they call MCP-style tool servers:

MCP Server	Responsibility
banking_db_server	Fetch customer + product data
insurance_db_server	Fetch card insurance coverage
policy_rag_server	Search policy documents

This cleanly separates:

🧠 reasoning (agents)

🛠️ execution (tools)

📚 knowledge (policies)

3️⃣ Multi-Agent Roles
🏦 Banking Agent

Retrieves products

Checks balances

Verifies credit line constraints

Consults banking policy

💳 Insurance Agent

Evaluates coverage eligibility

Answers claims questions

Checks exclusions

🛡️ Compliance Agent

Reviews final draft

Enforces policy constraints

Refuses unsafe actions

🎯 Orchestrator Agent

Classifies intent

Routes requests

Aggregates final answer

📂 Project Structure
Financial-MultiAgent-System/
├─ src/
│  ├─ app/                # CLI + orchestrator
│  ├─ a2a/                # Message schema + bus
│  ├─ agents/             # Banking, Insurance, Compliance
│  ├─ mcp/                # Tool servers
│  ├─ tools/              # SQLite + RAG helpers
│  ├─ llm/                # OpenAI wrapper
│  └─ settings.py
├─ data/                  # SQLite demo databases
├─ policies/              # Markdown policies
├─ notebooks/             # Debug + trace notebooks
├─ diagrams/              # Architecture diagrams
└─ tests/

🚀 Getting Started
1️⃣ Clone
git clone https://github.com/your-username/Financial-MultiAgent-System.git
cd Financial-MultiAgent-System
2️⃣ Install
pip install -r requirements.txt
3️⃣ Add Environment Variables

Create .env:

OPENAI_API_KEY=your_key_here
4️⃣ Run
python -m src.app.cli
💬 Example Questions
What products does CUST-2002 have and can I increase my credit line?
Does my card insurance cover theft while traveling?
If I lost my card abroad, what should I do?
🔍 RAG Implementation (v1)

Initial version uses:

TF-IDF

Chunked Markdown policies

Cosine similarity search

Future upgrades:

OpenAI embeddings

Qdrant vector DB

Hybrid retrieval
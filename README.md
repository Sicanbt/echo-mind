# 🧠 Echo Mind

> AI Memory Persistence Engine — Powered by MiMo V2.5

Echo Mind is a persistent AI memory engine that gives your AI total recall across every session. Four specialized agents — Encoder, Indexer, Retriever, and Synthesizer — work in a coordinated pipeline to transform raw experience into structured, retrievable, and synthesized knowledge.

---

## 🤖 Memory Agents

| Agent | Role |
|-------|------|
| **Encoder** | Converts raw inputs into dense semantic embeddings optimized for long-term storage |
| **Indexer** | Organizes memories into a multi-dimensional index — temporal, semantic, and relational |
| **Retriever** | Executes hybrid memory queries combining vector similarity, keyword, and contextual scoring |
| **Synthesizer** | Merges retrieved memories with current context to produce coherent, grounded responses |

---

## 🧠 Powered by MiMo V2.5

Echo Mind's Synthesizer agent runs on **MiMo V2.5** — delivering coherent, context-aware memory synthesis that grounds every AI response in verified, persistent knowledge. MiMo V2.5 enables deep reasoning over retrieved memory fragments to eliminate hallucinations and ensure factual continuity across sessions.

---

## ✨ Features

- **Persistent Cross-Session Memory** — Memories survive session boundaries across days, months, and years
- **Sub-10ms Retrieval** — Optimized ANN indexes and intelligent caching for ultra-low latency
- **Privacy-First Architecture** — Per-user isolation, end-to-end encryption, GDPR-compliant deletion
- **Drop-In Integration** — REST API, Python SDK, LangChain and LlamaIndex plugins
- **Memory Analytics** — Visualize memory graphs, access patterns, and knowledge gaps
- **Continuous Learning** — Real-time index updates as new information arrives, zero downtime

---

## 🚀 Quick Start

```bash
# Install Echo Mind SDK
pip install echo-mind

# Initialize memory store
from echo_mind import EchoMind

em = EchoMind(api_key="your_key")

# Store a memory
em.remember("User prefers dark mode and uses Python 3.12")

# Retrieve relevant memories
memories = em.recall("What are the user's preferences?")
print(memories)
```

---

## 📡 API Reference

```http
POST /v1/memory/store
Content-Type: application/json
Authorization: Bearer <token>

{
  "user_id": "usr_abc123",
  "content": "User completed onboarding on 2026-05-24",
  "tags": ["onboarding", "milestone"],
  "ttl": null
}
```

```http
POST /v1/memory/recall
Content-Type: application/json
Authorization: Bearer <token>

{
  "user_id": "usr_abc123",
  "query": "What has this user accomplished?",
  "top_k": 5,
  "min_score": 0.75
}
```

**Response:**
```json
{
  "memories": [
    {
      "id": "mem_xyz",
      "content": "User completed onboarding on 2026-05-24",
      "score": 0.94,
      "created_at": "2026-05-24T11:37:44Z"
    }
  ],
  "synthesis": "The user completed onboarding on May 24, 2026.",
  "latency_ms": 7
}
```

---

## 🏗️ Architecture

```
Raw Input (text, events, interactions)
          │
          ▼
    ┌───────────┐
    │  Encoder  │ ── Semantic embedding generation
    └─────┬─────┘
          │
          ▼
    ┌───────────┐
    │  Indexer  │ ── Multi-dimensional memory index
    └─────┬─────┘
          │
     (query time)
          │
          ▼
    ┌────────────┐
    │ Retriever  │ ── Hybrid search (vector + keyword + context)
    └─────┬──────┘
          │
          ▼
    ┌─────────────┐
    │ Synthesizer │ ── Context-aware response grounding (MiMo V2.5)
    └─────────────┘
```

---

## 🛠️ Tech Stack

- **Core Model:** MiMo V2.5
- **Vector Index:** Custom ANN engine (HNSW + IVF hybrid)
- **Storage:** Distributed object store + encrypted KV
- **Encoding:** Multi-modal embedding pipeline
- **API:** REST + Python SDK + LangChain plugin

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

*Echo Mind · AI Memory Persistence Engine · Powered by MiMo V2.5*

# 🤖 AI Conversational Agent with Memory & Real-Time Search

An n8n workflow that deploys a **context-aware AI chatbot** powered by OpenAI's GPT-4o-mini, with built-in conversation memory and live access to Google Search (SerpAPI) and Wikipedia — enabling it to answer questions that go far beyond a static LLM's training data.

---

## 📌 What Problem Does It Solve?

Standard LLM chatbots suffer from two fundamental limitations:

| Limitation | Impact |
|---|---|
| **No memory** | Every message is treated in isolation — the bot can't remember what you said 30 seconds ago. |
| **Knowledge cutoff** | The model only knows what it learned during training — no awareness of today's news, prices, weather, or live data. |

This workflow eliminates both problems in a single, zero-code automation:

- **Conversational memory** keeps a rolling window of the last 20 messages, so the agent understands context, follow-ups, and pronoun references ("What about *that* company?").
- **Real-time search tools** let the agent query Google (via SerpAPI) and Wikipedia on-the-fly, giving it access to current, factual information whenever needed.

The result is an AI assistant that **remembers what you've discussed** and can **look things up in real time** — behaving much closer to a knowledgeable human conversational partner.

---

## 🏗️ Workflow Architecture

```
┌──────────────────────┐
│  Chat Trigger         │   User sends a message via the
│  (n8n Chat Widget)    │   built-in n8n chat interface
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│     AI Agent          │   Central orchestrator — decides
│  (LangChain Agent)    │   when to answer directly vs.
│                       │   when to call a tool
└──┬───────┬───────┬───┘
   │       │       │
   ▼       ▼       ▼
┌──────┐ ┌──────┐ ┌────────────┐
│OpenAI│ │Memory│ │   Tools    │
│GPT-4o│ │Buffer│ │            │
│-mini │ │(20)  │ │• SerpAPI   │
│      │ │      │ │• Wikipedia │
└──────┘ └──────┘ └────────────┘
```

### Node Breakdown

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | **When chat message received** | `chatTrigger` | Entry point — listens for incoming messages from the n8n Chat widget (webhook-based). |
| 2 | **AI Agent** | `agent` (LangChain) | The brain of the workflow. Receives the user prompt, decides whether to answer from its own knowledge or invoke a tool, and synthesizes the final response. |
| 3 | **OpenAI Chat Model** | `lmChatOpenAi` | Provides the underlying language model — **GPT-4o-mini** — for reasoning, generation, and tool-use decisions. |
| 4 | **Simple Memory** | `memoryBufferWindow` | Stores the last **20 messages** (user + assistant) in a sliding window buffer, giving the agent conversational context. |
| 5 | **SerpAPI** | `toolSerpApi` | Google Search tool — the agent can search the web in real time for current events, live data, product info, etc. |
| 6 | **Wikipedia** | `toolWikipedia` | Wikipedia lookup tool — the agent can retrieve encyclopaedic knowledge for factual, in-depth answers. |

---

## 🔧 Tech Stack

| Layer | Technology | Role |
|-------|-----------|------|
| **Orchestration** | [n8n](https://n8n.io) (self-hosted / cloud) | Visual workflow automation platform — hosts and runs the entire agent pipeline. |
| **AI Framework** | [LangChain](https://langchain.com) (via n8n nodes) | Provides the agent architecture, tool-calling logic, and memory management. |
| **LLM** | [OpenAI GPT-4o-mini](https://platform.openai.com) | Fast, cost-efficient reasoning model that powers conversation and tool-use decisions. |
| **Web Search** | [SerpAPI](https://serpapi.com) | Structured Google Search results API — gives the agent access to real-time web information. |
| **Knowledge Base** | [Wikipedia API](https://www.mediawiki.org/wiki/API) | Encyclopaedic lookup tool for factual, well-sourced information. |
| **Memory** | Buffer Window Memory (LangChain) | In-session sliding window (20 messages) for multi-turn conversation context. |

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Details |
|---|---|
| **n8n instance** | Self-hosted (Docker / npm) or [n8n Cloud](https://n8n.io/cloud) |
| **OpenAI API key** | Get one at [platform.openai.com](https://platform.openai.com) |
| **SerpAPI key** | Get one at [serpapi.com](https://serpapi.com) (free tier: 100 searches/month) |

### Installation

1. **Import the workflow**
   - Open your n8n instance
   - Go to **Workflows → Import from File**
   - Select `AI_Conversational_Agent_with_Memory_and_Real-Time_Search.json`

2. **Configure credentials**
   - **OpenAI**: Settings → Credentials → Add → OpenAI API → paste your API key
   - **SerpAPI**: Settings → Credentials → Add → SerpAPI → paste your API key

3. **Activate & chat**
   - Toggle the workflow **Active**
   - Open the built-in **Chat** panel (bottom-right) and start chatting

---

## 💡 Example Use Cases

| Scenario | How It Works |
|----------|-------------|
| **"What's the latest news about SpaceX?"** | Agent invokes SerpAPI → retrieves current headlines → summarizes them conversationally. |
| **"Tell me more about their Starship program"** | Memory recalls that "their" = SpaceX → searches/retrieves Starship details without needing the user to repeat context. |
| **"Who founded that company?"** | Agent calls Wikipedia → pulls Elon Musk's biography → answers with citations. |
| **"Compare that to Blue Origin's founder"** | Memory retains the comparison context → fetches Jeff Bezos info → provides a structured comparison. |

---

## ⚙️ Configuration Options

| Parameter | Default | Description |
|-----------|---------|-------------|
| `model` | `gpt-4o-mini` | OpenAI model to use. Can be changed to `gpt-4o`, `gpt-4-turbo`, etc. |
| `contextWindowLength` | `20` | Number of past messages (user + assistant) retained in memory. Increase for longer conversations; decrease to save tokens. |

---

## 📄 License

This workflow is provided as-is for educational and personal use. See your n8n and API provider license terms for commercial usage.

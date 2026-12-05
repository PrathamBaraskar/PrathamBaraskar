# Agentic Assistant

> **A professional AI workspace combining conversational intelligence, document understanding, and real-time tool capabilities.**

![Python](https://img.shields.io/badge/python-3.12+-blue.svg)
![Streamlit](https://img.shields.io/badge/streamlit-1.38+-red.svg)
![LangChain](https://img.shields.io/badge/langchain-1.5+-green.svg)
![LangGraph](https://img.shields.io/badge/langgraph-0.2+-orange.svg)
![Groq](https://img.shields.io/badge/groq-API-purple.svg)
![License](https://img.shields.io/badge/license-MIT-yellow.svg)

---

## 📖 Overview

**Agentic Assistant** is an intermediate-level Agentic AI application demonstrating modern AI engineering practices. Built as a portfolio-ready project, it showcases the integration of Large Language Models (LLMs) with external tools, Retrieval-Augmented Generation (RAG), and a polished user interface.

### What Makes This Project Special

| Aspect | Description |
|--------|-------------|
| **Agentic Architecture** | Uses LangGraph's `create_agent` for structured tool-use and reasoning |
| **Multi-Tool Integration** | Calculator, Date, Web Search (DuckDuckGo), and Weather (Open-Meteo) |
| **Complete RAG Pipeline** | Document upload → Text splitting → Embeddings → Vector Store → Retrieval → QA |
| **Flexible Embeddings** | Local (HuggingFace) or cloud (Google GenAI) embedding providers |
| **Professional UI** | Custom-styled Streamlit workspace with personas, exports, and responsive design |
| **Production Patterns** | Error handling, streaming responses, session management, secure config |

---

## ✨ Features

### 🤖 Intelligent Agent Core
- **Model**: `openai/gpt-oss-120b` via Groq (ultra-fast inference)
- **Reasoning**: Structured tool selection with detailed system prompts
- **Personas**: Professional, Friendly, Professor, Entertainer, Critical Thinker
- **Streaming**: Real-time token-by-token response rendering

### 🔧 Custom Tools (Agent-Invoked)
| Tool | Purpose | Technology |
|------|---------|------------|
| **Calculator** | Safe mathematical expressions (arithmetic, trig, logs, factorial) | Python AST parser |
| **Date** | Current system date for time-aware responses | `datetime` |
| **Web Search** | Current information, news, research via DuckDuckGo | `ddgs` library |
| **Weather** | Real-time weather via Open-Meteo (geocoding + forecast) | `requests` + Open-Meteo API |

> **Note**: The LLM's capabilities are **extended through custom tools and RAG** rather than inherently provided by the model. The agent decides *when* to invoke each tool based on user intent.

### 📚 RAG Pipeline (Document Intelligence)
```
Upload → Process → Split → Embed → Store → Retrieve → Answer
```
- **Supported Formats**: PDF, DOCX, TXT, MD, JSON, CSV, XLSX, XLS
- **Text Splitting**: RecursiveCharacterTextSplitter (1000 chars, 200 overlap)
- **Embeddings**: 
  - **Default**: HuggingFace `all-MiniLM-L6-v2` (local, 384-dim, no API key)
  - **Optional**: Google GenAI `gemini-embedding-001` (cloud, 768-dim)
- **Vector Store**: FAISS (in-memory, fast similarity search)
- **Retrieval**: MMR (Maximal Marginal Relevance) for diverse results
- **QA**: Context-grounded responses with explicit source attribution

### 💬 Conversation Management
- Persistent session state across interactions
- Message history with role-based rendering (user/assistant)
- Export to TXT, JSON, or Markdown
- One-click conversation clearing

### 🎨 Professional UI/UX
- Custom CSS with DM Sans typography
- Responsive layout (mobile → desktop)
- Dark/light theme compatible
- Accessibility-conscious (reduced motion, contrast)
- Welcome state with capability grid
- Document context indicator

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph UI[Streamlit Frontend]
        A[User Interface]
        B[Chat Input + File Upload]
        C[Sidebar: Persona, Temp, Export]
        D[Conversation Renderer]
    end
    
    subgraph AGENT[Agent Core - LangGraph]
        E[System Prompt + Persona]
        F[Tool Registry]
        G[Agent Executor]
    end
    
    subgraph TOOLS[Custom Tools]
        H[Calculator]
        I[Date]
        J[Web Search DDGS]
        K[Weather Open-Meteo]
    end
    
    subgraph RAG[RAG Pipeline]
        L[File Upload]
        M[Process File]
        N[Text Splitter]
        O[Embeddings]
        P[FAISS Vector Store]
        Q[MMR Retriever]
    end
    
    subgraph LLM[LLM Provider]
        R[Groq API: gpt-oss-120b]
    end
    
    A --> B
    A --> C
    A --> D
    B --> G
    C --> E
    E --> G
    F --> H
    F --> I
    F --> J
    F --> K
    G --> R
    R --> G
    L --> M
    M --> N
    N --> O
    O --> P
    P --> Q
    Q --> G
    G --> D
```

---

## 🔄 Application Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Streamlit UI
    participant SM as Session Manager
    participant AG as LangGraph Agent
    participant TL as Tool Layer
    participant RAG as RAG Pipeline
    participant LLM as Groq LLM
    
    U->>UI: Sends message (+ optional files)
    UI->>SM: Store user message
    alt Files Uploaded
        UI->>RAG: Process documents
        RAG->>RAG: Load → Split → Embed → Store (FAISS)
        RAG-->>SM: Save vector_store
    end
    UI->>AG: Invoke agent with messages + system prompt
    AG->>LLM: Stream reasoning + tool calls
    LLM-->>AG: Tool decision (or final answer)
    alt Tool Required
        AG->>TL: Execute tool (calc/search/weather/date)
        TL-->>AG: Tool result
        AG->>LLM: Continue with tool context
    end
    alt RAG Context Available
        AG->>RAG: Retrieve relevant chunks (MMR)
        RAG-->>AG: Document context
        AG->>LLM: Generate grounded response
    end
    LLM-->>UI: Stream tokens
    UI->>SM: Append assistant message
    UI->>U: Render response
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| **Frontend** | Streamlit 1.38+, Custom CSS (DM Sans, CSS Variables) |
| **Agent Framework** | LangGraph 0.2+ (`create_agent`), LangChain Core |
| **LLM Provider** | Groq API (`openai/gpt-oss-120b`) |
| **Embeddings** | HuggingFace (`all-MiniLM-L6-v2`) / Google GenAI (`gemini-embedding-001`) |
| **Vector Store** | FAISS (CPU) via `langchain-community` |
| **Document Processing** | PyPDF, python-docx, pandas, unstructured |
| **Text Splitting** | `langchain-text-splitters` (RecursiveCharacterTextSplitter) |
| **Web Search** | `ddgs` (DuckDuckGo HTML scraping) |
| **Weather** | Open-Meteo API (free, no key) + Open-Meteo Geocoding |
| **Configuration** | `python-dotenv`, `.env` for secrets |
| **Export** | Custom JSON/TXT/Markdown serializers |

---

## 📁 Project Structure

```
agentic-assistant/
├── .env                      # Environment variables (API keys) — NOT COMMITTED
├── .gitignore                # Git ignore rules
├── LICENSE                   # MIT License
├── README.md                 # This file
├── requirements.txt          # Python dependencies
├── app.py                    # Main Streamlit application entry point
├── chat_export.py            # Conversation export (TXT/JSON/MD)
├── sidebar.py                # Sidebar UI: personas, temp, export, settings
├── RAG/                      # Retrieval-Augmented Generation pipeline
│   ├── __init__.py
│   ├── file_uploader.py      # Multi-format document loading
│   ├── text_splitter.py      # RecursiveCharacterTextSplitter config
│   ├── vector_store.py       # FAISS store + embedding provider selector
│   └── retriever.py          # MMR retriever configuration
├── tools/                    # Agent-invoked tools
│   ├── __init__.py
│   ├── agent.py              # LangGraph agent builder + system prompt
│   ├── calculator.py         # Safe AST-based math evaluator
│   ├── date.py               # Current date tool
│   ├── weather.py            # Open-Meteo weather + geocoding
│   └── websearch.py          # DDGS web/news search with pagination
└── .venv/                    # Virtual environment (excluded from git)
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.12+
- Git
- Groq API key ([get one free](https://console.groq.com/keys))
- Optional: Google API key for cloud embeddings ([AI Studio](https://aistudio.google.com/))

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/PrathamBaraskar/agentic-assistant.git
cd agentic-assistant

# 2. Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env  # See Configuration section
# Edit .env with your API keys

# 5. Run the application
streamlit run app.py
```

The app will open at `http://localhost:8501`.

---

## 🔐 Environment Configuration

Create a `.env` file in the project root:

```env
# Required: Groq API key for LLM inference
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxxxxxx

# Optional: Google API key for cloud embeddings (gemini-embedding-001)
# If not set, falls back to local HuggingFace embeddings
GOOGLE_API_KEY=AIzaSyxxxxxxxxxxxxxxxxxxxxxxxx

# Optional: LangSmith tracing (for debugging agent runs)
LANGCHAIN_API_KEY=lsv2_pt_xxxxxxxxxxxxxxxx
LANGCHAIN_PROJECT=agentic-assistant
LANGCHAIN_TRACING_V2=true

# Optional: HuggingFace token (for higher rate limits on model downloads)
HUGGINGFACEHUB_API_TOKEN=hf_xxxxxxxxxxxxxxxx
```

### Embedding Provider Selection

The RAG pipeline automatically selects the embedding provider:

```python
# In RAG/vector_store.py - defaults to "huggingface" (local)
create_vector_store(chunks)                    # Uses HuggingFace (default)
create_vector_store(chunks, "huggingface")     # Explicit local
create_vector_store(chunks, "google")          # Uses Google GenAI (requires GOOGLE_API_KEY)
```

| Provider | Model | Dimensions | Latency | Cost | Internet Required |
|----------|-------|------------|---------|------|-------------------|
| HuggingFace | all-MiniLM-L6-v2 | 384 | ~50ms | Free | No (after first download) |
| Google GenAI | gemini-embedding-001 | 768 | ~200ms | Free tier limits | Yes |

---

## 💻 Usage Examples

### Basic Chat
```
User: "Explain quantum computing in simple terms"
Assistant: [Streaming response with structured explanation]
```

### Tool Invocation (Automatic)
```
User: "What's the weather in Tokyo right now?"
→ Agent invokes get_weather("Tokyo")
→ Returns: temperature, humidity, condition, wind
Assistant: "Currently in Tokyo, Japan: 22°C, partly cloudy, feels like 21°C..."
```

```
User: "Calculate the compound interest on $10,000 at 7% for 10 years"
→ Agent invokes calculator("10000 * (1 + 0.07) ** 10")
Assistant: "Result: $19,671.51"
```

```
User: "Latest news about AI regulation in the EU"
→ Agent invokes advanced_web_search("EU AI regulation 2024", search_type="news")
Assistant: [Summarizes top results with source links]
```

### Document QA (RAG)
1. **Upload** a PDF/DOCX/CSV via the paperclip icon in chat input
2. **Wait** for processing confirmation
3. **Ask** questions about the document content

```
User: [Uploads "Q3_Financial_Report.pdf"]
System: "Document processing complete. 1 file(s) added to the current session."

User: "What was the total revenue in Q3?"
Assistant: "Based on the uploaded document, the total revenue in Q3 was $2.4M..."
```

### Persona Switching
Use the sidebar to change the assistant's communication style:
- **Professional** — Formal, structured, concise
- **Friendly** — Warm, conversational, empathetic
- **Professor** — Educational, step-by-step, analogies
- **Entertainer** — Witty, engaging, humorous
- **Critical Thinker** — Analytical, challenges assumptions

### Export Conversation
Sidebar → Conversation and Export → Choose format (TXT/JSON/MD) → Download

---

## 🔬 Implementation Deep Dive

### Agent Construction (`tools/agent.py`)

```python
from langgraph.prebuilt import create_agent as build_agent

def create_agent(llm, system_prompt=""):
    tools = [get_current_date, advanced_web_search, get_weather]
    
    agent = build_agent(
        model=llm,
        tools=tools,
        system_prompt=f"""
            You are BaruAI, an intelligent, helpful and conversational AI assistant.
            
            TOOL USAGE:
            1. CURRENT DATE TOOL: Use for date-related queries
            2. WEB SEARCH TOOL: Use for recent/current information
            3. WEATHER TOOL: Use for weather queries (city name only)
            
            TOOL SELECTION: Select based on user intent. Don't call unnecessarily.
            
            DOCUMENT AND RAG INSTRUCTIONS:
            - Prioritize provided document context
            - Distinguish document info from general knowledge
            
            ADDITIONAL SYSTEM INSTRUCTIONS:
            {system_prompt}
        """
    )
    return agent
```

Key design decisions:
- **Structured system prompt** with explicit tool usage rules prevents hallucination
- **Tool descriptions** (docstrings) guide the LLM's function-calling
- **Persona injection** via `system_prompt` parameter enables dynamic behavior

### RAG Pipeline Flow

```python
# 1. File Upload → Documents (RAG/file_uploader.py)
documents = process_file(uploaded_file)  # Returns List[Document]

# 2. Split → Chunks (RAG/text_splitter.py)
chunks = split_documents(documents)  # chunk_size=1000, overlap=200

# 3. Embed → Vector Store (RAG/vector_store.py)
vector_store = create_vector_store(chunks, embedding_provider="huggingface")

# 4. Retrieve → Context (RAG/retriever.py)
retrieved_docs = retrieve_documents(vector_store, query)
# MMR: k=5, fetch_k=10, lambda_mult=0.5

# 5. Generate → Answer (app.py)
context = "\n\n".join(doc.page_content for doc in retrieved_docs)
rag_prompt = f"DOCUMENT CONTEXT:\n{context}\n\nUSER QUESTION:\n{question}"
```

### Safe Calculator (`tools/calculator.py`)

Uses Python's `ast` module to parse and evaluate expressions **without `eval()`**:

```python
OPERATORS = {ast.Add: operator.add, ast.Mult: operator.mul, ...}
FUNCTIONS = {"sqrt": math.sqrt, "sin": math.sin, "factorial": math.factorial, ...}

def safe_calculate(node):
    if isinstance(node, ast.Constant): return node.value
    elif isinstance(node, ast.BinOp): 
        return OPERATORS[type(node.op)](safe_calculate(node.left), safe_calculate(node.right))
    elif isinstance(node, ast.Call):
        return FUNCTIONS[node.func.id](*[safe_calculate(arg) for arg in node.args])
    raise ValueError("Invalid mathematical expression")
```

This prevents code injection while supporting complex math.

### Weather Tool (`tools/weather.py`)

Two-step process using free Open-Meteo APIs:

```python
# 1. Geocode city name → lat/lon/timezone
location = geocode_city("Mumbai")  # Returns dict with name, lat, lon, country, timezone

# 2. Fetch current weather
weather_data = fetch_weather(lat, lon, timezone)

# 3. Format human-readable
formatted = format_weather(weather_data, location)
# Returns: {city, country, temperature, humidity, feels_like, condition, wind_speed, ...}
```

---

## 🚀 Future Improvements

### High Priority
- [ ] **Persistent Vector Store** — Save/load FAISS index to disk for session persistence
- [ ] **Conversation Memory** — LangGraph checkpointer for multi-session continuity
- [ ] **Tool: Code Execution** — Sandbox Python execution for data analysis
- [ ] **Tool: File Operations** — Read/write files in workspace directory

### Medium Priority
- [ ] **Multi-Modal Support** — Image upload + vision model (GPT-4o / Gemini)
- [ ] **Agent Evaluation** — Automated testing of tool selection accuracy
- [ ] **Streaming Tool Calls** — Show tool invocation progress in UI
- [ ] **Citations in RAG** — Inline source references in generated answers

### Nice to Have
- [ ] **Docker Support** — Containerized deployment
- [ ] **Authentication** — Multi-user support with session isolation
- [ ] **Plugin System** — Dynamic tool registration
- [ ] **Observability** — LangSmith / OpenTelemetry integration
- [ ] **Benchmark Suite** — Latency, accuracy, cost tracking

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

```
MIT License

Copyright (c) 2025 Pratham Baraskar
```

---

## 👨‍💻 Author

**Pratham Baraskar**  
AI Engineer | [GitHub](https://github.com/PrathamBaraskar) | [LinkedIn](https://linkedin.com/in/prathambaraskar)

---

## 🙏 Acknowledgments

- **Groq** for ultra-fast LLM inference
- **LangChain & LangGraph** for agent orchestration
- **Open-Meteo** for free weather API
- **DuckDuckGo / DDGS** for web search
- **HuggingFace** for open embedding models
- **Streamlit** for rapid UI development

---

⭐ **Star this repo if you found it useful!**  
🐛 **Report issues** on GitHub Issues  
💡 **Contribute** via Pull Requests
# DevSynapse 🧠⚡

> **Next-Generation Interactive Learning Platform for Software Engineers & Computer Scientists**

DevSynapse is an intelligent, dual-engine technical education platform designed to transform how software engineering concepts are learned, visualized, and mastered. Powered by **Google Antigravity Agentic MCP Workflows** on the backend and **Local SLM Edge Intelligence (via Ollama)** on the client, DevSynapse dynamically synthesizes comprehensive notes, visual mind maps, interactive quizzes, and real-time voice-assisted tutoring for any technical topic.

---

## 🌟 Key Features

* **🤖 Dual-Engine AI Architecture:**
  * **Cloud Agentic Core (Google Antigravity SDK & MCP):** Handles heavy reasoning, structured lesson output synthesis, and dynamic quiz/mind-map generation.
  * **Local SLM Edge Tutor (Ollama + Qwen2.5-Coder / Llama 3.2):** Provides zero-latency inline code explanations, highlighted text breakdowns, and instant Q&A.
* **🗺️ Dynamic Mind Mapping:** Generates live, interactive concept maps using `Mermaid.js` syntax to visualize complex technical workflows and memory structures.
* **📝 Structured Deep-Dive Notes:** Produces clean Markdown technical notes with memory layout diagrams, syntax callouts, performance trade-offs, and production edge cases.
* **⚡ Streaming & Async Rendering:** Leverages Server-Sent Events (SSE) to stream lesson notes in real-time without blocking on visual asset generation.
* **🎙️ Voice-Assisted Learning:** Embedded Web Speech API with optional high-fidelity server-side Python TTS (`edge-tts`) for hands-free audio explanations.
* **🎯 Interactive Quizzes & Code Exercises:** Automatically creates multiple-choice questions, code output predictions, and debugging challenges with instant feedback.
* **🌐 Multi-Domain Extensibility:** Built ground-up to support Java, Distributed Systems, Data Structures & Algorithms, System Design, Python, and modern DevOps tools.

---

## 📐 System Architecture

```
+---------------------------------------------------------------------------------+
|                                Frontend (Browser)                               |
|        HTML5 / CSS3 (Tailwind) / ES6+ JS + Web Speech API / Mermaid.js          |
+---------------------------------------------------------------------------------+
                                       |
                   +-------------------+-------------------+
                   | (Async SSE Stream)                    | (REST / JSON API)
                   v                                       v
+------------------------------------+   +------------------------------------+
|       FastAPI Backend Engine       |   |       Local Edge Service           |
|   Google Antigravity SDK + MCP     |   |          (Ollama SLM)              |
|  (Notes, Quiz, Mind Maps, Flow)    |   |  Qwen2.5-Coder / Llama 3.2         |
+------------------------------------+   +------------------------------------+
```

---

## 📁 Repository Structure

```
DevSynapse/
├── backend/
│   ├── app/
│   │   ├── main.py                   # FastAPI entrypoint & SSE routes
│   │   ├── agents/
│   │   │   ├── lesson_agent.py        # Antigravity SDK Agent for content generation
│   │   │   └── quiz_agent.py          # Structured Pydantic Quiz generator
│   │   ├── schemas/
│   │   │   └── lesson.py              # Pydantic V2 models (Notes, MindMaps, Quizzes)
│   │   ├── tools/
│   │   │   └── mcp_tools.py           # Custom MCP server connectors & tools
│   │   └── services/
│   │       ├── local_slm.py           # Ollama client proxy
│   │       └── tts_service.py         # High-fidelity TTS service
│   ├── requirements.txt               # Backend dependencies
│   └── .agents/
│       └── mcp_config.json            # MCP tool configurations
├── frontend/
│   ├── index.html                     # Responsive multi-pane dashboard
│   ├── css/
│   │   └── styles.css                 # Custom styles & Tailwind configurations
│   ├── js/
│   │   ├── app.js                     # Main application state logic
│   │   ├── stream_handler.js          # SSE reader for streaming notes
│   │   ├── mermaid_renderer.js        # Dynamic Mermaid.js mind map component
│   │   ├── quiz_engine.js             # Interactive quiz rendering and grading
│   │   ├── local_tutor.js             # Local SLM floating assistant controller
│   │   └── voice_engine.js            # Web Speech API wrapper
└── README.md                          # Project documentation
```

---

## 🛠️ Tech Stack

* **Backend:** Python 3.11+, FastAPI, Pydantic V2, `google-antigravity` SDK, Model Context Protocol (MCP), Uvicorn.
* **Frontend:** HTML5, CSS3, Tailwind CSS, ES6+ JavaScript, Mermaid.js, Prism.js / Monaco Editor.
* **Local AI:** Ollama (`qwen2.5-coder:3b` / `llama3.2:3b`).
* **Audio & Speech:** Browser Web Speech API (`window.speechSynthesis`), Edge-TTS (Python).

---

## 🚀 Quick Start Guide

### Prerequisites
* Python 3.11 or higher
* [Ollama](https://ollama.ai/) installed locally
* Google Antigravity API access / API Keys configured

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/DevSynapse.git
cd DevSynapse
```

### 2. Configure Backend
```bash
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r backend/requirements.txt

# Set Environment Variables
export GEMINI_API_KEY="your-gemini-api-key"
```

### 3. Setup Local SLM (Ollama)
```bash
# Pull recommended lightweight coding model
ollama pull qwen2.5-coder:3b
# Run Ollama local service
ollama serve
```

### 4. Launch Application
```bash
# Start FastAPI Backend
uvicorn backend.app.main:app --reload --port 8000
```
Open `frontend/index.html` in your browser or serve it via any static file server.

---

## 🛣️ Roadmap & Expansion Plans

- [ ] Core Antigravity Agent & MCP integration for Java topic generation.
- [ ] Streamed Markdown notes and dynamic Mermaid.js mind maps.
- [ ] Local SLM integration via Ollama for instant code explanations.
- [ ] Multi-subject curriculum expander (Distributed Systems, DSA, Python, System Design).
- [ ] User progress tracking with localized vector store (`ChromaDB` / `FAISS`).
- [ ] Interactive Java Code Executor Sandbox in browser using WebAssembly.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request or open an Issue to discuss prospective features and enhancements.

---

## 📜 License

Distributed under the GNU General Public License v3.0 . See `LICENSE` for more information.

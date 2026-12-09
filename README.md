# Agentic AI Workflows with LangGraph and MCP

This repository demonstrates how to build agentic AI applications using **LangGraph**, **MCP (Model Context Protocol)**, and **Groq LLMs**. It includes examples of multi-tool agents, human-in-the-loop workflows, and basic chatbots.

## 📁 Repository Structure

```
.
├── 1-BaiscChatbot/
│   └── 1-basicchatbot.ipynb      # Basic LangGraph chatbot with Groq
├── Human-assistant/
│   └── humanintheloop.ipynb      # Human-in-the-loop agent with Tavily search
├── client.py                     # Main agentic workflow with MCP tools
├── math-server.py                # MCP Math Server (stdio transport)
├── weather.py                    # MCP Weather Server (streamable-http transport)
├── requirements.txt              # Python dependencies
├── .python-version               # Python version specification
└── pyporject.toml               # Project configuration (Poetry)
```

## 🚀 Getting Started

### Prerequisites

- Python 3.12.0
- API Keys:
  - `GROQ_API_KEY` (for LLM inference)
  - `TAVILY_API_KEY` (for web search in human-in-the-loop example)

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Set Up the Python Environment

Create and activate a virtual environment:

```bash
python -m venv venv
# On macOS/Linux
source venv/bin/activate
# On Windows
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

> **Note:** The project is configured for Python 3.12.0. Ensure your interpreter matches this version.

### 3. Configure Environment Variables

Create a `.env` file in the project root directory with the following API keys:

```env
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

> **Security Warning:** Never commit your `.env` file to version control. Add `.env` to your `.gitignore` if it is not already present.

## 🤖 Running the Components

### 1. Basic Chatbot (Notebook)

This example demonstrates a simple LangGraph chatbot using Groq LLM with state-based message management.

**Steps:**

1. Open Jupyter Notebook/Lab.
2. Navigate to the `1-BaiscChatbot` directory.
3. Open `1-basicchatbot.ipynb`.
4. Run the cells sequentially to initialize the graph and test the chatbot.

**Requirements:**
- `GROQ_API_KEY` in `.env`

### 2. Human-in-the-Loop Agent (Notebook)

This example demonstrates an agentic workflow that can interrupt execution to request human assistance and use Tavily for web search.

**Steps:**

1. Open Jupyter Notebook/Lab.
2. Navigate to the `Human-assistant` directory.
3. Open `humanintheloop.ipynb`.
4. Run the cells sequentially. The workflow will pause when `human_assistance` tool is invoked.
5. Resume the workflow by providing human input via `Command(resume={"data": human_response})`.

**Requirements:**
- `GROQ_API_KEY` and `TAVILY_API_KEY` in `.env`

### 3. MCP Agentic Workflow (Script)

This example demonstrates a full agentic workflow using MCP (Model Context Protocol) servers for math and weather tools, connected via LangGraph.

**Files Involved:**
- `client.py` - Main agent orchestrator
- `math-server.py` - MCP server providing math operations (stdio transport)
- `weather.py` - MCP server providing weather data (streamable-http transport on port 8081)

**Steps:**

Run the agentic workflow in demo mode (predefined queries):

```bash
python client.py --demo
```

Run in interactive mode (manual input):

```bash
python client.py
```

**What Happens:**
1. The script starts `weather.py` as a background HTTP MCP server on port 8081.
2. Connects to `math-server.py` using stdio transport.
3. Connects to the weather server using streamable-http transport.
4. Discovers and wraps MCP tools into LangChain `StructuredTool` objects.
5. Builds a LangGraph state machine with conditional routing between LLM and tool execution.
6. Runs either demo queries or interactive chat.
7. Gracefully shuts down the weather server process on completion.

**Requirements:**
- `GROQ_API_KEY` in `.env`

## 🛠️ Technical Details

### MCP Transport Types

- **stdio:** `math-server.py` uses standard input/output for communication. The client spawns the server process and exchanges JSON-RPC messages via stdin/stdout.
- **streamable-http:** `weather.py` runs as an HTTP server on port 8081. The client connects via HTTP with streaming support.

### LangGraph State Management

All agents use `StateGraph` with a `messages` state key annotated with `add_messages` reducer, which appends new messages to the list rather than overwriting them.

### Tool Integration

MCP tools are dynamically discovered and wrapped into LangChain tools using Pydantic models for argument validation. This allows seamless integration of external MCP servers into LangGraph workflows.

## 📦 Dependencies

Listed in `requirements.txt`:

- `langgraph` - State machine framework
- `langchain` - LLM integration layer
- `langsmith` - Observability and tracing
- `python-dotenv` - Environment variable management
- `langchain-groq` - Groq LLM provider
- `langchain_tavily` - Tavily web search integration
- `mcp` - Model Context Protocol client/server

## ⚙️ Configuration

The project uses Poetry for dependency management (see `pyporject.toml`). However, `requirements.txt` is provided for standard `pip` installations.

## 📝 License

[Specify license here, e.g., MIT, Apache 2.0, etc.]

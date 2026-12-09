# Repository Upgrade Plan and Roadmap

This document outlines the structural and architectural improvements needed to upgrade the Agentic AI with LangGraph repository. It addresses current issues such as file naming, dependency management, lack of tests, and code organization, providing a clear roadmap for standardization and modernization.

## 1. Executive Summary

The repository currently functions as a collection of proof-of-concept scripts and Jupyter notebooks. To transition into a professional, maintainable, and scalable project, we need to restructure the codebase, enforce strict naming conventions, formalize dependency management, and integrate testing and CI/CD pipelines.

## 2. Current Issues

The following problems have been identified during the audit of the repository:

*   **Inconsistent and Typo'd File Naming:**
    *   The folder `1-BaiscChatbot` contains a typo. It should be `1-BasicChatbot` or `basic-chatbot`.
    *   The file `pyporject.toml` is a typo. It should be `pyproject.toml`. Furthermore, the contents of `pyporject.toml` are not valid TOML for Python project definition.
*   **Loose File Structure:**
    *   Code, notebooks, and scripts are scattered at the root level.
    *   There is no clear separation between library code, application code, and examples.
*   **Lack of Standardized Configuration:**
    *   Dependencies are managed by both `requirements.txt` and a malformed `pyporject.toml`. `requirements.txt` is outdated and lacks version pinning.
    *   `.python-version` file exists but is not standard across all environments without `pyenv`.
*   **Absence of Testing:**
    *   No unit tests are present for the Python scripts (`client.py`, `weather.py`, `math-server.py`).
    *   No integration tests to verify the end-to-end functionality of the LangGraph agents.
*   **No CI/CD Pipeline:**
    *   There is no automated process for linting, testing, or building the project.

## 3. Proposed Upgrade Roadmap

### Phase 1: Structural Reorganization & Naming Conventions

**Objective:** Create a clean, standard Python project layout and fix typos.

1.  **Fix Typos:**
    *   Rename `1-BaiscChatbot/` to `examples/basic-chatbot/`.
    *   Rename `pyporject.toml` to `pyproject.toml`.
2.  **Restructure Directory Layout:**
    Adopt a standard `src` layout to separate package code from project files.
    *   **Root:**
        *   `pyproject.toml` (Replaced `pyporject.toml`)
        *   `README.md` (Updated)
        *   `.gitignore`
        *   `.env.example` (New)
    *   **`src/` (Package Code):**
        *   `__init__.py`
        *   `mcp_servers/` (Move server code here)
            *   `__init__.py`
            *   `math_server.py` (Move from `math-server.py`)
            *   `weather_server.py` (Move from `weather.py`)
        *   `agents/` (Move agent logic)
            *   `__init__.py`
            *   `client.py` (Move from `client.py`, refactor as `main_agent.py`)
    *   **`tests/`:**
        *   `__init__.py`
        *   `test_math_server.py`
        *   `test_weather_server.py`
        *   `test_agent_client.py`
    *   **`examples/`:**
        *   `basic-chatbot/` (Moved here)
        *   `human-in-the-loop/` (Moved from `Human-assistant/`)

### Phase 2: Dependency & Project Management

**Objective:** Migrate to `pyproject.toml` using `Poetry` or `Pipenv` for reproducible environments.

1.  **Create a valid `pyproject.toml`:**
    ```toml
    [project]
    name = "agentic-ai-langgraph"
    version = "0.1.0"
    description = "Agentic AI applications built with LangGraph and MCP."
    requires-python = ">=3.10"
    dependencies = [
        "langgraph",
        "langchain",
        "langsmith",
        "python-dotenv",
        "langchain-groq",
        "langchain-tavily",
        "mcp"
    ]

    [tool.poetry.group.dev.dependencies]
    pytest = "*"
    mypy = "*"
    ruff = "*"
    ```
2.  **Remove `requirements.txt`:** Rely solely on `pyproject.toml` for dependency management.
3.  **Standardize Python Version:** Update `.python-version` to match the `requires-python` constraint in `pyproject.toml`.

### Phase 3: Refactoring Code & Modularity

**Objective:** Improve code quality, separation of concerns, and maintainability.

1.  **Refactor `src/agents/client.py`:**
    *   Separate the `MCP` client connection logic from the agent execution logic.
    *   Extract the `create_langchain_tool` function into a utility module `src/utils/mcp_tools.py`.
    *   Ensure all code is asynchronous (`async/await`) for better performance.
2.  **Refactor `src/mcp_servers/*.py`:**
    *   Use type hinting consistently.
    *   Add docstrings to MCP tools for better LLM understanding.
    *   Add error handling for external API calls (if any are introduced later).

### Phase 4: Testing Framework

**Objective:** Introduce unit and integration tests to ensure reliability.

1.  **Install Testing Tools:** `pytest`, `pytest-asyncio` (for async code).
2.  **Unit Tests:**
    *   `tests/test_math_server.py`: Test the `add`, `subtract`, `multiply`, and `divide` functions of the math server.
    *   `tests/test_weather_server.py`: Test the `get_weather` function with mock data.
    *   `tests/test_mcp_tools.py`: Test the `create_langchain_tool` wrapper function with a mocked MCP tool.
3.  **Integration Tests:**
    *   `tests/test_agent_client.py`: Mock the LLM and MCP servers, then test the full LangGraph execution to ensure the agent routes tool calls correctly.

### Phase 5: CI/CD & Code Quality

**Objective:** Automate validation and enforce code standards.

1.  **Configure Linters & Formatters:**
    *   Use `ruff` (linting and formatting).
    *   Use `mypy` (static type checking).
    *   Add configuration to `pyproject.toml`.
2.  **GitHub Actions Workflow:**
    *   Create `.github/workflows/ci.yml`.
    *   Steps:
        *   Checkout code.
        *   Set up Python (using `pyenv` or `setup-python` action).
        *   Install dependencies (`pip install -e .` or `poetry install`).
        *   Run `ruff check`.
        *   Run `mypy`.
        *   Run `pytest`.

## 4. Step-by-Step Action Plan

| Step | Action | Priority |
| :--- | :--- | :--- |
| 1 | Rename `1-BaiscChatbot` to `examples/basic-chatbot` | High |
| 2 | Rename `Human-assistant` to `examples/human-in-the-loop` | High |
| 3 | Rename `pyporject.toml` to `pyproject.toml` and rewrite content | High |
| 4 | Move `math-server.py` to `src/mcp_servers/math_server.py` | High |
| 5 | Move `weather.py` to `src/mcp_servers/weather_server.py` | High |
| 6 | Move `client.py` to `src/agents/client.py` and refactor | High |
| 7 | Create `tests/` directory and add initial unit tests | Medium |
| 8 | Delete `requirements.txt` and `.python-version` if using `pyproject.toml` properly | Medium |
| 9 | Add `.env.example` with required API keys (`GROQ_API_KEY`, `TAVILY_API_KEY`) | High |
| 10 | Set up GitHub Actions CI pipeline | Low |

## 5. Conclusion

Implementing this upgrade plan will transform the repository from a loose collection of scripts into a professional, well-structured Python project. This will significantly improve onboarding for new developers, ensure code reliability through testing, and establish a strong foundation for future feature development.
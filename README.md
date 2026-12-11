# Multi-Agent Software Development System

A production-ready multi-agent system that turns natural language feature requests into working, tested code through collaborative specialized AI agents.

## Architecture

```
Feature Request
      │
      ▼
┌─────────────────┐
│ Product Manager │  → Specs, User Stories, Acceptance Criteria
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Architect     │  → System Design, File Structure, Interfaces
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│     Coder       │  → Implementation (Python modules)
└────────┬────────┘
         │
         ▼
┌─────────────────┐     Feedback Loop (max 3 cycles)
│    Reviewer     │◄────────────────────────┐
└────────┬────────┘                         │
         │                                  │
    Pass │  Fail ───────────────────────────┘ (back to Coder)
         │
         ▼
┌─────────────────┐
│     Tester      │  → Unit Tests + Docker Sandbox Execution
└────────┬────────┘
         │
         ▼
   Working Code + Decision Log + Git Repo
```

### Agent Roles

| Agent | Responsibility |
|-------|----------------|
| **Product Manager** | Breaks feature request into specs, user stories, and acceptance criteria |
| **Architect** | Designs system architecture, file structure, data models, and interfaces |
| **Coder** | Writes clean, idiomatic Python implementation following the architecture |
| **Reviewer** | Performs code quality review, finds bugs, security issues, and style problems |
| **Tester** | Writes pytest tests and executes them in a Docker sandbox |
| **Orchestrator** | Manages state, routes between agents, enforces revision limits |

## Features

- **LangGraph StateGraph** with typed shared state and conditional edges
- **Feedback loop**: Reviewer can send code back to Coder (max 3 cycles)
- **Docker sandbox** for safe test execution
- **Git integration**: Automatically initializes a repo and commits each stage
- **Decision log**: Full audit trail of every agent decision
- **Rich CLI** with colored progress and final summary
- **Provider-agnostic LLM**: Works with OpenAI, Anthropic, or OpenRouter

## Quick Start

### 1. Install dependencies

```bash
cd multi_agent_dev_system
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY (or other provider)
```

### 3. Run with a feature request

```bash
python -m core.main "Build a CLI todo app that supports add, list, complete, and delete tasks. Persist to a JSON file."
```

Or run the interactive demo:

```bash
python -m core.main --demo
```

### 4. Inspect results

After a successful run you will find:

```
workspace/
├── generated_project/          # The produced code
│   ├── src/
│   ├── tests/
│   ├── README.md
│   └── requirements.txt
├── decision_log.json           # Full agent decision audit trail
└── .git/                       # Git history of the generation process
```

## Project Structure

```
multi_agent_dev_system/
├── agents/
│   ├── product_manager.py
│   ├── architect.py
│   ├── coder.py
│   ├── reviewer.py
│   └── tester.py
├── core/
│   ├── state.py                # Shared TypedDict state
│   ├── graph.py                # LangGraph StateGraph definition
│   ├── orchestrator.py         # High-level runner + logging
│   └── main.py                 # CLI entry point
├── tools/
│   ├── docker_sandbox.py       # Safe code execution
│   ├── git_tools.py            # Repo initialization & commits
│   └── file_tools.py           # Workspace file helpers
├── workspace/                  # Runtime generated projects
├── examples/
│   └── sample_requests.txt
├── tests/
│   └── test_system.py
├── requirements.txt
├── .env.example
├── Dockerfile                  # Sandbox image for test execution
└── README.md
```

## How the Feedback Loop Works

1. Coder produces implementation files.
2. Reviewer analyzes code against architecture + acceptance criteria.
3. If issues found → Reviewer writes structured feedback → state.revision_count++ → route back to Coder.
4. Coder receives previous code + feedback and produces a revised version.
5. After max revisions or clean review → proceed to Tester.
6. Tester writes tests and runs them inside Docker. Failures are logged but do not automatically loop (configurable).

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | – | Required for OpenAI |
| `OPENAI_MODEL` | `gpt-4o` | Model name |
| `MAX_REVISION_CYCLES` | `3` | Max Reviewer → Coder loops |
| `DOCKER_TIMEOUT_SECONDS` | `60` | Test execution timeout |
| `WORKSPACE_DIR` | `./workspace` | Output directory |

## Extending the System

- **Add a new agent**: Create a node function that reads/writes the shared `AgentState`, then register it in `core/graph.py`.
- **Change LLM provider**: Update `get_llm()` in `core/llm.py`.
- **Custom tools**: Agents can call tools via LangChain tool calling; see the Tester agent for an example.

## License

MIT

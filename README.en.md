# AI Framework

[Русская версия](README.md)

An experimental Python framework for building specialized AI agents powered by local language models.

**Status:** research MVP, not intended for production use.

## Motivation

Explore the internals of LLM-powered applications by implementing core components without high-level agent frameworks. Agent behavior is separated from model implementation, with independent memory, context and tool components.

## Implemented features

- LLM abstraction and Ollama adapter (Qwen3:8b).
- Agent loop with tool calls and tool results returned to the model.
- Bounded in-memory conversation history.
- Context and prompt building, project file discovery and reading.
- Tool registry, file reader and calculator.
- CLI with two selectable agents.

## Architecture

```mermaid
flowchart TD
    CLI --> Mentor[Engineering Mentor]
    CLI --> Vacancy[Engineering Vacancy]
    Mentor --> Agent[Agent core]
    Vacancy --> Agent
    Agent --> LLM[LLMClient]
    LLM --> Ollama[Ollama / Qwen3]
    Agent --> Memory[In-memory history]
    Agent --> Context[Context Builder]
    Context --> Files[Finder / Loader]
    Context --> Prompts[Prompt Builder]
    Agent --> Registry[Tool Registry]
    Registry --> Tools[File / Calculator]
```

The diagram shows shared component types used by two agent instances. File and calculator tools are enabled only for Engineering Mentor. Additional architecture materials are available in [docs](docs/).

## Agents

| Agent | Purpose |
|---|---|
| Engineering Mentor | Source code analysis, architecture review and inspection of related files. |
| Engineering Vacancy | Vacancy analysis, requirements and knowledge gaps, and cover letter drafting when sufficient information is available. |

Example for Engineering Mentor:

```text
@ai/agents/base.py
Review the architecture. Inspect related files if necessary.
Distinguish confirmed issues from suggested improvements.
```

## Potential industrial automation applications

- PLC program and technical documentation analysis.
- Test scenario preparation and assistance with control algorithm development.
- Local LLM-based engineering assistants for isolated corporate networks.

These are future research directions, not implemented capabilities. Model output requires engineering review; the project is not intended for direct process control.

## Quick start

Requires Python 3.12+, uv and a running Ollama installation. Once the model and dependencies are downloaded, local execution does not require a cloud LLM API.

```bash
git clone https://github.com/MaksGre/ai-framework.git
cd ai-framework
ollama pull qwen3:8b
uv sync
uv run python main.py
```

Select an agent in the CLI menu. Use `exit` or `выход` to quit.

## Limitations and security

- Ollama is the only implemented provider; runtime provider switching is unavailable.
- Memory is not persistent; RAG and streaming are not implemented.
- Automated tests and comprehensive error handling are missing.
- The tool execution loop has no iteration limit.
- The calculator uses Python `eval()`, allowing arbitrary code execution. Explore the prototype in an isolated environment without secrets or sensitive files; do not use untrusted inputs.
- Response quality depends on the model and context.

## Future directions

Safe tool execution, agent loop limits, tests, model configuration, context management, persistent memory, RAG, structured outputs, additional LLM providers, observability and specialized assistants (including industrial automation and EVE Online).

## Technology

Python · uv · Ollama · Qwen3 · httpx · Pydantic · prompt-toolkit

Author: Максим Гребеножко.

## App Builder — AI Code Builder Application

Create, iterate, and ship apps with an agentic AI workflow. App Builder wires together goals, tools, and stateful reasoning so you can describe a feature and watch the system plan, implement, and refine it.

### Why this exists
Modern development is as much about orchestration as it is about code. This project demonstrates a pragmatic, production-ready scaffold for an “AI code builder” that:
- **Understands goals** through structured prompts and state.
- **Plans tasks** with transparent, auditable steps.
- **Calls tools** (code edits, searches, shells) safely and deterministically.
- **Iterates** until done, tracking context and outcomes.

---

### Highlights
- **Agent Graph**: A small, composable graph drives plan → do → review loops.
- **Deterministic State**: All agent state is explicit in `agent/states.py`.
- **Prompt Library**: Reusable, role-specific prompts live in `agent/prompts.py`.
- **Extensible Tools**: Add new tools in `agent/tools.py` without touching core loops.
- **Single-Entry CLI**: `python main.py` runs the whole flow.

---

## Requirements

- **Python**: 3.11+
- **Package manager**: `uv` (recommended) or `pip`
- **API keys**: Set in `.env` (e.g., `OPENAI_API_KEY` or your chosen provider keys)
- **OS**: Windows 10/11, macOS, or Linux

Optional but recommended:
- Git (versioning and diffs)
- VS Code or Cursor (developer UX)

---

## Project Structure

```text
agent/
  graph.py       # Agent graph + control flow (plan → act → review)
  prompts.py     # System and role prompts used by the agent
  states.py      # Typed state containers and transitions
  tools.py       # Tool interfaces and implementations
main.py          # CLI entrypoint
pyproject.toml   # Project metadata and dependencies
README.md        # You are here
```

---

## Installation

You can use `uv` (fast, reproducible) or plain `pip`.

### Using uv (recommended)
```bash
uv sync
```

### Using pip
```bash
python -m venv .venv
. .venv/Scripts/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -U pip
pip install -e .
```

---

## Configuration

Copy `.env.example` to `.env` (or create `.env`) and set required variables:

```env
OPENAI_API_KEY=sk-...
MODEL=gpt-4o-mini
LOG_LEVEL=INFO
```

Notes:
- Use the model/provider your account supports. Align this with how `agent/tools.py` calls the API.
- Never commit secrets. `.gitignore` already excludes `.env`.

---

## Quick Start

Run the agent from the project root:

```bash
python main.py --goal "Add a /health endpoint and write unit tests"
```

Common flags:
- `--goal` or `-g`: Natural language description of what you want built.
- `--plan-only`: Generate a plan without executing tools.
- `--dry-run`: Simulate actions without changing files.
- `--verbose`: Print detailed reasoning breadcrumbs.

Windows PowerShell example:
```powershell
python .\main.py -g "Create a FastAPI app scaffold with /ping"
```

---

## How it Works (Architecture)

At a glance, the runtime follows a tight feedback loop:

1. Goal intake: Parse input goal and seed initial `AgentState`.
2. Planning: Build a stepwise plan from `prompts.py` templates.
3. Tooling: Execute plan steps via `tools.py` (file edits, searches, commands).
4. Review: Critique results, update state, and decide next step.
5. Stop or iterate: Exit when acceptance criteria are met.

Key modules:
- `agent/graph.py`: Orchestrates the loop and node transitions.
- `agent/states.py`: Defines state dataclasses (goal, plan, artifacts, logs).
- `agent/prompts.py`: Source of truth for prompting strategy and roles.
- `agent/tools.py`: Tool adapters with guardrails (non-interactive, idempotent).

---

## The Thinking Way (Steps and Rationale)

This project encodes a simple but powerful mental model:

- **Clarify**: Translate a user goal into explicit acceptance criteria.
- **Plan**: Propose minimal, verifiable steps with clear exit conditions.
- **Act**: Apply the smallest safe change; prefer edits over rewrites.
- **Review**: Evaluate diffs and errors; trim scope if noisy.
- **Loop**: Repeat until criteria are satisfied; stop early when done.

Design choices:
- Small, explicit state over opaque memory.
- Tool boundaries that are auditable and testable.
- Prompts that emphasize verification and safety.

---

## Standard Roles and Stages

This workflow can run as one agent or as staged roles. The standard, auditable breakdown is:

### Planner
- **Purpose**: Translate the goal into an actionable plan and acceptance criteria.
- **Inputs**: User goal, repository context, constraints.
- **Outputs**: Ordered task list, explicit done/acceptance criteria, risk notes.
- **Success**: Each step is testable, minimal, and can be executed non-interactively.

### Architect
- **Purpose**: Propose technical approach and file-level design before changes.
- **Inputs**: Planner output, current code structure.
- **Outputs**: Design notes (APIs, files to edit/create, interfaces), impact analysis.
- **Success**: Design is coherent, backwards-compatible where needed, and small-scope.

### Coder
- **Purpose**: Implement the plan with safe, minimal edits and guardrails.
- **Inputs**: Architect design, repository files.
- **Outputs**: Code edits, migrations, tests, and commands to run.
- **Success**: Lints/tests pass; diffs are focused; no unrelated refactors.

### End
- **Purpose**: Validate acceptance criteria and finalize.
- **Inputs**: Execution logs, diffs, test results.
- **Outputs**: Summary of changes, verification evidence, follow-ups if any.
- **Success**: Criteria met; clear summary and next steps documented.

Notes:
- These roles map to prompts in `agent/prompts.py` and state in `agent/states.py`.
- You can run all roles in a single pass or gate them with `--plan-only`/reviews.

---

## Development

Run the app in verbose mode during development:
```bash
python main.py -g "Refactor tool runner for better error messages" --verbose
```

Run linters/tests if configured in `pyproject.toml`:
```bash
pytest -q
ruff check .
```

Add a new tool:
1. Define the interface and guardrails in `agent/tools.py`.
2. Import/register it in `agent/graph.py` where actions are dispatched.
3. Extend prompts in `agent/prompts.py` to teach when to use it.

---

## Troubleshooting

- Missing API key: Ensure `.env` is present and environment is loaded.
- Network or rate limits: Retry with `--dry-run` to validate logic first.
- Tool failures on Windows: Prefer non-interactive flags and absolute paths.
- Nothing happens: Run with `--verbose` to view reasoning and decisions.

---

## Roadmap

- Multi-agent roles (planner, implementer, reviewer)
- First-class test-generation loop
- Structured change requests and automatic PR creation
- Cost and token-budget controls

---

## License

MIT — see `LICENSE` if present.



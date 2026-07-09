# CrewAI Serial & Parallel Multi-Agent Pipeline

Two CrewAI notebooks demonstrating the same underlying pattern — a Researcher agent (or agents)
feeding a Technical Writer agent — executed two different ways:

- **`serial_workflow.ipynb`** — sequential execution. One Researcher gathers information; the
  Writer's task explicitly depends on the Researcher's output via `context=[...]`, so CrewAI
  waits for research to finish before writing starts.
- **`parallel_workflow.ipynb`** — async/parallel execution. Two independent Researchers
  (Market + Competitor) run concurrently using `async_execution=True`, since neither depends on
  the other. A final Writer task waits on both before synthesizing a combined report.

## Why this matters

Not every multi-agent task has a linear dependency chain. Knowing when tasks *must* run in
sequence versus when they can run concurrently is a real orchestration decision — and it's where
latency savings come from in production multi-agent systems.

## Stack

- **CrewAI** — agent/task/crew orchestration
- **Azure OpenAI** (via **LiteLLM**) — the underlying LLM
- **Tavily API** — custom web-search tool (`BaseTool` subclass) used by the Researcher agent(s)

## Setup

```bash
python3 -m venv venv
source venv/bin/activate   # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your own credentials:

```bash
cp .env.example .env
```

You'll need:
- A [Tavily](https://tavily.com) API key
- An Azure OpenAI resource with a deployed chat model, plus its endpoint and API key

## Run

Open either notebook in Jupyter or VS Code and run all cells top to bottom:

```bash
jupyter notebook serial_workflow.ipynb
jupyter notebook parallel_workflow.ipynb
```

## Notes

- API keys are loaded from environment variables via `python-dotenv` — never hardcoded.
- `parallel_workflow.ipynb` reconstructs the async pattern from the original build (two
  independent researchers running concurrently via `async_execution=True`); if you have your own
  saved version of that notebook, compare and adjust freely.

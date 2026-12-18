# Minimal AI Agent Demo

Three tiny Jupyter notebooks that explain three core ideas behind modern AI
apps, using a **local** LLM (via [Ollama](https://ollama.com)) and one PDF.

The goal is educational clarity, not production code. Each notebook is flat,
runs top to bottom, and prints results at every step so you can follow along.

## The three notebooks

| Notebook | Idea | What it does |
|---|---|---|
| `1_rag.ipynb` | **RAG** | Splits the PDF into sections, finds the most relevant ones with TF-IDF, and answers a question using only that context. |
| `2_one_agent.ipynb` | **One agent + tools** | Gives the model a small set of tools (search the PDF, get the weather, save a note) and lets it choose which to use. |
| `3_multi_agent.ipynb` | **Two-agent workflow** | A research agent gathers notes and hands them to a writer agent that produces the final note. |

## How it works, briefly

- **Retrieval** uses TF-IDF similarity — no separate embedding model needed.
- The **agent** can only call an approved list of tools, not arbitrary code.
- The **two-agent** version is a fixed workflow to show role separation and
  handoff — it is not a fully autonomous system, and for a task this small the
  single agent is already enough.

## Reproduce it

See [reproduce.md](reproduce.md) for clone, environment, install, and local-LLM
setup steps.

## Notes

- Educational demo, not production-ready software.
- The LLM runs locally; only the weather tool calls the internet
  (Open-Meteo, no API key).
- Notebooks 2 generate a `study_note.md` file when run.
- Notebooks 3 generate a `study_notes.md` file when run.

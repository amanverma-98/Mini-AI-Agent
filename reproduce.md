# Reproduce this demo

Follow these steps to run the notebooks on your own machine.

## 1. Clone the repo

```bash
git clone https://github.com/amanverma-98/Mini-AI-Agent.git
cd Mini-AI-Agent
```

## 2. Create a Python environment

Python 3.10 or newer is required.

### macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

## 3. Install the libraries

```bash
pip install -r requirements.txt
```

This installs `ollama`, `pypdf`, `scikit-learn`, `requests`, and `notebook`.

## 4. Set up the local LLM (Ollama)

Install Ollama from https://ollama.com, then pull a model.

```bash

# Pull a model — pick ONE:
ollama pull qwen3-coder:30b      # larger, better quality (~18 GB)
# or a smaller, faster option:
ollama pull qwen3:4b-instruct    # lighter, runs on modest hardware

# Confirm it is available
ollama list

# Start the server (skip if the Ollama desktop app is already running)
ollama serve
```

If you use the smaller model, change the `MODEL` variable at the top of each
notebook to match:

```python
MODEL = "qwen3:4b-instruct"
```

## 5. Run the notebooks

```bash
jupyter notebook
```

Open each notebook and run the cells top to bottom:

- `1_rag.ipynb` — ask a question, get an answer grounded in the PDF.
- `2_one_agent.ipynb` — an agent that chooses tools (creates `study_note.md`).
- `3_multi_agent.ipynb` — a research agent hands off to a writer agent.

> Make sure the notebook kernel is your `.venv`, otherwise the packages won't
> be found. In VS Code / Jupyter, select the `.venv` interpreter as the kernel.

## Notes

- The model runs **locally**; only the weather tool calls the internet
  (Open-Meteo, no API key).
- The demo uses the first `.pdf` in the folder — drop in your own to try it.

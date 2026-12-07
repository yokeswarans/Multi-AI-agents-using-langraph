# Multi-Agent Systems with LangGraph, step by step

Learn to build **multi-agent AI systems** with [LangGraph](https://langchain-ai.github.io/langgraph/): from two agents handing work to each other, to a supervisor managing a team, to a small "company" of agents organized in teams with their own leaders.

Every notebook:
- is **standalone**: it runs top to bottom after a kernel restart, without opening any other notebook
- explains **every code cell** before you run it, with flow diagrams and "edge tables" for each graph
- prints a line whenever an agent starts working (🧑‍🔬 🧭 👔 …), so you can **watch the flow live**
- ends with **common mistakes**, a **recap** and **practice exercises**

All examples use a free **Groq** model (`openai/gpt-oss-20b`). Notebook 01 also uses **Tavily** for web search.

## Learning path

Read the notebooks in order: each one builds on the ideas of the one before.

| # | Notebook | Pattern | What you build | Use this pattern when… |
|---|---|---|---|---|
| 01 | [Simple multi-agent](01_simple_multi_agent.ipynb) | Agent + tool loop → fixed hand-off | A researcher that searches the web, then a writer that summarizes | one agent needs tools, and the next step is always the same |
| 02 | [Supervisor multi-agent](02_supervisor_multi_agent.ipynb) | Supervisor (boss ⇄ workers), compared with a pipeline | A supervisor that manages a researcher, an analyst and a writer | you have a few agents (about 2–5) and **which one works next depends on the request** |
| 03 | [Hierarchical multi-agent](03_hierarchical_multi_agent.ipynb) | Hierarchical (teams of teams) | A CEO that manages a research team and a writing team, each with a leader and two specialists | you have many agents that fall into natural groups |

## Pipeline vs Supervisor vs Hierarchical

| | Pipeline | Supervisor | Hierarchical |
|---|---|---|---|
| **Shape** | `A → B → C → END` | boss ⇄ every worker | CEO ⇄ teams; inside each team, leader ⇄ specialists |
| **Who decides the order** | fixed edges in the graph | one supervisor LLM, at run time | the CEO picks the team; each leader manages its own members |
| **LLM calls in these notebooks** | 3 | 7 (3 workers + 4 supervisor decisions) | 8 (3 CEO decisions + 5 inside the teams) |
| **What the boss sees** | there is no boss | every worker's output | only each team's **deliverable** |
| **Adding a new agent** | add a node and an edge | change the supervisor's prompt and routing | change only that **one team** |
| **Use it when** | the steps always happen in the same order | the steps needed depend on the request | one supervisor would have to manage too many workers |
| **Where** | end of notebook 02 | notebook 02 | notebook 03 |

**Rule of thumb:** start with a pipeline. Add a supervisor when the order really depends on the request. Split into teams when one supervisor's prompt starts listing too many workers.

## Setup

Tested with **Python 3.11**.

1. **Clone the repo**
   ```bash
   git clone https://github.com/yokeswarans/Multi-AI-agents-using-langraph.git
   cd Multi-AI-agents-using-langraph
   ```
2. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv

   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```
3. **Install the packages**
   ```bash
   pip install -r requirements.txt
   ```
4. **Copy `.env.example` to `.env`**
   ```bash
   # Windows
   copy .env.example .env
   # macOS / Linux
   cp .env.example .env
   ```
5. **Add your keys.** Open `.env` and paste your keys after the `=` signs (see [Free API keys](#free-api-keys) below). `.env` is in `.gitignore`, so your keys are never committed.
6. **Open notebook 01** (`01_simple_multi_agent.ipynb`), select the `.venv` kernel, and run the cells from top to bottom.
   - **VS Code:** install the Jupyter extension, open the notebook, and choose `.venv` in the kernel picker (top right).
   - **Jupyter in the browser:** run `pip install notebook`, then `jupyter notebook`.

## Free API keys

| Key | Needed by | Where to get it |
|---|---|---|
| `GROQ_API_KEY` | all notebooks (the LLM) | Create a free account at [console.groq.com](https://console.groq.com/keys), then **API Keys → Create API Key** |
| `TAVILY_API_KEY` | notebook 01 only (web search) | Create a free account at [app.tavily.com](https://app.tavily.com); your key is on the dashboard |

**Rate limits:** Groq's free tier limits how many tokens you can use per minute. If a cell fails with `RateLimitError` (error 429), wait a minute and run the cell again. Notebook 02 sends the most text, so it's the most likely to hit the limit.

## What's in the repo

| File | What it is |
|---|---|
| `01_simple_multi_agent.ipynb` | Researcher with a web-search tool loop → writer |
| `02_supervisor_multi_agent.ipynb` | Supervisor ⇄ researcher / analyst / writer, then the same job as a pipeline |
| `03_hierarchical_multi_agent.ipynb` | CEO → research team & writing team (each team is its own subgraph) |
| `requirements.txt` | The Python packages, at versions tested together |
| `.env.example` | Template for your `.env` file with the two API keys |

**Note:** in notebooks 02 and 03 the agents answer from the model's own knowledge (no web search), so numbers in their reports aren't checked against the web. Exercise 2 in notebook 03 shows how to add real search.

# Setup and Configuration

## Prerequisites

- Python 3.11 (conda recommended)
- Git
- A PostgreSQL database (Render free tier works)
- API keys for Groq, Tavily and AviationStack

## 1. Clone and install

```bash
git clone https://github.com/imranr979-lab/Travel-Planner-Multi-AI-Agent.git
cd Travel-Planner-Multi-AI-Agent

conda create -n travel python=3.11 -y
conda activate travel
pip install -r requirements.txt
```

## 2. Create a PostgreSQL database on Render

1. In Render, choose **New > Postgres**.
2. Use a lowercase database name made of letters, digits and underscores, for example `triprecord`. Uppercase letters are rejected.
3. After it is created, open the database and copy the **External Database URL**.

The URL has the form `postgresql://USER:PASSWORD@HOST/DBNAME`. Put it in `.env` as one value.

## 3. Create the `.env` file

In the project root:

```env
GROQ_API_KEY=your_groq_key
TAVILY_API_KEY=your_tavily_key
AVIATIONSTACK_API_KEY=your_aviationstack_key
DATABASE_URL=postgresql://USER:PASSWORD@HOST/DBNAME
DEFAULT_ORIGIN_IATA=IAD
```

| Variable | Required | Description |
|---|---|---|
| `GROQ_API_KEY` | Yes | Key for the Groq LLM. The app stops at start-up if it is missing |
| `TAVILY_API_KEY` | Yes | Key for hotel and web search |
| `AVIATIONSTACK_API_KEY` | Yes | Key for flight data. Without it, the flight agent returns an error message instead of flights |
| `DATABASE_URL` | Yes | PostgreSQL connection URL. `sslmode=require` is added if missing |
| `DEFAULT_ORIGIN_IATA` | No | Departure airport when the request names only a destination. Default `IAD` |
| `ANTHROPIC_API_KEY` | No | Only needed if you switch the LLM to Claude |

Choosing a default origin: Washington, DC has `DCA` (Reagan National), `IAD` (Dulles) and `BWI` (Baltimore/Washington). Use the airport code you fly from most.

`.env` is in `.gitignore`. Do not commit it.

## 4. Run

```bash
python app.py
```

The server starts on `http://0.0.0.0:8000` with auto-reload. Open <http://127.0.0.1:8000>.

To test the agent without the UI:

```bash
python test.py
```

## Switching the LLM

In `backend.py` the default is:

```python
llm = ChatGroq(model="openai/gpt-oss-120b", api_key=GROQ_API_KEY, max_retries=8, timeout=120)
```

To use Claude, create a `ChatAnthropic` instance instead (set `ANTHROPIC_API_KEY`), for example:

```python
from langchain_anthropic import ChatAnthropic
llm = ChatAnthropic(model="claude-haiku-5-5", max_tokens=8192)
```

Remove or relax the `GROQ_API_KEY` check if you no longer use Groq.

## Dependencies

All packages are pinned in `requirements.txt`: LangGraph, LangChain (Groq, Anthropic, Community, Tavily integrations), `psycopg[binary]`, `psycopg_pool`, `langgraph-checkpoint-postgres`, `python-dotenv`, `tavily-python`, `requests`, `airportsdata`, `pycountry`, `fastapi`, `uvicorn` and `jinja2`.

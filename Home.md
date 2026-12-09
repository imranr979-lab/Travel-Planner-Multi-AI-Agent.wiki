Welcome to the Travel-Planner-Multi-AI-Agent wiki!

# Travel Planner Wiki

Travel Planner turns a plain-English trip request into a complete travel plan using a team of LangGraph agents. This wiki explains how the project is built, how to run it, and how to extend it.

## Start here

| I want to... | Read |
|---|---|
| Understand how it works | [Architecture](Architecture) |
| Install and run it | [Setup and Configuration](Setup-and-Configuration) |
| See what each agent does | [Agents and Tools](Agents-and-Tools) |
| Call the API | [API Reference](API-Reference) |
| Customize the web UI | [Frontend](Frontend) |
| Fix an error | [Troubleshooting](Troubleshooting) |
| See what is planned | [Roadmap](Roadmap) |

## Project at a glance

- **Language / runtime:** Python 3.11
- **Orchestration:** LangGraph (sequential multi-agent graph with a shared state)
- **LLM:** Groq `openai/gpt-oss-120b` (Claude via `langchain-anthropic` is available in code)
- **Data sources:** AviationStack (live flights), Tavily (web search)
- **Memory:** PostgreSQL checkpoints keyed by `thread_id`
- **Serving:** FastAPI + Uvicorn, with a Jinja2 HTML page
- **License:** MIT

Repository: <https://github.com/imranr979-lab/Travel-Planner-Multi-AI-Agent>


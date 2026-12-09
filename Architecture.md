# Architecture

## Overview

A request flows from the browser to FastAPI, which calls one function, `run_travel_agent()`, in `backend.py`. That function invokes a compiled LangGraph workflow. Four agents run in a fixed order and pass data through a shared `TravelState`. LangGraph checkpoints the state to PostgreSQL after each step.

```mermaid
flowchart TD
    B[Browser UI] -->|POST /api/travel| A[FastAPI - app.py]
    A -->|run_travel_agent| W[travel_graph]
    W --> F[flight_agent]
    F --> H[hotel_agent]
    H --> I[itinerary_agent]
    I --> N[final_agent]
    N --> R[Response: answer + results]
    F -.-> AV[(AviationStack)]
    H -.-> TV[(Tavily)]
    I -.-> L[(Groq LLM)]
    N -.-> L
    W <--> DB[(PostgreSQL checkpointer)]
```

## Graph definition

Nodes and edges, from `backend.py`:

```
START -> flight_agent -> hotel_agent -> itinerary_agent -> final_agent -> END
```

## Shared state (`TravelState`)

| Field | Type | Purpose |
|---|---|---|
| `messages` | `list[AnyMessage]` (appended) | Conversation messages; the last one is the final answer |
| `user_query` | `str` | The user's request |
| `flight_results` | `str` | Formatted live flight data |
| `hotel_results` | `str` | Formatted Tavily hotel results |
| `itinerary` | `str` | Draft itinerary from the LLM |
| `llm_calls` | `int` | Counter of agent steps |

## Persistence

`PostgresSaver` is created with an autocommit `psycopg` connection and `dict_row` row factory. `checkpointer.setup()` creates the checkpoint tables on first start. The graph is compiled with `graph.compile(checkpointer=checkpointer)`, and each request uses a `thread_id`, so repeated calls with the same ID share saved state.

The connection requires SSL (`sslmode=require` is appended automatically for remote databases such as Render).

## Design notes

- **Plain functions as nodes.** Each agent is a normal Python function that reads and returns parts of the state.
- **Fixed order.** Flights and hotels do not depend on each other, but the itinerary needs both. A future version could run the first two in parallel.
- **Two LLM calls per request.** The itinerary agent and the final agent each call the LLM once. The flight and hotel agents call APIs only.

## Planned design

`TripMate_AI_Architecture.excalidraw` in the repository root contains the consolidated requirements, a combined diagram and three individual diagrams: Part-1 (this implementation), Part-2 (MCP tools) and Part-3 (supervisor, guardrails, human-in-the-loop). Open it at [excalidraw.com](https://excalidraw.com).

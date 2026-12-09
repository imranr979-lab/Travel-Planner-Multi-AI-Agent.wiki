# API Reference

Base URL (local): `http://127.0.0.1:8000`

Interactive documentation is available from FastAPI at `/docs` (Swagger UI) and `/redoc`.

## `GET /`
Returns the web UI (`templates/index.html`).

## `GET /health`
Health check.

```json
{ "status": "ok", "message": "Travel Planning API is running" }
```

## `POST /api/travel`
Runs the full agent workflow and returns the finished plan.

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `message` | string | Yes | The trip request in plain language |
| `thread_id` | string or null | No | Reuse the ID from an earlier response to continue the conversation. If omitted, a new one is created |

```json
{
  "message": "Plan a 4 day Dubai trip for next month",
  "thread_id": null
}
```

### Success response (`200`)

```json
{
  "success": true,
  "thread_id": "user_3f9a2c...",
  "answer": "## Trip Summary ...",
  "flight_results": "Live flights from IAD to DXB ...",
  "hotel_results": "1. **Hotel name** ...",
  "itinerary": "Day 1 ...",
  "llm_calls": 4
}
```

| Field | Description |
|---|---|
| `thread_id` | Conversation ID. Send it back to keep context |
| `answer` | Final formatted plan (Markdown) |
| `flight_results` | Raw formatted flight data |
| `hotel_results` | Raw formatted hotel search results |
| `itinerary` | Draft itinerary before final formatting |
| `llm_calls` | Number of agent steps that ran |

### Errors

| Status | Body | Cause |
|---|---|---|
| `400` | `{"success": false, "error": "Message cannot be empty."}` | Empty message |
| `422` | FastAPI validation detail | Missing or malformed `message` |
| `500` | `{"success": false, "error": "..."}` | Unexpected failure, such as an LLM or database error. The traceback is printed in the server console |

### Example

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message": "Plan a 5 day London trip from Washington DC"}'
```

Requests can take 20 to 60 seconds, because two LLM calls and two external searches run in sequence.

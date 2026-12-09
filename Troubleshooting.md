# Troubleshooting

## Start-up errors

| Error | Cause | Fix |
|---|---|---|
| `GROQ_API_KEY is missing` | No key in `.env` | Add `GROQ_API_KEY=...` and restart |
| `DATABASE_URL is missing` | No database URL | Add the Render External Database URL to `.env` |
| `FastAPIError: Invalid args for response field ... urllib.request.Request` | `Request` imported from `urllib` | Use `from fastapi import FastAPI, Request` and remove the `urllib` import |
| `ModuleNotFoundError: No module named 'x'` | Package not installed in the active environment | `conda activate travel`, then `pip install -r requirements.txt` |
| `Must set ...` or key errors for Tavily | Missing `TAVILY_API_KEY` | Add it to `.env` |

## Database

| Problem | Fix |
|---|---|
| `getaddrinfo failed` / cannot resolve host | The host field must contain only the hostname, for example `dpg-xxxx-a.oregon-postgres.render.com`. Do not append `/dbname` to it |
| Database name rejected on Render | Use lowercase letters, digits and underscores only, for example `triprecord` |
| SSL connection errors | Keep `sslmode=require` (added automatically) and use the **External** URL from your machine. The internal URL only works inside Render |
| Connection times out | Check VPN or firewall rules for port 5432 |

In pgAdmin, enter host, port `5432`, maintenance database, username and password in separate fields, and set SSL mode to `Require`.

## Flights

| Problem | Fix |
|---|---|
| "Flight API error: AVIATIONSTACK_API_KEY is missing" | Add the key to `.env` |
| API returns a usage or HTTPS error | The AviationStack free plan can require `http://` instead of `https://`. Check your plan |
| Results show live flights but no prices | Expected. The API provides live flight status, not fares |
| Wrong origin airport | Set `DEFAULT_ORIGIN_IATA` (for example `IAD`, `DCA` or `BWI`), or include the origin city in the request |
| No flights found for the route | The API only returns currently tracked flights. Try a broader request |

## LLM

| Problem | Fix |
|---|---|
| `429` / rate limit from Groq | The free tier has token-per-minute limits. Wait and retry, shorten the request or switch to a paid tier or Claude |
| Model not found (`404`) | The model name was retired. Update it in `backend.py` |
| Very slow responses | The two LLM calls run one after the other, so 20 to 60 seconds is normal |

## Web UI

| Problem | Fix |
|---|---|
| Page loads with no styling | Files must be in `templates/` and `static/`, and `app.py` must mount `/static`. Hard-refresh with Ctrl+F5 |
| Badge shows Offline | Check that the server is running and `/health` responds |
| Error box shows a message | The message is the `error` text from the API. Check the server console for the traceback |

## Git and secrets

- `.env` must never be committed. If a key was pushed or shared, revoke it and create a new one.
- If a push returns `403`, your token lacks write access to the repository. Create a token that includes this repo (Contents: read and write).

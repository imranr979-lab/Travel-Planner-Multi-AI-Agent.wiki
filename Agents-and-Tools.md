# Agents and Tools

All agents live in `backend.py`. Tools live in `tools/`.

## Agents

### Flight agent (`flight_agent`)
Calls `search_flights(user_query)`. Stores the formatted flight list in `flight_results` and adds a short AI message.

### Hotel agent (`hotel_agent`)
Builds the query `"Best hotels for <user query>"` and calls `tavily_search`. Stores up to five results in `hotel_results`.

### Itinerary agent (`itinerary_agent`)
Sends the user query, flight results and hotel results to the LLM with the instruction to make the itinerary practical, budget-aware and easy to follow. Stores the reply in `itinerary`.

### Final response agent (`final_agent`)
Asks the LLM to produce the final answer with these sections:

1. Trip Summary
2. Flight Information
3. Hotel Suggestions
4. Day-by-Day Itinerary
5. Estimated Cost
6. Final Recommendations

The prompt tells the model to say that live flight data may not include ticket prices. The last message in `messages` is returned to the user as `answer`.

## Tools

### `tools/flight_tool.py` (AviationStack)

`search_flights(query, limit=10)`:

1. `parse_route(query)` finds the departure and arrival airports in the text.
2. It queries `https://api.aviationstack.com/v1/flights` with `dep_iata` and/or `arr_iata`.
3. Each flight is formatted by `format_flight()` (airline, flight number, status, terminals, gates, times, delays).

Route detection uses:
- `airportsdata` (IATA airport data) and `pycountry` (country names)
- Alias tables such as `uk`, `usa`, `uae`, `dubai`
- Main-airport tables for countries and cities (for example Japan to `NRT`, UK to `LHR`)

Route outcomes:

| Request mentions | Result |
|---|---|
| Origin and destination | Flights for that route |
| Only a destination | Flights from `DEFAULT_ORIGIN_IATA` to the destination |
| Only an origin | All flights from that airport |
| Neither | Global live flights |

If the API key is missing, the request fails, or the API returns an error, the function returns an explanatory string instead of raising, so the workflow still completes.

### `tools/tavily_tool.py` (Tavily)

`tavily_search(query)` calls Tavily with `max_results=5` and formats each result as a numbered entry with title, URL and a snippet trimmed to about 300 characters.

## Adding a new agent

1. Add any new field to `TravelState`.
2. Write a function that takes the state and returns a dict of updated fields.
3. Register it with `graph.add_node("name", func)`.
4. Connect it with `graph.add_edge(...)` between existing nodes.
5. Pass an initial value for the new field in `run_travel_agent`.

Example: a weather agent between the hotel and itinerary agents would add `weather_info: str`, one node, and edges `hotel_agent -> weather_agent -> itinerary_agent`.

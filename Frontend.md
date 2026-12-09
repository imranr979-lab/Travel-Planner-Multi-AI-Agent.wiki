# Frontend

The UI is a single page served from `templates/index.html`, with `static/style.css` and `static/script.js`. It has no build step and no framework.

## Features

- Planner card with a character counter, quick-fill example chips and Ctrl+Enter to submit
- Online / Offline badge driven by `GET /health` (checked every 30 seconds)
- Results card with a loading skeleton, agent progress pills, Copy and Download PDF
- Built-in Markdown renderer (headings, lists, tables, links, code) that escapes HTML
- Light theme, responsive layout, keyboard-accessible, reduced-motion support

## How it talks to the backend

`static/script.js` has a small config block:

```js
const API = {
  health: "/health",
  plan: "/api/travel",   // POST { message, thread_id } -> { success, thread_id, answer, ... }
};
```

The `thread_id` from each response is kept in `sessionStorage`, so follow-up messages in the same browser tab continue the conversation. A new tab starts a new one.

## Customizing

| Change | Where |
|---|---|
| Colors and fonts | CSS variables at the top of `style.css` (`--brand`, `--brand-2`, `--bg`) |
| Example chips | The `data-prompt` attributes in `index.html` |
| Page title and text | `index.html` |
| API routes | The `API` object in `script.js` |

## Download PDF

The button calls the browser's print dialog. A print stylesheet hides everything except the plan, so choose **Save as PDF** in the dialog.

## Notes

- Progress pills advance on a timer, because the API returns one response at the end. Real step-by-step progress would require a streaming endpoint (see the [Roadmap](Roadmap)).
- Static files are mounted at `/static`, and links in the template use `url_for('static', path='...')`.

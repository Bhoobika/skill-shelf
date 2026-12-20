# Skill Shelf

A responsive course finder for 250 sample courses. Search by words, select multiple categories, filter by level, choose a sort order and browse paginated results. Search and filter settings are kept in the URL so a link or page refresh restores the same view.

**Live app:** Not deployed yet — add the Render URL after deployment.

**Built for:** Workora Full Stack Development, Task 7 (Live Query Filter System)

## Features

- Search course titles, summaries, teachers, categories and tags. Every search word must match.
- Debounced search (300 ms) to avoid sending a request for every keystroke.
- Multiple category checkboxes with counts that respond to the search and level filters.
- Beginner, Intermediate and Advanced level filters.
- Four sort orders: best match, highest rated, newest and shortest.
- 12 results per page, with numbered pagination and stable ordering.
- Cancels outdated fetch requests with `AbortController` so older responses cannot replace newer results.
- Loading skeletons, loading indicator, empty state and error/retry state.
- Responsive course cards and highlighted search matches.
- URL query parameters preserve search, filters, sort order and current page.

## Run locally

1. Install Node.js 22 or newer.
2. Open this project folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open [http://localhost:3000](http://localhost:3000).

## Tests

- `npm test` runs the helper unit tests using Node's built-in test runner.
- `npm run check` checks the API at `http://localhost:3000` (start the server first).
- `node check-api.mjs https://YOUR-RENDER-APP.onrender.com` checks the deployed API.
- `npm run slow` starts the server with delayed API responses to help test loading and request cancellation.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/categories` | Returns all categories and their course counts. |
| GET | `/api/courses` | Returns a filtered, sorted page of courses and category counts. |

`GET /api/courses` accepts these query parameters:

| Parameter | Allowed values / default |
|---|---|
| `search` | Optional text, maximum 100 characters. |
| `category` | Optional comma-separated category names (AI, Analytics, Cloud, Design, Development, Security). |
| `level` | Optional: `Beginner`, `Intermediate` or `Advanced`. |
| `sort` | `relevance` (default), `rating`, `newest` or `shortest`. |
| `page` | Positive whole number; default `1`. |
| `limit` | Whole number from `1` to `48`; default `12`. |

A successful courses response contains `items`, `page`, `limit`, `total`, `totalPages` and `counts`. Invalid query parameters return HTTP 400 with a JSON `error` message. Unknown API routes return HTTP 404 with a JSON error.

## Project structure

- `server.js` — Express API, query validation, filtering, sorting and pagination.
- `data/courses.seed.json` — 250 fictional sample courses.
- `public/index.html` — page structure.
- `public/style.css` — responsive styling.
- `public/app.js` — browser state, URL synchronization, API requests and rendering.
- `public/helpers.mjs` — debounce and pagination helper functions.
- `test/helpers.test.mjs` — unit tests for the helper functions.
- `check-api.mjs` — API acceptance checker.

## What I learned

I learned how to validate URL query parameters in an Express API and combine search, multi-category filters, sorting and pagination on the server. I also practised debouncing user input and cancelling outdated fetch requests so the interface stays responsive and displays the latest results.

## Screenshot

Add a screenshot of the running application as `screenshot.png` before final submission.

# web

A single-page URL shortener frontend. Enter a URL, click Shorten, and the short URL appears in a read-only field with a Copy button. If the API rejects the URL, a validation error is shown.

## Usage

- `API_URL` must point to the api service.
- `npm start` (listens on `PORT`, default 3000).
- Requests to `/api/*` are forwarded to `API_URL` with the `/api` prefix removed. The page only uses `POST /links`.
- `GET /health` returns `{ "ok": true }`.

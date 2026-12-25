# IssuePilot AI

IssuePilot AI is a premium developer dashboard for GitHub issue analysis and automatic classification. It includes responsive dashboard, manual/GitHub-style issue analysis, explorer filters, local classification history, settings, charts, loading/error/empty states, and a server-side API foundation for Gemini.

## Run locally

```bash
npm install
npm run dev
```

Optional API server:

```bash
GEMINI_API_KEY=your_key_here npm run server
```

Set `GITHUB_TOKEN` on the server only when you want higher GitHub API limits. Public issues work without authentication. The server accepts `GET /api/github-issue?url=https%3A%2F%2Fgithub.com%2Fowner%2Frepository%2Fissues%2F123`, validates the URL, rejects pull requests, and returns normalized issue metadata.

`POST /api/analyze` accepts `title`, `description`, `repository_context`, and `existing_labels`. With `GEMINI_API_KEY` configured it calls Gemini using JSON response mode and validates the result against the IssuePilot schema. Without a key, demo behavior is available only when the request explicitly includes `demo: true`; otherwise the API returns `503 GEMINI_NOT_CONFIGURED`. Gemini quota, authentication, invalid JSON, and schema failures return structured error codes.

The client is fully usable in demo mode without an API key. History is stored in browser `localStorage`. Public GitHub issue URLs can be pasted into the analysis form; the demo flow also includes a sample issue button.

## Production AI integration

Keep `GEMINI_API_KEY` only in the server environment. The `POST /api/analyze` endpoint in `server/index.js` is the integration boundary for a Gemini request and is intentionally structured to return JSON. Add the GitHub REST fetch there when authenticated/private repository access is needed.

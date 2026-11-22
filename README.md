# Document Assistant: Frontend

Angular chat interface for the Document Assistant.

**Backend repository:** https://github.com/Aish10030/doc-assistant-backend
(setup, architecture and API details are in the backend README)

## Features

- Login and registration
- Chat with streaming responses (read with `fetch` and a stream reader)
- Sidebar with conversations: create, rename (double-click), delete with confirmation
- PDF upload per conversation, with removable document chips
- Markdown rendering, sanitized with DOMPurify
- Source citations under each answer
- Dark and light theme, saved in the browser

## Run locally

Start the backend first (http://localhost:8080), then:

```bash
npm install
ng serve
```

Open http://localhost:4200.

The API address is configured in `src/environments/environment.ts`.
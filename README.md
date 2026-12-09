## Raees: full-stack engineer

I've spent eight years building web products end to end: React and Angular frontends, Node.js and Python services, SQL and MongoDB data models, background workers, and more recently AI agents and voice AI. I write mostly **TypeScript** and **Python**.

### What I build

- **Full-stack web apps** on the MERN and MEAN stacks: typed APIs in Express, React and Angular frontends, and data models in MongoDB and PostgreSQL.
- **Backends and background jobs**: REST APIs in Express and FastAPI, Celery workers with retries and idempotent tasks, and SQL schemas and migrations.
- **AI agents and RAG**: tool-using agents with human approval for risky actions, and retrieval over documents with hybrid search and cited answers.
- **Voice AI**: real-time phone agents built on streaming speech-to-text, an LLM and text-to-speech, with interruption handling.

### Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [**docs-chat**](https://github.com/rkagentic/docs-chat) | Chat with your documents: heading-aware ingestion, hybrid vector + full-text search with rank fusion, and answers streamed with citations. Includes an offline retrieval eval | MongoDB Vector Search, Express, React, Node.js, TypeScript, Claude API |
| [**phone-agent**](https://github.com/rkagentic/phone-agent) | Real-time voice agent for phone calls: Twilio media streams, streaming STT and TTS, tool calls that book appointments, barge-in, and per-turn latency tracking with a live dashboard | Node.js, Express, WebSockets, Angular, MongoDB, Deepgram, Claude API |
| [**agent-runner**](https://github.com/rkagentic/agent-runner) | Durable AI agent runs on Celery: every step persisted, resume after a worker crash without repeating tool calls, human approval for write tools, and guarded read-only SQL | Python, FastAPI, Celery, Redis, PostgreSQL, SQLAlchemy, Claude API |

### Open-source contributions

| Project | Fix | Status |
|---|---|---|
| [agenda](https://github.com/agenda/agenda/pull/1826) | A queued job whose lock expired kept counting against `lockLimit`, so that job type stopped running on the worker | Merged |
| [pipecat](https://github.com/pipecat-ai/pipecat/pull/7291) | Resemble TTS added a letter-by-letter copy of every reply to the LLM context | Open |
| [express-session](https://github.com/expressjs/session/pull/1164) | Cookie options set to `undefined` dropped the default `HttpOnly` and `Path` from new sessions | Open |
| [angular-eslint](https://github.com/angular-eslint/angular-eslint/pull/3416) | The `eqeqeq` autofix broke multi-line template bindings, and HTML entities could hang the linter | Open |
| [saq](https://github.com/tobymao/saq/pull/323) | A Redis `listen()` timeout restarted on every job update, so waits ran past their limit | Open |
| [saq](https://github.com/tobymao/saq/pull/324) | `map()` and `apply()` waited one extra poll interval after every job had finished | Open |

### Stack

| | |
|---|---|
| **Languages** | TypeScript, JavaScript, Python, SQL |
| **Frontend** | React, Angular |
| **Backend** | Node.js, Express, FastAPI, Celery |
| **Data** | MongoDB, PostgreSQL, Redis |
| **AI** | AI agents and tool calling, RAG and vector search, voice AI (STT, TTS, telephony), Claude API |
| **Delivery** | Docker, GitHub Actions |

### Contact

Open to full-stack, backend and AI engineering roles.

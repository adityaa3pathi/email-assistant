# Email Assistant

A Gmail client with AI built in. It summarises threads, finds emails by meaning, and drafts replies that sound like you. I built it alone to learn how far an AI inbox can go on real mail.

## What it does

- **Connects to Gmail directly.** Google sign-in for mail and calendar, with several accounts side by side.
- **Summarises and labels every thread**, so you can scan the inbox without opening it.
- **Searches two ways at once.** Meaning (vector search) and exact words (Postgres full-text search) are merged, then a model re-orders the best results. You can filter by sender, date, label and attachment.
- **Drafts in your tone.** It looks at what you wrote to the same person before.
- **Answers questions about your mail.** A chat panel can search emails, read a thread, check your calendar and draft a reply.
- **Works from the keyboard.** `Cmd+K` opens the command bar, and `Cmd+J` continues your sentence.
- **Plugs into other AI apps.** An MCP server offers `search_emails`, `get_calendar` and `draft_reply`.

## How it works

```mermaid
flowchart LR
  G[Gmail and Calendar] --> S[Sync jobs]
  S --> D[(Postgres + pgvector)]
  S --> A[Summaries, labels, embeddings]
  A --> D
  D --> W[Next.js app]
  W --> C[AI chat]
  D --> M[MCP server]
```

- **Sync runs in the background.** Recent mail comes first so the inbox is usable quickly, then older mail, then only changes. Each account runs one job at a time, so two syncs can't overlap.
- **AI work is separate from sync.** Summaries, labels and embeddings are their own jobs, so a slow model never blocks new mail.
- **The chat has two versions.** If the Python service (LangGraph) is running, the app uses it. If not, it uses a built-in one.

## Built with

| Part | Tools |
|---|---|
| App | Next.js, React, TypeScript, tRPC, Tailwind CSS, TipTap |
| Data | PostgreSQL, pgvector (HNSW index), Prisma |
| Background jobs | Inngest |
| AI | Gemini, Vercel AI SDK, LangGraph, FastAPI |
| Sign-in | Clerk, Google OAuth |

## Run it on your computer

You need Node 20, Docker, a Google Cloud project with the Gmail and Calendar APIs turned on, a Gemini API key and a Clerk account.

```bash
npm install
cp .env.example .env        # fill in the values
docker compose up -d db     # Postgres with pgvector
npm run db:migrate
npm run dev
```

In a second terminal, start the background jobs:

```bash
npx inngest-cli@latest dev
```

Also add these to `.env`: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY`. Then point a Clerk webhook at `/api/clerk/webhook`, because that is what creates your user.

**Optional Python chat service:**

```bash
cd backend
pip install -r requirements.txt
uvicorn src.main:app --port 8000    # then set FASTAPI_URL=http://localhost:8000
```

**MCP server:** `npm run mcp`. `mcp-config.json` has an example setup.

## What isn't finished

- **It isn't a public product.** Sign-in still runs in Clerk's development mode.
- **The fine-tuning code (`backend/src/training`, `backend/src/serving`) has never been run.** Every AI feature uses Gemini.
- **The Kubernetes files in `k8s/` have never been deployed.**
- **The MCP server has no login of its own.** Run it only on your own computer.
- **Tests are thin:** a few API tests for the Python service and one check script.

## Where to look

| Path | What is there |
|---|---|
| `src/inngest/functions.ts` | Sync and AI jobs |
| `src/lib/embeddings.ts`, `src/lib/bm25-search.ts` | Search |
| `src/app/api/ai/agent/route.ts` | Built-in chat |
| `backend/src/agent` | LangGraph chat |
| `src/mcp` | MCP server |

Built by [Aditya Tripathi](https://github.com/adityaa3pathi).

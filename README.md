# Aria: AI Voice Receptionist for Dubai Real Estate

Aria is a voice assistant that answers inbound calls for a real estate agency in Dubai. It understands what the caller needs, finds matching properties, books viewings, registers the caller, and notifies the sales team. Every call is saved to a team dashboard.

This is a working demonstration. The listings are sample data and are not real properties.

## What Aria does

When a customer calls, Aria introduces itself as an AI assistant, states that the call may be recorded, and asks what the caller is looking for. It collects the area, budget, number of bedrooms, timeline and financing status, then searches the listing database and offers up to two matching properties. It states only facts returned by its tools and never invents prices or availability.

Aria can check open viewing times in Gulf Standard Time, book a viewing after reading the details back to the caller, and register the caller by confirming their email letter by letter. For general questions about an area or transport, it uses a live web search and says so. If a caller is upset or asks for a human, Aria saves the lead with full context and flags a senior agent to call back. Aria does not give legal, visa, tax or mortgage advice.

After each call, the team dashboard shows the registered callers, scored leads, booked viewings, listings and full transcripts. A live activity feed on the call page shows each tool Aria uses while the call is in progress.

## Architecture

The voice layer runs on Cartesia Managed Agents. The backend is a FastAPI application that hosts the tools Cartesia calls during a conversation, issues browser session tokens, receives call events, and serves the dashboard API. Data is stored in SQLite. The frontend is a Next.js application with the call page and the dashboard.

```
Browser (Next.js)  <--audio WebSocket-->  Cartesia agent
       |                                       |
       | session + dashboard API               | tool calls and call events (HTTPS)
       v                                       v
                 FastAPI backend (SQLite)
```

## Project structure

```
backend/    FastAPI app (main.py), agent prompt, agent registration and URL update scripts
frontend/   Next.js app: call page (/) and team dashboard (/dashboard)
```

## Running locally

You need Python 3.12 with uv, Node.js, a Cartesia account with an agent, and a public HTTPS tunnel such as ngrok so that Cartesia can reach your backend.

Create `backend/.env` from the variables listed below, then start the backend:

```
cd backend
uv sync
uv run uvicorn main:app --reload
```

In a second terminal, start the tunnel:

```
ngrok http 8000
```

Set `PUBLIC_URL` in `backend/.env` to the HTTPS address ngrok shows, then register the tools and the agent configuration once:

```
uv run python register_agent.py
```

In a third terminal, start the frontend. Create `frontend/.env.local` containing `NEXT_PUBLIC_API_URL=http://localhost:8000`, then run:

```
cd frontend
npm install
npm run dev
```

Open http://localhost:3000 and select Talk to Aria. Headphones are recommended to avoid echo.

If your public URL changes, run `uv run python update-tools-url.py https://your-new-url` to preview the changes, and add `--apply` to update the existing tools and webhook without creating duplicates.

## Environment variables (backend)

| Variable | Purpose |
|---|---|
| CARTESIA_API_KEY | Cartesia API key |
| CARTESIA_AGENT_ID | Agent ID from the Cartesia dashboard |
| CARTESIA_WEBHOOK_SECRET | Secret used to verify call event webhooks |
| TOOL_TOKEN | Bearer token that protects the tool endpoints |
| ADMIN_TOKEN | Token required by the dashboard API |
| PUBLIC_URL | Public HTTPS address of the backend |
| FRONTEND_ORIGIN | Address of the frontend, used for CORS |
| AGENCY_NAME | Agency name spoken by Aria |
| TAVILY_API_KEY | Web search provider key |
| ORGANIZER_EMAIL | Address that receives new caller notifications |
| RESEND_API_KEY | Email delivery over HTTPS, needed on hosts that block SMTP |
| SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD, SMTP_FROM | Optional SMTP settings for local use |
| SEND_CONFIRMATION_TO_CALLER | Set to true to also email the caller |
| PUBLIC_DEMO_FEED | Set to false to disable the public activity feed |
| DB_PATH | SQLite file path, use a persistent volume when deployed |

The frontend needs one variable, `NEXT_PUBLIC_API_URL`, set to the backend address.

## Deployment

The frontend deploys to Vercel with the root directory set to `frontend`. The backend deploys to Railway with the root directory set to `backend`, a persistent volume for the database, and the environment variables above. Railway blocks outbound SMTP on its Free, Trial and Hobby plans, so use `RESEND_API_KEY` for email there. After deploying, run the URL update script so the Cartesia tools point to the new backend.

## Security notes

The session endpoint is open so that anyone with the frontend link can start a call, which consumes Cartesia credits. Share the link carefully and add an access code before public use. The public activity feed contains no caller details. Never commit `.env` files or API keys.

## Limitations

The listings are sample data. Aria does not transfer live calls and offers a callback instead. Voice usage is limited by the Cartesia plan quota.
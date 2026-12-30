# Spotter AI: Setup Guide

Spotter AI is a multi-agent coaching assistant built in [n8n](https://docs.n8n.io/). Athletes chat with it on Telegram. An orchestrator agent, **Spotter AI**, calls specialised sub-agents and keeps its memory in Supabase.

You can run it **locally** or **in the cloud**. The only difference is Step 1: a local install needs an **Ngrok tunnel**. Everything else is identical.

---

## What's in the repository

All files you need are in the `version 1.08` folder:

| Path | What it is |
|---|---|
| `Agents/Spotter AI.json` | The orchestrator |
| `Agents/Nutrition Agent.json`, `Sleep Agent.json`, `Technical Management Agent.json`, `Scheduling Agent.json`, `News Agent.json`, `Mental Health Agent.json` | Specialist sub-agents |
| `Agents/Ethical Supervisor Agent.json` | Safety review of every reply |
| `Agents/agent calls.md` | The "when to use this agent" text for each sub-agent (Step 6) |
| `SQL supabase.md` | The SQL to run in Supabase (Step 2) |
| `Workflows/Google Health sync.json` | Syncs wearable data from Google Health into Supabase |
| `Workflows/Open Food Facts - barcode lookup.json` | Barcode lookup for packaged food |

---

## Overview

| # | Step |
|---|------|
| 1 | Get n8n running (local needs Ngrok) |
| 2 | Set up Supabase and **run the SQL** |
| 3 | Import all workflows, then all agents |
| 4 | Connect your credentials |
| 5 | Connect Telegram |
| 6 | Add all agents as sub-agents of Spotter AI |
| 7 | Connect Google Health |
| 8 | Test |

---

## Prerequisites

- An n8n instance with the **Agents** feature (the agent files are n8n agent exports, not classic workflows)
- A [Supabase](https://supabase.com/) account (an EU region is recommended)
- An API key for the LLM of your choice
- A Google account (Calendar, plus a wearable synced to the Google Health app)
- A Telegram account
- A SearXNG instance

---

## Step 1: Get n8n running

### Option A: Cloud

Use [n8n Cloud](https://n8n.io/cloud/) or a self-hosted server with a public HTTPS URL. No tunnel is needed. Go to Step 2.

### Option B: Local (requires an Ngrok tunnel)

Telegram must be able to reach n8n through a public HTTPS address, so a local install has to be exposed with Ngrok.

1. Install and start n8n, e.g. with Docker (see the [n8n Docker docs](https://docs.n8n.io/hosting/installation/docker/)).
2. Create an Ngrok account and install the agent: **[Ngrok documentation](https://ngrok.com/docs/getting-started/)**.
3. Add your authtoken:
   ```bash
   ngrok config add-authtoken <YOUR_TOKEN>
   ```
4. Open the tunnel to n8n:
   ```bash
   ngrok http 5678
   ```
5. Copy the `https://….ngrok-free.app` URL and restart n8n with it as the webhook base:
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 \
     -e WEBHOOK_URL=https://<your-subdomain>.ngrok-free.app/ \
     -v n8n_data:/home/node/.n8n \
     docker.n8n.io/n8nio/n8n
   ```

> On Ngrok's free plan the URL changes every time the tunnel restarts. If it does, update `WEBHOOK_URL`, restart n8n and re-activate your Telegram connection. A reserved Ngrok domain avoids this.

---

## Step 2: Set up Supabase (memory) and run the SQL

1. Create a project in the [Supabase dashboard](https://supabase.com/dashboard).
2. Open **SQL Editor → New query**.
3. Paste the SQL from **`SQL supabase.md`** and click **Run**.

> ⚠️ **This step is mandatory.** The SQL creates the three tables the agents depend on. Without them, memory, chat history and wearable data will not work.
>
> - `athlete_memory`: durable facts about each athlete
> - `chat_history`: past conversation turns
> - `wearable_samples`: Google Health data

4. In **Table Editor**, check that all three tables exist.
5. In **Project Settings → API**, note your **Project URL** and **`service_role` key**. Keep the key secret.

---

## Step 3: Import everything into n8n

Import **every** file, workflows first. The orchestrator links to the workflows, so they must exist before you import the agents.

1. Import the two files in `Workflows/` with **Workflows → Add workflow → Import from file…**
2. Import all 8 files in `Agents/` (the 7 sub-agents and `Spotter AI.json`) using the n8n Agents import.

---

## Step 4: Connect your credentials

Each imported file contains credentials from the original author. Replace them with your own in every node or setting that shows a warning. Create each credential once and reuse it.

| Credential | Where to attach it |
|---|---|
| **Your LLM** | The model/credential setting of **all 8 agents**. The exported agents use Google Gemini models, so switch the model too if you use another provider. |
| **Supabase** (Project URL and `service_role` key) | The 5 Supabase tools of Spotter AI (`read_wearable_data`, `read_athlete_memory`, `save_athlete_fact`, `read_chat_history`, `save_chat_turn`) and the 3 Supabase nodes in `Google Health sync` |
| **Google Calendar** (OAuth2) | The 4 calendar tools of the **Scheduling Agent** (list, check availability, create, update) |
| **Google OAuth2 with Health access** | The 2 HTTP Request nodes in `Google Health sync` (see Step 7) |
| **SearXNG** | The `searxng_video_search` tool of the **Technical Management Agent** |
| **Telegram** | See Step 5 |

Notes:

- **Google Calendar and OAuth:** create OAuth client credentials in the [Google Cloud Console](https://console.cloud.google.com/) and use the redirect URL shown in n8n's credential dialog. See the [n8n Google credentials guide](https://docs.n8n.io/integrations/builtin/credentials/google/).
- **SearXNG:** see the [SearXNG docs](https://docs.searxng.org/) to run an instance. Enable JSON output in `settings.yml` (`search.formats` must include `json`). If n8n runs in Docker and SearXNG runs on the host, use `http://host.docker.internal:8080` as the base URL.
- **News Agent:** its web search is switched **off** in the exported file. Turn it on in the agent's settings, or it will have no way to fetch current news.

---

## Step 5: Connect Telegram

1. In Telegram, message [@BotFather](https://t.me/BotFather), send `/newbot` and copy the **bot token**.
2. In **Spotter AI → Integrations → Telegram**, add the token as a credential.
3. Set the access settings. The export lists a developer's username under allowed users, so **replace it with your own** (or change the access mode) or you may be locked out.

WhatsApp (beta) is covered in its own guide: `whatsapp_setup.md`.

---

## Step 6: Add all agents as sub-agents of Spotter AI

The orchestrator (**Spotter AI**) decides which specialist to call, and the export has an **empty** sub-agent list, so you must add them yourself.

1. Open **Spotter AI → Sub-agents** and add **all 7** agents:
   - Nutrition Agent
   - Sleep Agent
   - Technical Management Agent
   - Scheduling Agent
   - News Agent
   - Mental Health Agent
   - Ethical Supervisor Agent
2. For each one, n8n asks when the orchestrator should use it. **Copy that text from `Agents/agent calls.md`.** The file has one entry per agent, in the form `agent name: Use for …`; paste everything after the colon.
3. Save.

> The Ethical Supervisor must be included. Spotter AI's instructions require every draft reply to be reviewed by it, with up to 3 rejection loops, before anything is sent to the athlete.

### Re-link the workflow tools

Imported workflows get new IDs. In Spotter AI's **Tools**, re-select the workflow for each of these two tools so they point at *your* copies:

- `lookup_food_barcode` → *Open Food Facts - barcode lookup*
- `sync_wearable_data` → *Google Health sync*

---

## Step 7: Connect Google Health

The athlete syncs their wearable to the **Google Health** app on their phone. n8n then pulls the data from the Google Health API (`health.googleapis.com`) and stores it in `wearable_samples`.

1. In the Google Cloud Console, enable the **Google Health API** for your project, and add the Google Health read scopes to your OAuth consent screen. Follow Google's Health API documentation for the exact scopes.
2. In n8n, create a **Google OAuth2 API** credential with those scopes and sign in with the athlete's Google account.
3. Attach it to both HTTP Request nodes (*Fetch daily roll-ups* and *Fetch health records*) in `Google Health sync`.
4. Activate the workflow. It runs automatically **every day at 23:55**, and Spotter AI can also trigger it on demand through the `sync_wearable_data` tool.

Data collected: steps, distance, calories, active minutes and zones, heart rate, resting heart rate, HRV, weight, sleep stages and workouts.

> The sync code uses the **Europe/Rome** time zone. If your athletes are elsewhere, change it in the *Build sync window* code node. Each sync fetches at most the last 14 days.

---

## Step 8: Test

1. Make sure all workflows and agents are active/published.
2. Message your bot with `Hi`. It should introduce itself as an AI coach.
3. Try one prompt per specialist:
   - "How did I sleep this week compared to usual?" → Sleep Agent
   - "I had a big bowl of pasta with chicken" → Nutrition Agent
   - "Plan three sessions for next week" → Scheduling Agent (check Google Calendar)
   - "I feel anxious before my race" → Mental Health Agent
   - "Show me a drill video for freestyle swimming" → Technical Management Agent (SearXNG)
4. Check n8n's **Executions** to see which agents were called, and Supabase's tables to confirm new rows.

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Bot does not answer | Workflow or agent not active, or the webhook is not registered. Check `WEBHOOK_URL` and your Telegram access settings. |
| Worked yesterday, not today (local) | The Ngrok URL changed. Update `WEBHOOK_URL`, restart n8n and re-activate. |
| A sub-agent is never used | Its "when to use" box is empty. Re-copy it from `agent calls.md`. |
| "relation does not exist" | The SQL from `SQL supabase.md` was not run, or failed partway. |
| Barcode or Health sync tool fails | The tool still points at the original workflow ID. Re-select your imported workflow (Step 6). |
| No wearable data | Google OAuth or Health API access is missing, or the wearable is not syncing to the Google Health app. |
| Video search returns nothing | SearXNG JSON format not enabled, or the base URL is wrong. |
| No news results | Web search is still off on the News Agent. |
| Agent says it cannot perform an action | An API credential is invalid. This is expected: the agent reports the failure instead of inventing a result. |

---

## Security notes

- Never commit API keys or the Supabase `service_role` key.
- The provided SQL creates the tables but does **not** enable Row Level Security. Enable it in Supabase if the database holds data for several people or is exposed beyond n8n.
- Tell athletes which external AI provider processes their messages, and get consent before storing medical uploads.
- Spotter AI is a coaching tool, not a medical service.

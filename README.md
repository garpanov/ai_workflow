# 🧠 AI Office — an AI team that keeps you on track with your project

| Next.js | FastAPI | CrewAI | Supabase |
|---------|---------|--------|----------|
| ![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white) | ![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.12-009688?logo=fastapi&logoColor=white) | ![CrewAI](https://img.shields.io/badge/CrewAI-Agents-FF6F00?logo=robotframework&logoColor=white) | ![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white) |

> [!WARNING]
> 🚧 Currently **in active development**. Things will change.

# 💡 What it does

You describe your project or business in one text field. AI reads it and generates a team of agents — developer, team lead, marketer, economist, whoever fits — each with their own role and prompt.

Every agent has access to the same project database and sees your whole progress. You can go talk to any of them separately. If you don't know who to ask — there's a main agent who points you to the right one.

Basically it's like having consultants who specialize in exactly your kind of project, know your entire history, and don't let you get stuck.

# 🛠 MVP

- 📝 **Onboarding** — one text field, AI generates the agent team automatically
- 🏢 **Office screen** — cards with agent name, role, short description
- 💬 **Per-agent chat** — remembers project context, answers from its role
- 🧵 **Project memory** — rolling summary every 10 messages + shared insights between agents
- 🔐 **Auth** — Google OAuth via NextAuth
- 📊 **Limits** — Free: 3 agents, 20 requests/day

# 🚀 Tech Stack

**Frontend** — Next.js 15, TypeScript, Tailwind, NextAuth.js → Vercel
**Backend** — FastAPI, Python 3.12, SQLAlchemy (async), Alembic → Railway
**AI Core** — CrewAI, Anthropic SDK (Claude Sonnet), prompt caching from day one
**Database** — PostgreSQL via Supabase
**Storage** — Cloudflare R2

# 💳 Plans

| Plan | Agents | Requests/day | Integrations |
|------|--------|---------------|---------------|
| Free | 3 | 20 | — |
| Standard ~$19/mo | 5 | 100 | Notion, Trello, Asana |
| Pro ~$39/mo | 15 | 200 | + Slack, Google Drive, Calendar |
| Max ~$79/mo | 30 | 400 | everything + priority support |

# 🗺 Coming later

Proactive agents (deadline reminders via background jobs + push), multiple projects per user, mobile app, Stripe billing, usage analytics.

# 🚀 Quick Start

```sh
git clone https://github.com/yourname/ai-office.git
cd ai-office
cp .env.example .env
docker compose up --build
```
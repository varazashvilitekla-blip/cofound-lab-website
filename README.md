# CoFound Lab — Website

> Work together before you choose a co-founder.

**Live:** https://cofound-lab.onrender.com (free plan: first load after 15 min idle takes ~1 min)
**AI agents:** [cofound-lab-agent](https://github.com/varazashvilitekla-blip/cofound-lab-agent)

BTU · Vibe Coding & AI Agents · final project.

## What it is

Founders and team members run a **1–14 day trial project** together before committing. AI designs the project, helps during the work and summarizes anonymous reviews at the end.

**User flow:** sign up → profile from CV → search & invite → chat → AI trial project (both confirm) → board (To do / In progress / Done + AI assistant) → anonymous review → mutual "continue?" decision → profile with stats and reviews.

Georgian / English switch included.

## Stack

FastAPI (`server.py`) + plain HTML/CSS/JS (`web/`, no build step). The four agents are installed as a package from the agents repo. Data: Google Sheets. Hosting: Render (Docker).

Security: PBKDF2 password hashing, HMAC-signed tokens, only card owners move cards, projects visible to members only, AI threads private to their author.

## Run

```bash
pip install -r requirements.txt
uvicorn server:app --port 7860
```
Environment: `GROQ_API_KEY`, `SHEETS_WEBAPP_URL`, `SHEETS_SECRET`, `APP_SECRET` (never commit them). Sheets setup: see the agents repo.

## Tests

26 end-to-end scenarios (auth, permissions, invites, trial project, board, AI assistant, double-blind reviews) pass locally; core flows were also checked on the live site with real Groq and Sheets.

## Limitations

- Render free plan sleeps after 15 min; AI chat memory resets then.
- Google Sheets is slow and not a real database.
- The Sheet owner can see review authors.
- English UI uses a dictionary (`web/i18n.js`); new Georgian text must be added there.

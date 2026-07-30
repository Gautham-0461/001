# Admit Ledger — Full Stack Edition

A grad school application tracker with a real 3-tier architecture:

- **Frontend**: `public/index.html`, `public/style.css`, `public/app.js` — plain HTML/CSS/JS that calls a REST API
- **Backend**: `server.js` — Node.js + Express, exposes `/api/applications` (GET, POST, PATCH, DELETE)
- **Database**: SQLite (`ledger.db`, created automatically on first run) via `better-sqlite3`

## Run it locally

```
npm install
npm start
```

Then open http://localhost:3000 in your browser.

## Deploy it live (Render.com — free tier)

1. Push this whole folder to a GitHub repo
2. Go to render.com → sign up/log in with GitHub
3. Click **New +** → **Web Service**
4. Connect your repo
5. Settings:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
6. Click **Create Web Service**
7. Render builds and gives you a live URL like `https://admit-ledger.onrender.com`

**Note:** Render's free tier uses ephemeral storage — the SQLite file resets if the service restarts or redeploys. That's fine for a demo/interview. For a persistent production app, you'd swap in a hosted database like Render's free Postgres add-on.

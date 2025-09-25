# Deploy this Flask app in one go

This repo contains a Flask webapp (entrypoint: `RCT.py` exposing `app`). To deploy quickly, pick **one** of the paths below.

---

## Option A — Render (fastest + free instance)

1) Ensure these files exist at repo root: `requirements.txt`, `Procfile`, optionally `render.yaml` (included here).
2) Push to GitHub.
3) Go to Render → New → **Blueprint** (if using `render.yaml`) _or_ New → **Web Service**.
   - Language: **Python 3**
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn RCT:app`
   - Instance Type: **Free** (it spins down when idle)
4) Click **Deploy**. Your app will be live at an `onrender.com` URL.
   - Subsequent `git push` redeploys automatically.

## Option B — Railway (simple; generates a public URL)

1) Keep `requirements.txt` and `Procfile` at repo root. Add `nixpacks.toml` (included here).
2) Push to GitHub.
3) On Railway: New Project → **Deploy from GitHub** → select your repo.
   - Railway will detect Python and use the start command from `nixpacks.toml`.
   - After the first deploy: Settings → Networking → **Generate Domain** for a public URL.

## Option C — Heroku (paid dynos)

1) Make sure you have `requirements.txt` and `Procfile` in the repo root.
2) Install Heroku CLI, login, then:
   ```bash
   heroku create
   git push heroku main
   ```
   The `Procfile` runs Gunicorn: `web: gunicorn RCT:app`.

---

## Local development

```bash
pip install -r requirements.txt
python RCT.py     # dev server at http://127.0.0.1:5000
# Production locally:
gunicorn RCT:app  # http://127.0.0.1:8000
```

## Notes
- Do **not** remove `Procfile`. Hosting platforms use it to start the web process.
- For Render, `render.yaml` enables “infrastructure as code” one-click deploys.
- If you add env vars later (API keys, etc.), set them in the platform dashboard and redeploy.

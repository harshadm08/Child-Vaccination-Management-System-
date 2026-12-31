# AI Social Media Caption & Hashtag Generator (SocioManager 2 DYP)

A Python/Flask web application for authentication, caption/hashtag workflows, integrations, pricing, and post scheduling backed by SQLite.

## Project Structure (Observed)
- `app.py`, `.env`, `database.db` (root-level copies)
- `SocioManager 2 DYP/app.py` — Main Flask application entry point
- `SocioManager 2 DYP/requirements.txt` — Python dependencies
- `SocioManager 2 DYP/database.db` — SQLite database
- `SocioManager 2 DYP/templates/` — `login.html`, `main.html`, `scheduling.html`, `Integrations.html`, `aboutus.html`
- `SocioManager 2 DYP/static/` — `css/style.css`, `js/login.js`, `background.jpg` (plus root-level `pricing.js`, `scheduling.js`, and duplicate asset copies)
- `SocioManager 2 DYP/venv/` — Bundled virtual environment (do not commit)

## Setup & Run
1. Extract the archive and enter the project directory:
   ```bash
   cd "SocioManager 2 DYP"

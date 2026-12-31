[cite: 1]

---

### 2. Child Vaccination Management System

```markdown
# Child Vaccination Management System

A Django web application for managing child vaccination records and schedules.

## Project Structure (Observed)
- `childvaccinationmanagementsystem/` — Project root
- `childvaccinationmanagementsystem/.idea/` — JetBrains IDE configuration
- `childvaccinationmanagementsystem/.venv/` — Bundled virtual environment (Python 3.12, Django, `asgiref`; do not commit)

## Setup & Run
1. Extract the archive and enter the project folder:
   ```bash
   cd childvaccinationmanagementsystem

Recreate your virtual environment and install Django dependencies (add a requirements.txt if missing):
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv\bin/activate
pip install django

Run migrations and start the development server:
python manage.py migrate
python manage.py runserver

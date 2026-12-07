<p align="center"><img src="frontend/public/ace-procurement-logo.png" width="640" alt="ACE Procurement Intelligence"></p>

# ACE Procurement Intelligence (SE331 Capstone, Team ACE)

Procurement planning for education organizations.
Stack (as in the SRS): **Django + Django REST Framework + SQLite**, **React (Vite)**, **scikit-learn / NumPy** for the ML.

The transparent logo asset at `frontend/public/ace-procurement-logo.png` is used in the React app and can also be reused in presentations and reports.

## What the live demo covers

| Assessment item | Where it is |
|---|---|
| Authentication, profile editing, password and picture updates, organization user and role permissions, administrator-managed organization-wide fonts | `backend/accounts/`, `frontend/src/pages/AuthPage.jsx`, `frontend/src/pages/Profile.jsx` |
| **FR3** Transaction and inventory entry (record and edit purchases, consumption, stock counts) | `backend/inventory/`, `frontend/src/pages/DataEntry.jsx` |
| **FR8** Procurement dashboard: KPIs, demand chart, alerts and recent purchases | `backend/intelligence/services.py`, `frontend/src/pages/Dashboard.jsx` |
| **FR9** Demand forecasting with error range (+ **FR14** cold-start fallback) | `backend/intelligence/ml/forecast.py`, `services.py`, `views.py`, `frontend/src/pages/Forecast.jsx` |
| **FR11** Procurement planning and recommendations (quantity, timing, supplier, reasoning) | `backend/intelligence/ml/recommend.py`, `views.py`, `frontend/src/pages/Recommendations.jsx` |
| Analytics: inventory valuation, stock turnover, supplier price comparison and risk signals from recorded data | `frontend/src/pages/Analytics.jsx` |

Organization Administrators can select the bundled Inter, Manrope, or Nunito Sans font in Profile. The choice is applied throughout the workspace for every member of that organization.

Also implemented from the SRS: FR1 (organization registration), FR2 (role-based accounts for Procurement Officer, Inventory Manager, Organization Administrator, Finance Department, and Institution Management), NFR3 (each organization sees only its own data), NFR4 (organization-configurable role permissions), NFR6 (every recommendation shows its reasoning), NFR10 (fallback when history is short).

**Not implemented** : FR4 CSV import, FR12/FR13 decision recording and Organizational Memory personalization, FR15/FR16, FR17-FR19. Supplier quality and on-time delivery are not tracked, so Analytics does not present them as measured performance.

## Run it

You need Python 3.10+ and Node 18+.

```bash

cd backend
python -m venv .venv && source .venv/bin/activate      
pip install -r requirements.txt
python manage.py makemigrations accounts inventory        
python manage.py migrate
python manage.py test                                     
python manage.py seed_demo --org "DIU Campus Supershop" \
    --username demo_admin --email demo@example.com --password '<pick a strong password>' \
    --store-username demo_store --store-password '<another strong password>'
python manage.py runserver                               

cd frontend
npm install
npm run dev                                              

Vite and Django allow Cloudflare Quick Tunnel hostnames under `.trycloudflare.com`, so randomized tunnel URLs work without config edits. Run `cloudflared tunnel --url http://localhost:5173` to expose the frontend; its `/api` requests are proxied to Django on port 8000. For a named tunnel using a different custom hostname, include it in both `VITE_ALLOWED_HOSTS` and `DJANGO_ALLOWED_HOSTS` (comma-separated if multiple) and restart the dev servers. Keep this setup limited to local development; do not use Vite's `allowedHosts: true`.

No password is stored in the code. `SECRET_KEY` is read from `DJANGO_SECRET_KEY`, or generated once into `backend/.secret_key` (git-ignored). Passwords are saved as PBKDF2 hashes.

There is no default username or password. The demo seed command requires you to choose both; the seeded Inventory Manager account also requires its own password.

Newly registered organizations receive a synthetic starter catalog, supplier prices, and purchase/consumption history so dashboards, forecasts, planning, and analytics are populated immediately. Replace the sample records with real organization data before operational use.

## Demo script 

1. **Registration**: open the app, click *Register organization*, submit empty (validation messages), enter a weak password (rejected), a duplicate username (rejected), then register properly. Mention: password hashed (show `User.password` starts with `pbkdf2_` in the Django admin or shell), org + admin profile created in one transaction.
2. **Login / logout** with the demo accounts; show a wrong password gives one generic error.
3. **Roles**: log in as `demo_store` (Inventory Manager) to view and edit inventory and transactions, and access the dashboard and demand forecast. Planning and analytics are not enabled for that role by default. Log in as `demo_admin` to manage organization members and configure role permissions from Profile.
4. **FR3 Data entry**: add an item, add a supplier, record a purchase, then a consumption larger than stock (rejected: negative stock). Edit a quantity and watch current stock recompute. Show the rows in SQLite (`python manage.py shell` or a DB viewer) as proof of database interaction.
5. **FR9 Forecast**: pick *A4 Paper Ream* (12 months history: ML model chosen by backtest, error range, chart). Then *Lab Gloves* (4 months: cold-start fallback, low confidence).
6. **FR11 Recommendations**: shortage / ok / overstock rows, click a row to show reasoning (forecast, stock, cover days, cheapest supplier, price trend). Change a stock count in Data Entry, reload, and show the recommendation changes.
7. **Planning and Analytics**: filter the item plan and export its CSV. Reorder opens a prefilled transaction for review; it is recorded only after submitting. Review turnover and supplier price comparisons, noting that quality and on-time delivery are not tracked.

## Who should own what 

The SRS assigns auth/data entry to M1, ML to M2, frontend to M3. Suggested split of this code:

- **ML owner (M2):** `intelligence/` (`ml/forecast.py`, `ml/recommend.py`, `services.py`, `views.py`, `tests/`), `inventory/management/commands/seed_demo.py`
- **Backend/auth owner (M1):** `accounts/`, `inventory/` (models, serializers, views, stock.py)
- **Frontend owner (M3):** `frontend/`



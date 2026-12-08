<p align="center"><img src="frontend/public/ace-procurement-logo.png" width="520" alt="ACE Procurement Intelligence"></p>

# ACE Procurement Intelligence

**Plan. Forecast. Optimize.** A procurement planning web application for education organizations (campus shops, labs, administrative stores). It records purchases and consumption, forecasts monthly demand, and recommends what to order, when, and from which supplier, with the reasoning shown for every recommendation.

Built as the SE331 Capstone project by Team ACE.

| Layer | Technology |
|---|---|
| Backend | Python, Django 5, Django REST Framework, token authentication |
| Database | SQLite |
| Machine learning | NumPy, scikit-learn |
| Frontend | React 18, Vite 5 |

---

## Table of contents

1. [Features](#features)
2. [Roles and permissions](#roles-and-permissions)
3. [Project structure](#project-structure)
4. [Getting started](#getting-started)
5. [Daily use](#daily-use-after-the-first-setup)
6. [Demo data and demo accounts](#demo-data-and-demo-accounts)
7. [Running the tests](#running-the-tests)
8. [API overview](#api-overview)
9. [How the forecasting and recommendations work](#how-the-forecasting-and-recommendations-work)
10. [Security notes](#security-notes)
11. [Configuration](#configuration)
12. [Troubleshooting](#troubleshooting)
13. [Scope and limitations](#scope-and-limitations)
14. [Team](#team)

---

## Features

| Area | What it does | Where it is |
|---|---|---|
| **Organization registration and login** (FR1) | Register an organization with its first administrator, log in and out, edit profile, change password and picture | `backend/accounts/`, `frontend/src/pages/AuthPage.jsx`, `Profile.jsx` |
| **Role-based accounts** (FR2, NFR4) | Five stakeholder roles; administrators add teammates and choose which areas each role can use | `backend/accounts/roles.py`, `permissions.py`, `frontend/src/pages/Profile.jsx` |
| **Data isolation** (NFR3) | Every organization sees only its own items, suppliers and transactions | `backend/inventory/views.py` (`OrgScopedViewSet`) |
| **Transaction and inventory entry** (FR3) | Record and edit purchases, consumption and stock counts; invalid entries (for example consuming more than is in stock) are rejected | `backend/inventory/`, `frontend/src/pages/DataEntry.jsx` |
| **Procurement dashboard** (FR8) | KPIs, demand chart, alerts, total spend and recent purchases | `backend/intelligence/services.py`, `frontend/src/pages/Dashboard.jsx` |
| **Demand forecasting** (FR9, FR14, NFR10) | Next-month forecast with an error range; a simple fallback when history is short | `backend/intelligence/ml/forecast.py`, `frontend/src/pages/Forecast.jsx` |
| **Planning and recommendations** (FR11, NFR6) | Recommended quantity, order timing and supplier, with the reasoning behind each recommendation | `backend/intelligence/ml/recommend.py`, `frontend/src/pages/Recommendations.jsx` |
| **Analytics** | Inventory valuation, stock turnover, supplier price comparison and risk signals from recorded data | `frontend/src/pages/Analytics.jsx` |
| **Personalization** | Light, dark or system theme, English or Bangla, and an organization-wide font (Inter, Manrope or Nunito Sans) chosen by the administrator | `frontend/src/i18n.js`, `Profile.jsx` |
| **Starter data** | New organizations get a synthetic catalog, supplier prices and history so every screen is populated immediately | `backend/inventory/demo_data.py` |

---

## Roles and permissions

The five roles are **Procurement Officer**, **Inventory Manager**, **Organization Administrator**, **Finance Department** and **Institution Management**.

Each role starts with default permissions. An Organization Administrator can change them per organization from **Profile → Role permissions**. The permission keys are: dashboard, planning, demand forecast, view inventory, edit inventory, view transactions, edit transactions and analytics. Administrator access is always full.

Safeguards in user management:

- An administrator cannot change their own role (this is why their own role dropdown is locked).
- An organization always keeps at least one administrator.
- Teammate passwords must pass Django's password validators (minimum 8 characters, not too common, not all numeric, not similar to the username or email).

---

## Project structure

```
Capstone/
├── README.md
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   ├── config/                 Django settings and root URLs
│   ├── accounts/               Organizations, profiles, roles, authentication
│   │   ├── models.py           Organization, Profile, RolePermission
│   │   ├── roles.py            Permission keys and default role permissions
│   │   ├── permissions.py      DRF permission classes
│   │   ├── serializers.py      Registration, login, user and profile validation
│   │   └── views.py            Auth, users, roles and preferences endpoints
│   ├── inventory/              Items, suppliers, prices, transactions
│   │   ├── models.py           Item, Supplier, SupplierPrice, Transaction
│   │   ├── stock.py            Stock calculated by replaying transactions
│   │   ├── serializers.py      Validation (no negative stock, no future dates)
│   │   ├── views.py            Organization-scoped API viewsets
│   │   ├── demo_data.py        Synthetic starter catalog and history
│   │   └── management/commands/seed_demo.py
│   └── intelligence/           Forecasting and recommendations
│       ├── ml/forecast.py      Demand forecasting
│       ├── ml/recommend.py     Quantity, timing, supplier and reasoning
│       ├── services.py         Connects stored data to the ML code
│       ├── views.py            Dashboard, forecast and recommendation endpoints
│       └── tests/
└── frontend/
    ├── package.json
    ├── vite.config.js          Dev server and /api proxy to Django
    └── src/
        ├── api.js              API client (token, error handling)
        ├── App.jsx             Navigation and permission-based pages
        ├── i18n.js             English and Bangla text
        └── pages/              AuthPage, Dashboard, Forecast, Recommendations,
                                DataEntry, Analytics, Profile
```

---

## Getting started

### Requirements

- **Python 3.10 or newer** (check with `python --version`)
- **Node.js 18 or newer** (check with `node --version`)
- Git

### 1. Get the code

```bash
git clone <your-repository-url>
cd Capstone
```

### 2. Start the backend

Open a terminal in the `Capstone` folder.

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

- **Windows (PowerShell):** `venv\Scripts\activate`
  (if PowerShell blocks it, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` once, then retry)
- **macOS / Linux:** `source venv/bin/activate`

Then install, migrate and run:

```bash
pip install -r requirements.txt
python manage.py makemigrations accounts inventory
python manage.py migrate
python manage.py runserver
```

The API is now at `http://localhost:8000`. Leave this terminal running.

### 3. Start the frontend

Open a **second** terminal in the `Capstone` folder.

```bash
cd frontend
npm install
npm run dev
```

### 4. Open the app

Go to **http://localhost:5173** and click **Register organization**. New organizations receive sample data automatically, so the dashboard, forecast, recommendations and analytics are populated right away.

---

## Daily use (after the first setup)

You do not reinstall anything. In two terminals from the `Capstone` folder:

**Backend**

```bash
cd backend
venv\Scripts\activate          # Windows   (macOS/Linux: source venv/bin/activate)
python manage.py runserver
```

**Frontend**

```bash
cd frontend
npm run dev
```

Then open http://localhost:5173. Stop either server with `Ctrl+C`.

---

## Demo data and demo accounts

Registering a new organization already creates sample data. To create a prepared demo organization from the command line (with an administrator and an Inventory Manager account), run this from `backend/` with the virtual environment active:

```bash
python manage.py seed_demo --org "DIU Campus Supershop" \
    --username demo_admin --email demo@example.com --password "<choose a strong password>" \
    --store-username demo_store --store-password "<choose another strong password>"
```

On Windows PowerShell, put the command on one line (replace each trailing `\` and line break with a space).

The history is **simulated**. It contains 12 months of consumption for four items and only 4 months for "Lab Gloves", so you can show both the normal forecast and the cold-start fallback. There are no default usernames or passwords: you choose them when you run the command.

Suggested demonstration flow (about 8 minutes):

1. **Registration:** submit empty (validation messages), try a weak password (rejected), a duplicate username (rejected), then register properly.
2. **Login and logout:** a wrong password shows one generic error.
3. **Roles:** log in as the Inventory Manager (`demo_store`) to see restricted access, then as the administrator to manage members and role permissions in Profile.
4. **Data entry:** add an item and a supplier, record a purchase, then record a consumption larger than stock (rejected). Edit a quantity and watch current stock recompute.
5. **Forecast:** open *A4 Paper Ream* (full history, model chosen by backtest, error range), then *Lab Gloves* (short history, low-confidence fallback).
6. **Recommendations:** open a shortage, ok and overstock row and read the reasoning. Change a stock count in Data Entry and see the recommendation change.
7. **Planning and Analytics:** filter the plan and export it as CSV, use Reorder to open a prefilled transaction (it is recorded only after you submit it), and review turnover and supplier price comparisons.

---

## Running the tests

From `backend/` with the virtual environment active:

```bash
python manage.py test
```

The tests cover registration and password hashing, weak and duplicate input, login and token requirements, role enforcement, administrator protections, organization isolation, stock calculation and validation, and the forecasting and recommendation logic.

---

## API overview

All endpoints are under `/api/` and need a token (`Authorization: Token <token>`) except registration and login.

| Endpoint | Methods | Purpose |
|---|---|---|
| `/api/auth/register/` | POST | Register an organization and its administrator |
| `/api/auth/login/` | POST | Log in and receive a token |
| `/api/auth/logout/` | POST | Log out (deletes the token) |
| `/api/auth/me/` | GET, PATCH | Current user, permissions and profile update |
| `/api/auth/users/` | GET, POST | List or add organization members |
| `/api/auth/users/<id>/` | PATCH | Change a member's role |
| `/api/auth/roles/permissions/` | GET, PATCH | Read or edit the role permission matrix |
| `/api/auth/organization/preferences/` | PATCH | Organization-wide font |
| `/api/items/` | GET, POST | Inventory items |
| `/api/suppliers/` | GET, POST | Suppliers |
| `/api/prices/` | GET, POST | Supplier price history |
| `/api/transactions/` | GET, POST, PUT, PATCH, DELETE | Purchases, consumption and stock counts |
| `/api/dashboard/` | GET | Dashboard KPIs, demand chart, alerts, recent purchases |
| `/api/forecast/?item=<id>` | GET | Demand forecast for one item |
| `/api/recommendations/` | GET | Quantity, timing, supplier and reasoning per item |

Login and registration are rate limited (20 and 10 requests per minute) to slow brute-force attempts.

---

## How the forecasting and recommendations work

### Demand forecast (`backend/intelligence/ml/forecast.py`)

- Input: monthly consumption totals, oldest to newest. The current, incomplete month is excluded.
- **Fewer than 6 months of history (cold start):** a simple average of recent months, labelled *low confidence*.
- **Otherwise** two simple, explainable models are compared with a **rolling-origin backtest** (each month is predicted using only earlier months). The model with the lower mean absolute error predicts next month:
  - *moving average* of the last 3 months
  - *linear trend* (scikit-learn `LinearRegression`)
- **Error range:** the backtest RMSE of the chosen model multiplied by 1.28, an approximate 80% interval.

### Recommendations (`backend/intelligence/ml/recommend.py`)

| Output | Rule |
|---|---|
| Quantity | `max(0, ceil(forecast − current stock))` |
| Stock cover | `current stock ÷ (forecast ÷ 30)` days |
| Order by | today + (cover days − supplier delivery days), never earlier than today |
| Supplier | lowest current unit price; ties go to the shorter delivery time |
| Risk | **shortage** if cover is under 15 days; **overstock** if stock exceeds 1.5× the monthly forecast; otherwise **ok** |
| Price trend | change over the supplier's price history, shown as rising, falling or stable (under 2% change) |

Every recommendation shows its forecast, stock, cover days, cheapest supplier and price trend so users can accept or override it.

---

## Security notes

- Passwords are stored as **PBKDF2 hashes**; no password is stored in the code.
- `SECRET_KEY` is read from the `DJANGO_SECRET_KEY` environment variable, or generated once into `backend/.secret_key` (git-ignored).
- The SQLite database (`backend/db.sqlite3`) is git-ignored.
- Tokens are deleted on logout and rotated after a password change.
- Login returns one generic error so usernames cannot be guessed.
- Each organization's data is filtered on the server by the caller's organization.

This project is configured for local development. Before any real deployment: turn debug mode off, use a production database, serve over HTTPS and set a real `DJANGO_SECRET_KEY`.

---

## Configuration

| Variable | Used by | Purpose |
|---|---|---|
| `DJANGO_SECRET_KEY` | Backend | Django secret key (otherwise generated into `backend/.secret_key`) |
| `DJANGO_ALLOWED_HOSTS` | Backend | Extra allowed hostnames, comma-separated |
| `VITE_ALLOWED_HOSTS` | Frontend | Extra hostnames the Vite dev server accepts, comma-separated |

**Sharing the app over a temporary public link (optional):** Vite and Django already accept Cloudflare Quick Tunnel hostnames under `.trycloudflare.com`. Run `cloudflared tunnel --url http://localhost:5173` to expose the frontend. Its `/api` requests are proxied to Django on port 8000. For a named tunnel with a custom hostname, add it to both `VITE_ALLOWED_HOSTS` and `DJANGO_ALLOWED_HOSTS` and restart both servers. Keep this for local development only.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Blank page or "backend is not running" errors | Make sure `python manage.py runserver` is still running in its terminal |
| `python` or `node` not found | Install Python 3.10+ or Node 18+ and reopen the terminal |
| PowerShell blocks `venv\Scripts\activate` | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again |
| Port 8000 already in use | Run `python manage.py runserver 8001` and change the proxy port in `frontend/vite.config.js` to match |
| Adding a teammate seems to do nothing | The error message appears at the bottom of the Profile page; the temporary password must pass the password rules |
| A member's role dropdown is locked | You cannot change your own role; add another member and change theirs |
| Existing virtual environment from another computer does not work | Create a new one with `python -m venv venv` (environments are not portable between Mac and Windows) |

---

## Scope and limitations

**Implemented:** FR1, FR2, FR3, FR8, FR9, FR11, FR14, NFR3, NFR4, NFR6 and NFR10, plus analytics, theming, Bangla language support and organization-wide fonts.

**Not implemented:**

- FR4 CSV import of records
- FR12 and FR13 decision recording and organizational-memory personalization
- FR15, FR16 and FR17 to FR19
- Supplier quality and on-time delivery are not tracked, so the analytics do not present them as measured performance
- No planned budget per department; spend is measured from recorded purchases only

**Model limits:** no seasonality model, only about 12 monthly points per item, no safety stock, and the demo history is simulated.

---

## Team

| Name | Responsibility |
|---|---|
| _ Md Asif Raihan_ | Backend API, database schema, authentication, spend tracking, system integration |
| _Md Abu Musha Rony_ | Machine learning: forecasting, recommendations, analytics services |
| _Md Mostahid Islam Riad_ | Frontend: React interface |

Course: SE331 Capstone, Team ACE.

# Daily Expense Tracker

Two separate apps that talk over HTTP:

```
expense-tracker/
  backend/    Node.js + Express + MongoDB REST API (port 3000)
  frontend/   HTML + CSS + JS (ES modules), served on port 5173
```

## Features
- Accounts with email login and a profile (currency, monthly budget)
- Income, expenses (18 icon categories) and savings, with balance = income - expenses - savings
- Donut chart by category, daily spending bars, month navigation, search
- Bike service log with next-due reminders (date and km) per bike
- Loans with EMI auto-calculation, payment history, remaining balance and next EMI date
- Bike services and EMI payments can also be added to expenses (kept in sync on edit or delete)
- Friends ledger: money you gave or took, repayments that reduce the amount, balance per friend, settle up in one click, optional link to your own balance
- Reminders: dashboard card and tab badges for money to collect from friends, money to pay back, and loan EMIs (overdue, due today, due soon); one-tap WhatsApp message to a friend
- Phone layout: bottom tab bar, summary first, and a + button that jumps to the form
- Expenses grouped by day with daily totals; compact category picker; short chart legend
- Download as PDF, Excel, CSV or JSON
- Seven colour palettes (Sunset, Indigo, Ocean, Forest, Berry, Teal, Graphite), each with light and dark mode; PDF and Excel downloads use the chosen colour

## Run

Terminal 1, API:
```
cd backend
npm install
npm start
```
Settings are in `backend/.env` (see `.env.example`): `MONGODB_URI`, `JWT_SECRET`, `CLIENT_ORIGIN`.

Terminal 2, website:
```
cd frontend
npm start
```
Open http://localhost:5173

## How they connect
- `frontend/config.js` holds `API_URL` (default `http://localhost:3000/api`).
- `frontend/js/api.js` is the only file that calls the backend and attaches the login token.
- `backend/server.js` allows the frontend's origin through CORS. Set `CLIENT_ORIGIN` in `backend/.env` to your frontend address (comma-separated for several).

To deploy, host `frontend/` on any static host, change `API_URL` in `config.js` to the deployed API, and add the frontend address to `CLIENT_ORIGIN`.

## Frontend layout
```
frontend/
  index.html, config.js, server.js (static dev server)
  css/  base (default palette), palettes (other palettes + picker), auth, layout, dashboard, profile
  js/   main, api, state, utils, events, theme, palette, auth, profile, panel,
        dashboard, charts (donut + daily bars), expenses, income, saving, bike, loans, friends, reminders, nav, icons, export, toolbar
```

## Backend layout
```
backend/
  server.js
  routes/      auth, expenses, income, savings, bike, loans, friends, reminders, export
  models/      User, Expense, Income, Saving, BikeService, Loan, LoanPayment, Friend, FriendEntry
  middleware/  auth (JWT check)
  utils/       wrap, dates, loanMath (EMI), linkedExpense, friendMath, friendLink, report (PDF/Excel/CSV/JSON)
```

## API
Auth: `POST /api/auth/register`, `POST /api/auth/login`, `GET|PUT /api/auth/me`, `PUT /api/auth/password`
Income (token required): `GET /api/income?month=YYYY-MM`, `POST`, `POST /copy-salary`, `PUT /:id`, `DELETE /:id`
Expenses (token required): `GET /api/expenses?month=YYYY-MM&category=`, `GET /summary`, `POST`, `PUT /:id`, `DELETE /:id`
Export (token required): `GET /api/export?format=pdf|xlsx|csv|json&scope=month|year|all&month=YYYY-MM`
Bike service (token required): `GET /api/bike-services`, `POST`, `PUT /:id`, `DELETE /:id`
Loans (token required): `GET /api/loans`, `POST`, `PUT /:id`, `DELETE /:id`, `POST /:id/payments`, `DELETE /:id/payments/:pid`
Friends (token required): `GET /api/friends`, `POST /entries`, `PUT /entries/:id`, `DELETE /entries/:id`, `PUT /:id` (rename), `DELETE /:id`
Reminders (token required): `GET /api/reminders`
Health: `GET /api/health`

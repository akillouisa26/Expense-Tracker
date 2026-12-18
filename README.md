# Akil's Expense Tracker

A personal expense tracker with category-based fund segregations, monthly analytics, a passbook-style transaction history, long-form notes & reminders, an app lock screen, offline-first persistence, and MongoDB Atlas synchronization.

**Live App:** https://al-expense-tracker.vercel.app/

---

## Features

- **Dashboard & My Segregations**
  - Create and manage custom categories (e.g., *Amma*, *Makeup*, etc.) with allocated funds.
  - View each category's total amount, debit, credit, remaining balance, and per-category transaction history.
  - Chronological balance validation prevents expenses from exceeding available category funds.
- **Monthly Expenses Overview & Interactive Chart**
  - Month-by-month navigation with a 4-card summary (**Total**, **Debit**, **Credit**, **Remaining Amount**).
  - Click any summary card to switch the **Chart.js** category bar graph view.
- **Transaction History (Passbook Ledger)**
  - Filter transactions by **Month**, **Category**, and **Type** (`Credit (Expenses)` / `Debit (Add Money)`).
  - Displays running balance and supports **Download PDF Report**.
- **My Notes & Reminders**
  - Unlimited multi-line notes with target/reminder dates and an **Alert Notification** toggle.
  - Upcoming/due reminders appear on the Dashboard banner and via browser notifications.
- **Security & Data Backup**
  - Password-protected **Lock Screen** with customizable User ID and password management in **Settings**.
  - Full **JSON Backup & Restore** directly from the Settings tab.
- **MongoDB Atlas Sync (Offline-First)**
  - Persists locally in the browser and synchronizes with MongoDB Atlas via the Express backend.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript, [Chart.js](https://www.chartjs.org/), Font Awesome
- **Backend:** Node.js, Express, MongoDB Node.js Driver, `dotenv`, `cors`
- **Hosting:** Vercel (`vercel.json` + serverless `api/index.js`)

---

## Project Structure

```text
Expense-Tracker/
├── api/
│   └── index.js        # Vercel serverless entrypoint
├── public/             # Static frontend assets served in production
│   ├── index.html
│   ├── app.js
│   └── styles.css
├── index.html          # Main HTML entry
├── app.js              # Frontend state, UI, charts, sync & PDF print logic
├── styles.css          # Application styling
├── server.js           # Express server & MongoDB Atlas API routes
├── vercel.json         # Vercel routing configuration
├── .env.example        # Environment variables template
└── package.json
```

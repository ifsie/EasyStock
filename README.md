<p align="center">
</p>

<h1 align="center">EasyStock</h1>

<p align="center">
  <strong>Inventory management & production tracking for PC builders</strong><br>
  <sub>Track parts. Manage builds. Sync orders. Ship PCs.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/frontend-React_19-61DAFB?style=flat-square&logo=react" />
  <img src="https://img.shields.io/badge/backend-FastAPI-009688?style=flat-square&logo=fastapi" />
  <img src="https://img.shields.io/badge/database-SQLite-003B57?style=flat-square&logo=sqlite" />
  <img src="https://img.shields.io/badge/style-Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss" />
  <img src="https://img.shields.io/badge/platform-any-E95420?style=flat-square&logo=ubuntu" />
</p>

---

## What is EasyStock?

A full-stack inventory management and production tracking system built for PC builders and small hardware manufacturers. Track parts, manage builds, sync orders, generate QC documents, and monitor business performance. And it's from one dashboard.

---

## Features

<table>
<tr>
<td width="50%" valign="top">

### Inventory & Parts
- Real-time stock levels, costs, and reorder thresholds
- Warehouse and location tracking
- Low stock alerts with auto-calculated minimums
- CSV import/export for bulk operations
- Category management

### PC Build Management
- Stage-based workflow (Mobo Prep → QC → Testing → Shipping → Shipped)
- Model catalog with build templates
- Auto-calculated build cost from components
- Sell price, profit, and margin tracking
- PC family grouping with revision tracking
- Barcode scanning for stage advancement

### Printable Documents
- **Spec labels** — auto-generated with barcode & specs
- **SKU barcode labels** — individual PC tracking
- **QC inspection sheets** — full-page checklists with sign-off

</td>
<td width="50%" valign="top">

### Order Sync
- ShipStation integration (auto-polls every 5 min)
- Order matching against PC catalog
- Multi-platform detection (Amazon, Walmart, Best Buy, Newegg, eBay, etc.)
- Customer tracking with full order history
- New SKU discovery from unmatched orders

### Returns & RMA
- Return tracking with check-in notes & defective status
- Google Sheets integration for bulk import
- Part RMA and outgoing RMA tabs
- Freshdesk ticket integration (read-only)

### Reports & Analytics
- **Sales** — by platform, by model, period comparisons with 2W/4W deltas
- **Production** — builder performance, cycle time trends
- **Inventory** — parts usage, inventory valuation
- **Returns** — monthly trends, defective rates, top returned models
- **Issues** — RMA rates, order exceptions

</td>
</tr>
</table>

### Also includes
- Multi-user auth with role-based access (admin, builder)
- Dark mode
- Responsive design
- Audit log for all inventory movements

---

## Tech Stack

```
┌─────────────┬──────────────────────────────────────────────────┐
│ Frontend    │ React 19 · Vite · Tailwind CSS v4 · Recharts     │
├─────────────┼──────────────────────────────────────────────────┤
│ Backend     │ Python · FastAPI · SQLAlchemy (async) · SQLite   │
├─────────────┼──────────────────────────────────────────────────┤
│ Integrations│ ShipStation · Freshdesk · Google Sheets          │
└─────────────┴──────────────────────────────────────────────────┘
```

---

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Linux / Mac
# .venv\Scripts\activate       # Windows
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8080
```

### Frontend

```bash
cd viprstock
npm install
npm run dev
```

> App runs at `http://localhost:5173` — API on port `8080`

### Environment Variables

Create `backend/.env`:

```env
# ShipStation (optional — configurable in Settings)
SHIPSTATION_API_KEY=
SHIPSTATION_API_SECRET=

# Freshdesk (optional — configurable in Settings)
FRESHDESK_DOMAIN=
FRESHDESK_API_KEY=

# Auth
SECRET_KEY=your-secret-key
```

---

## Project Structure

```
.
├── backend/
│   ├── app/
│   │   ├── main.py              # App entry, migrations, scheduled jobs
│   │   ├── config.py            # Settings & env vars
│   │   ├── db.py                # SQLite async engine
│   │   ├── models/              # SQLAlchemy models
│   │   ├── schemas/             # Pydantic schemas
│   │   ├── routers/
│   │   │   ├── auth.py          # Login & users
│   │   │   ├── entities.py      # CRUD, PCs, parts, models, orders, returns
│   │   │   ├── reports.py       # Analytics & report data
│   │   │   ├── integrations.py  # ShipStation, Freshdesk, Google Sheets
│   │   │   └── imports.py       # CSV import
│   │   └── services/
│   │       ├── shipstation.py
│   │       └── freshdesk.py
│   └── requirements.txt
├── viprstock/
│   ├── index.jsx                # Main React app
│   ├── src/
│   │   ├── api.js               # API client
│   │   ├── DataContext.jsx      # Auth & data provider
│   │   └── index.css            # Tailwind + animations
│   └── package.json
└── README.md
```

---

## Screenshots

*Coming soon*

---

<p align="center">
  <sub>Built with coffee and terminal windows.</sub><br>
  <img src="https://img.shields.io/badge/license-MIT-E95420?style=flat-square" />
</p>

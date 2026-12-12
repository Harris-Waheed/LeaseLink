<div align="center">

# LeaseLink

**A full-stack property and lease management platform for administrators and tenants.**

LeaseLink brings properties, tenants, leases, payments, and maintenance into a single, secure workspace.

[![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.141-005571?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![GitHub stars](https://img.shields.io/github/stars/Harris-Waheed/LeaseLink?style=flat-square&logo=github&label=Stars)](https://github.com/Harris-Waheed/LeaseLink/stargazers)

[Overview](#overview) · [Features](#features) · [Screenshots](#screenshots) · [Architecture](#architecture) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started) · [API](#api-documentation) · [Project Structure](#project-structure)

</div>

---

## Overview

LeaseLink is a full-stack property and lease management platform built around two role-specific portals:

- **Administrators** manage the property portfolio, onboard tenants, create lease agreements, record rent payments, and resolve maintenance tickets.
- **Tenants** use a dedicated portal to review their lease, check balances and payment history, submit maintenance requests, and update account credentials.

The frontend is a React single-page application styled with Tailwind CSS. The backend is a FastAPI REST API that uses JWT authentication, asynchronous PostgreSQL access through `asyncpg`, stored procedures for core operations, Cloudinary for image and PDF storage, and SMTP for one-time verification codes.

---

## Features

### Administrator portal

- **Operational dashboard** — property count, active leases, pending rent, open tickets, monthly revenue, and recent activity.
- **Property management** — create and edit properties, track occupancy and monthly revenue, and activate or deactivate listings.
- **Tenant management** — onboard tenants with contact details and photos, assign units, update status, and remove records.
- **Lease management** — create and edit leases, attach PDF agreements, set rent and dates, and track active, expired, or terminated status.
- **Payment ledger** — record rent payments with proof-of-payment images, review payment history, and update payment status.
- **Maintenance queue** — create tickets, set priority, update status, and delete requests.
- **Account security** — email OTP verification, JWT login, and password recovery.

### Tenant portal

- **Lease overview** — property, unit, lease dates, rent amount, tenant status, and a link to the lease agreement.
- **Rent payments** — current balance, payment history, and a payment flow with proof-of-payment upload.
- **Maintenance requests** — submit issues with priority and description, monitor progress, and remove pending requests.
- **Account security** — OTP-based password recovery.

Only email addresses registered by an administrator can create a tenant account.

---

## Screenshots

<p align="center">
  <img src="docs/assets/Screenshot%20(1771).png" alt="LeaseLink administrator dashboard" width="100%" />
  <br />
  <sub>Administrator dashboard</sub>
</p>

### Administrator portal

<p align="center">
  <img src="docs/assets/Screenshot%20(1770).png" alt="Administrator sign in" width="49%" />
  <img src="docs/assets/Screenshot%20(1772).png" alt="Property management" width="49%" />
  <br />
  <sub>Sign in and property management</sub>
</p>

<p align="center">
  <img src="docs/assets/Screenshot%20(1773).png" alt="Tenant management" width="49%" />
  <img src="docs/assets/Screenshot%20(1774).png" alt="Lease management" width="49%" />
  <br />
  <sub>Tenant and lease management</sub>
</p>

<p align="center">
  <img src="docs/assets/Screenshot%20(1775).png" alt="Payment ledger" width="49%" />
  <img src="docs/assets/Screenshot%20(1776).png" alt="Maintenance queue" width="49%" />
  <br />
  <sub>Payments and maintenance</sub>
</p>

<p align="center">
  <img src="docs/assets/Screenshot%20(1777).png" alt="Administrator account settings" width="49%" />
  <br />
  <sub>Account settings</sub>
</p>

### Tenant portal

<p align="center">
  <img src="docs/assets/Screenshot%20(1778).png" alt="Tenant sign in" width="49%" />
  <img src="docs/assets/Screenshot%20(1779).png" alt="Tenant dashboard" width="49%" />
  <br />
  <sub>Sign in and tenant dashboard</sub>
</p>

<p align="center">
  <img src="docs/assets/Screenshot%20(1780).png" alt="Tenant payments" width="49%" />
  <img src="docs/assets/Screenshot%20(1781).png" alt="Tenant maintenance" width="49%" />
  <br />
  <sub>Payments and maintenance</sub>
</p>

<p align="center">
  <img src="docs/assets/Screenshot%20(1782).png" alt="Tenant account settings" width="49%" />
  <br />
  <sub>Account settings</sub>
</p>

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["React SPA"]
        UI["Vite + React 19<br/>Tailwind CSS"]
    end

    subgraph Server["FastAPI"]
        API["REST API<br/>JWT authentication"]
        Mail["Mail service<br/>OTP delivery"]
    end

    DB[("PostgreSQL<br/>Neon")]
    Storage[("Cloudinary<br/>images and PDFs")]

    UI -->|"HTTPS / JSON"| API
    API -->|"asyncpg"| DB
    API -->|"upload / delete"| Storage
    API --> Mail
```

The backend exposes role-scoped routers under `/admin`, `/prop`, `/tenant`, `/lease`, `/pay`, `/maintain`, `/dashboard`, and `/tenants`. Core operations are implemented as PostgreSQL stored procedures, while Cloudinary handles property images, tenant photos, payment references, and lease PDFs.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, Tailwind CSS 4, React Router 7, TanStack Query 5, Axios, React Hook Form, Zod, Recharts, Framer Motion, Lucide React, React Hot Toast |
| Backend | FastAPI, Uvicorn, Pydantic 2, asyncpg, python-jose, Passlib (bcrypt), FastAPI-Mail |
| Database | PostgreSQL (Neon), stored procedures, refcursor-based queries |
| Storage | Cloudinary |
| Authentication | JWT bearer tokens, bcrypt password hashing, OTP email verification, role-scoped endpoints |

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- PostgreSQL 14 or newer, or a Neon account
- Cloudinary account
- SMTP credentials for OTP email delivery

### 1. Clone the repository

```bash
git clone https://github.com/Harris-Waheed/LeaseLink.git
cd LeaseLink
```

### 2. Backend setup

<details>
<summary>Show backend setup</summary>
<br />

```bash
cd Backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r ../requirements.txt
```

Create `Backend/.env` from `Backend/.env.example` and fill in the values:

```env
DB_USER=your_database_user
DB_PASS=your_database_password

MY_SECRET_KEY=your_jwt_secret
ALGORITHM=HS256

MAIL_USERNAME=your_smtp_username
MAIL_PASSWORD=your_smtp_password
MAIL_FROM=your_sender_address
MAIL_PORT=465
MAIL_SERVER=smtp.example.com

CLOUDINARY_URL=cloudinary://<api_key>:<api_secret>@<cloud_name>
```

> `database.py` currently points to a Neon PostgreSQL instance. If you deploy against a different database, update the connection string there before starting the server.

Start the API:

```bash
uvicorn main:app --host localhost --port 8000 --reload
```

</details>

### 3. Frontend setup

<details>
<summary>Show frontend setup</summary>
<br />

```bash
cd Frontend
npm install
```

Create `Frontend/.env`:

```env
VITE_API_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

</details>

### 4. Open the application

- Administrator portal: `http://localhost:5173/landlord`
- Tenant portal: `http://localhost:5173/tenant`
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Database

Table definitions and stored procedures are located in `Backend/DataBase/`. A full database backup is included at the repository root as `LeaseLink_Backup.sql`:

```bash
psql -U your_database_user -d your_database -f LeaseLink_Backup.sql
```

---

## API Documentation

FastAPI generates interactive documentation automatically:

- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`
- **OpenAPI schema:** `http://localhost:8000/openapi.json`

An exported OpenAPI document is also available at [`docs/assets/api_documentation.json`](docs/assets/api_documentation.json).

### API modules

| Prefix | Purpose |
| --- | --- |
| `/admin` | Administrator authentication, OTP verification, and password recovery |
| `/prop` | Property records, occupancy statistics, and status updates |
| `/tenant` | Tenant records for administrators and tenant authentication for the portal |
| `/lease` | Lease agreements and status updates |
| `/pay` | Payment logging, history, status, and balances |
| `/maintain` | Maintenance requests and status updates |
| `/dashboard` | KPIs, revenue trends, and recent activity |
| `/tenants` | Tenant portal data |

---

## Project Structure

```text
LeaseLink/
├── Backend/
│   ├── Admin_Routers/       # Administrator API routes
│   ├── Tenant_Routers/      # Tenant portal API routes
│   ├── DataBase/            # Table definitions and stored procedures
│   ├── models/              # Pydantic request models
│   ├── cloudinary_id.py     # Cloudinary public-ID helper
│   ├── database.py          # asyncpg connection pool
│   ├── mail.py              # OTP email delivery
│   ├── main.py              # FastAPI entry point and router registration
│   └── security.py          # Password hashing and JWT creation
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/      # Shared UI components
│   │   ├── context/         # Authentication context
│   │   ├── hooks/           # TanStack Query hooks
│   │   ├── layouts/         # Admin and tenant layouts
│   │   ├── pages/           # Route components
│   │   │   └── tenant/      # Tenant portal pages
│   │   ├── services/        # Axios service modules
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── docs/
│   └── assets/              # Screenshots, ER diagram, OpenAPI export
├── LeaseLink_Backup.sql     # Full database backup
├── requirements.txt         # Backend Python dependencies
└── README.md
```

---

## Data Model

Core entities include properties, tenants, leases, payments, maintenance requests, administrator accounts, tenant accounts, and OTP verification records.

<details>
<summary>Entity-relationship diagram</summary>
<br />
<p align="center">
  <img src="docs/assets/ERM%20Diagram.png" alt="LeaseLink entity-relationship diagram" width="620" />
</p>
</details>

---

## Implementation Notes

- The API is stateless and uses JWT bearer tokens. Administrator and tenant sessions are stored separately in the browser.
- Core operations are encapsulated in PostgreSQL stored procedures and exposed through thin FastAPI route handlers.
- Cloudinary stores property images, tenant photos, payment references, and lease PDFs; only secure URLs are persisted in PostgreSQL.
- The frontend uses TanStack Query for server state, React Hook Form and Zod for form validation, and Recharts for dashboard analytics.

---

## Security Notes

- Passwords are hashed with bcrypt before storage.
- Signup and password recovery use six-digit OTP codes with a ten-minute expiry.
- JWTs are signed with `MY_SECRET_KEY` and expire after thirty minutes.
- For production deployments, restrict CORS origins, serve the API over HTTPS, store secrets in a managed secret store, and use dedicated Cloudinary and SMTP accounts.

---

## Contributing

Contributions are welcome. Please open an issue to discuss significant changes, then submit a focused pull request.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request.

---

## License

No open-source license has been added to this repository. All rights are reserved by the author. Contact the maintainer before redistributing or reusing the code.

---

<div align="center">
  <sub>Built and maintained by <a href="https://github.com/Harris-Waheed">Haris Waheed</a>.</sub>
</div>

<div align="center">

# 🏫 SMISSI — School Management Information System

**A full-stack, multi-school platform that digitises every department of a secondary school — from enrolment and academics to finance, payroll, boarding, health, security and beyond.**

![NestJS](https://img.shields.io/badge/NestJS-API-E0234E?logo=nestjs&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Full%20Stack-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache%20%26%20Queues-DC382D?logo=redis&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-Realtime-010101?logo=socketdotio&logoColor=white)

*Built for Ugandan secondary schools operating at scale — 500 to 5,000 students per school, multi-school capable.*

</div>

---

## 📖 Overview

**SMISSI** unifies an entire school onto one platform. Instead of juggling spreadsheets, paper ledgers and disconnected apps, every role — from the Head Teacher to the gate guard — gets a dedicated, permission-scoped web portal backed by a single source of truth.

The system is built for the realities of Ugandan secondary schools: **UGX** currency, **PAYE/NSSF** payroll compliance, **MTN & Airtel Mobile Money** payments (via Pesapal), and **Africa's Talking** SMS. It is **multi-tenant** from the ground up — each school is an isolated tenant whose data is never shared with another.

Delivered in two phases:

- **Phase 1 — Core Platform:** the revenue-critical backbone the school runs on every day (auth, students, academics, fees, payroll, communications, leadership dashboards).
- **Phase 2 — Extended Operations:** the wider ecosystem (boarding, sick bay, security gate, facilities, ECA, uniforms, HR, SEN & counselling, HOD).

> **Scope:** 16 functional modules · 35 role-based portals designed · 17 portals implemented · multi-school tenancy.

---

## 📑 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Modules](#-modules)
- [Role-Based Portals](#-role-based-portals)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Deployment](#-deployment)
- [Security](#-security)
- [Delivery Roadmap](#-delivery-roadmap)
- [License](#-license)

---

## ✨ Features

- 🔐 **Role-based access control** — 20+ roles, multi-school isolation, JWT auth with refresh-token rotation, full login audit trail.
- 🎓 **Academic management** — timetables, attendance with automated parent alerts, weighted gradebook, report cards with review/approval workflow, and full examinations management.
- 💰 **Finance & fees** — fee structures by class/term/student-type, payment capture (cash, bank, MTN, Airtel), instant receipts, bulk invoicing, defaulter tracking, and an **immutable** financial audit trail.
- 🧾 **Payroll** — monthly runs with automatic **PAYE** and **NSSF** deductions, payslip generation, approval & disbursement workflow, and URA/NSSF compliance reports.
- 📣 **Communications** — notices, bulk SMS/email broadcasts to targeted groups, in-app notifications, and delivery tracking.
- 🏠 **Boarding** — room allocation, roll call, exeat/leave approvals, overdue-return alerts, and a parent welfare portal.
- 🩺 **Health & medical** — sick bay visits, vitals, diagnosis, medication logs, referrals, with restricted record access.
- 🛡️ **Security & gate** — student exit/return passes, visitor & vehicle logs, incident tracking, and a security dashboard.
- 📦 **Facilities, store & uniforms** — asset register, lab bookings, requisition workflows, stock control and uniform issuance.
- 🎭 **ECA, SEN & counselling** — clubs and competitions, accommodation plans, observations, and confidential welfare records.
- ⚡ **Real-time & async** — Socket.io live notifications, Redis caching, and BullMQ background queues for payroll, PDF, SMS, email and archival jobs.
- 🧪 **Tested** — integration test suites across auth, payroll, gate, finance, ECA, parents, store and uniform.
- 🌐 **Offline-friendly UI** — every portal page tries the live API first and gracefully falls back to seed data with an offline banner, so the frontend stays fully functional during development.

---

## 🏗 Architecture

```
┌──────────────────────────┐         ┌──────────────────────────────┐
│   React + Vite Frontend  │  HTTPS  │      NestJS REST API         │
│  17 role-based portals   │ ◄─────► │  35+ modules · JWT · RBAC    │
│  Tailwind · TypeScript   │   WS    │  Socket.io real-time gateway │
└──────────────────────────┘         └───────────────┬──────────────┘
                                                      │
            ┌───────────────────┬─────────────────────┼─────────────────────┐
            │                   │                     │                     │
      ┌─────▼─────┐      ┌──────▼─────┐        ┌───────▼──────┐      ┌───────▼────────┐
      │PostgreSQL │      │   Redis    │        │   BullMQ     │      │   External     │
      │  TypeORM  │      │  caching   │        │  job queues  │      │  integrations  │
      │ migrations│      │            │        │ payroll·PDF· │      │ R2·SMS·email·  │
      │ + indexes │      │            │        │ SMS·email·   │      │ Pesapal·PDF    │
      └───────────┘      └────────────┘        │ archival     │      └────────────────┘
                                               └──────────────┘
```

**Multi-school tenancy:** every entity is scoped to a school. Staff at School A can never read or write School B's data; a super-admin layer manages all schools centrally.

---

## 🧩 Modules

The backend is organised into focused NestJS modules under `backend/src/`:

| Domain | Modules |
|--------|---------|
| **Access & Core** | `auth`, `users`, `schools`, `admin`, `common` |
| **Students & Academics** | `students`, `academic`, `exam`, `hod`, `reports` |
| **Finance** | `finance`, `payroll`, `approvals` |
| **Communication** | `announcements`, `messaging`, `notifications`, `calendar` |
| **Operations** | `boarding`, `medical`, `gate`, `security`, `facilities`, `store`, `uniform` |
| **Welfare & Activities** | `counseling`, `sen`, `eca` |
| **Family & Insights** | `parents`, `staff`, `dashboard`, `activity` |

**Cross-cutting infrastructure** (in `common/`): Redis cache layer, BullMQ queue processors, Socket.io notification gateway, Puppeteer PDF service (invoice & payslip templates), Africa's Talking SMS, Resend email, Cloudflare R2 storage, and Pesapal payments.

---

## 🖥 Role-Based Portals

Implemented React portals (`frontend/src/pages/`), each scoped to a role:

| Portal | What it covers |
|--------|----------------|
| 🎓 **Head Teacher** | School-wide dashboard, staff, students, finance, academics, boarding, security, reports |
| 🧑‍💼 **Deputy Head** | Discipline, duties, timetabling, student leadership, communications |
| 💵 **Bursar / Finance** | Fee capture, invoicing, balances, financial reports |
| 👩‍🏫 **Teacher** | Classes, gradebook, attendance, assignments, lesson notes, curriculum coverage |
| 🧠 **Counsellor** | Welfare cases, counselling session logs, referrals |
| 🛏️ **Dorm Master** | Roll call, boarding operations, incidents |
| 🛡️ **Security** | Gate logs, visitor management, incidents |
| 🩺 **Nurse** | Sick bay records, vitals, medication, referrals |
| 📚 **HOD** | Department staff, schemes of work, performance analytics |
| 📝 **Exam Officer** | Marks, exam scheduling, invigilation |
| 🎭 **ECA Office** | Clubs, competitions, sports, attendance, leadership, patrons |
| ⚙️ **Admin** | Users, school config, fees, integrations, reports, support, settings |
| 👪 **Parent** | Child's results, attendance, fees, announcements |
| 🧑‍🎓 **Student** | Results, timetable, assignments, fees |

Plus a landing page, login, and portal selector.

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | Node.js · NestJS · TypeScript |
| **Database** | PostgreSQL · TypeORM (migrations + indexes) |
| **Auth** | JWT + RBAC · bcrypt |
| **Cache / Queues** | Redis · BullMQ |
| **Real-time** | Socket.io (WebSockets) |
| **Payments** | Pesapal (MTN MoMo + Airtel Money) |
| **SMS** | Africa's Talking |
| **Email** | Resend |
| **File Storage** | Cloudflare R2 |
| **PDF** | Puppeteer |
| **Frontend** | React · Vite · TypeScript · Tailwind CSS |
| **Deployment** | Railway (API) · Vercel / Netlify (web) · Docker |

---

## 📁 Project Structure

```
school_management_system/
├── backend/                 # NestJS API
│   ├── src/
│   │   ├── <modules…>        # 35+ feature modules (see Modules table)
│   │   ├── common/           # cache, queues, gateways, pdf, sms, email, storage, payments
│   │   ├── database/         # migrations + seeds
│   │   ├── app.module.ts
│   │   └── main.ts
│   ├── test/                 # integration & e2e specs
│   ├── docker-compose.yml
│   ├── Dockerfile
│   └── railway.toml
└── frontend/                 # React + Vite SPA
    ├── src/
    │   ├── pages/            # role-based portals
    │   ├── components/
    │   ├── contexts/
    │   ├── lib/              # API client (lib/api.ts)
    │   └── App.tsx
    ├── Dockerfile
    ├── vercel.json
    └── netlify.toml
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+
- **PostgreSQL** 14+
- **Redis** 6+ (caching & job queues)

### Backend

```bash
cd backend
npm install

# Configure environment
cp .env.example .env
# → fill in DB, Redis, JWT, and integration credentials

# Database: run migrations + seed demo data
npm run migration:run
npm run seed

# Start the API in watch mode
npm run start:dev
```

**Handy scripts:** `npm run build` · `npm run start:prod` · `npm run test` · `npm run test:integration` · `npm run migration:generate` · `npm run migration:revert`

### Frontend

```bash
cd frontend
npm install

# Start the dev server
npm run dev
```

Build for production with `npm run build`, preview with `npm run preview`.

> 💡 **Seed-fallback pattern:** every portal page tries the live API first and falls back to local seed data (with an offline banner) — so you can explore the full UI even without the backend running.

---

## 🔑 Environment Variables

Backend config lives in `backend/.env` (see **`backend/.env.example`** for the full list):

| Group | Purpose |
|-------|---------|
| **Database** | PostgreSQL connection |
| **Redis** | Cache + queue connection |
| **JWT** | Access / refresh token secrets |
| **Pesapal** | Payment gateway keys (MTN / Airtel) |
| **Africa's Talking** | SMS credentials |
| **Resend** | Email API key |
| **Cloudflare R2** | Object storage keys |

> ⚠️ **Never commit real secrets.** `.env` is gitignored — only `.env.example` is tracked.

---

## ☁️ Deployment

- **Backend** → Railway (`backend/railway.toml`) or any Docker host (`backend/Dockerfile`, `docker-compose.yml`).
- **Frontend** → Vercel (`frontend/vercel.json`), Netlify (`frontend/netlify.toml`), or Docker + Nginx (`frontend/Dockerfile`, `frontend/nginx.conf`).

---

## 🔒 Security

- 🔐 HTTPS / TLS for all data in transit
- 🧂 bcrypt password hashing (never plain text)
- 🎟️ JWT with short expiry + refresh-token rotation
- 🧱 RBAC with multi-school isolation — no cross-scope data access
- 🚦 Rate limiting on API endpoints
- 🧾 Immutable financial audit logs + full login audit trail
- 🩺 Additional access layer for medical & counselling records
- 🛡️ Input validation and SQL-injection prevention on all queries

---

## 📅 Delivery Roadmap

### Phase 1 — Core Platform

| Module | Description |
|--------|-------------|
| 1. Authentication & RBAC | Login, roles, permissions, multi-school |
| 2. Student Information | Student records, enrolment, guardians |
| 3. Academic Management | Timetables, attendance, gradebook, report cards, exams |
| 4. Finance — Fees | Fee structure, capture, invoicing, student portal, reports, audit |
| 5. Payroll | Salary processing, PAYE/NSSF, payslips, disbursement |
| 6. Communications | Notices, SMS/email broadcasts, delivery tracking |
| 7. Leadership Dashboards | Head Teacher & Deputy HM dashboards |

### Phase 2 — Extended Operations

| Module | Description |
|--------|-------------|
| 8. Boarding Management | Room allocation, roll call, leave, parent portal |
| 9. Health & Medical | Sick bay records, medication, referrals |
| 10. Security & Gate | Exit/return, visitor management, incidents |
| 11. Facilities & Inventory | Assets, labs, requisitions, suppliers |
| 12. ECA | Clubs, activities, achievements, scheduling |
| 13. Uniform Management | Stock, issuance, student allocation |
| 14. Human Resources | Staff profiles, leave, appraisals, contracts |
| 15. SEN & Counselling | Accommodation plans, observations, welfare records |
| 16. HOD Portal | Curriculum, schemes of work, teacher appraisals |

---

## 📄 License

Proprietary software built for **SMISSI Secondary School**. All rights reserved.

<div align="center">

---

*One platform for the whole school — from the classroom to the boarding house to the gate.*

</div>

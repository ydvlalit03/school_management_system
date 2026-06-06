# SMISSI — School Management Information System

A full-stack, multi-role **School Management Information System** built for Ugandan secondary schools operating at scale (500–5,000 students). SMISSI digitises the entire school operation — from student enrolment and academics to finance, payroll, boarding, health, security and extra-curriculars — across **17 role-based web portals**.

> **Tech:** NestJS · PostgreSQL · TypeORM · Redis · BullMQ · Socket.io · React · TypeScript · Vite · Tailwind CSS

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Feature Modules](#feature-modules)
- [Role-Based Portals](#role-based-portals)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Security](#security)
- [License](#license)

---

## Overview

SMISSI connects every department of a school into a single platform. Each staff role gets a dedicated portal scoped to their responsibilities, with strict role-based access control (RBAC) and multi-school data isolation. The system is built in two phases:

- **Phase 1 — Core Platform:** Authentication & RBAC, Student Information, Academic Management, Finance/Fees, Payroll, Communications, Leadership dashboards.
- **Phase 2 — Extended Operations:** Boarding, Health & Medical, Security & Gate, Facilities & Inventory, Extra-Curricular Activities, Uniforms, HR, SEN & Counselling, Head of Department.

## Architecture

```
┌──────────────────────────┐         ┌──────────────────────────────┐
│   React + Vite Frontend  │  HTTPS  │      NestJS REST API         │
│  17 role-based portals   │ ◄─────► │  35+ modules · JWT · RBAC    │
│  Tailwind · TypeScript   │  WS     │  Socket.io real-time gateway │
└──────────────────────────┘         └───────────────┬──────────────┘
                                                      │
                  ┌───────────────────┬───────────────┼────────────────┐
                  │                   │               │                │
            ┌─────▼─────┐      ┌──────▼─────┐   ┌──────▼─────┐   ┌──────▼──────┐
            │PostgreSQL │      │   Redis    │   │   BullMQ   │   │  External   │
            │  TypeORM  │      │  caching   │   │  job queues│   │ integrations│
            └───────────┘      └────────────┘   └────────────┘   └─────────────┘
                                                  (payroll, PDF,   (R2 storage,
                                                   SMS, email,      Africa's Talking
                                                   archival)        SMS, Resend email,
                                                                    Puppeteer PDF,
                                                                    Pesapal payments)
```

## Feature Modules

The backend is organised into focused NestJS modules:

| Domain | Modules |
|--------|---------|
| **Access & Core** | `auth`, `users`, `schools`, `admin`, `common` |
| **Students & Academics** | `students`, `academic`, `exam`, `hod`, `reports` |
| **Finance** | `finance`, `payroll`, `approvals` |
| **Communication** | `announcements`, `messaging`, `notifications`, `calendar` |
| **Operations** | `boarding`, `medical`, `gate`, `security`, `facilities`, `store`, `uniform` |
| **Welfare & Activities** | `counseling`, `sen`, `eca` |
| **Family & Insights** | `parents`, `staff`, `dashboard`, `activity` |

Infrastructure built in: TypeORM migrations with full indexes, Redis cache (global), BullMQ background queues, Socket.io real-time gateway, and integration tests (auth, payroll, gate, finance, store).

## Role-Based Portals

The frontend ships dedicated portals for each role:

Head Teacher · Deputy Head · Bursar · Teacher · Counsellor · Dorm Master · Security · Nurse · HOD · Exam Officer · ECA Office · Admin · Parent · Student · plus a landing page, login, and portal selector.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Node.js · NestJS · TypeScript |
| Database | PostgreSQL · TypeORM |
| Auth | JWT + RBAC, bcrypt |
| Cache / Queues | Redis · BullMQ |
| Real-time | Socket.io (WebSockets) |
| Payments | Pesapal (MTN MoMo + Airtel) |
| SMS | Africa's Talking |
| Email | Resend |
| File Storage | Cloudflare R2 |
| PDF | Puppeteer |
| Frontend | React · Vite · TypeScript · Tailwind CSS |
| Deployment | Railway (API) · Vercel/Netlify (web) · Docker |

## Project Structure

```
school_management_system/
├── backend/                 # NestJS API
│   ├── src/
│   │   ├── modules…         # 35+ feature modules (see table above)
│   │   ├── common/          # guards, interceptors, shared utils
│   │   ├── database/        # migrations, seeds
│   │   ├── app.module.ts
│   │   └── main.ts
│   ├── test/                # integration & e2e tests
│   ├── docker-compose.yml
│   ├── Dockerfile
│   └── railway.toml
└── frontend/                # React + Vite SPA
    ├── src/
    │   ├── pages/           # role-based portals
    │   ├── components/
    │   ├── contexts/
    │   ├── lib/             # API client (lib/api.ts)
    │   └── App.tsx
    ├── Dockerfile
    ├── vercel.json
    └── netlify.toml
```

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Redis 6+ (for caching and job queues)

### Backend Setup

```bash
cd backend
npm install

# Configure environment
cp .env.example .env
# → fill in DB, Redis, JWT, and integration credentials

# Run database migrations + seed
npm run migration:run
npm run seed

# Start the API (watch mode)
npm run start:dev
```

Useful scripts: `npm run build`, `npm run start:prod`, `npm run test`, `npm run test:integration`, `npm run migration:generate`, `npm run migration:revert`.

### Frontend Setup

```bash
cd frontend
npm install

# Start the dev server
npm run dev
```

Build for production with `npm run build`, preview with `npm run preview`.

> The frontend uses a **seed-fallback pattern**: each portal tries the live API first and falls back to local seed data (with an offline banner) so the UI stays fully functional even when the backend isn't running.

## Environment Variables

Backend configuration lives in `backend/.env` (see `backend/.env.example` for the full list). It covers:

- **Database** — PostgreSQL connection
- **Redis** — cache + queue connection
- **JWT** — access/refresh token secrets
- **Pesapal** — payment gateway keys
- **Africa's Talking** — SMS credentials
- **Resend** — email API key
- **Cloudflare R2** — object storage keys

> ⚠️ Never commit real secrets. `.env` is gitignored — only `.env.example` is tracked.

## Deployment

- **Backend** → Railway (`backend/railway.toml`) or any Docker host (`backend/Dockerfile`, `docker-compose.yml`).
- **Frontend** → Vercel (`frontend/vercel.json`), Netlify (`frontend/netlify.toml`), or Docker + Nginx (`frontend/Dockerfile`, `nginx.conf`).

## Security

- HTTPS/TLS for data in transit
- bcrypt password hashing
- JWT with short expiry + refresh-token rotation
- RBAC with multi-school isolation (no cross-scope data access)
- Rate limiting on API endpoints
- Immutable financial audit logs and full login audit trail
- Additional access layer for medical and counselling records

## License

This project is proprietary software built for SMISSI Secondary School. All rights reserved.

---

<p align="center"><i>Built for Ugandan secondary schools — one platform for the whole school.</i></p>

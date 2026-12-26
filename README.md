# Shree Clinic Management System — Bilingual Healthcare Operations Monorepo

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-TypeScript%20Monorepo-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript Monorepo" />
  <img src="https://img.shields.io/badge/Stack-React%2018%20%7C%20Express%20%7C%20PostgreSQL-0EA5E9?style=for-the-badge&logo=react&logoColor=white" alt="React Express PostgreSQL" />
  <img src="https://img.shields.io/badge/Languages-English%20%26%20Hindi-10B981?style=for-the-badge" alt="Bilingual" />
</p>

> **Showcase Notice:** This repository serves as the public project overview and engineering architecture showcase for **Shree Clinic Management System**. Application source code and clinical data are kept strictly private.

---

## Overview

**Shree Clinic Management System** is a secure, bilingual (**English & Hindi**) modular monolith built for end-to-end clinical operations—supporting the complete patient journey from registration and online/walk-in appointment booking through doctor consultation, structured PDF prescriptions, controlled external pharmacy fulfilment, lab orders, billing, and operational reporting.

## Key Capabilities

- **Appointment & OPD Queue Management:** Supports both online patient booking and receptionist walk-in scheduling with live clinic queue tracking.
- **Doctor Consultation & Prescriptions:** Structured clinical notes, diagnosis recording, follow-up scheduling, and bilingual (Devanagari + Latin) printable PDF prescription generation (`PDFKit`).
- **Controlled External Pharmacy Fulfilment Portal:** Scoped prescription handoff to independent external pharmacy partners with strict separation of clinical records and pharmacy financial transactions.
- **Lab Orders & Patient Portal:** Diagnostic order tracking, secure patient access to appointments and personal medical documents, and upload workflows.
- **Billing & Reconciliation:** Supports cash, UPI, and optional Razorpay online payments with dedicated accountant reconciliation and audit reporting.
- **Granular Role-Based Access Control (RBAC):** Dedicated role boundaries for **Super Admin**, **Clinic Admin**, **Doctor**, **Receptionist**, **Accountant**, **Lab Staff**, **External Pharmacy Partner**, and **Patient**.

## Monorepo & Engineering Standards

- **Workspace Structure:**
  - `packages/shared` — Shared domain types, Zod validation schemas, and localization utilities.
  - `apps/api` — Express TypeScript API + background worker, PostgreSQL migrations, structured Pino logging, Helmet security headers, and rate limiting.
  - `apps/web` — React 18 + Vite + Tailwind CSS bilingual web portal.
- **Quality & Safety Gates:** Strict TypeScript (`--noEmit`), zero-warning ESLint, Prettier formatting checks, and automated unit/integration test suites via **Vitest** and **PGlite**.
- **Privacy-First Design:** Private Docker networking for PostgreSQL, encrypted scheduled backups, and strict separation of non-clinical actors from sensitive patient histories.

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 6, TypeScript 5, Tailwind CSS, React Router 7, Lucide Icons |
| **Backend & Worker** | Node.js 20+, Express, TypeScript, Zod, PDFKit, Pino Logger, Helmet, Multer |
| **Database** | PostgreSQL, PGlite (isolated testing) |
| **Testing & QA** | Vitest, React Testing Library, ESLint 9, Prettier |
| **Infrastructure** | Docker, Docker Compose, Nginx/Traefik Reverse Proxy |

---

*Built and maintained by **Vikash Dangi** ([@nearitofficial](https://github.com/nearitofficial))*

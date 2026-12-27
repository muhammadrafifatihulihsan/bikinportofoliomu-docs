> **Note:** Source code is kept private. Below is the project overview adapted from its repository (with original badges, icons, and previews). For a demo or technical walkthrough, contact me on [LinkedIn](https://www.linkedin.com/in/muhammad-rafi-fatihul-ihsan-mrfi/) or `rafifatihulihsanm@gmail.com`.

# Bikinportofoliomu SaaS Platform

[![TypeScript](https://img.shields.io/badge/TypeScript-5.0%2B-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Fastify](https://img.shields.io/badge/Fastify-v5-000000?logo=fastify&logoColor=white)](https://fastify.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Preset_bd1gAbAG-000000?logo=shadcnui&logoColor=white)](https://ui.shadcn.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Cloudflare R2](https://img.shields.io/badge/Storage-Cloudflare_R2-F38020?logo=cloudflare&logoColor=white)](https://cloudflare.com/)
[![pnpm](https://img.shields.io/badge/pnpm-single_root-F69220?logo=pnpm&logoColor=white)](https://pnpm.io/)

> A modern SaaS platform for building and publishing self-service professional portfolios for the Indonesian market. Buy a template once and use it for the lifetime of the account, renew hosting every 90 days, fill in data through a structured form, and publish instantly on a custom domain (e.g., `bikinportofoliomu.id/nama-anda`).

---

## 🚀 Architecture Overview & Tech Stack

This platform is built as a **single root package** (one `node_modules`) with public SSR rendering and an authenticated SPA, optimized for a 2 vCPU / 2 GB RAM VPS. 2 GB is a starting point, not a hard limit.

| Layer | Technology | Description |
|---|---|---|
| **Frontend** | React 19 + TypeScript + Vite | [shadcn/ui](https://ui.shadcn.com) preset `bd1gAbAG` (`base-vega`, Base UI, Figtree, Hugeicons), Tailwind CSS v4, TanStack Query, Zustand |
| **Backend API** | Fastify v5 + TypeScript | High-speed asynchronous framework, schema validation via Zod, WebSocket autosave |
| **Public Rendering** | Streaming SSR via Fastify | Catalog, pricing, and portfolios (`/:slug`) for SEO; SPA at `/app` for dashboard/editor/admin |
| **Payments** | Provider-agnostic adapter | Midtrans (QRIS, including DANA via QRIS) as the first production adapter; DANA direct after GATE-01/02 |
| **Database** | PostgreSQL 16 + Prisma ORM | ACID transactional relations, backed by PgBouncer for efficient connection pooling |
| **Cache & Queue** | Redis 7 + BullMQ | Background job queue (email, webhook retry) & transaction deduplication |
| **Object Storage** | Cloudflare R2 | Distributed media asset storage with no egress fees via S3-compatible API |
| **Authentication** | better-auth | Email/Password, Google OAuth, 2FA/TOTP; `SUPPORT/FINANCE/CATALOG/OWNER` roles require MFA |
| **Email Service** | Resend + React Email | Modern transactional email delivery service with React component templates |
| **Hosting / DevOps** | Tencent Lighthouse Jakarta + Nginx + PM2 | Reverse proxy, automatic Let's Encrypt SSL, PM2 cluster runtime |

Full details on technology decisions are available in the Tech Stack Documentation.

---

## 📁 Repository Structure

The baseline is frozen and the starter scaffold exists. Structure:

```text
bikinportofoliomu-saas-platform/
├── docs/               # BRD, rules, schema, API contract, ADR (active)
├── .github/            # Issue & PR templates
├── prisma/             # schema.prisma + migrations (scaffold stage)
├── shared/             # Zod schema, types, constants (@bipo/shared alias)
├── web/                # React 19 + Vite + shadcn/ui
├── api/                # Fastify v5 + SSR + WebSocket + worker
├── scripts/            # Local dev helpers (PostgreSQL)
├── .agents/skills/     # Project-scoped skills (not node_modules)
├── skills-lock.json
├── AGENTS.md           # Coding agent rules
├── package.json        # Single root package
├── pnpm-lock.yaml      # Single lockfile
├── pnpm-workspace.yaml # Settings only (allowBuilds)
└── node_modules/       # Single, at root
```

`pnpm-workspace.yaml` is settings-only (no `packages` list) for pnpm 12 build approvals; there is no `package.json` in subfolders and only one root `node_modules`. See ADR-0002.

---

## 📖 Technical & Product Documentation

All comprehensive project documentation is stored in the `docs/` folder:

1. **BRD (Business Requirements Document)**: Business scope, actors, package model, and launch requirements.
2. **Decisions & Open Questions**: Decision register (DEC-01 through DEC-52), baseline, candidates, gates.
3. **Tech Stack**: Architecture, repository structure, rendering, payments, DevOps.
4. **API Contract**: Auth/domain/webhook endpoints, WebSocket autosave, errors, rate limiting.
5. **Database Schema**: Complete Prisma schema + indexes + idempotency rules.
6. **Threat Model (STRIDE)**: Threats, mitigations, OWASP API Top 10.
7. **Frontend Plan**: design direction, route map, page scope, contract-first mocks, build sequence.
8. **ADR**: 16 architecture decisions (repo, SSR, auth, payments, SEO, roles, backup, R2, schema, skills, agent workflow, language, `.agents`, frontend-first).
9. **UI Design System** & **Theme Tokens**: shadcn preset `bd1gAbAG` tokens.
10. **Checkpoint**: verified setup, environment facts, and agent handoff.
11. **AGENTS.md**: Coding agent working rules.

---

## 🛠️ Local Development

Starter kit is scaffolded. From the root:

The dev database script uses the installed PostgreSQL 18 binaries, data in `%LOCALAPPDATA%\bipo-pg`, port **5433**, role `bipo`, database `bipo_dev`. The existing 5432 service is untouched.

Skills are already available in `.agents/skills/`; read `AGENTS.md` before writing code. Do not create a second `node_modules` or a `package.json` in subfolders.

---

## 🤝 Contributing

---

## 🔒 Security

If you discover a security vulnerability, please report it privately according to the procedure in the SECURITY POLICY (SECURITY.md).

---

## 📄 License

Copyright © 2026 **Muhammad Rafif Fatihul Ihsan**.  
Distributed under the MIT License.

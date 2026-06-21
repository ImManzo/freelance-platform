# Cybrion — Freelance Marketplace Platform

> **A note from the maker:**  
> This code isn't perfect. It's not the best looking, and honestly it looks old and basic to me now. But when I was building it back then, I was genuinely *happy*. Every line taught me something. I'm keeping it exactly like this on purpose — not because I can't do better (I can now), but because this is where I started.  
>  
> This is the beginning of my journey. One day when I look back, I want to remember how far I've come. ??  
>  
> If you're just starting out too — keep going. It gets better. **You** get better.

---

## Overview

Cybrion is a full-stack freelance marketplace connecting clients with freelancers. This was my most ambitious project — a Turborepo monorepo with a Next.js frontend, NestJS API, and comprehensive feature set including AI-powered matching, real-time messaging, and milestone-based payments.

## Architecture

`
cybrion/
+-- apps/
¦   +-- web/          # Next.js 15 frontend (client-facing)
¦   +-- admin/        # Standalone admin dashboard
¦   +-- api/          # NestJS backend API
+-- packages/
    +-- ui/           # Shared UI components
    +-- types/        # Shared TypeScript types
    +-- database/     # Prisma schema & migrations
    +-- config/       # Shared config (ESLint, etc.)
`

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS |
| Backend | NestJS, TypeScript |
| Database | PostgreSQL + Prisma ORM |
| Monorepo | Turborepo + pnpm workspaces |
| Real-time | Socket.io (chat, notifications) |
| AI | LLM integration for job matching & proposals |
| Auth | JWT-based authentication |
| Payments | Milestone-based escrow system |

## Features

### For Clients
- Post jobs with budgets, requirements & attachments
- Browse freelancer profiles with trust scores & portfolios
- AI-powered freelancer matching & proposal generation
- Milestone-based contract payments with escrow

### For Freelancers
- Create detailed profiles with work history
- Browse & apply to relevant jobs
- AI-assisted proposal writing
- Real-time messaging with clients

### Platform-wide
- Real-time chat with file attachments
- Review & rating system
- Dispute resolution workflow
- Content moderation tools
- Admin dashboard with analytics

## Status

This is a **learning project** built to practice full-stack development concepts. The architecture is solid but the code reflects my skill level at the time — which means it's not production-ready, and that's okay. It represents where I started.

## Author

**Mansour Kanswa** — [mansourkarslan@gmail.com](mailto:mansourkarslan@gmail.com) — [GitHub](https://github.com/ImManzo)

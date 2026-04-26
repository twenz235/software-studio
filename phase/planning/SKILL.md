---
name: software-studio-planning
description: Phase 2 — Transform validated idea into technical spec and architecture. MVP scope definition, tech stack selection, database schema, IoT considerations, and cost estimation.
parent: software-studio
phase: 2
requires: ideation (phase 1)
---

# Phase 2: Planning

Transform validated idea into actionable technical specification.

## 🎯 Goals

- [ ] Define MVP scope (must-have vs nice-to-have)
- [ ] Select tech stack
- [ ] Design database schema
- [ ] Plan IoT architecture (if applicable)
- [ ] Estimate costs (MVP + Operations)
- [ ] Create project timeline

---

## 📋 Planning Checklist

### 1. MVP Scope Definition

**The Question:** What is the absolute minimum that proves your value?

**Format:**

| Feature | Must Have | Should Have | Nice to Have | Post-launch |
|---------|-----------|-------------|--------------|-------------|
| Auth | ✓ | | | |
| Dashboard | ✓ | | | |
| API | | ✓ | | |
| Mobile app | | | ✓ | |

**Rule:** If it's not a must-have, it doesn't ship in MVP.

### 2. Tech Stack Selection

**Decision factors:**
- Your existing skills
- Team size (solo = prefer managed services)
- Budget
- Scalability needs
- IoT requirements

**Standard stack (SaaS):**

| Layer | Recommended | Alternative |
|-------|-------------|-------------|
| Frontend | Next.js 14 | React, Vue |
| Backend | Supabase | Firebase, PocketBase |
| Database | PostgreSQL | MySQL, PlanetScale |
| Auth | Supabase Auth | Clerk, Auth0 |
| Storage | Supabase Storage | S3, Cloudflare R2 |
| Hosting | Vercel | Railway, Fly.io |
| Payments | Stripe | Paddle, LemonSqueezy |
| Email | Resend | SendGrid |
| Monitoring | Vercel Analytics | Sentry, LogRocket |

**IoT extensions (if applicable):**

| Layer | Option | Notes |
|-------|--------|-------|
| Protocol | MQTT | Lightweight, pub/sub |
| Broker | HiveMQ Cloud | Managed, free tier |
| Edge | ESP32, Raspberry Pi | Sensor hardware |
| Gateway | Custom middleware | Translate MQTT → your API |

### 3. Database Schema

**Key entities to define:**

```
users/
├── id (UUID)
├── email
├── name
├── created_at
└── (add fields as needed)

organizations/ (for multi-tenant)
├── id
├── name
├── plan
├── created_at
└──

products/ (your SaaS offering)
├── id
├── name
├── description
├── price_monthly
├── price_yearly
└──
```

**Design principles:**
- Start simple, normalize later
- Use UUIDs for IDs
- Always include `created_at`, `updated_at`
- Soft deletes for audit trail

### 4. Architecture Diagram

**Types to create:**
- System architecture (components + relationships)
- Data flow (user → API → DB → response)
- IoT architecture (sensors → gateway → broker → your system)

**Tools:** Excalidraw, draw.io, Mermaid

### 5. Cost Estimation

**Use the cost calculator below.**

---

## 💰 Cost Calculator

### Input Your Stack

```
Tech Stack:
- Frontend: Next.js
- Backend: Supabase
- Database: Supabase (PostgreSQL)
- Auth: Supabase Auth
- Storage: Supabase Storage
- Hosting: Vercel
- Payments: Stripe
- Email: Resend
```

### MVP Costs (One-time)

| Item | Free Tier | Paid Tier | Notes |
|------|-----------|-----------|-------|
| Domain (.com) | $0 (.app) | $12/yr | Required for production |
| Supabase | $0 | $25/mo | Pro tier for >500MB DB |
| Vercel | $0 | $20/mo | Pro for >5 members |
| Stripe | $0 | 2.9% + 30¢ | Per transaction |
| Resend | $0 (100/day) | $20/mo | For transactional email |
| SSL | $0 | $0 | Free via Vercel/Cloudflare |
| **Total MVP** | **$0** | **~$500-700/yr** | |

### Operations Costs (Monthly)

| Service | Free Tier Limit | Paid Tier | When to Upgrade |
|---------|------------------|-----------|-----------------|
| Vercel | 100GB bandwidth | $20/mo | After 1K visitors |
| Supabase DB | 500MB | $25/mo (2GB) | When approaching limit |
| Supabase API | 60K MAU | $25/mo | When growing |
| Resend | 100/day | $20/mo (50K/month) | After 100 users |
| Stripe | 2.9%+30¢ | Same | No free tier |
| Monitoring | Vercel built-in | $0 | Use free tier initially |
| **Total Ops (lean)** | **$0** | **$45-95/mo** | |

### IoT Additional Costs (if applicable)

| Item | Cost | Notes |
|------|------|-------|
| MQTT Broker (HiveMQ Cloud) | $0-50/mo | Free tier = 100 connections |
| IoT Hardware | $10-100/device | ESP32 = ~$5-10 |
| Edge computing | $0-20/mo | Raspberry Pi = $35 one-time |
| **Total IoT Ops** | **$0-50/mo** | |

---

## 📁 Output Files

```
docs/
└── planning/
    ├── mvp-scope.md
    ├── tech-stack.md
    ├── database-schema.md
    ├── architecture-diagram.md      (Excalidraw file)
    ├── iot-architecture.md         (if applicable)
    ├── cost-estimate.md
    └── project-timeline.md
```

---

## 🤖 Consult Agents

| Agent | When | Purpose |
|-------|------|---------|
| **technical-director** | Start | Architecture review, tech decisions |
| **devops-lead** | After schema | Infrastructure, deployment plan |
| **product-director** | MVP scope | Scope validation |

---

## 🚀 Next Step

After completing planning:

```
/software-studio design
```

---

## ⚠️ Red Flags (Reconsider)

- MVP has >10 must-have features
- Tech stack requires expertise you don't have
- Estimated MVP cost > $1000 (too complex?)
- No clear primary key strategy
- IoT requirements unclear

---

## 📅 Sample Timeline (MVP)

| Week | Milestone |
|------|-----------|
| 1 | Auth, DB setup, project structure |
| 2 | Core feature #1 (e.g., dashboard) |
| 3 | Core feature #2, API endpoints |
| 4 | Integration (payments, email) |
| 5 | Testing, bug fixes |
| 6 | Launch preparation |
| **Total** | **6-8 weeks** |

---

*Phase 2 of 6 — Complete ideation first.*

---
name: software-studio
description: Complete software development lifecycle management — from idea validation through launch and operations. Uses a virtual team of AI agents to guide solo founders through ideation, planning, design, build, launch, and operations phases. Built for SaaS + IoT products, Next.js base stack.
---

# Software Studio

Transform your idea into a launched SaaS product with AI-powered virtual team.

## 🎯 What This Is

A complete software development studio in skill form. You get a virtual team of specialists who guide you through every phase — from validating your idea to running operations after launch.

Designed for **solo founders** who want structure without a full team.

---

## 🏗️ Architecture

```
software-studio/
├── SKILL.md                    ← You are here
├── phase/
│   ├── ideation/               ← Phase 1: Validate idea
│   ├── planning/               ← Phase 2: Spec + Architecture
│   ├── design/                 ← Phase 3: UX + UI
│   ├── build/                  ← Phase 4: Implementation
│   ├── launch/                 ← Phase 5: Go-to-market
│   └── operate/                ← Phase 6: Run + Iterate
└── shared/
    ├── agents/                 ← Virtual team members
    └── templates/              ← Shared templates
```

---

## 👥 Virtual Team

| Agent | Role | When to Consult |
|-------|------|----------------|
| **product-director** | Product vision, market fit | Ideation, Planning |
| **technical-director** | Architecture, tech decisions | Planning, Build |
| **market-analyst** | Competitor analysis, positioning | Ideation, Launch |
| **ux-lead** | User experience, wireframes | Design |
| **engineering-lead** | Implementation approach | Build |
| **qa-lead** | Testing strategy, quality | Build, Launch |
| **devops-lead** | Infrastructure, CI/CD | Build, Operate |
| **growth-lead** | Go-to-market, pricing | Launch |

---

## 🔄 Phase Workflow

Sequential — complete each phase before moving to the next.

```
Ideation → Planning → Design → Build → Launch → Operate
                                                  ↓
                                              [Feedback]
                                                  ↓
Ideation (v2) ←─────────────────────────────────────┘
```

---

## 🚀 Quick Start

### `/software-studio ideation`
Start with your raw idea — validates market, competition, viability

### `/software-studio planning`
Transform validated idea into technical spec + architecture

### `/software-studio design`
Design the UX/UI — wireframes, design system, review

### `/software-studio build`
Implementation — project structure, code, testing

### `/software-studio launch`
Go-to-market — pricing, legal docs, launch checklist

### `/software-studio operate`
Post-launch — monitoring, iteration, feedback loop

---

## 💰 Cost Framework

### MVP Phase (One-time)

| Category | Low | Mid | High | Free Alternative |
|----------|-----|-----|------|-----------------|
| Domain | $12/yr | $30/yr | $100/yr | $0 (.app, .dev) |
| Database | $0 | $25/mo | $75/mo | Supabase Free |
| Hosting | $0 | $20/mo | $100/mo | Vercel Free |
| Email | $0 | $5/mo | $20/mo | Resend Free |
| Auth | $0 | $0 | $0 | Supabase Auth |
| Monitoring | $0 | $0 | $50/mo | Vercel Analytics |
| **Total MVP** | **$12/yr** | **~$500** | **~$2000** | **$0** |

### Operations Phase (Monthly)

| Category | Lean | Standard | Full |
|----------|------|----------|------|
| Hosting | $0 | $20/mo | $100/mo |
| Database | $0 | $25/mo | $75/mo |
| Monitoring | $0 | $0 | $50/mo |
| Support | $0 | $0 | $200/mo |
| Marketing | $0 | $50/mo | $200/mo |
| **Total Ops** | **$0** | **$95/mo** | **$625/mo** |

---

## 📁 Shared Templates

### Project Brief (`shared/templates/project-brief.md`)
Starting document for every project — problem, solution, audience, goals.

### Decision Log (`shared/templates/decision-log.md`)
Track all major decisions — tech stack, architecture, trade-offs.

---

## ⚙️ Tech Stack Assumptions

Base stack (flexible based on your choice):

| Layer | Default | Alternatives |
|-------|---------|-------------|
| Frontend | Next.js 14 | React, Vue, Svelte |
| Backend | Supabase | Firebase, PlanetScale |
| Auth | Supabase Auth | Clerk, Auth0 |
| Hosting | Vercel | Railway, Fly.io |
| Payments | Stripe | Paddle, LemonSqueezy |
| Email | Resend | SendGrid, Postmark |
| IoT | MQTT | WebSockets, Server-Sent Events |

---

## 📊 Phase Outputs

| Phase | Output | Location |
|-------|--------|----------|
| Ideation | Market research, competitor matrix, idea validation | `docs/ideation/` |
| Planning | Spec doc, architecture diagram, MVP cost estimate | `docs/planning/` |
| Design | Wireframes (Excalidraw), UX review, design system | `docs/design/` |
| Build | Source code, tests, deployment pipeline | `src/` |
| Launch | GTM plan, pricing page, legal docs, launch checklist | `docs/launch/` |
| Operate | Runbook, monitoring setup, feedback loop | `docs/operate/` |

---

## 🔑 Key Principles

1. **Sequential phases** — Don't skip. Each phase builds on the previous.
2. **You decide** — Agents advise, you choose. No auto-execution.
3. **Document everything** — Write decisions to `docs/` as you go.
4. **Cost-aware** — Start lean, scale when revenue allows.
5. **Feedback loop** — Operations feeds back into Ideation for v2.

---

## ❓ Common Questions

**Q: I'm already building. Where do I start?**
A: Start at the phase that matches your current stage. No need to redo previous work unless you want a reset.

**Q: Can I customize the tech stack?**
A: Yes. The defaults are recommendations. Override anytime via decision log.

**Q: How do I handle IoT components?**
A: IoT considerations are built into Planning phase. Plan for sensors, MQTT, edge devices there.

**Q: What if I'm solo?**
A: That's the target user. Lean mode maximizes managed services to reduce your workload.

---

*Last updated: 2026-04-26*

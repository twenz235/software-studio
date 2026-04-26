---
name: software-studio-operate
description: Phase 6 — Run and iterate your product. Monitoring, incident response, user feedback, feature iteration, and the feedback loop back to ideation for v2.
parent: software-studio
phase: 6
requires: launch (phase 5)
---

# Phase 6: Operate

Keep your product running and continuously improve.

## 🎯 Goals

- [ ] Set up monitoring and alerting
- [ ] Define incident response process
- [ ] Collect and analyze user feedback
- [ ] Plan iteration (v2, v3...)
- [ ] Establish feedback loop to ideation

---

## 📋 Operations Checklist

### 1. Monitoring & Observability

**The three pillars:**

| Pillar | Metrics | Tools |
|--------|---------|-------|
| **Metrics** | CPU, memory, request rate, error rate | Vercel Analytics, Datadog |
| **Logs** | Application logs, error logs | LogRocket, CloudWatch |
| **Traces** | Request traces, API latency | Vercel, Sentry |

**Key metrics to track:**

| Metric | Target | Alert threshold |
|--------|--------|-----------------|
| Error rate | < 1% | > 5% |
| P95 latency | < 500ms | > 1s |
| Uptime | > 99.9% | < 99% |
| Signup rate | Track weekly | Drop > 50% |
| Churn rate | Track monthly | Increase |

**Free tier setup:**

```typescript
// Sentry (free tier = 5K errors/month)
import * as Sentry from '@sentry/nextjs';
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 0.1,
});

// Vercel Analytics (free)
import { Analytics } from '@vercel/analytics/react';
```

### 2. Incident Response

**Severity levels:**

| Level | Definition | Response time | Example |
|-------|------------|---------------|---------|
| **P1 Critical** | Service down, data loss | 15 minutes | Database inaccessible |
| **P2 High** | Core feature broken | 1 hour | Payments failing |
| **P3 Medium** | Feature degraded | 4 hours | Slow API responses |
| **P4 Low** | Minor issue | 24 hours | Typo in UI |

**Incident response process:**

```
1. DETECT    → Alert fires / user reports
2. TRIAGE    → Assess severity
3. COMMUNICATE → Update status page
4. MITIGATE  → Fix or rollback
5. RESOLVE   → Confirm fix
6. REVIEW    → Post-mortem
```

**Status page (free):**
- [Statuspage](https://statuspage.io) (free tier = 1 page)
- [Cachet](https://cachethq.io) (self-hosted)
- [Vercel built-in](https://vercel.status.branch.io) (free)

### 3. User Feedback

**Collection channels:**

| Channel | Pros | Cons |
|---------|------|------|
| In-app feedback | Contextual | Requires users to act |
| Email support | Direct | Reactive only |
| User interviews | Deep insights | Time intensive |
| Surveys | Scalable | Shallow |
| Analytics | Behavioral data | No qualitative |
| NPS score | Benchmarkable | Single number |

**Feedback to features:**
1. Collect feedback continuously
2. Categorize (bugs, features, UX)
3. Vote/rank by frequency
4. Add to backlog with priority
5. Sprint review with stakeholders

### 4. Iteration Planning

**Regular review cadence:**

| Cadence | Focus |
|---------|-------|
| Daily | Bug fixes, small improvements |
| Weekly | Feature progress, metrics |
| Monthly | Roadmap review, prioritization |
| Quarterly | Strategy, v2 planning |

**Feature prioritization matrix:**

| | Low Impact | High Impact |
|---|---|---|
| **Low Effort** | Quick wins | Major projects |
| **High Effort** | Fill-ins | Strategic bets |

### 5. Feedback Loop to Ideation

**The key insight:** Operations reveals what users actually need vs what you thought they'd need.

```
Launch → Operate → Feedback Analysis
                        ↓
              ┌────────┴────────┐
              ↓                 ↓
        Ideation (v2)      Keep Operating
              ↓
        Planning → ...
```

**When to start v2:**
- Churn is low (< 5%/month)
- Users requesting same features repeatedly
- NPS score > 40
- Revenue is stable/growing

---

## 📁 Output Files

```
docs/
└── operate/
    ├── monitoring-setup.md
    ├── incident-response.md
    ├── runbook.md
    ├── feedback-log.md
    └── roadmap/
        └── v2-plan.md
```

---

## 🤖 Consult Agents

| Agent | When | Purpose |
|-------|------|---------|
| **devops-lead** | Setup | Monitoring, alerting |
| **qa-lead** | Incidents | Post-mortem analysis |
| **product-director** | Quarterly | Roadmap, v2 planning |
| **market-analyst** | Feedback review | User insights |

---

## 💰 Operations Costs

### Lean Operations ($0/month)

| Service | Tier | Cost |
|---------|------|------|
| Vercel | Free | $0 |
| Supabase | Free | $0 |
| Sentry | Free (5K errors) | $0 |
| Status page | Vercel built-in | $0 |
| **Total** | | **$0** |

### Standard Operations ($95-150/month)

| Service | Tier | Cost |
|---------|------|------|
| Vercel Pro | Team | $20/mo |
| Supabase Pro | Database | $25/mo |
| Sentry Pro | Error tracking | $20/mo |
| Statuspage | Entry | $8/mo |
| PagerDuty | Alerting | $10/mo |
| Datadog | Logs (free tier) | $0 |
| **Total** | | **$83/mo** |

### Full Operations ($500+/month)

Add: dedicated support, premium services, marketing budget.

---

## 🔄 The Full Loop

```
IDEA → PLAN → DESIGN → BUILD → LAUNCH → OPERATE
  ↑                                       ↓
  └────────────── FEEDBACK ───────────────┘
```

**Every major feature follows this loop.**

---

## 🚀 After Operating (Next Iteration)

When you're ready for v2 or major iteration:

```
/software-studio ideation
```

Restart the cycle with new insights.

---

## ⚠️ Common Operations Mistakes

1. **No monitoring** — Find out about outages from users
2. **No backups** — Data loss is permanent
3. **Ignoring feedback** — Users tell you what they need
4. **No post-mortems** — Same incidents repeat
5. **Scaling too early** — Premature optimization
6. **Scaling too late** — Users experience pain

---

## 📊 Success Metrics

| Metric | Good | Target |
|--------|------|--------|
| Uptime | 99.9% | 99.99% |
| Error rate | < 1% | < 0.1% |
| P95 latency | < 500ms | < 200ms |
| NPS | > 30 | > 50 |
| Churn (monthly) | < 5% | < 2% |
| Time to recover | < 1hr | < 15min |

---

*Phase 6 of 6 — The loop continues. After iteration planning, return to Phase 1.*

---
name: software-studio-launch
description: Phase 5 — Launch your product. Go-to-market strategy, pricing, legal documents (ToS, Privacy Policy), and launch checklist.
parent: software-studio
phase: 5
requires: build (phase 4)
---

# Phase 5: Launch

Prepare for and execute your launch.

## 🎯 Goals

- [ ] Define pricing strategy
- [ ] Create legal documents
- [ ] Build landing page
- [ ] Execute launch checklist
- [ ] Announce to users

---

## 📋 Launch Checklist

### 1. Pricing Strategy

**Models to consider:**

| Model | Description | Best for |
|-------|-------------|----------|
| **Freemium** | Free tier + paid upgrade | Products with network effects |
| **Subscription** | Monthly/annual billing | SaaS, recurring value |
| **Usage-based** | Pay per consumption | API products, utilities |
| **One-time** | Single purchase | Desktop software |
| **Hybrid** | Subscription + usage | Complex SaaS |

**Pricing factors:**
- Cost to serve (hosting, support, payment fees)
- Market rate (competitor pricing)
- Value-based (what problem does it solve?)
- Willingness to pay (survey existing customers)

**Example pricing tiers:**

| Tier | Price | Features |
|------|-------|----------|
| Free | $0 | Basic features, 100 records |
| Pro | $29/mo | Everything, 10K records |
| Team | $99/mo | Pro + team features, 100K records |
| Enterprise | Custom | Unlimited, SLA, support |

### 2. Legal Documents

**Required for most SaaS:**

#### Terms of Service (ToS)
- License to use your service
- Acceptable use policy
- Content ownership
- Account termination
- Liability limitations

#### Privacy Policy
- Data collected
- How data is used
- Data sharing (third parties)
- User rights (GDPR, CCPA)
- Data retention
- Security measures

#### Cookie Policy (if using cookies)
- Types of cookies used
- Purpose of cookies
- User consent mechanism

**Tools to generate:**
- [Claus](https://claus.dev) (free)
- [Termly](https://termly.io) (freemium)
- [iubenda](https://iubenda.com) (paid)
- [PrivacyPolicies.com](https://privacypolicies.com) (free)

**Important:** Legal documents are GENERALLY COMPLIANT templates. Consult a lawyer for your specific jurisdiction and use case.

### 3. Landing Page

**Essential sections:**

| Section | Purpose |
|---------|---------|
| Hero | Value proposition in 1 sentence |
| Problem | What pain are you solving? |
| Solution | How does your product work? |
| Features | What does it do? |
| Pricing | How much? |
| Social proof | Who uses it? (even beta users) |
| CTA | Sign up / Get early access |

**Landing page tools:**
- [Carrd](https://carrd.co) ($19/year, simple)
- [Framer](https://framer.com) (free tier, beautiful)
- [Webflow](https://webflow.com) (complex, powerful)
- Next.js (your own, full control)

### 4. Pre-Launch Checklist

#### Technical
- [ ] All features from MVP scope complete
- [ ] No critical bugs in production
- [ ] SSL certificate active
- [ ] Custom domain configured
- [ ] Email sending working (test emails)
- [ ] Payments processing (test mode verified)
- [ ] Database backups enabled
- [ ] Monitoring active
- [ ] Error tracking active (Sentry)

#### Legal
- [ ] Terms of Service published
- [ ] Privacy Policy published
- [ ] Cookie policy (if applicable)
- [ ] Contact info visible
- [ ] Refund policy defined

#### Marketing
- [ ] Landing page live
- [ ] Social media accounts created
- [ ] Email list captured (waiting list)
- [ ] Launch announcement drafted
- [ ] Beta user testimonials ready

#### Operations
- [ ] Support channels set up (email, chat)
- [ ] Documentation started (at least FAQ)
- [ ] Billing system tested
- [ ] Invoice generation working

### 5. Launch Execution

**Launch types:**

| Type | Effort | Reach | Risk |
|------|--------|-------|------|
| **Soft launch** | Low | Limited | Low |
| **Public launch** | High | Full | High |

**Soft launch (recommended for first-time founders):**
1. Release to small group (friends, beta list)
2. Collect feedback for 2-4 weeks
3. Fix critical issues
4. Iterate on feedback
5. Public launch with confidence

**Public launch checklist:**
- [ ] Announce on social media
- [ ] Email to waiting list
- [ ] Post on relevant communities (HN, Reddit, Indie Hackers)
- [ ] Submit to product directories
- [ ] Update LinkedIn (if B2B)
- [ ] Press release (optional)

---

## 📁 Output Files

```
docs/
└── launch/
    ├── pricing-strategy.md
    ├── gtm-plan.md
    ├── legal/
    │   ├── terms-of-service.md
    │   └── privacy-policy.md
    ├── landing-page/
    │   └── (assets, copy)
    └── launch-checklist.md
```

---

## 🤖 Consult Agents

| Agent | When | Purpose |
|-------|------|---------|
| **growth-lead** | Start | Pricing, GTM strategy |
| **market-analyst** | Pre-launch | Positioning, channels |
| **qa-lead** | Technical check | Pre-launch validation |

---

## 💰 Launch Costs

| Item | Cost | Notes |
|------|------|-------|
| Domain | $12/yr | .com recommended |
| SSL | $0 | Free via Vercel/Cloudflare |
| Landing page | $0-19/mo | Carrd or self-hosted |
| Legal docs | $0-50/mo | Template tools |
| Marketing | $0-500 | Social ads, content |
| **Total Launch** | **$12-600** | |

---

## 🚀 Next Step

After launching:

```
/software-studio operate
```

---

## ⚠️ Red Flags (Don't Launch)

- Payment not tested (customers will pay!)
- No way to contact support
- Privacy policy missing (especially for EU users)
- Terms of service missing (you have no legal protection)
- Landing page is broken on mobile
- 404 pages not handled

---

## 🎉 Post-Launch

**First week:**
- Monitor error rates
- Respond to all feedback
- Fix critical bugs priority
- Track signup rate

**First month:**
- Analyze user behavior (mixpanel, amplitude)
- Collect testimonials
- Start content marketing
- Plan iteration based on usage data

---

*Phase 5 of 6 — Complete build first.*

---
name: software-studio-ideation
description: Phase 1 — Validate your SaaS idea. Market research, competitor analysis, audience definition, and idea validation. Use before spending time on planning or building.
parent: software-studio
phase: 1
---

# Phase 1: Ideation

Validate your idea before investing time and money.

## 🎯 Goals

- [ ] Define the problem you're solving
- [ ] Identify your target audience
- [ ] Research competitors
- [ ] Validate market opportunity
- [ ] Assess feasibility

---

## 📋 Ideation Checklist

### 1. Problem Definition

**Ask yourself:**
- What specific problem does this solve?
- Who experiences this problem?
- How are they solving it today?
- What's frustrating about current solutions?

**Document in:** `docs/ideation/problem-statement.md`

### 2. Target Audience

**Segments to consider:**
- Age, role, industry
- Company size (for B2B)
- Technical sophistication
- Budget authority
- Geographic focus

**Create:** 2-3 user personas

### 3. Competitor Analysis

**Research:**
- Direct competitors (same solution)
- Indirect competitors (alternative solutions)
- Free alternatives (spreadsheets, manual processes)

**Matrix format:**

| Competitor | Pricing | Strengths | Weaknesses | Differentiation |
|------------|---------|-----------|------------|-----------------|
| Competitor A | $X/mo | Feature X | No Y | Focus on Z |
| Competitor B | $Y/mo | Feature Y | No X | Cheaper |

### 4. Market Validation

**Questions to answer:**
- Market size (TAM/SAM/SOM)
- Growth trend
- Barriers to entry
- Regulatory considerations

### 5. Idea Viability Score

Rate each dimension 1-5:

| Dimension | Score | Notes |
|-----------|-------|-------|
| Problem fit | /5 | How well does your solution fit? |
| Market opportunity | /5 | Size + growth |
| Competition | /5 | 5 = low competition |
| Feasibility | /5 | Can you build it? |
| Revenue potential | /5 | Will people pay? |

**Total: /25** — Below 15 = reconsider, 15-20 = promising, 20+ = strong

---

## 📁 Output Files

```
docs/
└── ideation/
    ├── problem-statement.md
    ├── target-audience.md
    ├── personas.md
    ├── competitor-analysis.md
    └── viability-score.md
```

---

## 🤖 Consult Agents

| Agent | When | Purpose |
|-------|------|---------|
| **market-analyst** | Start | Market research, competitor matrix |
| **product-director** | After research | Validation, positioning |

---

## 💰 Cost Awareness

Ideation phase is primarily **research** — most tools are free:

| Activity | Cost |
|----------|------|
| Market research | Free (public sources) |
| Competitor analysis | Free |
| User interviews | Free (if done yourself) |
| Surveys | $0-50 (Typeform free tier) |
| **Total** | **$0-50** |

---

## 🚀 Next Step

After completing ideation:

```
/software-studio planning
```

This transforms your validated idea into technical specification and architecture.

---

## ⚠️ Red Flags (Stop Here)

- No clear problem statement
- No viable competitors (means no market?)
- Problem is "nice to have" not "must have"
- Market too small (< $1M TAM for SaaS)
- Heavy regulatory barriers without expertise

---

*Phase 1 of 6 — Sequential. Don't skip to planning until ideation is complete.*

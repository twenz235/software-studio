# Decision Log

> Track all major technical and product decisions. This creates institutional memory and helps future-you understand why things are the way they are.

---

## How to Use

For each decision:
1. Create a section with date and title
2. Document the context, options considered, and final decision
3. Note who made the decision (you or your AI advisor)

---

## Decision Template

```markdown
### YYYY-MM-DD: [Title]

**Context:**
> What was the situation?

**Options considered:**
1. Option A — pros / cons
2. Option B — pros / cons
3. Option C — pros / cons

**Decision:**
> What was chosen and why?

**Consequences:**
> What's the impact (positive and negative)?

**Reversal criteria:**
> When would we reconsider this decision?
```

---

## Decisions Log

<!-- Add decisions below -->

<!--
### 2026-04-26: Use Supabase for database

**Context:**
Need a database that supports relational data, has good free tier, and integrates with auth.

**Options considered:**
1. Supabase — PostgreSQL, great free tier, built-in auth, RLS
2. Firebase — NoSQL, good for real-time, lock-in concerns
3. PlanetScale — MySQL, serverless, no RLS

**Decision:**
Supabase — Better fit for our relational data model, superior RLS for multi-tenant security.

**Consequences:**
- Need to learn PostgreSQL RLS
- Dependency on Supabase ecosystem

**Reversal criteria:**
If Supabase pricing becomes prohibitive at scale (>10K users).
-->

---

---
name: software-studio-build
description: Phase 4 — Implement your product. Project structure, coding standards, testing strategy, security review, and deployment pipeline.
parent: software-studio
phase: 4
requires: design (phase 3)
---

# Phase 4: Build

Transform designs into working software.

## 🎯 Goals

- [ ] Set up project structure
- [ ] Configure development environment
- [ ] Implement core features
- [ ] Write tests
- [ ] Conduct security review
- [ ] Deploy to staging

---

## 📋 Build Checklist

### 1. Project Setup

**Recommended Next.js structure:**

```
project/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/
│   │   ├── page.tsx
│   │   └── settings/
│   ├── api/
│   │   └── (route handlers)
│   ├── layout.tsx
│   └── page.tsx (landing)
├── components/
│   ├── ui/           (reusable UI components)
│   ├── features/    (feature-specific components)
│   └── layouts/     (layout components)
├── lib/
│   ├── supabase.ts
│   ├── auth.ts
│   └── utils.ts
├── stores/           (Zustand stores)
├── types/            (TypeScript types)
├── hooks/            (custom React hooks)
├── docs/             (architecture docs)
└── scripts/          (utility scripts)
```

**Initial setup:**
- [ ] Initialize Git repo
- [ ] Set up TypeScript
- [ ] Configure ESLint + Prettier
- [ ] Set up Pre-commit hooks
- [ ] Configure environment variables

### 2. Implementation Order

**Week 1-2: Foundation**
1. Auth (login, register, password reset)
2. Database connection
3. Basic layout (sidebar, header)
4. Environment setup

**Week 3-4: Core Feature**
1. Primary user flow (e.g., dashboard)
2. CRUD operations
3. Data fetching + caching

**Week 5: Integrations**
1. Payments (Stripe)
2. Email (Resend)
3. File storage (Supabase Storage)

**Week 6: Polish**
1. Error handling
2. Loading states
3. Responsive design
4. Performance optimization

### 3. Coding Standards

**TypeScript:**
```typescript
// Prefer interfaces for object shapes
interface User {
  id: string;
  email: string;
  name: string;
  createdAt: Date;
}

// Use type for unions
type UserRole = 'admin' | 'user' | 'guest';
```

**React:**
```tsx
// Component structure
export async function DashboardPage() {
  // Server component for data fetching
  const data = await fetchData();
  return <DashboardView data={data} />;
}

// Separate view component
function DashboardView({ data }: { data: Data }) {
  // Client interaction here
  return <div>{/* ... */}</div>;
}
```

**Database:**
```sql
-- Always include audit fields
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  name TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  deleted_at TIMESTAMPTZ  -- soft delete
);
```

### 4. Testing Strategy

**Test pyramid:**

```
        /\
       /e2e\        ← 10% (Playwright, Cypress)
      /------\
     /integrat\     ← 30% (API tests, DB tests)
    /----------\
   /  unit tests \  ← 60% (Jest, Vitest)
  /--------------\
```

**Coverage targets:**
- Unit tests: 70%+ for business logic
- Integration: Cover critical paths
- E2E: 3-5 critical user flows only

**Tools:**
| Level | Tool |
|-------|------|
| Unit | Jest, Vitest |
| Integration | Supertest, Playwright |
| E2E | Playwright, Cypress |
| Visual | Percy, Chromatic |

### 5. Security Review

**Pre-launch checklist:**

#### Authentication
- [ ] Passwords hashed (bcrypt, argon2)
- [ ] Session tokens are random, long, expiring
- [ ] 2FA available (for admin accounts)
- [ ] Rate limiting on auth endpoints

#### Authorization
- [ ] Row-level security in database
- [ ] Server-side permission checks (never trust client)
- [ ] Admin routes protected
- [ ] API endpoints validate permissions

#### Data Protection
- [ ] Sensitive data not logged
- [ ] Environment variables secured (.env not committed)
- [ ] File uploads validated (type, size, content)
- [ ] SQL injection prevention (parameterized queries)

#### Infrastructure
- [ ] HTTPS everywhere
- [ ] CORS configured
- [ ] CSP headers set
- [ ] Dependencies up-to-date

### 6. Deployment Pipeline

**GitHub Actions example:**

```yaml
name: CI/CD
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: vercel --prod
```

---

## 📁 Output Files

```
src/
├── (your source code)
├── __tests__/
│   ├── unit/
│   ├── integration/
│   └── e2e/
docs/
└── build/
    ├── security-review.md
    ├── deployment-guide.md
    └── decisions.md  (any trade-offs made during build)
```

---

## 🤖 Consult Agents

| Agent | When | Purpose |
|-------|------|---------|
| **engineering-lead** | Start | Implementation approach |
| **qa-lead** | Testing | Test strategy, coverage |
| **devops-lead** | Deployment | Pipeline, infrastructure |
| **technical-director** | Security review | Threat modeling |

---

## 🚀 Next Step

After completing build:

```
/software-studio launch
```

---

## ⚠️ Red Flags (Fix Before Launch)

- Security vulnerabilities found
- < 50% test coverage on core features
- No error boundaries (app crashes on error)
- Sensitive data in logs
- No backup/restore plan
- Hardcoded credentials

---

## ⏱️ Build Speed Tips

1. **Use shadcn/ui** or **Ant Design** — don't build UI from scratch
2. **Supabase auth** — don't build login from scratch
3. **Vercel** — one-click deploy, no Docker config needed
4. **Zustand** — simpler than Redux, sufficient for most apps
5. **Focus MVP** — ship core feature only, skip polish

---

*Phase 4 of 6 — Complete design first.*

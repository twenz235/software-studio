---
name: software-studio-design
description: Phase 3 — Design the user experience and interface. Wireframes, design system, UX review, and feedback incorporation. Uses Excalidraw for visual design.
parent: software-studio
phase: 3
requires: planning (phase 2)
---

# Phase 3: Design

Transform technical specification into user experience.

## 🎯 Goals

- [ ] Create wireframes (low-fidelity)
- [ ] Define design system (colors, typography, spacing)
- [ ] Build high-fidelity mockups (optional)
- [ ] Conduct UX review
- [ ] Finalize designs for development

---

## 📋 Design Checklist

### 1. Wireframe Phase

**Purpose:** Establish layout and information architecture before colors.

**Key screens to wireframe:**

| Screen | Priority | Notes |
|--------|----------|-------|
| Landing page | Must have | Value proposition |
| Dashboard (main) | Must have | Core product view |
| Settings | Must have | User preferences |
| Auth pages | Must have | Login, register, forgot |
| Key user flows | Should have | e.g., checkout, onboarding |

**Tools:**
- Excalidraw (recommended — supports collaboration)
- Figma (high-fidelity)
- Pen + paper (low-tech)

**Wireframe specs to define:**
- Grid system (12-column for web)
- Spacing scale (4px base: 4, 8, 12, 16, 24, 32, 48, 64)
- Responsive breakpoints (mobile-first)
- Safe areas (for mobile)

### 2. Design System

**Colors:**

| Token | Value | Usage |
|-------|-------|-------|
| Primary | #1890ff | CTAs, links, highlights |
| Secondary | #6b7280 | Supporting text |
| Success | #22c55e | Positive states |
| Warning | #f59e0b | Caution states (amber, not yellow) |
| Error | #ef4444 | Error states |
| Background | #0f0f23 | Dark mode base |
| Surface | #1a1a2e | Cards, panels |
| Text | #ffffff | Primary text |

**Typography:**

| Style | Font | Size | Weight |
|-------|------|------|--------|
| H1 | Inter | 32px | 700 |
| H2 | Inter | 24px | 600 |
| H3 | Inter | 18px | 600 |
| Body | Inter | 14px | 400 |
| Caption | Inter | 12px | 400 |

**Spacing:**

```
4px  = space-1  (tight)
8px  = space-2  (compact)
16px = space-4  (normal)
24px = space-6  (comfortable)
32px = space-8  (spacious)
48px = space-12 (section)
```

**Components to define:**
- Button states (default, hover, active, disabled)
- Input fields (focus, error, disabled)
- Cards (elevated, flat)
- Alerts (success, warning, error, info)
- Navigation patterns

### 3. UX Review

**Review checklist:**

#### P1: Accessibility & Safety
- [ ] Color contrast meets WCAG 2.1 AA (4.5:1 for text)
- [ ] All interactive elements keyboard-accessible
- [ ] Focus states visible
- [ ] Error messages clear and actionable

#### P2: Interaction & Navigation
- [ ] Clear call-to-action buttons
- [ ] Navigation consistent across pages
- [ ] Loading states for async operations
- [ ] Empty states designed (not blank screens)
- [ ] Error states designed (not just "error")

#### P3: Layout & Polish
- [ ] Information hierarchy clear
- [ ] Responsive design works on target devices
- [ ] Typography readable at distance (factory floor = large text)
- [ ] Touch targets ≥ 44px (mobile)

### 4. Dark Mode (Recommended)

**For industrial/SaaS products:**

```css
/* Background layers */
--bg-base: #0f0f23;
--bg-surface: #1a1a2e;
--bg-elevated: #252542;

/* Text */
--text-primary: #ffffff;
--text-secondary: rgba(255, 255, 255, 0.65);
--text-muted: rgba(255, 255, 255, 0.45);

/* Accents */
--accent-primary: #1890ff;
--accent-success: #22c55e;
--accent-warning: #f59e0b;  /* Amber, not yellow */
--accent-error: #ef4444;
```

---

## 📁 Output Files

```
docs/
└── design/
    ├── wireframes/
    │   ├── home.excalidraw
    │   ├── dashboard.excalidraw
    │   └── ...
    ├── design-system.md
    ├── ux-review.md
    └── final-designs/
        └── (high-fidelity mockups if created)
```

---

## 🤖 Consult Agents

| Agent | When | Purpose |
|-------|------|---------|
| **ux-lead** | Start | Layout, flow, component design |
| **product-director** | After wireframes | Business logic review |

---

## 🎨 Design Principles

1. **Mobile-first** for consumer apps, **desktop-first** for B2B/industrial
2. **Dark mode default** for industrial/operations products
3. **High contrast** for safety-critical applications
4. **Large touch targets** for factory floor / hands-busy scenarios
5. **Consistent patterns** — same solution for same problem

---

## 🚀 Next Step

After completing design:

```
/software-studio build
```

---

## ⚠️ Red Flags (Reconsider)

- > 7 clicks to reach core action
- No clear visual hierarchy
- Inconsistent patterns across screens
- Critical path not obvious
- Forms too long (> 5 fields in a row)

---

## 📊 UX Score Reference

| Score | Interpretation |
|-------|----------------|
| 9-10 | Production-ready |
| 7-8 | Minor tweaks needed |
| 5-6 | Significant usability issues |
| < 5 | Reconsider core flow |

---

*Phase 3 of 6 — Complete planning first.*

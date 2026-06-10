# Light Theme Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the dark "Dark Executive" palette with a bright white/light-gray theme and swap the accent color from blue to green.

**Architecture:** All color values live as CSS custom properties in `frontend/src/index.css`. No component files use hardcoded colors — they all reference `var(--token-name)`. The entire theme swap is a single-file edit. After applying, visually verify in the browser.

**Tech Stack:** CSS custom properties, Vite dev server (already running on http://localhost:5173)

---

### Task 1: Update background, text, and border tokens

**Files:**
- Modify: `frontend/src/index.css:3-53`

- [ ] **Step 1: Update the comment and core background/text/border tokens**

In `frontend/src/index.css`, replace:

```css
/* ── Design tokens (Dark Executive) ───────── */
:root {
  /* Core dark palette */
  --bg-base:        #0f172a;
  --bg-card:        #1e293b;
  --bg-hover:       #263348;
  --text-primary:   #f8fafc;
  --accent:         #3b82f6;
  --accent-hover:   #2563eb;
  --danger:         #f87171;
  --warning:        #fb923c;
  --success:        #4ade80;
  --border:         #2d3f55;
  --text-muted:     #64748b;
  --text-faint:     #94a3b8;
```

With:

```css
/* ── Design tokens (Light) ─────────────────── */
:root {
  /* Core light palette */
  --bg-base:        #ffffff;
  --bg-card:        #f0f2f5;
  --bg-hover:       #e8edf2;
  --text-primary:   #111827;
  --accent:         #16a34a;
  --accent-hover:   #15803d;
  --danger:         #f87171;
  --warning:        #fb923c;
  --success:        #4ade80;
  --border:         #d1d5db;
  --text-muted:     #6b7280;
  --text-faint:     #9ca3af;
```

- [ ] **Step 2: Update accent-subtle and backwards-compat aliases**

Still in `frontend/src/index.css`, replace:

```css
  /* Subtle tints (for badges) */
  --accent-subtle:  rgba(59,130,246,0.14);
  --danger-subtle:  rgba(248,113,113,0.14);
  --success-subtle: rgba(74,222,128,0.14);
  --warning-subtle: rgba(251,146,60,0.14);
  --info:           #38bdf8;
  --info-subtle:    rgba(56,189,248,0.14);

  /* Backwards-compat aliases (existing pages use these) */
  --bg:             #0f172a;
  --white:          #1e293b;
  --text:           #f8fafc;
  --border-mid:     #3d5170;
  --sky:            #3b82f6;
  --sky-hover:      #2563eb;
  --amber:          #fb923c;
  --amber-hover:    #ea7c1a;
  --amber-subtle:   rgba(251,146,60,0.14);
  --green:          #4ade80;
  --green-hover:    #22c55e;
  --green-light:    #86efac;
  --green-subtle:   rgba(74,222,128,0.14);
  --navy:           var(--text-primary);
  --forest:         var(--text-primary);
  --cream:          #1e293b;
  --accent-light:   #60a5fa;
```

With:

```css
  /* Subtle tints (for badges) */
  --accent-subtle:  rgba(22,163,74,0.12);
  --danger-subtle:  rgba(248,113,113,0.14);
  --success-subtle: rgba(74,222,128,0.14);
  --warning-subtle: rgba(251,146,60,0.14);
  --info:           #38bdf8;
  --info-subtle:    rgba(56,189,248,0.14);

  /* Backwards-compat aliases (existing pages use these) */
  --bg:             #ffffff;
  --white:          #f0f2f5;
  --text:           #111827;
  --border-mid:     #9ca3af;
  --sky:            #16a34a;
  --sky-hover:      #15803d;
  --amber:          #fb923c;
  --amber-hover:    #ea7c1a;
  --amber-subtle:   rgba(251,146,60,0.14);
  --green:          #4ade80;
  --green-hover:    #22c55e;
  --green-light:    #86efac;
  --green-subtle:   rgba(74,222,128,0.14);
  --navy:           var(--text-primary);
  --forest:         var(--text-primary);
  --cream:          #f0f2f5;
  --accent-light:   #4ade80;
```

- [ ] **Step 3: Update shadow tokens**

Replace:

```css
  --shadow-xs: 0 1px 3px rgba(0,0,0,0.3);
  --shadow-sm: 0 2px 8px rgba(0,0,0,0.35);
  --shadow:    0 4px 16px rgba(0,0,0,0.40);
  --shadow-lg: 0 12px 40px rgba(0,0,0,0.45);
  --shadow-modal: 0 24px 64px rgba(0,0,0,0.55);
```

With:

```css
  --shadow-xs: 0 1px 3px rgba(0,0,0,0.08);
  --shadow-sm: 0 2px 8px rgba(0,0,0,0.10);
  --shadow:    0 4px 16px rgba(0,0,0,0.12);
  --shadow-lg: 0 12px 40px rgba(0,0,0,0.14);
  --shadow-modal: 0 24px 64px rgba(0,0,0,0.18);
```

- [ ] **Step 4: Fix table row divider (invisible on white background)**

Find the `.sap-table tbody td` rule. Replace:

```css
  border-bottom: 1px solid rgba(255,255,255,0.05);
```

With:

```css
  border-bottom: 1px solid rgba(0,0,0,0.06);
```

- [ ] **Step 5: Commit**

```bash
git add frontend/src/index.css
git commit -m "feat: switch to light theme with green accent"
```

---

### Task 2: Browser verification

**Files:** None — visual spot-check only.

- [ ] **Step 1: Open the app**

Navigate to http://localhost:5173 (Vite dev server must be running — if not, run `cd frontend && npm run dev`).

- [ ] **Step 2: Check the Dashboard page**

Go to `/dashboard`. Verify:
- Background is white, not dark navy
- Cards have a light gray (`#f0f2f5`) background with visible borders
- Text is dark (`#111827`), easy to read
- Accent elements (buttons, active nav link, chart colors) show green, not blue

- [ ] **Step 3: Check the sidebar**

Verify:
- Sidebar background is `#f0f2f5` (light gray, slightly distinct from white content area)
- Nav links are readable dark text
- Active nav link has a green left border and green text

- [ ] **Step 4: Check a table page (e.g. Products)**

Go to `/products`. Verify:
- Table header row has light gray background
- Table row dividers are visible (subtle gray lines, not invisible)
- Row hover shows a slightly darker gray (`#e8edf2`)
- Badges (status pills) are still readable

- [ ] **Step 5: Check a modal (e.g. add a product)**

Open any add/edit modal. Verify:
- Modal background is light gray (`#f0f2f5`), not dark
- Input fields have white backgrounds and gray borders
- Primary button is green

- [ ] **Step 6: If any element still appears dark**

It has a hardcoded color that bypassed the token system. Find it by inspecting in DevTools, locate the hardcoded value in the relevant `.jsx` file, and replace it with the appropriate `var(--token)`.

- [ ] **Step 7: Commit any hardcoded-color fixes**

```bash
git add frontend/src/pages/<affected-file>.jsx
git commit -m "fix: replace hardcoded dark colors with theme tokens"
```

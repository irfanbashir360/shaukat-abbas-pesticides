# Light Theme Redesign

**Date:** 2026-06-10
**Status:** Approved

## Goal

Switch the app from the current "Dark Executive" palette to a bright, white-based light theme that is easy to read. The accent color changes from blue to green.

## Approach

Edit only `frontend/src/index.css` — swap CSS custom property values in the `:root` block. All components already reference design tokens (`var(--bg-base)`, etc.), so no component files need to change. After the swap, do a quick browser spot-check for any hardcoded dark colors that bypassed the token system.

## Token Changes

### Backgrounds

| Token | Old | New |
|---|---|---|
| `--bg-base` | `#0f172a` | `#ffffff` |
| `--bg-card` | `#1e293b` | `#f0f2f5` |
| `--bg-hover` | `#263348` | `#e8edf2` |
| `--bg` | `#0f172a` | `#ffffff` |
| `--white` | `#1e293b` | `#f0f2f5` |
| `--cream` | `#1e293b` | `#f0f2f5` |

### Text

| Token | Old | New |
|---|---|---|
| `--text-primary` | `#f8fafc` | `#111827` |
| `--text-muted` | `#64748b` | `#6b7280` |
| `--text-faint` | `#94a3b8` | `#9ca3af` |
| `--text` | `#f8fafc` | `#111827` |
| `--navy` | `var(--text-primary)` | unchanged (already an alias) |
| `--forest` | `var(--text-primary)` | unchanged (already an alias) |

### Accent (blue → green)

| Token | Old | New |
|---|---|---|
| `--accent` | `#3b82f6` | `#16a34a` |
| `--accent-hover` | `#2563eb` | `#15803d` |
| `--accent-light` | `#60a5fa` | `#4ade80` |
| `--accent-subtle` | `rgba(59,130,246,0.14)` | `rgba(22,163,74,0.12)` |
| `--sky` | `#3b82f6` | `#16a34a` |
| `--sky-hover` | `#2563eb` | `#15803d` |

### Borders

| Token | Old | New |
|---|---|---|
| `--border` | `#2d3f55` | `#d1d5db` |
| `--border-mid` | `#3d5170` | `#9ca3af` |

### Shadows (lightened for white background)

| Token | Old | New |
|---|---|---|
| `--shadow-xs` | `0 1px 3px rgba(0,0,0,0.3)` | `0 1px 3px rgba(0,0,0,0.08)` |
| `--shadow-sm` | `0 2px 8px rgba(0,0,0,0.35)` | `0 2px 8px rgba(0,0,0,0.10)` |
| `--shadow` | `0 4px 16px rgba(0,0,0,0.40)` | `0 4px 16px rgba(0,0,0,0.12)` |
| `--shadow-lg` | `0 12px 40px rgba(0,0,0,0.45)` | `0 12px 40px rgba(0,0,0,0.14)` |
| `--shadow-modal` | `0 24px 64px rgba(0,0,0,0.55)` | `0 24px 64px rgba(0,0,0,0.18)` |

### Table row divider

The `sap-table tbody td` border uses `rgba(255,255,255,0.05)` — nearly invisible on white. Change to `rgba(0,0,0,0.06)`.

### Unchanged tokens

- Status colors (`--success`, `--danger`, `--warning`, `--info` and their `*-subtle` variants) — all read fine on white, no change needed.
- `--amber`, `--amber-hover`, `--amber-subtle`, `--green`, `--green-hover`, `--green-light`, `--green-subtle` — unchanged.
- Border radii (`--r-*`) — unchanged.

## Files Changed

- `frontend/src/index.css` — only file that needs editing.

## Verification

After applying changes, open the app in a browser and spot-check:
- Dashboard, Products, Sales pages for any lingering dark backgrounds
- Sidebar and nav links
- Modals and buttons
- Table rows and badges

# HTML Component Library

Copy-paste HTML snippets for building report sections. All classes defined in `assets/report-template.html`.

## Table of Contents

1. [Cover Page](#cover-page)
2. [Section Headers](#section-headers)
3. [KPI Row](#kpi-row)
4. [Stat Cards](#stat-cards)
5. [Progress Bars](#progress-bars)
6. [Tables](#tables)
7. [Feature Cards](#feature-cards)
8. [Checkmark Lists](#checkmark-lists)
9. [Screenshots](#screenshots)
10. [Bar Charts](#bar-charts)
11. [Mini Stat Boxes](#mini-stat-boxes)
12. [Numbered Layers](#numbered-layers)
13. [Callout Boxes](#callout-boxes)
14. [Timeline](#timeline)
15. [Comparison Cards](#comparison-cards)
16. [Donut Charts](#donut-charts)
17. [Badges](#badges)
18. [Multi-Column Layouts](#multi-column-layouts)
19. [Back Cover](#back-cover)
20. [Color Palette](#color-palette)

---

## Cover Page

Dark gradient with radial glow accents, centered branding:

```html
<div class="cover">
  <div class="cover-logo">COMPANY NAME</div>
  <h1>Engineering Progress Report</h1>
  <p class="cover-sub">Tagline or project description</p>
  <div class="cover-divider"></div>
  <div class="cover-meta">
    <b>Date:</b> February 16, 2026<br/>
    <b>Author:</b> Name<br/>
    <b>Version:</b> 1.0.0
  </div>
  <div class="cover-badge">v1.0 — Phase 3 Complete</div>
</div>
```

Radial gradient orbs are rendered via `::before` and `::after` pseudo-elements. The `cover-divider` is a 48px cyan line.

## Section Headers

Accent-bordered header with subtitle — use at the start of each major section:

```html
<div class="section-header">
  <h2>1. Executive Summary</h2>
  <p>High-level overview of project progress and key achievements.</p>
</div>
```

Alternative: plain h2 (without the box) works too — the template styles both.

## KPI Row

Hero numbers in a connected strip — ideal for executive summaries:

```html
<div class="kpi-row">
  <div class="kpi-item">
    <div class="kpi-value">23,790</div>
    <div class="kpi-label">Lines of Code</div>
  </div>
  <div class="kpi-item">
    <div class="kpi-value">184</div>
    <div class="kpi-label">Source Files</div>
  </div>
  <div class="kpi-item">
    <div class="kpi-value">22</div>
    <div class="kpi-label">Database Tables</div>
  </div>
  <div class="kpi-item">
    <div class="kpi-value">110</div>
    <div class="kpi-label">Automated Tests</div>
    <div class="kpi-delta kpi-up">+37 this phase</div>
  </div>
</div>
```

Add `kpi-delta` with `kpi-up` (green) or `kpi-down` (red) for change indicators.

## Stat Cards

Individual cards with colored top border — use when cards need spacing between them:

```html
<div class="stat-row">
  <div class="stat-card">
    <div class="stat-value">~94</div>
    <div class="stat-label">API Endpoints</div>
  </div>
  <div class="stat-card stat-card-accent">
    <div class="stat-value">3</div>
    <div class="stat-label">Cloud Connectors</div>
  </div>
  <div class="stat-card stat-card-warn">
    <div class="stat-value">5</div>
    <div class="stat-label">Background Jobs</div>
  </div>
  <div class="stat-card stat-card-danger">
    <div class="stat-value">0</div>
    <div class="stat-label">Critical Bugs</div>
  </div>
</div>
```

Variants: default (sky top border), `stat-card-accent` (green), `stat-card-warn` (amber), `stat-card-danger` (red).

## Progress Bars

Phase completion tracker:

```html
<div class="phase-row">
  <div class="phase-label">Phase 1</div>
  <div class="phase-bar"><div class="progress-track"><div class="pf-complete" style="width:100%"></div></div></div>
  <div class="phase-pct" style="color:#10b981">100%</div>
</div>
<div class="phase-row">
  <div class="phase-label">Phase 2</div>
  <div class="phase-bar"><div class="progress-track"><div class="pf-active" style="width:75%"></div></div></div>
  <div class="phase-pct" style="color:#0ea5e9">75%</div>
</div>
<div class="phase-row">
  <div class="phase-label">Phase 3</div>
  <div class="phase-bar"><div class="progress-track"><div class="pf-active" style="width:0%"></div></div></div>
  <div class="phase-pct" style="color:#94a3b8">0%</div>
</div>
```

Fill classes: `pf-complete` (green), `pf-active` (sky), `pf-warn` (amber).

## Tables

Dark-header enterprise table:

```html
<table>
  <thead><tr><th>Component</th><th>Technology</th><th>Runtime</th><th>Purpose</th></tr></thead>
  <tbody>
    <tr><td><strong>Agent</strong></td><td>Rust (hyper, tokio, rustls)</td><td>Native binary</td><td>On-device proxy</td></tr>
    <tr><td><strong>API</strong></td><td>Hono, Drizzle ORM, Zod</td><td>Bun</td><td>Backend server</td></tr>
    <tr><td><strong>Dashboard</strong></td><td>Next.js 16, Tailwind 4</td><td>Node 22</td><td>Admin console</td></tr>
  </tbody>
</table>
```

For lighter headers, add class `table-light` to the table element.

## Feature Cards

2-column grid with icon, description, and mini-metrics:

```html
<div class="card-grid">
  <div class="feature-card">
    <div class="feature-icon" style="background:#fee2e2;color:#dc2626;">&#9888;</div>
    <div class="feature-title">Data Loss Prevention</div>
    <div class="feature-desc">Inline content inspection at the proxy layer with regex, keyword, and built-in pattern matching.</div>
    <div class="feature-metrics">
      <div class="fm"><b>7</b>Detectors</div>
      <div class="fm"><b>5</b>Rule types</div>
      <div class="fm"><b>3</b>Actions</div>
    </div>
  </div>
</div>
```

Icon color combos:
- Red: `background:#fee2e2;color:#dc2626;` — alerts, DLP, security
- Orange: `background:#ffedd5;color:#ea580c;` — threats, warnings
- Purple: `background:#ede9fe;color:#7c3aed;` — analytics, UEBA
- Blue: `background:#dbeafe;color:#2563eb;` — cloud, files
- Cyan: `background:#cffafe;color:#0891b2;` — integrations, API
- Green: `background:#dcfce7;color:#16a34a;` — settings, policies, success

HTML entities: `&#9888;` warning, `&#9733;` star, `&#9684;` circle, `&#9729;` cloud, `&#9741;` link, `&#9881;` gear, `&#128274;` lock, `&#9889;` lightning

## Checkmark Lists

```html
<ul class="check">
  <li>Per-device EC P-256 CA generation</li>
  <li>Dynamic TLS certificate issuance</li>
  <li>HTTP/HTTPS proxy with interception</li>
</ul>
```

## Screenshots

Full-width with rounded border and italic caption:

```html
<div class="screenshot-container">
  <img src="screenshots/overview.png" alt="Overview Dashboard"/>
  <p class="caption">Overview — Real-time device status, traffic statistics, and system health</p>
</div>
```

Place 1-2 screenshots per page. Add `class="mt-24"` between two on the same page.

## Bar Charts

Horizontal bars with proportional widths:

```html
<div class="bar-chart">
  <div class="bar-row">
    <div class="bar-label">Dashboard</div>
    <div class="bar-track">
      <div class="bar-fill" style="width:100%;background:#3b82f6;"></div>
      <div class="bar-val">10,356</div>
    </div>
  </div>
  <div class="bar-row">
    <div class="bar-label">API</div>
    <div class="bar-track">
      <div class="bar-fill" style="width:58%;background:#0ea5e9;"></div>
      <div class="bar-val">6,052</div>
    </div>
  </div>
  <div class="bar-row">
    <div class="bar-label">Agent</div>
    <div class="bar-track">
      <div class="bar-fill" style="width:47%;background:#f97316;"></div>
      <div class="bar-val">4,918</div>
    </div>
  </div>
</div>
```

Set largest bar to `width:100%`, scale others proportionally. Colors: `#3b82f6` blue, `#0ea5e9` sky, `#f97316` orange, `#8b5cf6` purple, `#10b981` green, `#ef4444` red.

## Mini Stat Boxes

Equal-width boxes for category breakdowns:

```html
<div class="mini-stat">
  <div class="mini-box"><b>18,872</b><span>TypeScript (79%)</span></div>
  <div class="mini-box"><b>4,918</b><span>Rust (21%)</span></div>
  <div class="mini-box"><b>23,790</b><span>Total Lines</span></div>
</div>
```

Add colored left border: `style="border-left:3px solid #10b981;"`.

## Numbered Layers

Security architecture or process steps:

```html
<div class="layer-card">
  <div class="layer-num">1</div>
  <div>
    <div class="layer-title">Transport Security</div>
    <div class="layer-desc">TLS 1.3 enforced by rustls. Per-device EC P-256 root CA with dynamic leaf cert issuance.</div>
  </div>
</div>
<div class="layer-card">
  <div class="layer-num">2</div>
  <div>
    <div class="layer-title">Authentication</div>
    <div class="layer-desc">JWT sessions for users, X-Device-Token for agents, OIDC for SSO.</div>
  </div>
</div>
```

## Callout Boxes

Highlighted information with accent border:

```html
<div class="callout">
  <div class="callout-title">Key Achievement</div>
  <p>Delivered 3 complete phases in 11 days, from zero to a production-grade security platform with 23,790 lines of code across Rust and TypeScript.</p>
</div>
```

## Timeline

Vertical timeline for milestones or sprint history:

```html
<div class="timeline">
  <div class="timeline-item done">
    <div class="timeline-date">Feb 5, 2026</div>
    <div class="timeline-title">Phase 1 — Core Infrastructure</div>
    <div class="timeline-desc">Proxy, device management, admin dashboard</div>
  </div>
  <div class="timeline-item done">
    <div class="timeline-date">Feb 10, 2026</div>
    <div class="timeline-title">Phase 2 — Policy Engine & CASB</div>
    <div class="timeline-desc">SSO, OAuth monitoring, risk scoring, analytics</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Feb 16, 2026</div>
    <div class="timeline-title">Phase 3 — Advanced Security</div>
    <div class="timeline-desc">DLP, threats, UEBA, cloud file governance</div>
  </div>
  <div class="timeline-item pending">
    <div class="timeline-date">Planned</div>
    <div class="timeline-title">Phase 4 — AI-Powered DLP</div>
    <div class="timeline-desc">Semantic classification, compliance templates</div>
  </div>
</div>
```

States: default (sky dot), `done` (green dot), `pending` (grey dot).

## Comparison Cards

Before/after or option comparison:

```html
<div class="compare-row">
  <div class="compare-card compare-before">
    <div class="compare-header">Before (Phase 2)</div>
    <div class="compare-body">
      <p><b>11</b> database tables</p>
      <p><b>0</b> DLP rules</p>
      <p><b>0</b> threat feeds</p>
    </div>
  </div>
  <div class="compare-card compare-after">
    <div class="compare-header">After (Phase 3)</div>
    <div class="compare-body">
      <p><b>22</b> database tables</p>
      <p><b>7</b> built-in DLP detectors</p>
      <p><b>4</b> threat feed types</p>
    </div>
  </div>
</div>
```

## Donut Charts

CSS conic-gradient donut (set percentages inline):

```html
<div class="donut-container">
  <div class="donut" style="background:conic-gradient(#3b82f6 0% 79%, #f97316 79% 100%);padding:12px;">
    <div style="width:100%;height:100%;border-radius:50%;background:#fff;display:flex;align-items:center;justify-content:center;">
      <div class="donut-center">79%</div>
    </div>
  </div>
  <div class="donut-legend">
    <b style="color:#3b82f6;">&#9632;</b> TypeScript — 18,872 lines (79%)<br/>
    <b style="color:#f97316;">&#9632;</b> Rust — 4,918 lines (21%)
  </div>
</div>
```

## Badges

```html
<span class="badge badge-green">COMPLETE</span>
<span class="badge badge-cyan">IN PROGRESS</span>
<span class="badge badge-blue">P2</span>
<span class="badge badge-orange">WARNING</span>
<span class="badge badge-red">CRITICAL</span>
<span class="badge badge-grey">PLANNED</span>
<span class="badge badge-dark">v0.3.0</span>
```

## Multi-Column Layouts

Two columns:
```html
<div class="two-col">
  <div><!-- left --></div>
  <div><!-- right --></div>
</div>
```

Three columns:
```html
<div class="three-col">
  <div><!-- col 1 --></div>
  <div><!-- col 2 --></div>
  <div><!-- col 3 --></div>
</div>
```

## Back Cover

Matching dark gradient with branding:

```html
<div class="page-break back-cover">
  <div style="position:relative;z-index:1;margin-bottom:40px;">
    <div style="font-size:12pt;font-weight:800;letter-spacing:0.3em;color:#0ea5e9;text-transform:uppercase;">Company Name</div>
    <div style="width:48px;height:2px;background:#0ea5e9;margin:18px auto;border-radius:1px;"></div>
    <div style="font-size:11pt;color:#94a3b8;margin-top:14px;font-weight:400;">Tagline here.</div>
  </div>
  <div style="position:relative;z-index:1;font-size:9pt;color:#64748b;line-height:2.4;">
    <b style="color:#cbd5e1;">Prepared by:</b> Name<br/>
    <b style="color:#cbd5e1;">Date:</b> February 16, 2026<br/>
    <b style="color:#cbd5e1;">Version:</b> 1.0.0
  </div>
  <div style="position:relative;z-index:1;margin-top:44px;padding:14px 24px;background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:10px;max-width:380px;">
    <div style="font-size:7.5pt;color:#475569;text-align:center;line-height:1.6;">This document contains confidential and proprietary information. Distribution is restricted to authorized stakeholders only.</div>
  </div>
</div>
```

## Color Palette

### Primary Palette (replace to match project branding)
| Role | Hex | Usage |
|------|-----|-------|
| Primary | `#0ea5e9` | Headings, accents, borders, progress fills |
| Dark | `#0c4a6e` | Cover bg, table headers, layer numbers |
| Text | `#0f172a` | Headings, stat values, bold text |
| Body | `#475569` | Paragraph text, descriptions |
| Muted | `#94a3b8` | Captions, metadata, footer text |
| Surface | `#f1f5f9` | Table alt-rows, track backgrounds |

### Semantic Colors
| Color | Hex | Usage |
|-------|-----|-------|
| Green | `#10b981` | Complete, passing, checkmarks |
| Amber | `#f59e0b` | Warning, in-progress |
| Red | `#ef4444` | Critical, danger, blocked |
| Blue | `#3b82f6` | Charts, TypeScript, info |
| Purple | `#8b5cf6` | Analytics, UEBA |
| Orange | `#f97316` | Threats, Rust, charts |

### Page Structure
| Element | Rule |
|---------|------|
| Page break | `<div class="page-break">` |
| Avoid break | `<div class="avoid-break">` |
| Footer left | Company name (set in `@page @bottom-left`) |
| Footer right | "Page N" (auto via `counter(page)`) |
| Cover | No footer (`:first` page rule) |

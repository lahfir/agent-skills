# HTML Component Library for Progress Reports

Copy-paste HTML snippets for building report sections. All classes are defined in the CSS template at `assets/report-template.html`.

## Table of Contents

1. [Cover Page](#cover-page)
2. [Stat Cards](#stat-cards)
3. [Progress Bars](#progress-bars)
4. [Tables](#tables)
5. [Feature Cards](#feature-cards)
6. [Checkmark Lists](#checkmark-lists)
7. [Screenshots](#screenshots)
8. [Bar Charts](#bar-charts)
9. [Mini Stat Boxes](#mini-stat-boxes)
10. [Security Layers](#security-layers)
11. [Badges](#badges)
12. [Two-Column Layout](#two-column-layout)
13. [Back Cover](#back-cover)
14. [Page Breaks](#page-breaks)

---

## Cover Page

```html
<div class="cover">
  <div class="cover-logo">COMPANY NAME</div>
  <h1>Report Title</h1>
  <p class="cover-sub">Subtitle or tagline</p>
  <div class="cover-line"></div>
  <div class="cover-meta">
    <b>Date:</b> February 16, 2026<br/>
    <b>Author:</b> Name<br/>
    <b>Branch:</b> feat/current-branch
  </div>
  <div class="cover-badge">Version v1.0 — Milestone Name</div>
</div>
```

The cover uses a dark gradient background with cyan accents. The `cover-line` is a small cyan divider. The `cover-badge` is a pill-shaped label.

## Stat Cards

Row of 4 stat cards with a cyan left border accent:

```html
<div class="stat-row">
  <div class="stat-card">
    <div class="stat-value">23,790</div>
    <div class="stat-label">Lines of Code</div>
  </div>
  <div class="stat-card">
    <div class="stat-value">184</div>
    <div class="stat-label">Source Files</div>
  </div>
  <div class="stat-card">
    <div class="stat-value">22</div>
    <div class="stat-label">Database Tables</div>
  </div>
  <div class="stat-card">
    <div class="stat-value">11 days</div>
    <div class="stat-label">Development Time</div>
  </div>
</div>
```

Stack multiple `.stat-row` divs for 2 rows of 4 (8 total metrics).

## Progress Bars

Phase completion with colored fill bars and percentage labels:

```html
<div class="phase-row">
  <div class="phase-label">Phase 1</div>
  <div class="phase-bar">
    <div class="progress-track">
      <div class="pf-green" style="width:100%"></div>
    </div>
  </div>
  <div class="phase-pct" style="color:#10b981">100%</div>
</div>
<div class="phase-row">
  <div class="phase-label">Phase 2</div>
  <div class="phase-bar">
    <div class="progress-track">
      <div class="pf-cyan" style="width:60%"></div>
    </div>
  </div>
  <div class="phase-pct" style="color:#0ea5e9">60%</div>
</div>
<div class="phase-row">
  <div class="phase-label">Phase 3</div>
  <div class="phase-bar">
    <div class="progress-track">
      <div class="pf-cyan" style="width:0%"></div>
    </div>
  </div>
  <div class="phase-pct" style="color:#94a3b8">0%</div>
</div>
```

Colors: `pf-green` (#10b981) for complete, `pf-cyan` (#0ea5e9) for in-progress. Grey text for 0%.

## Tables

Standard data table with header row:

```html
<table>
  <thead>
    <tr><th>Component</th><th>Technology</th><th>Runtime</th><th>Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>Agent</strong></td><td>Rust</td><td>Native</td><td>On-device proxy</td></tr>
    <tr><td><strong>API</strong></td><td>Hono</td><td>Bun</td><td>Backend server</td></tr>
  </tbody>
</table>
```

Tables auto-break at page boundaries. Add `page-break-inside: avoid` inline if they must stay together.

## Feature Cards

2x3 grid of feature cards with icon, title, description, and mini-metrics:

```html
<div class="card-grid">
  <div class="feature-card">
    <div class="feature-icon" style="background:#fee2e2;color:#dc2626;">&#9888;</div>
    <div class="feature-title">Feature Name</div>
    <div class="feature-desc">Short description of what this feature does and why it matters.</div>
    <div class="feature-metrics">
      <div class="fm"><b>7</b>Detectors</div>
      <div class="fm"><b>3</b>Actions</div>
      <div class="fm"><b>O(1)</b>Lookup</div>
    </div>
  </div>
  <!-- repeat for each feature -->
</div>
```

Icon color combos (background;color):
- Red: `#fee2e2;#dc2626` (alerts, DLP)
- Orange: `#ffedd5;#ea580c` (threats)
- Purple: `#ede9fe;#7c3aed` (analytics, UEBA)
- Blue: `#dbeafe;#2563eb` (cloud, files)
- Cyan: `#cffafe;#0891b2` (integrations)
- Green: `#dcfce7;#16a34a` (settings, policies)

HTML entities for icons: `&#9888;` (warning), `&#9733;` (star), `&#9684;` (circle), `&#9729;` (cloud), `&#9741;` (link), `&#9881;` (gear)

## Checkmark Lists

Green checkmark bullet list:

```html
<ul class="check">
  <li>Feature one description</li>
  <li>Feature two description</li>
  <li>Feature three description</li>
</ul>
```

## Screenshots

Full-width screenshot with caption:

```html
<div class="screenshot-container">
  <img src="screenshots/overview.png" alt="Overview"/>
  <p class="caption">Overview — Real-time device status and traffic statistics</p>
</div>
```

Place 1-2 screenshots per page. Add `style="margin-top:20px;"` between two on the same page.

## Bar Charts

Horizontal bar chart for LOC breakdown or similar:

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
</div>
```

Set the largest bar to `width:100%` and scale others proportionally.

Bar colors: `#3b82f6` (blue), `#0ea5e9` (sky), `#f97316` (orange), `#8b5cf6` (purple), `#10b981` (green).

## Mini Stat Boxes

Three equal-width boxes for category totals:

```html
<div class="mini-stat">
  <div class="mini-box"><b>18,872</b><span>TypeScript (79%)</span></div>
  <div class="mini-box"><b>4,918</b><span>Rust (21%)</span></div>
  <div class="mini-box"><b>23,790</b><span>Total Lines</span></div>
</div>
```

Add a colored left border for visual grouping:

```html
<div class="mini-box" style="border-left:3px solid #10b981;"><b>8</b><span>Phase 1</span></div>
```

## Security Layers

Numbered security layer cards:

```html
<div class="sec-layer">
  <div class="sec-num">1</div>
  <div>
    <div class="sec-title">Transport Security</div>
    <div class="sec-desc">TLS 1.3 enforced by rustls with dynamic cert issuance.</div>
  </div>
</div>
<div class="sec-layer">
  <div class="sec-num">2</div>
  <div>
    <div class="sec-title">Authentication</div>
    <div class="sec-desc">JWT sessions for users, device tokens for agents.</div>
  </div>
</div>
```

## Badges

Inline colored pills for status/phase labels:

```html
<span class="badge badge-green">COMPLETE</span>
<span class="badge badge-cyan">IN PROGRESS</span>
<span class="badge badge-blue">P2</span>
<span class="badge badge-grey">PLANNED</span>
```

Colors: green (#dcfce7/#166534), cyan (#cffafe/#155e75), blue (#dbeafe/#1e40af), grey (#f1f5f9/#64748b).

## Two-Column Layout

Side-by-side content:

```html
<div class="two-col">
  <div>
    <h3>Left Column</h3>
    <ul class="check">
      <li>Item one</li>
      <li>Item two</li>
    </ul>
  </div>
  <div>
    <h3>Right Column</h3>
    <ul class="check">
      <li>Item one</li>
      <li>Item two</li>
    </ul>
  </div>
</div>
```

## Back Cover

Dark background with centered branding:

```html
<div class="page-break back-cover">
  <div style="margin-bottom:40px;">
    <div style="font-size:14pt;font-weight:700;letter-spacing:0.2em;color:#06b6d4;text-transform:uppercase;">Company Name</div>
    <div style="width:60px;height:3px;background:#06b6d4;margin:16px auto;border-radius:2px;"></div>
    <div style="font-size:12pt;color:#94a3b8;margin-top:12px;">Tagline here.</div>
  </div>
  <div style="font-size:10pt;color:#94a3b8;line-height:2.2;">
    <b style="color:#cbd5e1;">Prepared by:</b> Name<br/>
    <b style="color:#cbd5e1;">Date:</b> February 16, 2026<br/>
    <b style="color:#cbd5e1;">Version:</b> 1.0
  </div>
  <div style="margin-top:40px;padding:16px 24px;background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);border-radius:8px;max-width:400px;">
    <div style="font-size:8pt;color:#64748b;text-align:center;">Confidential and proprietary. Distribution restricted to authorized stakeholders only.</div>
  </div>
</div>
```

## Page Breaks

Force a new page before a section:

```html
<div class="page-break">
  <h2>Section Title</h2>
  <!-- section content -->
</div>
```

Prevent breaking inside an element:

```html
<div class="avoid-break">
  <!-- content that must stay together -->
</div>
```

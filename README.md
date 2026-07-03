# QualiTrack — Système de Gestion Qualité

A web-based **Quality Management System (QMS)** built as a Progressive Web App (PWA). It centralizes audit conduction, non-conformity reporting, corrective action tracking, and performance dashboards for two companies: **Baltimar** and **Revey**.

---

## Overview

QualiTrack lets authorized users:

- Conduct structured quality audits zone by zone and export results as PDF or Excel
- Report non-conformities with photos, assign responsible persons, and set deadlines
- Track corrective actions through their full lifecycle (open → in progress → closed)
- Visualize audit scores and action statuses through charts
- Browse the full history of past audit reports with filters

The UI is in **French**. All data is stored and served through **Supabase** (database, authentication, file storage, and edge functions).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5 / CSS3 / JavaScript (ES modules) |
| Backend / DB | [Supabase](https://supabase.com) (PostgreSQL + Auth + Storage + Edge Functions) |
| Charts | [Chart.js](https://www.chartjs.org/) |
| PDF export | [jsPDF](https://github.com/parallax/jsPDF) + jspdf-autotable |
| Excel export | [SheetJS / xlsx](https://sheetjs.com/) |
| PWA | Service Worker + Web App Manifest |

No build step required — all dependencies are loaded from CDN.

---

## Pages & Navigation

```
index.html  ──►  landing.html  ──►  login.html
                                        │
                              ┌─────────┴──────────┐
                              │                    │
                          accueil.html        non-conformite.html
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
     baltimar.html        revey.html        visualisation.html
                               │
               ┌───────────────┼───────────────┐
               │               │               │
         historique.html  my-actions.html  (NC management inline)
```

| Page | Purpose |
|---|---|
| `landing.html` | Public home page — two entry cards (Audit & Non-conformité) |
| `login.html` | Email + password login via Supabase Auth |
| `forgot-password.html` | Send a password-reset email |
| `update-password.html` | Set a new password after reset |
| `accueil.html` | Role-gated dashboard — entry point after login |
| `baltimar.html` | Step-by-step audit form for Baltimar |
| `revey.html` | Step-by-step audit form for Revey |
| `non-conformite.html` | Non-conformity report form (open to all roles) |
| `historique.html` | Browse and download past audit reports |
| `visualisation.html` | Bar charts of audit scores per zone |
| `my-actions.html` | Corrective actions list with filters and export |

---

## User Roles

Roles are stored in the `authorized_users` Supabase table alongside the user's email and username.

| Role | Permissions |
|---|---|
| `auditeur` | Conduct audits (Baltimar / Revey), report non-conformities |
| `responsable` | All of the above + view NC management, charts, history, corrective actions |
| `autre` | Report non-conformities only |

Unauthenticated users are redirected to the login page. Users whose email is not in `authorized_users` are blocked with an error message.

---

## Core Features

### Audit Module (Baltimar & Revey)

- Cascading selectors: **Audit type → Zone → Sub-zone → Section → Questions**
- Each question is scored (pass / fail / N/A) with optional comments and corrective action assignment
- A live progress bar tracks completion percentage
- Audit progress is auto-saved in `sessionStorage` so a refresh does not lose work
- On submission, the result is saved to Supabase and the user can export to **PDF** or **Excel**

### Non-Conformity Reporting

- Free-text description + required action field
- Multi-select responsible person(s) from a dynamic list loaded from Supabase
- Deadline date picker (enforces future dates)
- Optional photo upload (drag-and-drop or click, max 5 MB per image, stored in Supabase Storage `nc-images` bucket)
- On save, an **email notification** is sent to each assigned responsible via a Supabase Edge Function (`notify-ca`)

### Non-Conformity Management (`accueil.html`)

Responsables can open an inline NC table that shows:

- All non-conformities ordered by creation date
- Status badges: `Open within schedule`, `Open but late`, `Closed within schedule`, `Closed but late`
- Responsible persons with editable deadlines (owners only)
- Closure workflow: enter a date and click *Clôturer* to mark as done
- A stacked bar chart showing open actions per responsible, split by on-time vs. late
- One-click **PDF report** generation (printable in-browser)

### Corrective Actions (`my-actions.html`)

- Toggle between *All actions* view and *My actions* (filtered to logged-in user)
- Filter tabs: All / Open / In Progress / Late / Closed
- Summary stats row (count per status)
- Inline closure modal with date picker and remarks
- Export to **PDF** (open actions or closed actions separately) and **Excel** (all actions)

### Visualisation Dashboard (`visualisation.html`)

- Select company (Baltimar / Revey) and optionally a workshop (Revey)
- Select audit type
- Bar chart showing score % per zone
- Summary table below the chart
- Download chart as PNG image

### Audit History (`historique.html`)

- Lists all saved audit reports from Supabase
- Filters by company, audit type, and zone
- Each entry can be opened or downloaded

---

## Authentication & Security

- Supabase Auth handles login, session management, and password reset flows
- Every protected page checks for a valid session on load and redirects to `login.html` if none exists
- Role verification is done server-side via a Supabase Row-Level Security (RLS) query on `authorized_users`
- The Supabase anon key is public by design — actual data access is controlled by RLS policies on each table

---

## PWA Support

QualiTrack is installable as a standalone app on desktop and mobile.

- `manifest.json` defines the app name (`QualiTrack`), icons, and standalone display mode
- `service-worker.js` is registered via `pwa.js` on every page for offline caching support

---

## Supabase Tables (summary)

| Table | Purpose |
|---|---|
| `authorized_users` | Stores email, username, and role for each allowed user |
| `non_conformites` | Non-conformity records (description, responsible, deadline, photos, closure date) |
| `corrective_actions` | Actions linked to audit findings (responsible, due date, status, closure) |
| Audit result tables | Per-company tables storing zone scores and question answers |

Storage bucket: `nc-images` — public bucket for non-conformity photos.

---

## Project Structure

```
ApplicationAudit/
├── index.html              # Redirect entry point → landing.html
├── landing.html            # Public home page
├── login.html              # Login form
├── forgot-password.html    # Password reset request
├── update-password.html    # Password update form
├── accueil.html            # Main dashboard (post-login)
├── baltimar.html           # Baltimar audit form
├── revey.html              # Revey audit form
├── non-conformite.html     # NC report form
├── historique.html         # Audit report history
├── visualisation.html      # Charts dashboard
├── my-actions.html         # Corrective actions tracker
├── supabase.js             # Supabase client initialization
├── utils.js                # Shared helpers (e.g. clearAuditProgress)
├── corrective-actions.js   # Shared corrective action logic & multi-select widget
├── baltimar.js             # Baltimar audit logic
├── revey.js                # Revey audit logic
├── historique.js           # History page logic
├── visualisation.js        # Charts page logic
├── style.css               # Global stylesheet
├── pwa.js                  # Service worker registration
├── service-worker.js       # PWA service worker
├── manifest.json           # PWA manifest
├── icon.png                # App icon
└── logo1–6.png             # Company / section logos
```

---

## Getting Started

QualiTrack requires no build step. To run it locally:

1. Serve the folder with any static file server, for example:
   ```bash
   npx serve .
   # or
   python -m http.server 8080
   ```
2. Open `http://localhost:8080` in a browser.
3. Log in with an account that exists in the `authorized_users` Supabase table.

> Direct `file://` access will not work because ES module imports and the Supabase client require an HTTP context.

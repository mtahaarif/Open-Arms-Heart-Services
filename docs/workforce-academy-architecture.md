# Open Arms Workforce Academy — System Architecture, Implementation Plan & Cost Proposal

| | |
|---|---|
| **Client** | Open Arms & Heart Services Inc. (Haines City, FL) |
| **Client contacts** | Owner / CEO; Gloria B. O'Neal, RN — Director of Nursing (DON) |
| **Product** | *Open Arms Workforce Academy* — private, invitation-only employee training portal |
| **Address** | `academy.openarmsandheart.org` (not linked from the public website) |
| **Document version** | 1.2 — 8 December 2026 (Hostinger hosting; Supabase's built-in backups only; no extra monitoring services) |
| **Prepared by** | Muhammad Taha (developer) |

> **Diagrams** use **Mermaid**. They render on GitHub, in VS Code (with the *Markdown Preview Mermaid Support* extension), in Obsidian and on <https://mermaid.live>. A plain-text block diagram is also included in Section 3 for viewers without Mermaid.

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [Requirements traceability matrix](#2-requirements-traceability-matrix)
3. [System architecture (block diagram)](#3-system-architecture)
4. [Hosting, domains and deployment topology](#4-hosting-domains-and-deployment-topology)
5. [Technology stack and open-source licensing](#5-technology-stack-and-open-source-licensing)
6. [Users, roles and permissions](#6-users-roles-and-permissions)
7. [Data model](#7-data-model)
8. [Course design: the 60-minute in-service template](#8-course-design-the-60-minute-in-service-template)
9. [Narration, captions and Spanish (Kokoro TTS + FFmpeg pipeline)](#9-narration-captions-and-spanish)
10. [Key workflows (flowcharts and sequence diagrams)](#10-key-workflows)
11. [Examinations, grading, remediation and answer-key protection](#11-examinations-grading-remediation-and-answer-key-protection)
12. [Live Zoom sessions and attendance verification](#12-live-zoom-sessions-and-attendance-verification)
13. [Electronic signatures and training certificates](#13-electronic-signatures-and-training-certificates)
14. [Mandatory external dementia training](#14-mandatory-external-dementia-training)
15. [Compliance reports (AHCA, ACHC, Medicare surveys)](#15-compliance-reports)
16. [Security, privacy, audit trail, backups and disaster recovery](#16-security-privacy-audit-trail-backups-and-disaster-recovery)
17. [Running costs (recurring and one-time)](#17-running-costs)
18. [Hosting on Hostinger Business (with migration plan and Vercel fallback)](#18-hosting-on-hostinger-business)
19. [Implementation timeline, milestones and acceptance criteria](#19-implementation-timeline-milestones-and-acceptance-criteria)
20. [Ownership, handover, risks and information needed from the client](#20-ownership-handover-risks-and-information-needed-from-the-client)

[Sources](#sources)

---

## 1. Executive summary

Open Arms & Heart Services Inc. needs a **private training platform** for its home health aides (HHAs). The platform must:
- deliver **twelve one-hour annual in-service courses** in English and Spanish;
- run **RN-supervised live Zoom sessions**;
- **track instructional time and attendance**, run **graded exams** (pass mark 80%) with remediation;
- issue **RN-signed electronic certificates**;
- produce **survey-ready compliance reports** for AHCA, ACHC and Medicare.

**The proposed solution** is a separate Next.js application hosted on **Hostinger Business Web Hosting** (instead of Vercel, to lower the monthly cost), backed by the client's Supabase project and integrated with the client's existing Zoom Workplace account:

- **Narration is free to produce.** It is generated with **Kokoro TTS** (voice `af_sarah` at speed 0.95 for English, a Spanish Kokoro voice for Spanish) and assembled with **FFmpeg**. Both are open source, so there are **no AI-voice subscription fees**.
- **Captions come from the narration script**, not from speech recognition, so they are exact. They are WebVTT files, in both languages.
- **Certificates cannot be issued until every requirement is met:** attendance, instructional time, the exam score and RN verification. A designated RN then applies an authenticated electronic signature, which produces a tamper-evident PDF with a unique certificate ID and a verification QR code.
- **The client owns everything:** code, content, database, domain and hosting accounts are all in the client's name.

**Estimated recurring cost: about US $31 per month** (up to about $45 after Hostinger's introductory price renews) for Hostinger Business, Supabase Pro (from go-live; the free plan is enough during development), the free email tier and existing Zoom. By comparison, a commercial home-care training subscription such as CareAcademy lists from about **$239–$419 per month** before per-seat add-ons ([CareAcademy pricing](https://careacademy.com/pricing/)).

**Estimated delivery:** about **16–18 weeks**, with a pilot of two courses around week 10.

---

## 2. Requirements traceability matrix

Every requirement in the client's request, how it will be met, and when it is delivered (phases are defined in Section 19).

### 2.1 Platform configuration

| # | Client requirement | How it is implemented | Phase |
|---|---|---|---|
| P1 | Use existing Next.js + Vercel | New Next.js 16 (App Router, TypeScript) app. **Hosting changes from Vercel to Hostinger Business Web Hosting** to cut the monthly cost (Section 18); the app is standard Next.js, so it can move back to Vercel at any time without code changes | 1 |
| P2 | Private portal at `academy.openarmsandheart.org` | Subdomain added in Hostinger hPanel and pointed at the academy web app, with a free SSL certificate; every route requires sign-in (middleware) | 1 |
| P3 | Not listed on public website | No links, not in sitemap, `robots.txt: Disallow: /`, `X-Robots-Tag: noindex, nofollow` on every response | 1 |
| P4 | Connect the new *Open Arms Workforce Academy* Supabase project | The client's **existing** project is used directly: Supabase Auth, Postgres (with Row-Level Security), Storage, Edge Functions and `pg_cron`. Free plan during development; upgraded to **Pro** at go-live for automatic daily backups and no idle pausing | 1 |
| P5 | Integrate existing Zoom Workplace account | Zoom **Server-to-Server OAuth app** in the client's Zoom account; meetings are created via API, attendance arrives via webhooks and the participant report | 4 |
| P6 | Secure, invitation-only accounts | Public sign-up disabled; admins invite by email; time-limited invite link; MFA for RN/DON/admin | 1 |

### 2.2 Training content and narration

| # | Client requirement | How it is implemented | Phase |
|---|---|---|---|
| C1 | 12 one-hour HHA annual in-service courses | Course template in Section 8; content built from the client's starter materials | 2–3 |
| C2 | Kokoro TTS, voice `af_sarah`, American English, speed ≈ 0.95 | Render pipeline in Section 9 (`voice="af_sarah"`, `lang_code="a"`, `speed=0.95`) | 2 |
| C3 | Professional, natural female narration | `af_sarah` for English. Spanish uses Kokoro's Spanish female voice **`ef_dora`**, because `af_sarah` is English-only; this needs client approval (Section 9.3) | 2 |
| C4 | English and Spanish | UI in both languages (`next-intl`); every slide, script, scenario, exam question and certificate label stored in both | 2–3 |
| C5 | Closed captions | WebVTT captions generated from the script with exact timings; captions on by default, toggle in player | 2 |
| C6 | Navy, purple and white branding | Design tokens: navy `#1B2A5B`, Open Arms violet `#662D91`, white; WCAG AA contrast checked | 1 |
| C7 | Free / open-source tools, no recurring voice fees; verify commercial licensing | Kokoro (Apache-2.0 weights), FFmpeg (LGPL build); licensing table in Section 5.2 | 2 |
| C8 | 60 minutes of meaningful activities: narrated material, demonstrations, interactive scenarios, RN-supervised discussion, then a 10-question exam | Activity types `presentation`, `demonstration`, `scenario`, `live_session`, `exam`, with minimum engaged time per activity (Section 8) | 2–4 |

### 2.3 Employee features

| # | Client requirement | How it is implemented | Phase |
|---|---|---|---|
| E1 | Individual secure login | Email + password (and optional MFA); sessions expire after inactivity | 1 |
| E2 | Assigned courses and deadlines | `assignments` table; bulk-assign by group or training year; email reminders at 30, 14, 7 and 1 days | 2 |
| E3 | Scheduled live Zoom sessions | "My sessions" list, personal join link (Zoom registrant), calendar file (.ics) | 4 |
| E4 | Narrated presentations with playback controls | Player: play/pause, ±10 s, speed 0.75–1.5×, captions, transcript, resume where left off | 2 |
| E5 | Attendance and instructional time tracking | Heartbeat-based engaged-time tracking (visible tab + playing + active); Zoom attendance | 2, 4 |
| E6 | Online exams, automatic grading | Server-side grading; answer key never sent to the browser | 3 |
| E7 | Minimum passing score 80% | Configurable setting, default 80% | 3 |
| E8 | Remediation and retesting | Failed attempt → targeted review of missed topics → retest with reshuffled questions; attempt limit → RN notified | 3 |
| E9 | Downloadable certificates | PDF certificate with QR code and unique ID | 5 |
| E10 | Annual training transcripts | Transcript PDF per training year (hours, courses, scores, dates, signatures) | 5 |
| E11 | Upload external certificates | Upload PDF or image to a private bucket; RN verifies or rejects with a reason | 5 |

### 2.4 DON and RN administration

| # | Client requirement | How it is implemented | Phase |
|---|---|---|---|
| A1 | Curriculum approval and version control | Immutable course versions: Draft → In review → Approved (DON e-sign) → Published → Retired. Every learner record points to the exact version taken. | 2 |
| A2 | Authorise designated RN instructors | DON grants the `rn_instructor` role, recording RN licence number and expiry; the authorisation is e-signed | 1 |
| A3 | Schedule live Zoom sessions | Admin screen creates the Zoom meeting through the API and registers the assigned employees | 4 |
| A4 | Verify attendance and instructional time | Attendance review screen (Zoom join/leave minutes + platform engaged time) → RN verifies and e-signs | 4 |
| A5 | Exam results and progress monitoring | Dashboards: per course, per employee, overdue, at-risk (failed attempts) | 3, 6 |
| A6 | Authenticated electronic signatures | Re-authentication (password + MFA code) at the moment of signing; signature manifest stored with a content hash (Section 13) | 5 |
| A7 | Approve and issue certificates | Certificate queue; issued only when every gate passes | 5 |
| A8 | Compliance reports for AHCA, ACHC and Medicare | CSV and PDF exports (Section 15) | 6 |

### 2.5 Certificates, external training and security

| # | Client requirement | How it is implemented | Phase |
|---|---|---|---|
| X1 | Certificate only after attendance, time, exam and RN supervision are verified | Database function `can_issue_certificate()` enforces every gate; it cannot be bypassed from the browser | 5 |
| X2 | Certificate fields (name, course title, course ID, hours, score, completion date, RN name and credentials, e-signature, signature date, unique certificate ID) | All included, plus a verification QR code and a document hash (Section 13.3) | 5 |
| X3 | Link to the Florida DOEA dementia course and approved additional two-hour dementia training, with upload and verification | External-training module (Section 14) | 5 |
| S1 | Client owns code, materials, database, domain and hosting | All accounts created in the client's name; developer invited as a member (Section 20.1) | 0 |
| S2 | Security permissions and confidential employee records | Row-Level Security on every table; private storage buckets; short-lived signed URLs | 1 |
| S3 | Protected exam answer keys | Answer keys in a non-public database schema; grading in a `SECURITY DEFINER` function | 3 |
| S4 | Audit trails | Append-only `audit_log` written by database triggers | 1 |
| S5 | Database backups | Supabase Pro automatic daily database backups, kept 7 days (Section 16.4) | 1 |

---

## 3. System architecture

### 3.1 Block diagram (Mermaid)

```mermaid
flowchart LR
    subgraph USERS["People"]
        EMP["Employees / HHAs<br/>(phone, tablet, PC)"]
        RN["Designated RN instructors"]
        DON["Director of Nursing<br/>and administrators"]
        SURV["Surveyors<br/>(AHCA / ACHC / Medicare)<br/>receive exported reports"]
    end

    subgraph HOST["Hostinger Business Web Hosting (client account)"]
        WEB["Web app 1: public website<br/>openarmsandheart.org<br/>(moved from Vercel)"]
        APP["Web app 2: academy — Next.js 16<br/>academy.openarmsandheart.org<br/>• Employee portal<br/>• RN / DON admin<br/>• Course player<br/>• PDF certificates and reports<br/>• Zoom webhook endpoint"]
    end

    subgraph SUPA["Supabase project: Open Arms Workforce Academy"]
        AUTH["Auth<br/>invite-only, MFA"]
        DB[("Postgres<br/>Row-Level Security<br/>audit triggers<br/>private schema for answer keys<br/>daily backups (Pro)")]
        STO[("Storage<br/>private buckets: audio, captions,<br/>video, certificates, uploads")]
        EDGE["Edge Functions<br/>email reminders, Zoom sync"]
        CRON["pg_cron<br/>scheduled jobs"]
    end

    subgraph GH["GitHub (client-owned organisation)"]
        REPO["Source code<br/>academy repository"]
        RENDER["GitHub Actions: Render worker<br/>Kokoro TTS + FFmpeg<br/>(narration and captions)"]
    end

    ZOOM["Zoom Workplace<br/>(client account)<br/>Server-to-Server OAuth app"]
    MAIL["Email (SMTP)<br/>Resend free tier<br/>or client's Google / Microsoft mail"]
    DOEA["Florida DOEA<br/>dementia training websites"]

    EMP --> APP
    RN --> APP
    DON --> APP
    APP --> AUTH
    APP --> DB
    APP --> STO
    APP -- "create meetings, registrants,<br/>participant reports" --> ZOOM
    ZOOM -- "webhooks: participant joined / left,<br/>meeting ended" --> APP
    EDGE --> MAIL
    CRON --> EDGE
    AUTH --> MAIL
    REPO --> APP
    DB -- "approved script version<br/>triggers render job" --> RENDER
    RENDER -- "uploads audio + VTT" --> STO
    APP -. "external link only" .-> DOEA
    APP -- "CSV / PDF exports" --> SURV
```

### 3.2 Plain-text block diagram (for viewers without Mermaid)

```
                       ┌───────────────────────────────────────────────┐
   Employees ─────┐    │  HOSTINGER BUSINESS (client account)          │
   RN instructors ├──▶ │  academy.openarmsandheart.org  (Next.js 16)   │
   DON / admins ──┘    │   employee portal · admin · player · PDFs     │
                       └──────┬──────────────┬───────────────┬─────────┘
                              │ Auth/DB/Files │ Zoom API       │ webhooks ▲
                              ▼               ▼                │          │
   ┌──────────────────────────────────┐   ┌────────────────────┴──────┐
   │ SUPABASE (client project)        │   │ ZOOM WORKPLACE (client)   │
   │  Auth (invite-only, MFA)         │   │  meetings · registrants · │
   │  Postgres + RLS + audit triggers │   │  participant report       │
   │  Storage (private buckets)       │   └───────────────────────────┘
   │  Edge Functions + pg_cron ──▶ Email (SMTP: Resend / Workspace)
   └───────┬───────────────▲──────────┘
           │ render job    │ audio + captions
           ▼               │
   ┌──────────────────────────────────┐
   │ GITHUB ACTIONS (client org)      │
   │  Render worker: Kokoro + FFmpeg  │
   └──────────────────────────────────┘
```

### 3.3 Why this shape

- **Separate app on the same hosting plan.** The academy is its own web app on Hostinger, with its own code, deployment and database, so a problem on one cannot affect the other, and the academy is easy to keep unlisted. Both sites share one inexpensive Hostinger Business plan.
- **Hostinger only runs the web pages.** Everything heavy runs elsewhere: the database, logins, files and backups on Supabase, narration rendering on GitHub Actions, and audio and video are streamed from Supabase Storage. That is why a shared hosting plan is enough.
- **Supabase as the single back end.** Login, database, file storage, scheduled jobs and server functions all come from one paid plan, which keeps subscriptions to a minimum.
- **Narration is rendered offline, not live.** Kokoro runs when the DON *approves* a script, never while an employee is watching. Playback is then a plain audio file: fast, cheap and identical for every learner, which matters for surveys. GitHub Actions minutes are free within the plan's monthly allowance, so no always-on server is needed.
- **Zoom stays in Zoom.** Employees join through their personal registrant link. The academy *reads* attendance from Zoom rather than embedding a video client, which avoids extra SDK licensing and keeps meetings reliable.

---

## 4. Hosting, domains and deployment topology

```mermaid
flowchart TB
    subgraph DNS["Domain registrar / DNS for openarmsandheart.org (client-owned)"]
        A1["@ and www → Hostinger (public website)"]
        A2["academy → Hostinger (academy web app)"]
        A3["SPF / DKIM / DMARC records<br/>for the sending service"]
    end

    subgraph VT["Hostinger Business Web Hosting (client account) — 3 of 5 web app slots used"]
        P1["Web app 1: public-website<br/>branch main → production"]
        P2["Web app 2: workforce-academy<br/>branch main → production"]
        P3["Web app 3: academy-staging<br/>branch develop → staging (password-protected)"]
    end

    subgraph SB["Supabase organisation: Open Arms (Pro)"]
        S1["Project: open-arms-workforce-academy<br/>region us-east-1 (closest to Florida)"]
        S2["Optional: a free staging project<br/>for testing with fake data"]
    end

    subgraph GHO["GitHub organisation: open-arms-heart-services"]
        R1["repo: public-website"]
        R2["repo: workforce-academy<br/>(private)"]
    end

    A1 --> P1
    A2 --> P2
    R1 --> P1
    R2 --> P2
    R2 --> P3
    P2 --> S1
    P3 --> S2
    R2 -. "CI: tests, migrations,<br/>render workflow" .-> S1
```

**Environments.**

| Environment | URL | Database | Purpose |
|---|---|---|---|
| Local development | `localhost:3000` | Supabase CLI (Docker) | Development; fake data only |
| Staging | `academy-staging.openarmsandheart.org` (third Hostinger web app, password-protected) | Free Supabase staging project | Client review, UAT; no real employee data |
| Production | `academy.openarmsandheart.org` | Supabase Pro project | Live |

**Deployments.** Each Hostinger web app is connected to its GitHub repository and branch, and redeploys on every push. Rolling back means redeploying the previous commit.

**Database changes** are managed as SQL migration files in the repository (Supabase CLI). They are applied by a GitHub Actions workflow only after review, never by hand in the dashboard. Every change is therefore versioned and repeatable.

---

## 5. Technology stack and open-source licensing

### 5.1 Stack

| Layer | Technology | Why |
|---|---|---|
| Front end and server | **Next.js 16** (App Router), React 19, TypeScript, Tailwind CSS v4 | Same stack as the public site; the client asked for it |
| Hosting | **Hostinger Business Web Hosting** (Node.js web apps, Node 22 LTS) | Runs the public website and the academy on one low-cost plan; free SSL |
| Internationalisation | `next-intl` | English and Spanish UI |
| Auth | **Supabase Auth** (email + password, invite links, TOTP MFA) | Included in the Supabase plan; Row-Level Security integrates with it |
| Database | **Supabase Postgres 15+** | Relational data, Row-Level Security, triggers for the audit trail, `pg_cron` |
| Files | **Supabase Storage** (private buckets, signed URLs) | Audio, captions, video, PDFs, uploads |
| Background jobs | Supabase Edge Functions + `pg_cron`; GitHub Actions for heavy jobs | Reminders, Zoom sync, narration rendering |
| Narration | **Kokoro TTS** (Kokoro-82M) via the `kokoro` Python package | Free, local, no per-character fees |
| Audio / video assembly | **FFmpeg** (LGPL build) | Joins narration segments, normalises loudness, encodes Opus/AAC, optional MP4 |
| Slide import (optional) | **LibreOffice** headless (PPTX → PDF → PNG) | Converts existing PowerPoint material |
| PDF generation | `pdf-lib` or `@react-pdf/renderer` | Certificates, transcripts, reports |
| QR codes | `qrcode` (npm) | Certificate verification link |
| Email | **Resend** (free tier) or the client's Google Workspace / Microsoft 365 SMTP | Invites, reminders, password resets |
| Video conferencing | **Zoom Workplace** + Zoom REST API + webhooks | The client's existing account |
| Testing | Vitest (unit), Playwright (end-to-end), pgTAP (database policies) | Catch regressions; prove that security policies work |

### 5.2 Licensing check (commercial use)

| Component | Licence | Commercial use? | Notes / obligations |
|---|---|---|---|
| **Kokoro-82M model weights** | Apache-2.0 | ✅ Yes | The model card states Apache-licensed weights suitable "from production environments to personal projects" ([Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)). Keep a copy of the licence and a NOTICE file in the repository. |
| **Kokoro voicepacks** (`af_sarah`, `ef_dora`) | Distributed with the Apache-2.0 model | ✅ Yes, with caveat | Voice list: [VOICES.md](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md). Re-check the exact model version and voice files at build time, and store their SHA-256 hashes with each rendered file. |
| `kokoro` Python package and `misaki` G2P | Permissive open-source | ✅ Yes | Confirm the versions pinned in `requirements.txt` at build time. |
| **espeak-ng** (fallback phonemiser, mainly for Spanish) | **GPL-3.0** | ✅ For this use | The Kokoro card notes the GPLv3 espeak-ng dependency. Here it runs only inside the private render job and is never distributed or linked into the web app. The **generated audio is not covered by the GPL**. |
| **FFmpeg** | LGPL-2.1 (GPL if built with GPL parts such as libx264) | ✅ Yes | Use an **LGPL build** (no `--enable-gpl`): Opus and AAC need no GPL parts ([FFmpeg legal](https://www.ffmpeg.org/legal.html)). FFmpeg runs only server-side and is not distributed. |
| LibreOffice (optional) | MPL-2.0 | ✅ Yes | Internal conversion only |
| Next.js, React, Tailwind, next-intl, pdf-lib, qrcode | MIT | ✅ Yes | — |
| Supabase (hosted service) | Commercial terms of service | ✅ Paid plan | The client signs up directly |
| Zoom API | Zoom Marketplace terms | ✅ Yes | Internal ("account-level") app; not published to the Zoom Marketplace |

> ⚖️ *This is a technical licensing review, not legal advice.* The combination above is commonly used commercially. If the client wants certainty, a one-hour review by its attorney of the Apache-2.0 and GPL notes is inexpensive.

---

## 6. Users, roles and permissions

### 6.1 Roles

| Role | Who | Summary |
|---|---|---|
| `employee` | Home health aides and other staff | Takes assigned training; sees only their own records |
| `rn_instructor` | RNs designated by the DON | Runs live sessions, verifies attendance, reviews uploads, signs certificates *for courses they are authorised on* |
| `don` | Director of Nursing (Gloria B. O'Neal, RN) | Approves curriculum, authorises RN instructors, everything an RN can do, all reports |
| `admin` | Owner / office administrator | Manages users, invitations, assignments and schedules; reads reports; **cannot** approve curriculum or sign clinical items |
| `auditor` (optional) | Internal QA or consultant | Read-only access to reports, for a time-limited period |

A user can hold more than one role, for example the owner as `admin`, or the DON as `don` plus `rn_instructor`. Roles are stored in `user_roles` and placed in the login token through a Supabase *custom access token hook*. Every Row-Level Security policy checks them.

### 6.2 Permission matrix

| Capability | employee | rn_instructor | don | admin | auditor |
|---|:-:|:-:|:-:|:-:|:-:|
| View and take own assigned courses | ✅ | ✅ | ✅ | ✅ | — |
| Upload own external certificates | ✅ | ✅ | ✅ | ✅ | — |
| See other employees' records | — | Assigned courses only | ✅ | ✅ | ✅ (read) |
| Create and edit course drafts | — | ✅ | ✅ | — | — |
| **Approve and publish** a course version | — | — | ✅ (e-sign) | — | — |
| Authorise RN instructors | — | — | ✅ (e-sign) | — | — |
| Invite and deactivate users, assign courses | — | — | ✅ | ✅ | — |
| Schedule Zoom sessions | — | ✅ | ✅ | ✅ | — |
| **Verify attendance and instructional time** | — | ✅ (e-sign) | ✅ (e-sign) | — | — |
| Verify external training uploads | — | ✅ (e-sign) | ✅ (e-sign) | — | — |
| **Issue certificates** | — | ✅ (e-sign) | ✅ (e-sign) | — | — |
| Revoke a certificate (with reason) | — | — | ✅ (e-sign) | — | — |
| Export compliance reports | — | Own courses | ✅ | ✅ | ✅ |
| View exam answer keys | — | Read-only in authoring | ✅ | — | — |
| View audit log | — | — | ✅ | ✅ | ✅ |
| System settings (pass mark, attempt limits, reminders) | — | — | ✅ | ✅ (non-clinical) | — |

**The developer** gets no standing access to production employee data after launch. Emergency ("break-glass") access is granted by the client, time-limited, and recorded in the audit log.

---

## 7. Data model

### 7.1 Entity-relationship diagram

```mermaid
erDiagram
    PROFILES ||--o{ USER_ROLES : has
    PROFILES ||--o| INSTRUCTOR_CREDENTIALS : "may have"
    COURSES ||--o{ COURSE_VERSIONS : "versioned as"
    COURSE_VERSIONS ||--o{ ACTIVITIES : contains
    ACTIVITIES ||--o{ SLIDES : "presentation slides"
    SLIDES ||--o{ MEDIA_ASSETS : "audio, captions"
    ACTIVITIES ||--o{ MEDIA_ASSETS : "video, images"
    COURSE_VERSIONS ||--o{ QUESTIONS : "exam bank (private schema)"
    PROFILES ||--o{ ASSIGNMENTS : receives
    COURSE_VERSIONS ||--o{ ASSIGNMENTS : "assigned as"
    ASSIGNMENTS ||--o{ ACTIVITY_PROGRESS : tracks
    ASSIGNMENTS ||--o{ EXAM_ATTEMPTS : has
    EXAM_ATTEMPTS ||--o{ EXAM_RESPONSES : records
    COURSE_VERSIONS ||--o{ LIVE_SESSIONS : schedules
    LIVE_SESSIONS ||--o{ SESSION_REGISTRATIONS : registers
    LIVE_SESSIONS ||--o{ ATTENDANCE_EVENTS : "Zoom join/leave"
    LIVE_SESSIONS ||--o{ ATTENDANCE_VERIFICATIONS : "RN verifies"
    ASSIGNMENTS ||--o| CERTIFICATES : "results in"
    PROFILES ||--o{ EXTERNAL_TRAININGS : uploads
    SIGNATURES }o--|| PROFILES : "signed by"
    CERTIFICATES }o--|| SIGNATURES : "signed with"
    COURSE_VERSIONS }o--o| SIGNATURES : "approved with"
    ATTENDANCE_VERIFICATIONS }o--|| SIGNATURES : "signed with"
    EXTERNAL_TRAININGS }o--o| SIGNATURES : "verified with"
    AUDIT_LOG }o--o| PROFILES : actor

    PROFILES {
        uuid id PK
        text full_name
        text email
        text employee_number
        text job_title
        date hire_date
        text preferred_language
        text status
    }
    USER_ROLES {
        uuid user_id FK
        text role
        uuid granted_by FK
        timestamptz granted_at
        timestamptz revoked_at
    }
    INSTRUCTOR_CREDENTIALS {
        uuid user_id FK
        text credential
        text license_number
        date license_expires
        uuid authorized_by FK
        uuid signature_id FK
    }
    COURSES {
        uuid id PK
        text code
        text title_en
        text title_es
        numeric approved_hours
    }
    COURSE_VERSIONS {
        uuid id PK
        uuid course_id FK
        text version
        text status
        text change_summary
        text content_sha256
        uuid approved_signature_id FK
        timestamptz published_at
    }
    ACTIVITIES {
        uuid id PK
        uuid course_version_id FK
        int position
        text type
        int required_minutes
    }
    SLIDES {
        uuid id PK
        uuid activity_id FK
        int position
        jsonb content_en
        jsonb content_es
        text script_en
        text script_es
    }
    MEDIA_ASSETS {
        uuid id PK
        text lang
        text kind
        text storage_path
        int duration_ms
        text sha256
        text tts_voice
        numeric tts_speed
    }
    QUESTIONS {
        uuid id PK
        uuid course_version_id FK
        text stem_en
        text stem_es
        jsonb options
        text correct_option_key
        text topic_tag
    }
    ASSIGNMENTS {
        uuid id PK
        uuid user_id FK
        uuid course_version_id FK
        int training_year
        date due_date
        text status
    }
    ACTIVITY_PROGRESS {
        uuid assignment_id FK
        uuid activity_id FK
        int engaged_seconds
        timestamptz completed_at
    }
    EXAM_ATTEMPTS {
        uuid id PK
        uuid assignment_id FK
        int attempt_no
        numeric score_pct
        bool passed
        timestamptz submitted_at
    }
    EXAM_RESPONSES {
        uuid attempt_id FK
        uuid question_id FK
        text chosen_option_key
        bool is_correct
    }
    LIVE_SESSIONS {
        uuid id PK
        uuid course_version_id FK
        uuid instructor_id FK
        bigint zoom_meeting_id
        timestamptz starts_at
        int planned_minutes
    }
    SESSION_REGISTRATIONS {
        uuid session_id FK
        uuid user_id FK
        text zoom_registrant_id
        text join_url
    }
    ATTENDANCE_EVENTS {
        uuid session_id FK
        uuid user_id FK
        timestamptz joined_at
        timestamptz left_at
        text source
    }
    ATTENDANCE_VERIFICATIONS {
        uuid session_id FK
        uuid user_id FK
        int verified_minutes
        uuid signature_id FK
    }
    SIGNATURES {
        uuid id PK
        uuid signer_id FK
        text signer_name_snapshot
        text credentials_snapshot
        text meaning
        text record_type
        uuid record_id
        text record_sha256
        text auth_method
        inet ip
        timestamptz signed_at
    }
    CERTIFICATES {
        text id PK
        uuid assignment_id FK
        jsonb snapshot
        text pdf_path
        text pdf_sha256
        uuid signature_id FK
        timestamptz issued_at
        timestamptz revoked_at
    }
    EXTERNAL_TRAININGS {
        uuid id PK
        uuid user_id FK
        text training_type
        text provider
        date completed_on
        text file_path
        text status
        uuid signature_id FK
    }
    AUDIT_LOG {
        bigint id PK
        timestamptz at
        uuid actor_id FK
        text action
        text table_name
        text record_id
        jsonb old_data
        jsonb new_data
        inet ip
    }
```

### 7.2 Table notes

| Table | Key rules |
|---|---|
| `course_versions` | **Immutable once approved.** Any change creates a new version (e.g. `1.0 → 1.1`). `content_sha256` is a hash of the whole version (slides, scripts, questions), so the DON's signature covers exactly what learners see. |
| `questions` | Lives in a **`private` schema** that the public API does not expose. The browser receives questions only through a function that strips `correct_option_key`. |
| `assignments` | One row per employee, course version and training year. Status: `assigned → in_progress → exam_passed → awaiting_verification → certified` (or `overdue`). |
| `activity_progress` | Engaged seconds are **added on the server** from heartbeats; the browser cannot set totals directly. |
| `signatures` | Append-only. Stores a snapshot of the signer's name and credentials, so a later change to a profile cannot alter old certificates. |
| `certificates` | Primary key is the human-readable certificate ID. `snapshot` freezes every printed field. A revocation sets `revoked_at` and a reason; rows are never deleted. |
| `audit_log` | Written only by triggers; no user can update or delete rows, including admins. |
| `settings` (not shown) | Pass mark (80), maximum exam attempts, reminder schedule, training-year rule (calendar year or hire anniversary), minimum live-attendance minutes. |

---

## 8. Course design: the 60-minute in-service template

Each course is **one approved instructional hour**, made up of activities that each require a minimum engaged time. The exact split is configurable per course and approved by the DON.

| # | Activity | Default minutes | What the learner does | How time is counted |
|---|---|---:|---|---|
| 1 | Welcome and learning objectives | 3 | Narrated slides | Player engaged time |
| 2 | Narrated educational presentation | 22 | Watches narrated slides with captions; short knowledge checks every 5–7 slides | Engaged time; cannot skip ahead past unseen slides the first time |
| 3 | Demonstration | 10 | Skill demonstration (video provided or recorded by the client, or a narrated step-by-step demonstration with photos) | Engaged time on the video |
| 4 | Interactive scenarios | 10 | 2–3 branching home-care scenarios ("What should the aide do next?") with feedback | Engaged time + every scenario completed |
| 5 | RN-supervised discussion | 10 | **Live Zoom session** led by a designated RN (recommended), with discussion prompts | Zoom join/leave minutes, **verified by RN** |
| 6 | Examination | 5–10 | 10 questions, pass at ≥ 80% | Attempt timestamps |
| | **Total** | **60** | | |

**Course catalogue placeholders.** Final titles come from the client's starter package (*not yet received*; see Section 20.4).

| Course ID | Working title (example) | Approved hours |
|---|---|---:|
| `OA-HHA-01` | Infection Control & Hand Hygiene | 1.0 |
| `OA-HHA-02` | Patient Rights, Privacy & Abuse Prevention | 1.0 |
| `OA-HHA-03` | Safe Transfers, Body Mechanics & Fall Prevention | 1.0 |
| `OA-HHA-04` | Emergency Preparedness & Home Safety | 1.0 |
| `OA-HHA-05` | Dementia Care Basics & Communication | 1.0 |
| `OA-HHA-06` | Personal Care Skills (Bathing, Grooming, Skin Care) | 1.0 |
| `OA-HHA-07` | Nutrition, Hydration & Meal Assistance | 1.0 |
| `OA-HHA-08` | Recognising & Reporting Changes in Condition | 1.0 |
| `OA-HHA-09` | Documentation & Professional Boundaries | 1.0 |
| `OA-HHA-10` | Cultural Competence & Communication | 1.0 |
| `OA-HHA-11` | Workplace Safety & Bloodborne Pathogens | 1.0 |
| `OA-HHA-12` | End-of-Life & Comfort Care | 1.0 |

> **Regulatory context (to be confirmed by the DON).** Medicare's home health Conditions of Participation require each home health aide to receive **at least 12 hours of in-service training in every 12-month period**, and require the agency to keep documentation that this standard was met ([42 CFR 484.80](https://www.ecfr.gov/current/title-42/chapter-IV/subchapter-G/part-484/subpart-B/section-484.80)). Published versions of the rule have also stated that in-service training "must be supervised by a registered nurse" ([CFR 2019 edition](https://www.govinfo.gov/content/pkg/CFR-2019-title42-vol5/pdf/CFR-2019-title42-vol5-sec484-80.pdf)). The design above supports both through RN-verified sessions, RN signatures and the per-employee 12-hour transcript.

---

## 9. Narration, captions and Spanish

### 9.1 Render pipeline

```mermaid
flowchart TD
    A["RN / DON edits slide text and narration script<br/>(English and Spanish) in the academy admin"] --> B["DON approves the course version<br/>(authenticated e-signature)"]
    B --> C["Database marks version 'approved'<br/>and creates render jobs (one per slide per language)"]
    C --> D["GitHub Actions 'render' workflow starts<br/>(Docker image: Python + Kokoro + espeak-ng + FFmpeg)"]
    D --> E["Split each script into sentences<br/>apply pronunciation dictionary<br/>(e.g. 'HHA' → 'H H A', 'PRN' → 'P R N')"]
    E --> F["Kokoro synthesises each sentence<br/>EN: voice af_sarah, lang 'a', speed 0.95<br/>ES: voice ef_dora, lang 'e', speed 0.95"]
    F --> G["Measure each sentence's duration<br/>→ build WebVTT cues from the exact text"]
    G --> H["FFmpeg joins the sentences with 250 ms pauses<br/>normalises loudness (EBU R128, −16 LUFS)<br/>encodes Opus 48 kbps (+ AAC fallback)"]
    H --> I["Upload audio and .vtt to private Storage<br/>record duration, SHA-256, voice, speed and model version"]
    I --> J{"Automatic checks pass?<br/>(no silence gaps, durations sane,<br/>captions cover the audio)"}
    J -- No --> K["Job marked failed<br/>admin sees the error and the slide"]
    J -- Yes --> L["RN listens in 'Preview' mode<br/>and confirms pronunciation"]
    L --> M["Version can be published to employees"]
    H -. optional .-> N["FFmpeg renders a downloadable MP4<br/>(slide images + audio + burned or soft captions)"]
```

**Why per-sentence synthesis?** It gives **frame-accurate captions** from the script, with no speech recognition, no added cost and no transcription errors. A single mispronounced word can also be fixed and re-rendered without regenerating the whole hour.

### 9.2 Narration specification

| Setting | English | Spanish |
|---|---|---|
| Engine | Kokoro-82M, `kokoro` Python package (pinned version) | same |
| Language code | `a` (American English) | `e` (Spanish) |
| Voice | **`af_sarah`** (female, American English) — client-selected | **`ef_dora`** (female, Spanish) — *needs client approval* |
| Speed | 0.95 | 0.95 (adjustable after listening test) |
| Sample rate / output | 24 kHz synthesis → Opus 48 kbps mono (`.webm`/`.ogg`) + AAC 64 kbps (`.m4a`) fallback | same |
| Loudness | −16 LUFS integrated, true-peak −1.5 dBTP (FFmpeg `loudnorm`) | same |
| Captions | WebVTT, ≤ 42 characters per line, ≤ 2 lines per cue | same |
| Transcript | Full text shown under the player (accessibility, and helps searching) | same |

### 9.3 Spanish: important notes

1. **`af_sarah` speaks English only.** Kokoro's Spanish voices are `ef_dora` (female) and `em_alex` and `em_santa` (male) ([VOICES.md](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md)). The closest match to the client's choice is **`ef_dora`**. I will send a 60-second sample for the DON to approve.
2. **Spanish quality.** Kokoro's Spanish voices have less training data than its English ones, and Spanish phonemes come partly from espeak-ng. Expect "clear but slightly less natural" Spanish. If the client finds it unacceptable, the fallback is a recorded human voice-over for Spanish only. That is a one-time cost, and still no subscription.
3. **Translation is a content task, not a software task.** About **72,000 words** of English need translating: 12 courses × (≈ 4,500 narration words + ≈ 1,500 words of slides, scenarios and exam). Section 17.2 gives two options: machine translation reviewed by a bilingual RN, or professional medical translation.

### 9.4 Storage and bandwidth estimate

| Item | Calculation | Size |
|---|---|---:|
| Narration audio | 12 courses × ~35 min × 2 languages at 48 kbps (≈ 21.6 MB/hour) | ≈ 0.3 GB |
| Demonstration videos | 12 × ~10 min at 720p (≈ 100 MB each) | ≈ 1.2 GB |
| Captions, slides, images | — | < 0.2 GB |
| Certificates and transcripts | ~100 KB each × hundreds per year | < 0.1 GB/yr |
| Employee uploads | ~1 MB × a few per employee per year | < 0.5 GB/yr |
| **Total storage** | | **< 5 GB** (the Supabase Pro plan includes 100 GB) |
| **Bandwidth** | 60 employees × 12 courses × ~125 MB | **≈ 90 GB per year** (Pro includes 250 GB per month) |

---

## 10. Key workflows

### 10.1 Invitation and first login

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin / DON
    participant App as Academy app
    participant Auth as Supabase Auth
    participant Mail as Email (SMTP)
    actor Emp as New employee

    Admin->>App: Invite employee (name, email, job title, hire date, language)
    App->>Auth: auth.admin.inviteUserByEmail (server only, service role)
    Auth->>Mail: Send branded invitation (link valid 24 h)
    Mail-->>Emp: "You are invited to Open Arms Workforce Academy"
    Emp->>App: Opens link, sets password (min. 12 characters, leaked-password check)
    App->>App: Shows privacy notice and training acknowledgement (recorded)
    App->>Auth: Creates session (MFA enrolment required for RN, DON and admin)
    App-->>Emp: Dashboard: assigned courses, due dates, upcoming Zoom sessions
    App->>App: Audit log: user.invited, user.activated
```

### 10.2 Course lifecycle (version control)

```mermaid
stateDiagram-v2
    [*] --> Draft: RN or DON creates or copies a version
    Draft --> InReview: Author submits
    InReview --> Draft: DON requests changes (comment)
    InReview --> Approved: DON e-signs approval (hash of full content)
    Approved --> Rendering: Narration and captions generated
    Rendering --> Approved: Render failed, fix and retry
    Rendering --> Published: Checks pass, DON publishes
    Published --> Retired: Replaced by a newer version
    Retired --> [*]
    note right of Published
        Learner records always point to the exact
        published version they took, so old certificates
        stay valid after a course is updated.
    end note
```

### 10.3 Employee learning flow

```mermaid
flowchart TD
    S([Employee signs in]) --> D[Dashboard: courses due this training year]
    D --> C[Open course OA-HHA-xx]
    C --> P["Presentation player<br/>audio + slides + captions<br/>heartbeat every 15 s"]
    P --> P2{"Required minutes met<br/>and all slides seen?"}
    P2 -- No --> P
    P2 -- Yes --> V[Demonstration video]
    V --> SC[Interactive scenarios]
    SC --> L{"Live RN session<br/>required for this course?"}
    L -- Yes --> Z["Join scheduled Zoom session<br/>via personal registrant link"]
    Z --> E
    L -- No --> E["Exam unlocked<br/>(10 questions, randomised)"]
    E --> R{"Score ≥ 80%?"}
    R -- Yes --> W["Status: awaiting RN verification"]
    R -- No --> M["Remediation: review the topics missed"]
    M --> E2{"Attempts left?"}
    E2 -- Yes --> E
    E2 -- No --> N["Locked: RN notified to coach the employee<br/>RN may grant extra attempts (e-signed)"]
    W --> Q["RN verifies time, attendance and score<br/>and e-signs"]
    Q --> CERT["Certificate issued (PDF + QR)<br/>transcript updated"]
```

**Time tracking rules.** A heartbeat counts only while **(a)** the browser tab is visible, **(b)** media is playing or the learner is interacting, and **(c)** there has been activity in the last 2 minutes; otherwise an "Are you still there?" prompt pauses the count. Heartbeats are **rate-limited on the server**: at most 15 seconds are credited per 15 seconds of real time. Totals are summed in the database, so a learner cannot inflate their time by editing the page.

### 10.4 Certificate issuance gates

```mermaid
flowchart LR
    A["Assignment complete?"] --> G1{"All activities ≥<br/>required minutes?"}
    G1 -- no --> X1["Blocked:<br/>show missing time"]
    G1 -- yes --> G2{"Exam passed ≥ 80%?"}
    G2 -- no --> X2["Blocked:<br/>remediation / retest"]
    G2 -- yes --> G3{"Live session attendance<br/>verified by RN?<br/>(if the course requires one)"}
    G3 -- no --> X3["Blocked:<br/>awaiting RN verification"]
    G3 -- yes --> G4{"Signing RN authorised<br/>for this course and<br/>RN licence not expired?"}
    G4 -- no --> X4["Blocked:<br/>DON must authorise RN"]
    G4 -- yes --> G5["RN re-authenticates<br/>(password + MFA code)<br/>and e-signs"]
    G5 --> OUT["Certificate snapshot frozen<br/>PDF generated, SHA-256 stored<br/>unique ID assigned<br/>audit log written"]
```

All five gates are checked **inside one database transaction** (`issue_certificate()`), so nothing can be skipped by calling the API directly.

---

## 11. Examinations, grading, remediation and answer-key protection

| Feature | Design |
|---|---|
| Question bank | **20 questions per course recommended** (10 shown per attempt). A retest then shows a different mix. Each question is tagged with a topic for remediation. |
| Question types | Single answer (multiple choice) and true/false; optional image-based questions |
| Randomisation | Question order and option order shuffled per attempt; the order is stored with the attempt |
| Answer-key protection | Keys live in the `private` schema, which is **not reachable through the Supabase API**. The browser calls `start_exam()`, which returns questions without keys, and then `submit_exam()`. That function grades on the server (`SECURITY DEFINER`) and returns only the score and the topics missed. Correct answers are never sent to the browser, even after the exam. |
| Timing | Optional time limit (default 20 minutes); the attempt auto-submits on expiry |
| Pass mark | 80% (8 of 10), configurable by the DON |
| Remediation | On failure, the learner gets a remediation page linking the slides and segments for the topics missed. It must be reviewed (minimum time) before the retest unlocks. |
| Attempt limit | Default 3 attempts. After the third failure the assignment locks and the RN is notified. The RN can unlock it with an e-signed note, for example "coached on 12/04". |
| Integrity | One attempt in progress at a time; the attempt is tied to the session; copy and right-click blocked on exam pages (deterrent only); the attempt log records IP and device |
| Records | Each attempt stores the questions shown, answers chosen, the score and timestamps, giving a complete survey trail |

```mermaid
sequenceDiagram
    autonumber
    actor E as Employee
    participant B as Browser
    participant API as Academy server
    participant DB as Postgres (private schema)
    E->>B: Start exam
    B->>API: POST /exam/start (assignment id)
    API->>DB: start_exam(): check eligibility, pick 10 questions, shuffle
    DB-->>API: questions WITHOUT answer keys + attempt id
    API-->>B: render questions
    E->>B: Submit answers
    B->>API: POST /exam/submit (attempt id, answers)
    API->>DB: submit_exam(): grade against private keys, store responses
    DB-->>API: score 90%, passed = true, missed topics = [hand hygiene]
    API-->>B: Result page (no correct answers revealed)
```

---

## 12. Live Zoom sessions and attendance verification

### 12.1 Integration design

| Item | Design |
|---|---|
| App type | **Server-to-Server OAuth** app created in the client's Zoom account (Zoom App Marketplace → Develop → internal app). No Zoom Marketplace listing, no extra fee. |
| Scopes (indicative) | `meeting:write:admin`, `meeting:read:admin`, `user:read:admin`, `report:read:admin` (participant report). The exact granular scopes are confirmed during setup; developers report that some report scopes must be added explicitly ([Zoom dev forum](https://devforum.zoom.us/t/request-for-clarification-on-meeting-participants-api-endpoints-and-required-oauth-scopes/141765)). |
| Creating sessions | Admin picks the course, RN host, date and time, and capacity → the academy creates the meeting via the API **with registration required** → each assigned employee is added as a registrant and gets a **personal join link**. This is how attendance is matched to the right person. |
| Hosts | Each RN who hosts needs a **licensed Zoom user** (Zoom Workplace Pro is about $14.16 per user per month billed annually, or $15.99 monthly — [Zoom pricing](https://explore.zoom.us/en/collaboration-tools/zoom-one-pro)). The existing account may already cover this. |
| Attendance capture | 1) **Webhooks**: `meeting.participant_joined`, `meeting.participant_left`, `meeting.ended` → `/api/zoom/webhook` (signature verified). 2) **Reconciliation**: after the meeting ends, the academy fetches the meeting's **participant report** and fills any gaps, because webhooks are occasionally missed ([forum reports](https://devforum.zoom.us/t/zoom-webhook-some-meeting-events-not-firing/141840)). |
| Matching | By registrant ID (from the personal link) first, then by email, then manual matching by the RN |
| Minutes | All join/leave intervals per person are merged; overlapping and repeated joins are counted once |
| Verification | After the session, the RN sees each attendee's Zoom minutes, any reported issues and the required minutes. The RN can adjust a value with a reason (e.g. "audio problems, attended by phone"), then e-signs. |
| Recording (optional) | Cloud recording stays in Zoom (Pro includes 10 GB); the academy stores only the link |

### 12.2 Sequence

```mermaid
sequenceDiagram
    autonumber
    actor RN as RN instructor
    participant App as Academy
    participant Z as Zoom API
    participant WH as Zoom webhooks
    actor E as Employees

    RN->>App: Schedule session (course, date, host, invitees)
    App->>Z: POST /users/{host}/meetings (registration required)
    Z-->>App: meeting id, settings
    App->>Z: POST /meetings/{id}/registrants (each employee)
    Z-->>App: personal join URLs
    App-->>E: Email + dashboard: "Join your RN session" (+ .ics)
    E->>Z: Join via personal link
    WH->>App: participant_joined / participant_left (signed)
    App->>App: Store attendance_events
    WH->>App: meeting.ended
    App->>Z: GET participant report (reconcile)
    App->>App: Merge intervals → minutes per employee
    RN->>App: Review attendance, adjust with reason, re-authenticate, e-sign
    App->>App: attendance_verifications + signature + audit log
```

---

## 13. Electronic signatures and training certificates

### 13.1 What "authenticated electronic signature" means here

US electronic signatures are valid under the federal **ESIGN Act** and Florida's **Uniform Electronic Transaction Act** (s. 668.50, F.S.), provided there is intent to sign and the signature is attributable to the signer. The design follows the well-known "Part 11-style" pattern:

1. **Unique accounts.** Each RN has a personal login with **mandatory MFA**. Shared accounts are not allowed.
2. **Re-authentication at signing.** The RN enters their password and a fresh MFA code in the signing dialog, even if already logged in.
3. **Signature meaning.** The signer sees a statement such as *"I verify that this employee completed the required instructional time, attendance and examination for OA-HHA-03 v1.1."* and must tick a box.
4. **Signature manifest.** Stored with each signature: the signer's full name and credentials (snapshotted), the meaning, UTC timestamp, method (`password+totp`), IP address and device, and the **SHA-256 hash of the exact record being signed**.
5. **Binding.** If a signed record changes, its hash no longer matches and it is flagged "signature invalid". Signed records cannot be edited; corrections are new records that reference the old one.
6. **Printed signature block** on the certificate PDF: *"Electronically signed by Gloria B. O'Neal, RN — 2027-03-02 14:31 EST — Signature ID SIG-7F3A…"*.

> No paid signature service (DocuSign, Adobe Sign) is needed for this internal use. That saves **≈ US $10–40 per user per month**.

### 13.2 Certificate design

- Branded in navy, purple and white, with the Open Arms logo; US Letter, landscape.
- Language follows the employee's preference, with bilingual field labels optional.
- **QR code** → `https://academy.openarmsandheart.org/verify/<certificate-id>`. The verification page is the *only* public page. It shows only name, course, completion date, status (valid or revoked) and the issuing agency, which is enough for a surveyor to confirm authenticity.

### 13.3 Certificate fields (client requirement → data source)

| Field (client requirement) | Source in the system | Example |
|---|---|---|
| Employee name | `profiles.full_name` (snapshot) | Maria L. Gonzalez |
| Course title | `courses.title_en` / `title_es` (snapshot) | Infection Control & Hand Hygiene |
| Course identification number | `courses.code` + version | OA-HHA-01 v1.1 |
| Approved instructional hours | `courses.approved_hours` | 1.0 hour |
| Examination score | best passing attempt `score_pct` | 90% |
| Completion date | date the final gate (RN verification) passed | March 2, 2027 |
| Approving RN's name and credentials | `signatures.signer_name_snapshot`, `credentials_snapshot` | Gloria B. O'Neal, RN |
| Electronic signature | Signature block + signature ID | "Electronically signed by …" |
| Signature date | `signatures.signed_at` | March 2, 2027, 2:31 PM EST |
| Unique certificate ID | Generated, with a check character | `OAHS-2027-000184-K` |
| *(added)* Verification QR and URL | Generated | `/verify/OAHS-2027-000184-K` |
| *(added)* Document fingerprint | `certificates.pdf_sha256` (first 12 characters printed) | `a91f…3c0e` |

**Certificate ID format:** `OAHS-<year>-<6-digit sequence>-<check letter>`. The sequence comes from a database sequence, so IDs are never reused; the check letter catches typing mistakes.

### 13.4 Annual transcript

One PDF per employee per training year:
- every course (ID, title, version, hours, score, completion date, certificate ID, signer);
- external trainings, including dementia;
- **total in-service hours versus the 12-hour requirement**;
- a generation timestamp and document hash.

---

## 14. Mandatory external dementia training

```mermaid
flowchart TD
    A["Employee dashboard:<br/>'Required external training'"] --> B["Link to the official<br/>Florida DOEA dementia course"]
    A --> C["Link to the approved additional<br/>two-hour dementia training provider"]
    B --> D["Employee completes the course<br/>on the external site"]
    C --> D
    D --> E["Uploads certificate (PDF / JPG / PNG, ≤ 10 MB)<br/>enters completion date and provider"]
    E --> F["File stored in a private bucket<br/>status: pending verification"]
    F --> G{"RN reviews the document"}
    G -- "Valid" --> H["RN e-signs verification<br/>status: verified<br/>counts on the transcript"]
    G -- "Invalid / unreadable" --> I["Rejected with a reason<br/>employee notified to re-upload"]
    H --> J["Deadline tracking:<br/>due date calculated from hire date<br/>using the rule configured by the DON"]
```

**Regulatory note (to be confirmed by the DON).** Section 400.4785, F.S. now requires home health agency employees to complete the training required under **s. 430.5025, F.S.** ([Florida Senate](https://m.flsenate.gov/Statutes/400.4785)).
- The 2023 law sets a **7-month window** after beginning employment for home health agency employees.
- It adds **2 additional hours** for employees who provide personal care.
- Completed training carries over when an employee changes employers ([s. 430.5025](https://m.flsenate.gov/Statutes/430.5025), [ch. 2023-278](https://laws.flrules.org/2023/278)).

Because the hours and deadlines must match the DON's reading of the current statute and DOEA rules, **all deadlines and required hours are settings, not hard-coded.**

---

## 15. Compliance reports

| Report | Audience | Contents | Format |
|---|---|---|---|
| **Employee training file** | AHCA / ACHC / Medicare surveyor | One employee: annual transcript, all certificates, exam attempts, live attendance, external trainings, signatures | PDF bundle (merged) + ZIP of certificates |
| **12-hour in-service compliance** | DON, surveyor | Every aide: hours completed in the 12-month window versus 12 required; status compliant / at-risk / non-compliant | PDF + CSV |
| Course completion roster | DON | Per course version: who completed, scores, dates, certificate IDs | CSV + PDF |
| Overdue and upcoming | Admin, DON | Assignments due in the next 30 days or overdue; reminder history | Screen + CSV |
| Live session attendance log | Surveyor, DON | Per session: Zoom meeting ID, host RN, attendees, join/leave times, verified minutes, RN signature | PDF + CSV |
| Exam analytics | DON | Pass rate, average attempts, most-missed questions (to improve content) | Screen + CSV |
| External training status | DON | Dementia training per employee: due date, verified, pending, missing | CSV |
| Curriculum history | Surveyor | Every course version: approval date, approving DON signature, change summary, retired date | PDF |
| RN instructor authorisations | Surveyor | Authorised RNs, licence numbers and expiry, authorising signature | PDF |
| Audit extract | Internal / legal | Filtered audit log | CSV |

Every report shows the report date, the date range, who generated it and a page count. Each generation is itself recorded in the audit log.

---

## 16. Security, privacy, audit trail, backups and disaster recovery

### 16.1 Security controls

| Area | Control |
|---|---|
| Authentication | Invite-only; public sign-up disabled; password ≥ 12 characters; leaked-password protection; **TOTP MFA required** for `rn_instructor`, `don` and `admin`; lockout after repeated failures; sessions expire after 30 minutes idle (15 for admins) |
| Authorisation | **Row-Level Security on every table**, tested automatically with pgTAP. Admin routes require MFA-level sessions (`aal2`). |
| Secrets | Service-role key and Zoom secrets only in the Hostinger web app's environment variables (hPanel) and GitHub Actions secrets; never shipped to the browser |
| Files | All buckets private; **signed URLs that expire in ≤ 1 hour**; uploads limited to PDF, JPG and PNG, ≤ 10 MB; file type checked server-side |
| Web | HTTPS only with HSTS; Content-Security-Policy; X-Frame-Options; rate limiting on login, exam and webhook routes; Zoom webhook signatures verified |
| Privacy | Employee personnel data (no patient data); data minimisation; employees see only their own records; staff access is logged |
| Not indexed | `noindex`, no public links, no sitemap; only `/verify/*` is public |
| Dependencies | Dependabot updates; `npm audit` in CI; pinned Python versions for the render image |
| Developer access | No standing production access after handover; break-glass access only, logged |

**HIPAA.** The academy stores **employee training records, not patient health information.** Scenarios use fictional patients, and the upload policy forbids patient documents. A HIPAA Business Associate Agreement is therefore **not required**. That matters for cost, because HIPAA-eligible hosting tiers cost far more. If patient information ever needs to be stored, the hosting plan must be re-evaluated first.

### 16.2 Audit trail

- **What is logged:**
  - logins (successful and failed);
  - invitations and role changes;
  - course version state changes;
  - every signature;
  - assignment changes;
  - exam submissions;
  - attendance edits;
  - certificate issue and revoke;
  - report exports;
  - setting changes.
- **How:** Postgres triggers write to `audit_log` within the same transaction, with the actor, action, before and after values (JSON), timestamp, IP address and user agent.
- **Tamper resistance:** the table grants `INSERT` only to the trigger function; nobody, admins included, can `UPDATE` or `DELETE` rows. Each row also stores a **hash chain** (the hash of the previous row plus this row), so deleted or edited history is detectable.
- **Retention:** kept indefinitely by default. The DON sets the official retention period.

### 16.3 Record immutability

| Record | Can it be changed after signing? | How corrections work |
|---|---|---|
| Approved course version | No | Create a new version |
| Attendance verification | No | New verification referencing the old one, with reason and signature |
| Certificate | No | Revoke (with reason, DON signature) → issue a new certificate |
| Exam attempt | No | RN grants an extra attempt (signed note) |

### 16.4 Backups and disaster recovery

```mermaid
flowchart LR
    DB[("Supabase Postgres<br/>(Pro plan)")] -- "automatic daily backup<br/>kept 7 days" --> SBK[("Supabase backups")]
    SBK -- "restore from the dashboard<br/>(any of the last 7 days)" --> DB
    GH[("GitHub repository")] -. "code, database schema<br/>and migrations" .-> DB
```

- **What is backed up:** Supabase Pro takes an automatic daily backup of the database (employee records, assignments, exam results, signatures, certificate records, audit log) and keeps the last 7 days ([Supabase backups docs](https://supabase.co/docs/guides/platform/backups)). The code, the database structure and every migration are also kept in GitHub.
- **Limitation:** these backups cover the **database, not the files in Storage** (certificate PDFs, uploaded external certificates, audio). Files are protected by Supabase's own storage durability. Narration audio and captions can be regenerated from the approved scripts, and certificate PDFs can be regenerated from the frozen certificate records in the database. Employee uploads cannot be regenerated, so deleting them is restricted to the DON and logged.
- **During development** the project runs on Supabase's free plan, which has no automatic backups. Only test data is stored, and the upgrade to Pro happens before any real employee data is entered.
- **Targets:** at most 24 hours of database changes lost; service back within a few hours.
- **Runbook** in the repository: how to restore a backup from the Supabase dashboard, update the Hostinger web app's environment variables if the project changes, and update DNS.

---

## 17. Running costs

Prices are in US dollars, current as of December 2026, and **paid by the client directly to each vendor** (the client owns every account). Check each vendor's pricing page when signing up.

### 17.1 Recurring costs

| Service | Plan | Monthly | Yearly | Notes |
|---|---|---:|---:|---|
| **Hostinger** | Business Web Hosting (5 Node.js web apps; hosts **both** the public website and the academy) | ≈ $6 | ≈ $72 | Introductory price on a 12-month or longer term; **renews at about $17–19 per month**, so budget up to ≈ $216 a year after the first term (check the current price in hPanel) ([Hostinger Node.js apps](https://www.hostinger.com/support/how-to-deploy-a-nodejs-website-in-hostinger/)) |
| **Supabase** | The client's existing project: **Free during development → Pro from go-live** (smallest compute covered by the included credit) | $0 → $25 | $300 | Pro: 8 GB database, 100 GB files, 250 GB egress, automatic daily backups kept 7 days, no idle pausing ([Supabase pricing](https://supabase.com/docs/pricing)) |
| Supabase staging project | Free plan | $0 | $0 | Fake data only (free projects pause when idle; acceptable for staging) |
| **Zoom Workplace** | Existing account | $0 extra | — | Each RN *host* needs a licensed seat (≈ $14.16–15.99 per month, if not already licensed) |
| **Email** | Resend Free (3,000 per month, 100 per day) | $0 | $0 | Upgrade to Pro ($20 per month) only if more than 100 emails a day are needed ([Resend](https://resend.com/docs/knowledge-base/what-is-resend-pricing)). Supabase's built-in mailer is for testing only. |
| Domain | Existing `openarmsandheart.org` | $0 | — | Subdomain is free |
| Kokoro TTS, FFmpeg, LibreOffice | Open source | $0 | $0 | No per-minute voice fees |
| GitHub | Free organisation | $0 | $0 | The narration render workflow fits the free Actions allowance for private repositories (confirm current minutes) |
| **Total during development** | | **≈ $6** | — | Hostinger only; Supabase on the free plan |
| **Total after go-live (typical)** | | **≈ $31** | **≈ $372** | Up to ≈ $45 a month (≈ $516 a year) once the Hostinger price renews |
| *Possible extras* | Resend Pro; extra Zoom host seats; more Supabase compute; Hostinger Cloud upgrade | +$20 / +$14–16 per host / +$10–60 / higher hosting tier | | Only if needed |

### 17.2 One-time costs (third-party, outside development)

| Item | Option A (low cost) | Option B (premium) |
|---|---|---|
| Spanish translation (≈ 72,000 words) | Machine translation (e.g. DeepL API free tier) + review by a **bilingual RN** on staff: **$0** plus staff time | Professional medical translation: **≈ $7,000–13,000** at typical $0.10–0.18 per word *(estimate; get quotes)* |
| Demonstration videos (12 × ~10 min) | Recorded by the client's RN on a phone and tripod: **$0** | Professionally filmed: from **$2,000–8,000** *(estimate)* |
| Spanish human voice-over (only if Kokoro Spanish is rejected) | — | ≈ $1,500–4,000 for about 7 hours of finished audio *(estimate)* |
| Images and illustrations | Free licensed stock (Unsplash, Pexels) or the client's photos: **$0** | Custom illustrations: varies |
| Legal review of signature and certificate wording | Optional | ≈ $300–600 (1–2 attorney hours) *(estimate)* |

### 17.3 Build-versus-buy comparison (five-year view)

| Option | Year 1 | Years 2–5 (per year) | Five-year total (excluding development) | Fit with requirements |
|---|---:|---:|---:|---|
| **Open Arms Workforce Academy (this proposal)** | ≈ $372 hosting | ≈ $372–516 | **≈ $2,100–2,500** + development | Exactly as specified; Kokoro narration; client owns everything |
| CareAcademy Advanced (example SaaS) | ≈ $4,596 base (25 seats) + per-seat add-ons | ≈ $4,596+ | **≈ $23,000+** | Off-the-shelf library; no ownership; your own courses, voice and certificate rules limited ([CareAcademy](https://careacademy.com/pricing/)) |

---

## 18. Hosting on Hostinger Business

### 18.1 Decision

**Both the public website and the academy will run on one Hostinger Business Web Hosting plan instead of Vercel.**

- **Why:** cost. Vercel Pro is $20 a month, because Vercel's free Hobby plan is for personal, non-commercial use only ([Vercel fair use](https://vercel.com/docs/limits/fair-use-guidelines)). Hostinger Business runs both sites for roughly $6 a month at the introductory price.
- **The client asked for Vercel.** This proposal still builds a standard Next.js app with nothing Vercel-specific in it, so the academy and the website can move back to Vercel in about a day, with no code changes (Section 18.7).
- **Nothing else moves.** Supabase, GitHub, Zoom and email stay exactly as described; hosting only serves the web pages.

### 18.2 Does the Business plan have enough capacity?

| Resource | Hostinger Business provides | What the two sites need |
|---|---|---|
| Node.js web apps | 5 | 3: public website, academy, academy staging |
| Memory | 1.5 GB | ≈ 150–300 MB per running Next.js app |
| CPU | 2 cores | Low; a few employees online at once |
| Storage | 50 GB | Very little: training files live in Supabase Storage |
| Files (inodes) | 600,000 | ≈ 100,000 per app for dependencies; fits, and the "standalone" build below needs far fewer |
| Node.js versions | 18, 20, 22, 24 ([Hostinger](https://www.hostinger.com/support/how-to-deploy-a-nodejs-website-in-hostinger/)) | 22 LTS |
| SSL | Free | Both domains |

**Not on Hostinger:** the database, logins, files and backups (Supabase), narration rendering (GitHub Actions), audio and video streaming (Supabase Storage), and scheduled reminders (Supabase `pg_cron`).

### 18.3 Setup on Hostinger

```mermaid
flowchart LR
    GH["GitHub repository<br/>(client organisation)"] -- "push to main" --> HP["Hostinger hPanel<br/>Websites → Web Apps<br/>Node.js app connected to GitHub"]
    HP --> B["Build: npm ci and npm run build<br/>(Node 22 LTS)"]
    B --> R["Run: npm start<br/>environment variables set in hPanel"]
    R --> D["academy.openarmsandheart.org<br/>free SSL, HTTPS forced"]
    GH -. "fallback if the build runs out of memory" .-> GA["GitHub Actions builds the app<br/>(standalone output)<br/>and pushes it to a deploy branch"]
    GA -. "Hostinger only runs<br/>node server.js" .-> R
```

| Step | Action |
|---|---|
| 1 | In hPanel, add a **Node.js web app** for the academy, connect the GitHub repository and branch `main`, choose Node 22 |
| 2 | Build command `npm run build`, start command `npm start`; add the environment variables (Supabase URL and keys, Zoom credentials, email settings) |
| 3 | Add the subdomain `academy.openarmsandheart.org` to the app and enable the free SSL certificate and forced HTTPS |
| 4 | Repeat for `academy-staging` on branch `develop`, with a password prompt enabled by an environment variable |
| 5 | Point Zoom's webhook URL at `https://academy.openarmsandheart.org/api/zoom/webhook` |

### 18.4 Shared-hosting risks and how they are handled

| Risk | Mitigation |
|---|---|
| **Build runs out of memory.** Building a Next.js 16 app can briefly need 1–2 GB, and Hostinger documents Next.js 16 build errors on its platform | Test the public website first (Section 18.6). If builds fail, GitHub Actions builds the app and Hostinger only runs the finished version (the dotted path in 18.3) |
| **App pauses when idle**, so the first visit after a quiet period is a few seconds slower | Acceptable for this use. Zoom retries undelivered webhooks, and the academy fetches Zoom's participant report after each session, so attendance is not lost |
| **No automatic preview links or one-click rollback** (Vercel has both) | Staging web app on its own subdomain; roll back by redeploying the previous commit |
| **Shared server resources** with other Hostinger customers | Light workload; if the agency grows to hundreds of concurrent users, upgrade to **Hostinger Cloud Startup** (a plan change, not a rebuild) |
| Next.js image optimisation uses server CPU | The academy uses few images; the public website's images are already compressed WebP; results are cached |

### 18.5 Options compared

| | **A. Hostinger Business (chosen)** | **B. Vercel Pro (fallback)** | **C. Hostinger Cloud Startup (growth path)** |
|---|---|---|---|
| Monthly cost | ≈ $6 intro, ≈ $17–19 at renewal | $20 | Higher than Business (check hPanel) |
| Next.js support | Node.js web apps (SSR, API routes) | Native, best | Node.js web apps, up to 10 |
| Builds | Hostinger, or GitHub Actions if memory is short | Vercel | Hostinger (more resources) |
| Preview deployments | Staging app on a subdomain | Automatic for every change | Staging app on a subdomain |
| Resources | 1.5 GB RAM, 2 CPU, shared | Serverless, scales automatically | More RAM and CPU; 24/7 priority support |
| Maintenance | Low | None | Low |
| Best for | Today's size, lowest cost | Least effort, highest reliability | If the agency grows significantly |

```mermaid
flowchart TD
    Q0{"Will patient health information<br/>ever be stored?"} -- Yes --> H["Stop: choose HIPAA-eligible hosting<br/>and sign BAAs before building"]
    Q0 -- No --> Q1{"Does the public website build and run<br/>smoothly on Hostinger Business?"}
    Q1 -- Yes --> A["Option A: Hostinger Business<br/>for both sites (chosen)"]
    Q1 -- "No, even with the<br/>GitHub Actions build" --> B["Option B: Vercel Pro<br/>(about $20 per month)"]
    A --> Q2{"Hundreds of employees online at once,<br/>or more than 5 apps needed?"}
    Q2 -- Yes --> C["Option C: upgrade to<br/>Hostinger Cloud Startup"]
    Q2 -- No --> A2["Stay on Business"]
```

### 18.6 Migration plan: moving the public website from Vercel to Hostinger

The public website currently runs on the developer's personal Vercel account. Moving it to the client's Hostinger account also settles hosting ownership.

| Step | Action | Who | Downtime |
|---|---|---|---|
| 1 | Hostinger Business plan in the **client's name** (or an existing plan upgraded); developer added as a collaborator | Client (developer guides) | — |
| 2 | Client creates the GitHub organisation; developer transfers the `public-website` repository into it | Both | — |
| 3 | In hPanel, create web app 1 from the repository, Node 22, `npm run build` / `npm start`; copy the environment variables from Vercel (e.g. `NEXT_PUBLIC_SITE_URL`) | Developer | — |
| 4 | **Test on Hostinger's temporary address before touching DNS:** every page, the contact form, images, redirects, page speed | Developer | — |
| 5 | If the build fails for memory, switch to the GitHub Actions build (Section 18.3) and retest | Developer | — |
| 6 | Point `openarmsandheart.org` and `www` at Hostinger (DNS records, or nameservers if the domain is with Hostinger); enable SSL | Developer | Minutes, while DNS updates |
| 7 | Keep the Vercel project running for **7 days** as an instant rollback (switch DNS back if needed) | Developer | — |
| 8 | Delete the Vercel project from the developer's personal account | Developer | — |

### 18.7 Moving back to Vercel later (if ever needed)

Because the app is plain Next.js, moving back takes about **1 day for both sites**:
1. Import both repositories into a client-owned Vercel team (Pro).
2. Copy the environment variables.
3. Point DNS at Vercel.

Supabase, Zoom, email and GitHub do not change, so a hosting move never touches the data.

---

## 19. Implementation timeline, milestones and acceptance criteria

Assumes kickoff on **Monday 4 January 2027**, after the deposit, account access and starter materials are received. One full-stack developer at about 40–45 hours a week.

```mermaid
gantt
    title Open Arms Workforce Academy — delivery plan
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    excludes    weekends

    section Phase 0 — Setup
    Discovery, content review, wireframes      :p0a, 2027-01-04, 7d
    Client-owned accounts, repo, CI, DNS, SMTP :p0b, 2027-01-06, 6d

    section Phase 1 — Core platform
    Auth, invitations, roles, MFA              :p1a, after p0b, 8d
    Database schema, RLS, audit trail          :p1b, after p0b, 10d
    Branding and app shell, EN/ES UI           :p1c, after p0b, 6d

    section Phase 2 — Courses & narration
    Curriculum authoring and version approval  :p2a, after p1b, 12d
    Kokoro + FFmpeg render pipeline, captions  :p2b, after p1b, 10d
    Course player and time tracking            :p2c, after p2b, 10d
    Scenarios and demonstrations               :p2d, after p2c, 7d

    section Phase 3 — Exams
    Question bank, secure grading, remediation :p3a, after p2c, 9d
    Pilot with 2 courses EN+ES for DON         :milestone, m1, after p3a, 0d

    section Phase 4 — Zoom
    Meetings, registrants, webhooks, reconcile :p4a, after p3a, 9d

    section Phase 5 — Signatures & certificates
    E-signature, certificates, QR verify       :p5a, after p4a, 8d
    Transcripts, external training, uploads    :p5b, after p4a, 8d

    section Phase 6 — Reports
    Admin dashboards and compliance exports    :p6a, after p5a, 8d

    section Content (parallel)
    Build courses 1–4                          :c1, after p2b, 12d
    Build courses 5–8                          :c2, after c1, 12d
    Build courses 9–12                         :c3, after c2, 12d
    Spanish integration and voice QA           :c4, after c1, 30d

    section Phase 7 — Launch
    Security hardening, Supabase Pro upgrade   :p7a, after p6a, 5d
    QA, accessibility, UAT with DON            :p7b, after p7a, 8d
    Staff onboarding and go-live               :milestone, m2, after p7b, 0d
    Warranty and hypercare (60 days)           :p7c, after p7b, 43d
```

### 19.1 Milestones and acceptance criteria

| Milestone | Target | Acceptance criteria (signed off by the client) |
|---|---|---|
| **M0 — Kickoff complete** | Week 2 | Client-owned accounts created (Hostinger plan, Supabase org, GitHub org, Zoom app, email domain verified); public website running on Hostinger; wireframes approved |
| **M1 — Core platform** | Week 5 | Invite → login → MFA works; roles enforced (automated RLS tests pass); audit log records actions |
| **M2 — Pilot** | Week 10 | 2 courses in EN and ES with Kokoro narration and captions; time tracking; exam with ≥ 80% pass and remediation; DON can approve versions |
| **M3 — Zoom and certificates** | Week 14 | Live session created from the academy; attendance arrives automatically and is RN-verified; certificate issued only after all gates; PDF shows every required field; QR verification works |
| **M4 — Launch** | Week 17 | All 12 courses published in EN and ES; compliance reports export correctly; Supabase upgraded to Pro with daily backups on, and a test restore succeeds; UAT checklist signed |
| **M5 — Warranty end** | Week 26 | 60 days of fixes for defects at no charge |

---

## 20. Ownership, handover, risks and information needed from the client

### 20.1 Ownership

| Asset | Owner | Developer access |
|---|---|---|
| Domain and DNS (`openarmsandheart.org`) | Client | Delegated DNS editing during setup |
| GitHub organisation and repositories (source code) | Client | Member (removable) |
| Hostinger Business Web Hosting (both sites) | Client (billing owner) | Collaborator access |
| Supabase organisation and project (database, files, backups) — **already created by the client** | Client (billing owner) | Developer role during build; break-glass afterwards |
| Zoom account and Server-to-Server app | Client | Credentials stored only in Hostinger and Supabase secrets |
| Email sending account | Client | Member |
| Training content (scripts, slides, audio, captions, exams) | Client | — |

**The contract** should state that all intellectual property in the code and content is **assigned to Open Arms & Heart Services Inc. on final payment**. Open-source components keep their own licences.

**Handover package:**
- architecture document (this file, updated);
- admin user guide (PDF, with screenshots);
- RN and DON quick-reference cards;
- restore runbook;
- "how to add a new course" guide;
- credentials inventory (in the client's password manager, e.g. Bitwarden);
- two recorded training calls (DON and admin).

### 20.2 Risks and mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Starter content is incomplete or needs heavy rewriting | Content timeline slips | Medium | Content review in week 1; content is a separate line item in the quote; DON approves scripts in batches |
| Kokoro Spanish voice judged not natural enough | Re-recording cost | Medium | Sample approved in week 2; fallback to a human Spanish voice-over |
| Translation accuracy (clinical terms) | Compliance and safety | Medium | Bilingual RN review is required before the DON approves any Spanish version |
| Zoom webhooks occasionally missed | Missing attendance | Medium | Automatic participant-report reconciliation + RN manual adjustment with reason |
| Regulatory interpretation (hours, deadlines, RN supervision) | Survey findings | Low–medium | DON confirms the requirements matrix in writing; all thresholds are settings |
| Employees with limited devices or internet | Low completion | Medium | Mobile-first player; small audio files (≈ 20 MB per hour); downloadable transcripts |
| Single developer | Continuity | Medium | Client-owned repo, documentation, standard stack, runbooks |
| Public site still on the developer's personal Vercel account | Ownership issue | High (current state) | Move it to the client's Hostinger plan in Phase 0 (Section 18.6) |
| Next.js build fails on shared hosting (memory) | Deployment delay | Medium | Build in GitHub Actions instead; Vercel remains a fallback (Section 18.4) |
| Scope creep (new modules, mobile app) | Budget and time | Medium | Change requests priced separately; backlog for Phase 2 |

### 20.3 Assumptions

- Up to **200 employees** and **10 RN instructors**; the design scales to thousands without changes.
- 12 courses × 1 hour, each with 1 live RN discussion block. Live sessions are group sessions (several aides per session).
- The client supplies or records the demonstration videos.
- No integration with payroll, HR or EVV systems in this phase. CSV import of employees is included.
- Modern browsers only (Chrome, Safari, Edge, Firefox; last 2 versions) on phone, tablet or PC.

### 20.4 Information and access needed from the client

1. **The starter package mentioned in the email** (training materials and the "application starter package"). *It has not reached me yet.*
2. Final list and order of the 12 course titles, learning objectives, and any existing slides, handouts or videos.
3. Exam questions: 10 per course minimum, **20 recommended**, with correct answers and the topic each question covers.
4. Who will translate and review Spanish (bilingual RN on staff, or a professional service)?
5. Approval of the Spanish voice **`ef_dora`** after hearing a sample.
6. The DON's confirmation of:
   - the training-year rule (calendar year or hire anniversary);
   - due dates and reminder schedule;
   - the maximum exam attempts;
   - minimum live-session minutes;
   - the dementia-training hours and deadlines.
7. The URLs of the **DOEA dementia course** and the **approved additional two-hour dementia training** provider.
8. Names, emails and RN licence numbers and expiry dates of the designated RN instructors.
9. Zoom: account type and the admin who will create the Server-to-Server OAuth app (a guided 15-minute call); which RNs have licensed seats.
10. Access to the DNS for `openarmsandheart.org`, the Hostinger account that will host both sites, and the email address that will own the new accounts (GitHub, Resend).
11. **Supabase:** an invitation to the organisation that owns the *Open Arms Workforce Academy* project (Developer or Administrator role), its current plan, and the region it was created in (US East is best for Florida; if it is elsewhere, recreating it now, before any data is added, is easiest).
12. Logo files and the exact navy shade, if a brand guide exists.
13. Record-retention period for training records (default: keep indefinitely).
14. Confirmation that **no patient health information** will be stored in the academy.
15. Number of employees at launch, and a CSV of employees (name, email, job title, hire date, preferred language).

---

## Sources

- Kokoro-82M model card and licence — <https://huggingface.co/hexgrad/Kokoro-82M>
- Kokoro voice list (af_sarah, ef_dora) — <https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md>
- FFmpeg licence and legal notes — <https://www.ffmpeg.org/legal.html>
- Supabase pricing (Pro plan quotas) — <https://supabase.com/docs/pricing>
- Supabase database backups (Storage objects not included) — <https://supabase.co/docs/guides/platform/backups>
- Supabase production checklist (custom SMTP) — <https://supabase.com/docs/guides/deployment/going-into-prod>
- Hostinger Node.js web apps (supported plans and Node versions) — <https://www.hostinger.com/support/how-to-deploy-a-nodejs-website-in-hostinger/>, Next.js hosting — <https://www.hostinger.com/uk/web-apps-hosting/nextjs-hosting>
- Hostinger Business Node.js app limit — <https://www.techradar.com/pro/new-managed-web-hosting-service-brings-flat-rate-node-js-pricing>; renewal prices — <https://themeisle.com/blog/hostinger-pricing/>
- Vercel fair use guidelines (Hobby = non-commercial) — <https://vercel.com/docs/limits/fair-use-guidelines>
- Vercel Pro plan — <https://vercel.com/docs/plans/pro>
- Zoom Workplace Pro — <https://explore.zoom.us/en/collaboration-tools/zoom-one-pro>
- Zoom developer forum (report scopes; webhook reliability) — <https://devforum.zoom.us/t/request-for-clarification-on-meeting-participants-api-endpoints-and-required-oauth-scopes/141765>, <https://devforum.zoom.us/t/zoom-webhook-some-meeting-events-not-firing/141840>
- Resend pricing (free plan limits) — <https://resend.com/docs/knowledge-base/what-is-resend-pricing>
- 42 CFR 484.80 (home health aide in-service training) — <https://www.ecfr.gov/current/title-42/chapter-IV/subchapter-G/part-484/subpart-B/section-484.80>, 2019 edition: <https://www.govinfo.gov/content/pkg/CFR-2019-title42-vol5/pdf/CFR-2019-title42-vol5-sec484-80.pdf>
- Florida s. 400.4785, F.S. — <https://m.flsenate.gov/Statutes/400.4785>
- Florida s. 430.5025, F.S. — <https://m.flsenate.gov/Statutes/430.5025>; ch. 2023-278 — <https://laws.flrules.org/2023/278>
- CareAcademy pricing — <https://careacademy.com/pricing/>

*Figures marked "estimate" were not verified against a live price list; obtain quotes before relying on them.*

This page describes the high-level architecture and data design of the **Push for Fulfillment – Community Platform** (עמותת דחיפה להגשמה).

## System Architecture

### Overview

The system follows a classic **3-tier architecture** — Presentation, Logic, and Data — stacked top-to-bottom. Each tier is a tree: a root node fans out to named groups, which fan out to concrete elements.

The three tiers are connected by vertical dependency arrows on the diagram: the UI **Calls** the service layer, which **Reads/Writes** the data layer. The arrows are intentionally generic so the architecture stays stable if specific technologies change.

### Stack mapping (concrete technology per tier)

| Tier | Technology | Lives in |
|---|---|---|
| Presentation | React 18 + Next.js (Pages Router) + Tailwind CSS | `frontend/` |
| Logic | Node.js + Express + Firebase Admin SDK | `backend/` |
| Data | Firebase — Firestore (DB) + Auth + Storage | Firebase managed services |

In concrete terms: the Next.js UI calls the Express API over HTTP, and the Express service reads/writes Firebase via the Firebase Admin SDK.

**Frontend structure & styling.** The UI is a Next.js **Pages Router** app under `frontend/src/pages`. Styling is **hybrid CSS Modules**: each component carries a co-located `*.module.css` for its own styles, on top of a shared global layer (design tokens, base/reset, utilities, and grouped primitives). Right-to-left support is handled with CSS logical properties so the same modules serve both Hebrew and English.

<img width="1887" height="735" alt="image" src="https://github.com/user-attachments/assets/8061c60a-b0e9-49dc-b775-9159c6138f3a" />

**Presentation Layer** — user-facing screens, grouped by section
- **Home Screen** — landing page with live impact numbers and the two primary calls to action (request help from Push for Fulfillment / find community answers)
- **Auth** — Login, Register
- **Requests** — Smart Request Form, My Requests, Request Detail
- **Community** — Answers Directory (partner organizations are listed here as answers), Businesses Directory
- **Business Registration** — free-registration form for community businesses
- **Chat** — Chat List, Chat Window (staff ↔ beneficiary on an open case)
- **Admin** — Admin Dashboard, Approval Queue, Request Management Board (+ request detail), Volunteers (+ volunteer profile), Users (roles/permissions), Chats oversight, Directory CRUD, Categories taxonomy, Insights (recharts dashboard)
- **Volunteer Operational Hub** — `/volunteer-hub`: a volunteer-facing work area (gated to `volunteer`/`admin`) with a dashboard, the available request pool (priority-sorted), the volunteer's own assigned requests, a calendar of availability and deadlines, and personal insights. See **Volunteer Operational Hub** below.
- **Language Switcher** — HE / EN toggle available across the app

**Logic Layer** — application services, grouped by concern
- **Identity** — AuthService, ValidationService
- **Requests** — RequestService, ReferralService, ApprovalWorkflowService
- **Matching** — VolunteerMatchingEngine (`backend/src/lib/matchVolunteers.ts`): a transparent, rule-based scorer that ranks volunteers for a request and exposes its reasoning. See **Volunteer matching engine** below.
- **Volunteer Operations** — VolunteerHubService (pool browse, claim, edit urgency/deadline, mark done, self-drop with report), backing the `/api/volunteer/*` routes
- **Directory** — DirectoryService, BusinessRegistrationService
- **Messaging** — ChatService, NotificationService
- **Cross-cutting** — AuditLogService, InsightsService (now including age insights — average request age KPI and an age-distribution histogram)

**Data Layer** — stored domain entities (the 13 Firestore collections, grouped by aggregate)
- **Identity** — `users`, `volunteers`, `volunteerApplications`, `auditLogs`
- **Cases** — `requests`, `requestEvents` (per-transition history), `ratings` (the partner `referral` and uploaded `attachments` are embedded on each request, not separate collections)
- **Catalog** — `answers` (partner organizations are modeled here; there is **no** separate `organizations` collection), `businesses`
- **Messaging** — `chats`, `messages`
- **Taxonomy / counters** — `categories` (admin-managed); `counters` (server-side sequence backing the friendly `REQ-####` request IDs). `regions` is a **static taxonomy / select list**, not a Firestore collection.

### Class Diagram

The data model covers the **13 Firestore collections** of the platform — `users`, `volunteers`, `volunteerApplications`, `requests`, `requestEvents`, `ratings`, `answers`, `businesses`, `chats`, `messages`, `auditLogs`, `categories`, and `counters` — with their attributes, operations, and associations. Partner organizations are modeled as `answers` (there is no separate `organizations` collection), and `regions` is a **static taxonomy / select list**, not a collection. A request's `referral` (a hand-off to a partner from the live Answers catalog) and its `attachments` are **embedded on the request document**, not modeled as separate collections.

<img alt="Class diagram — Firestore data model" src="https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/db-design.png" />

> Note: the diagram image above still depicts the earlier entity set and should be re-exported from `db-design.drawio` to match the corrected 13-collection model described here.

Layout convention: hub entities (`users`, `requests`, `chats`) are placed in the center column, reference/catalog data (`categories`, `answers`) on the left, and leaf entities (`businesses`, `messages`, `auditLogs`) on the right. Association lines are orthogonal to keep relationships readable.

### Recent schema additions

Three attribute additions extend the model beyond the base entities; the schema is documented in `db-design.drawio` (hand-edited in app.diagrams.net — the source of truth, re-exported to the wiki image):

- **`users.photoURL`** — an optional profile photo, stored as a Firebase Storage path and served to chat participants through a short-lived signed URL, so a beneficiary sees the name and face of the volunteer handling their case.
- **`businesses.website`** — an optional external website for a community business, surfaced in the directory's detail view.
- **`requests`** — the case lifecycle is now explicit: a refined `status` enum, an `archived` flag, a structured `attachments` array (`{ name, path, type, size, uploadedBy }`), and an embedded `referral` (`{ answerId, partnerName, note, referredAt, referredBy }`) that records a hand-off to a partner organization.

### Schema additions for volunteer operations

The volunteer hub adds operational fields to the `requests` and `users` entities. These are additive — they do not change the existing lifecycle, they describe how a request moves between the **pool** and a volunteer's **assigned** list.

- **`requests`** gains:
  - `origin` — where the request came from (e.g. `beneficiary` vs `admin`).
  - `requestType` — distinguishes a normal assistance request from an admin-authored **task request**.
  - `title` — a short human-readable label, used in the pool and assigned lists.
  - `poolStatus` — whether the request is currently in the available pool or claimed/assigned.
  - `hasClaims` / `claims[]` — whether volunteers have claimed the request, and the list of claimants (`{ volunteerId, note, claimedAt }`) for the admin to review.
  - `wasPreviouslyTaken` — set when a request returns to the pool after a self-drop, so it can be flagged "previously taken".
  - `dropReports[]` — the history of self-drop reports (`{ volunteerId, outcome: done|reached|stuck, note, droppedAt }`).
  - `attachments[].volunteerVisible` — a **per-file** flag that controls whether a given attachment is exposed to volunteers (default private on admin task requests). See Risk #15.
- **`users`** gains:
  - `workStatus` — the volunteer's self-declared availability (`free` / `working` / `unavailable`).
  - `approvedCategories[]` — request categories the volunteer is approved (by an admin) to take. This is **informational** — it does not itself enforce access.
  - `requestedCategories[]` — categories the volunteer has asked to be approved for, pending admin review.

### Request Lifecycle

A request moves through a small set of states governed by a **server-side transition map** — illegal moves are rejected by the API. Every transition is timestamped as a `requestEvents` record, which is what powers the admin Insights dashboard (volume over time, average resolution time, per-volunteer workload).

| State | Meaning | Set by |
|---|---|---|
| `pending` | Submitted, awaiting triage | beneficiary (on submit) |
| `in_progress` | Assigned to a volunteer / handler | admin |
| `awaiting_review` | Volunteer marked the case done | assigned volunteer |
| `closed` | Admin confirmed resolution (beneficiary rating opens) | admin |
| `referred` | Handed off to a partner organization from the Answers catalog | admin |
| `rejected` | Cannot be handled | admin |

`archived` is a separate boolean flag rather than a state, so `closed` and `referred` cases stay queryable for statistics while dropping out of the active queues. The admin may **reopen** a closed case (`closed → in_progress`) or **send back** one that is awaiting review. Uploaded documents are private: admins and the assigned volunteer view them only through a re-minted short-lived signed URL, never a public link.

### Chat collaboration: consent-close, attachments, notifications

The internal chat (UC-04) gained three collaboration capabilities that span the Logic and Data layers. All three are participant-gated — only the beneficiary and the assigned volunteer/staff on the case may use them — and reuse the same private-by-default storage and audit posture as request attachments.

**Consent-close flow (mutual agreement).** Closing a request/chat now requires both parties to agree, so neither side can unilaterally end an open case. Either party **proposes** a close; the other party **confirms** it, and only then does the request transition to `closed` and the chat go inactive. A proposal that is not yet confirmed is held on the request as `requests.closeRequest` (`{ requestedBy, requestedAt, status }` — pending until the counterpart confirms or declines). The two endpoints are:
- `POST /api/requests/:id/close` — the beneficiary proposes or confirms a close on their own request.
- `POST /api/volunteer/requests/:id/close` — the assigned volunteer proposes or confirms a close.

When the second party confirms, the request moves to `closed` and `chats.active` is set to `false`. Every propose/confirm step is written to the audit log.

**Chat file attachments (both parties).** Either participant can upload a file into the chat and download files the other party shared. Files are stored under `chats/{chatId}/{file}` in Firebase Storage, which — like request attachments — **denies all client reads**; a file is opened only through a short-lived server-minted **signed URL**, and the download route verifies the caller is a participant on that chat before minting it. The attachment metadata rides on the message document as `messages.attachment` (`{ name, path, type, size, uploadedBy }`). The endpoints are:
- `POST /api/chats/:id/attachments` — upload a file into the chat (participant-gated; MIME-allowlisted and size-capped — see Risk #17).
- `GET /api/chats/:id/attachments/:name` — fetch a participant-gated signed download URL for a chat file.

**Email notification service.** A `NotificationService` keeps the beneficiary informed by email when the case moves. It is implemented over the **SendGrid REST API** and is **environment-gated**: if no provider credentials are configured (the default), it falls back to **logging the message in development** rather than sending — so no PII leaves the system unless a provider is explicitly enabled (see Risk #18). It triggers on:
- a **volunteer reply** in the chat — **throttled** (at most one reply notification roughly every 15 minutes, tracked via `chats.lastReplyNotifyAt`) so a burst of messages does not flood the beneficiary;
- a volunteer being **assigned/accepting** the request;
- the request being **closed**.

**New fields introduced by these features:**
- `requests.closeRequest` — the pending mutual-close proposal (`{ requestedBy, requestedAt, status }`).
- `chats.active` — whether the chat is still open (set `false` once a request is closed).
- `chats.lastReplyNotifyAt` — timestamp used to throttle volunteer-reply email notifications.
- `messages.attachment` — embedded file metadata for a message-borne chat attachment (`{ name, path, type, size, uploadedBy }`).

## Volunteer Operational Hub

The **Volunteer Operational Hub** (`/volunteer-hub`) is a self-service work area for volunteers, gated to the `volunteer` and `admin` roles. It is backed by a dedicated `/api/volunteer/*` route group and gives a volunteer everything needed to pick up and run their own cases without going through an admin for routine actions.

**Frontend area** — five views inside `/volunteer-hub`:
- **Dashboard** — at-a-glance summary of the volunteer's workload and the pool.
- **Available pool** — open requests a volunteer can claim, **priority-sorted** (see below).
- **My assigned requests** — the requests currently assigned to this volunteer.
- **Calendar** — recurring weekly availability windows plus request deadlines on an RTL-safe month grid.
- **Insights** — the volunteer's own activity metrics.

**API** — `/api/volunteer/*`:
- `GET /api/volunteer/me` — the volunteer's own profile, including `workStatus` and category permissions.
- `GET /api/volunteer/assigned` — requests assigned to the calling volunteer.
- `GET /api/volunteer/pool` — the available request pool, priority-sorted.
- `POST /api/volunteer/pool/:id/claim` — claim a pooled request with a note (records a `claims[]` entry; the admin later approves one claimant).
- `PATCH /api/volunteer/requests/:id` — edit `urgency` / `deadline` on an assigned request (takes effect immediately and is written to the audit log).
- `POST /api/volunteer/requests/:id/drop` — self-drop an assigned request with a report (`done` / `reached` / `stuck`); the request returns to the pool flagged `wasPreviouslyTaken`.
- `GET /api/volunteer/insights` — the volunteer's own metrics.

**Volunteer self-service capabilities:**
- Set their own `workStatus` (`free` / `working` / `unavailable`).
- Request approval for one or more request categories (`requestedCategories[]`); an admin approves into `approvedCategories[]`. This permission is **informational** — it surfaces fit, it does not gate the API.
- Claim an available request with a note.
- Edit urgency/deadline on an assigned request (immediate, logged).
- Mark an assigned request done.
- Self-drop a request with a report; the request returns to the pool.

### Admin task requests and claim flow

The admin operations sit on top of the same request model:
- **Operational dashboard** — KPIs plus "needs-attention" queues (e.g. requests with pending claims, pending category requests).
- **Create task requests** — `POST /api/admin/requests/task` creates an admin-authored request (`origin: admin`, `requestType: task`), badged "from admin" in the UI. Each attached file carries its own `volunteerVisible` flag; task attachments default to **private** and are only exposed to volunteers when explicitly marked visible (uploads accept a `?volunteerVisible=` query param; the server projects out non-visible files for volunteer-facing responses).
- **Multi-claimant review + assign** — when several volunteers have claimed the same request, the admin reviews the `claims[]` list and assigns one. Assigning **clears the other claims** and moves the request out of the pool.
- **Admin account guards** — an admin cannot demote or disable another admin account, nor their own account (enforced on the user demote/disable routes).
- **Age insights** — admin insights add an `ageStats` block: an average-request-age KPI plus an age-distribution histogram. Admin stats also expose `requestsWithClaims` and `pendingCategoryRequests` counters for the needs-attention queues.

### Volunteer matching engine

When an admin assigns a request, the platform does not use opaque AI routing (a documented scope-creep risk). Instead it offers a **transparent, rule-based matcher** that ranks the available volunteers and *explains every score*, leaving the final choice to the admin.

- **Where it lives:** `backend/src/lib/matchVolunteers.ts`, surfaced through `GET /api/admin/requests/:id/candidates`, which returns the ranked candidate list consumed by the candidate cards in the admin request-detail screen.
- **Scoring inputs:** each volunteer is scored against the request on **category fit** (does the request's category appear in the volunteer's `approvedCategories`), **current workload** (how many requests they already hold, and their self-declared `workStatus`), **availability** (their `availabilityWindows` checked against the request's day/deadline — see the volunteer calendar), and **language match** between the volunteer and the request's `preferredLanguage` (`he` / `am` / `en`).
- **Reason chips:** every candidate carries human-readable **reason chips** (for example "category match", "available today", "speaks Amharic", "light workload") so the admin can see *why* a volunteer ranked where they did. The matcher ranks and advises; it never auto-assigns.

`preferredLanguage` is a request field captured at intake specifically to feed this language-match dimension and to route the case to a volunteer the beneficiary can communicate with comfortably.

### Request prioritization

The available pool is ordered by a fixed priority rule, applied in memory after the query:
1. **Urgency** (most urgent first),
2. then **deadline** (soonest first),
3. then **previously-taken** requests (those returned to the pool via a self-drop are surfaced so they are not orphaned).

### Querying and indexing note

The volunteer pool, the volunteer's assigned list, and the admin request lists all use **single-field Firestore queries followed by in-memory sorting/filtering**: prioritization (urgency → deadline → previously-taken) and the various needs-attention filters are computed in application code on the fetched set, so these *specific* lists need no composite index of their own. The project does, however, ship composite indexes for other queries — `firestore.indexes.json` defines several (for example `requests` on status/category/urgency + createdAt, `requests` on status + assignedVolunteerId, and `messages` on chatId + timestamp DESC for chat pagination), and they are deployed with `firebase deploy --only firestore:indexes`. The trade-off for the in-memory approach (and when to revisit it with composite indexes + pagination) at larger data volumes is captured in Risk #16.

## Deployment topology

The platform is **deployed and live** on a single Firebase project, `push-for-fulfillment-staging`. It is reachable at **https://push-for-fulfillment-staging.web.app**.

- **Front end** — the Next.js app is served from Firebase **Hosting** (framework-aware Next.js build).
- **Back end** — the Express API runs as a **Cloud Functions 2nd-gen** function named `api` (Node.js 22 runtime, region `us-east1`).
- **Routing** — Hosting rewrites **`/api/**` → the `api` function**, so the browser calls the back end on the *same origin* as the front end. There is therefore **no CORS** layer to configure, and there is **no separate API host** to publish.
- **Managed services** — Firestore (database), Firebase Auth (identity and the role custom claims), and Firebase Storage (private uploads) are all in the same project.

This single-origin topology means the deployed app is one URL for users and operators alike. The step-by-step build/deploy commands, the human-only `firestore:indexes` / `firestore:rules` deploy steps, and local-run instructions are documented in the [Client Handover & Installation Guide](Client-Handover-and-Installation-Guide).

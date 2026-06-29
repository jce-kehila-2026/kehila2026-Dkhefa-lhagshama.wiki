# Overview

## Background
"Push for Fulfillment" (עמותת דחיפה להגשמה) is an NGO that supports the Ethiopian community in Israel through education, employment, personal empowerment, and social integration, and also provides humanitarian support for Ethiopians in need in Ethiopia.

Today, the organization needs **one digital community platform** that centralizes:
- Submitting a request to the association through a **smart form** (personal details, category, region, urgency, optional documents).
- Searching for **community responses** — a catalog of NGOs, initiatives, public bodies, and the concrete community offerings ("answers") they provide. Filterable by field, region, and target audience.
- A directory of **Ethiopian community businesses**, with free registration and admin approval before public visibility.
- An internal management area where each request receives a **status**, is assigned to a volunteer, and is documented for impact measurement (referrals to partners, geographic split, need categories).

## Goals
- Build a smart community platform that connects beneficiaries, volunteers/staff, businesses, and partner NGOs in one place.
- Enable beneficiaries to submit requests digitally and track them through an internal workflow (status + assignment), rating the outcome once a request is closed.
- Enable a volunteer to submit a request **on behalf** of a beneficiary with low digital literacy (built and live).
- Provide searchable directories (community answers catalog + businesses) with filtering, so users find the right support quickly.
- Let admins **refer a request to a partner** from the answers catalog, and track that hand-off so the NGO can measure impact and make data-driven decisions.
- Support the NGO's management with an **insights dashboard** (request counts over time, need categories, status breakdown, average resolution days, per-volunteer workload).

## Scope

### In Scope
- User roles: **Beneficiary, Volunteer, Business owner, and Admin** — enforced via Firebase Auth custom claims, where **admin is a superset** that satisfies any role check. Business owner is a real role: any signed-in user may submit a community business for admin approval and then manage that profile.
- Smart Request Form (UC-01): a 4-step submission with draft autosave and email-verify reminder, category + region + urgency selects, document upload, and a request lifecycle in **6 states** (`pending`, `in_progress`, `awaiting_review`, `closed`, `rejected`, `referred`), plus a separate `archived` flag.
- **Volunteer on-behalf submission (UC-01 A2) — built and live:** a volunteer submits for a low-digital-literacy beneficiary; the request records `onBehalf` + `submittedBy`, the volunteer becomes steward, and the admin detail view shows an "on behalf" badge.
- **Suggest Alternatives (UC-01 A1) — built and live:** a simple If-Then rule (not AI) surfaces up to 3 approved answers in the same category on My Requests, via public `GET /api/suggestions?category=`.
- Internal request management: server-validated status transitions, volunteer assignment (`assignedVolunteerId`), **refer-to-partner** (pick an answer → `referred` + archived), archive, internal notes, volunteer "mark as done", and audit logging across ~15 action types. Requests carry a friendly **`REQ-####` display ID** (server counter) and a **`preferredLanguage`** field (he/am/en).
- **Transparent rule-based volunteer matcher:** when assigning a request, the admin sees a ranked list of candidate volunteers scored by category, current workload, day-aware availability, and language, each with human-readable **reason chips** (`backend/src/lib/matchVolunteers.ts`, served by `GET /api/admin/requests/:id/candidates`). This is a simple If-Then ranking, not AI.
- **Volunteer Operational Hub:** a dedicated area for volunteers with a dashboard, an **available pool** (claim open requests), **my requests** (assigned work), an **availability calendar** (recurring weekly windows + deadlines on an RTL-safe month grid), and personal insights.
- **Admin back office:** dashboard, requests list + request detail, volunteers list + per-volunteer profile, users (roles / enable-disable), chats oversight console, approval queue, directory CRUD, **admin-managed category taxonomy**, and the insights dashboard.
- Community Answers Catalog (UC-02): a filterable catalog of community offerings.
- Businesses Directory (UC-03): self-registration, admin approval, search and filter, detail modal with optional website. (Organizations exist only as an admin-approval entity type, not a separate public directory.)
- Internal Chat (UC-04): realtime, participant-only, showing both participants' photo + name via short-lived signed avatar URLs (initials fallback). Supports **chat attachments**, message pagination, and a **consent-close handshake** (an admin proposes closing a request and the counterpart confirms before it closes).
- **Email notifications:** the NGO and participants receive transactional email on key events (a server-side `NotificationService`, throttled; there is no separate notifications UI screen).
- Admin Approval Workflow (UC-05): approval queue for businesses and answers (partner organizations are modeled as `answers`), with an audit log.
- **Admin Insights dashboard** (recharts): requests over time, by category, by status, average resolution days, and per-volunteer workload.
- **Private document viewing:** request documents are never public — Storage denies all client reads; the admin and the assigned volunteer open a document only via a short-lived (~1h) server-minted signed URL. The same mechanism serves avatars.
- **File safety:** uploads validated by MIME-type allowlist + size limit, stored in private Storage, accessed only via signed URLs to authorized roles.
- Beneficiary ratings (opened on `closed`) with a per-volunteer rating aggregate.
- Bilingual (HE/EN) UI with RTL across every screen; the language menu scales beyond a 2-way toggle.

### Out of Scope
- Full AI/ML smart-routing engine (beyond simple rule-based suggestions).
- Antivirus / malware scanning of uploads — **future work** (uploads are validated by MIME-type allowlist + size limit and kept in private Storage in the MVP).
- A separate organizations directory or collection (partner organizations are modeled as `answers` entries in the community answers catalog).
- Native mobile apps (iOS / Android) — web platform only.
- Payments / donations processing.
- Multilingual support beyond Hebrew and English.
- Deep integrations with external government systems or third-party NGO systems.

## Target Users
- **Community Members / Beneficiaries** — submit requests, browse the answers catalog, view businesses, chat with staff, and rate the outcome once a request is closed.
- **Business Owners (Ethiopian community businesses)** — register and manage a business profile after admin approval.
- **Partner NGOs / Organizations / Public bodies** — provide community offerings ("answers") in the catalog, and are the targets when an admin refers a request to a partner.
- **Volunteers / Staff** — handle assigned requests, communicate with beneficiaries via chat, and may submit requests on behalf of beneficiaries.
- **Admin** — approve profiles and answers, manage requests (assign, transition, refer, archive), manage taxonomies (categories / regions), and view the insights dashboard and audit logs.

## Tech Stack
- **Frontend:** React 18 + Next.js (Pages Router, under `frontend/src/pages`) + Tailwind CSS in `frontend/`. Styling uses hybrid **CSS Modules** (a co-located `*.module.css` per component) on top of a shared global layer (tokens / base / utilities / primitives).
- **Backend:** Node.js + Express + Firebase Admin SDK in `backend/`.
- **Data / Auth / Storage:** Firebase — Firestore (DB), Firebase Auth (with custom claims for roles), Firebase Storage (uploads). The data model is **13 Firestore collections** (`answers`, `auditLogs`, `businesses`, `categories`, `chats`, `counters`, `messages`, `ratings`, `requestEvents`, `requests`, `users`, `volunteerApplications`, `volunteers`). Partner organizations are modeled as `answers` (there is no separate `organizations` collection); `regions` is a static taxonomy rather than a collection; and `referrals` and `attachments` are **embedded on the request** rather than standalone collections.
- **Insights:** recharts powers the admin dashboard.
- **Security:** deny-by-default Firestore + Storage rules; trusted writes via Express (Admin SDK); client SDK read-mostly + auth-only writes; admin-only `auditLogs`; participant-only chats; owner-or-admin requests; private attachments/avatars served via short-lived signed URLs.
- **Deployment (live):** a single Firebase project `push-for-fulfillment-staging`. The Next.js frontend runs on Firebase **Hosting** (framework-aware); the Express backend runs on **Cloud Functions 2nd-gen** (function `api`, Node.js 22, region `us-east1`) and is reached through a Hosting rewrite **`/api/** → api`** (same-origin, no CORS). Live URL: **https://push-for-fulfillment-staging.web.app**.
- **Bilingual:** HE/EN switch wired across all screens.

## Team

| Member | GitHub | Area |
|---|---|---|
| Abdullah Abu Lafi (lead) | `abdullahabulafi` | Backend + customer/product interface · UC-05 Admin Approval owner |
| Muhammad Marmash | `MuhammadMarmash` | Frontend integration + i18n + Test Plan · UC-01 Submit Request owner |
| Mhammad Siag | `mhammadsiag` | Backend (Node.js + Firebase rules + auth) · UC-04 Chat owner |
| Hamza Karaky | `hamzakaraky` | Frontend (built the prototype, leads the Next.js port) · UC-02 + UC-03 Directories owner |

The team uses **vertical slicing** — each member owns one use case end-to-end (UI in `frontend/` + Express route in `backend/` + Firestore + security rules).

## Timeline
- **Semester A (done):** UML diagrams + system requirements + 5 use case templates + first risk assessment, all on this wiki.
- **Semester B (current):** the platform is **implemented end-to-end and deployed to staging** at **https://push-for-fulfillment-staging.web.app** — all 5 use cases (UC-01..UC-05) are live and none are mocked, alongside the Volunteer Operational Hub, the rule-based volunteer matcher, admin lifecycle controls, the full admin back office, insights, private document viewing, and bilingual HE/EN. The wiki **Test Plan documents 25 test cases (TC-01..TC-25)**; the cases are designed but their execution results are still pending. Remaining work is the end-to-end demo with the customer (NGO) and the project handover (see the [Client Handover & Installation Guide](Client-Handover-and-Installation-Guide)).

### Hard deadlines confirmed with the professor
- **2026-05-24** — wiki Test Plan filled with at least 10 test cases.
- **End of semester** — fully working app + complete wiki documentation. All 5 use cases must be live in the demo (none mocked). Demo must work in both HE and EN.

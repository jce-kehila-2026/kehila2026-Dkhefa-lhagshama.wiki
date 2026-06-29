# Push for Fulfillment – Community Platform
Welcome to the project wiki.

A smart community platform for the Ethiopian-Israeli community: connects beneficiaries, NGOs, volunteers, and Ethiopian-community businesses. Supports request management, community directories, internal chat, admin approvals, and impact insights.

## Project Status
**Semester 2 — implementation largely complete and deployed.** All 5 use cases (UC-01..UC-05) are built and live end-to-end — none are mocked. The React + Next.js frontend, the Express + Firebase Admin SDK backend, and the Firebase project (Firestore + Auth + Storage) are all in place and running. Remaining work is polish, testing, and demo preparation for the end-of-semester demo.

**Live (staging):** https://push-for-fulfillment-staging.web.app — the front end runs on Firebase Hosting and the Express back end on Cloud Functions 2nd-gen (Node.js 22, region `us-east1`), reached same-origin via a Hosting rewrite `/api/** → api` (no CORS).

## Quick Navigation
* [Project Overview](Project‐Overview)
* [System Requirements](System‐Requirements)
* [Architecture & Design](Architecture-and-Design)
* [Use Case Documentation](Use‐Case‐Documentation)
* [Risk Assessment](Risk‐Assessment)
* [Test Plan](Test‐Plan)
* [Client Handover & Installation Guide](Client-Handover-and-Installation-Guide)

## Project Tracking
* [Issues](https://github.com/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/issues)
* [Milestones](https://github.com/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/milestones)

## Tech Stack
* **Frontend:** React 18 + Next.js (Pages Router) + Tailwind CSS in `frontend/`
* **Backend:** Node.js + Express + Firebase Admin SDK in `backend/`
* **Data / Auth / Storage:** Firebase — Firestore + Firebase Auth + Firebase Storage
* **Bilingual:** HE / EN switch across every screen

## Key Features
* Registration & roles (Beneficiary / Volunteer / Business owner / Admin) — Firebase Auth custom claims; Business owner is a real role (any signed-in user may submit a business for approval), and Admin is a superset that satisfies any role check
* Assistance Requests (UC-01) — 4-step smart form with draft autosave, document upload, email-verify reminder, and a 6-state lifecycle (`pending → in_progress → awaiting_review → closed`, plus terminal `rejected` and `referred`); `archived` is a separate boolean flag
* Volunteer on-behalf submission (UC-01 A2) — a volunteer submits for a low-digital-literacy beneficiary; the request records `onBehalf` + `submittedBy` and shows an "on behalf" badge for admins
* Suggest alternatives (UC-01 A1) — after submitting, My Requests surfaces up to 3 approved answers in the same category via a simple If-Then rule (not AI)
* Community Answers catalog (UC-02) + Businesses directory (UC-03) — list/filter, business self-registration, detail modal with optional website
* Internal Chat (UC-04) — realtime, participant-only; supports file attachments and shows both participants' photo + name via short-lived signed avatar URLs (initials fallback); email notifications keep participants informed
* Admin Approval Workflow (UC-05) — businesses and answers (the partner-organization / initiative catalog) only become public after admin approval; every action audit-logged
* Transparent rule-based volunteer matcher — `backend/src/lib/matchVolunteers.ts` ranks candidate volunteers by category, current workload, day-aware availability, and language, exposed via `GET /api/admin/requests/:id/candidates` with human-readable reason chips (an If-Then rule, not AI)
* Friendly request IDs & language preference — each request gets a short `REQ-####` display ID alongside its durable key, and carries a `preferredLanguage` (he/am/en) used by the matcher and surfaced to staff
* Lifecycle admin controls — assign volunteer, status transitions, refer-to-partner (pick an answer from the catalog → `referred`), archive, internal notes; volunteer "mark as done"; a consent-close handshake where the beneficiary confirms before a request is closed and then rates the help
* Volunteer Hub — a dedicated workspace with a dashboard, an available-requests pool, "my requests" (assigned), a calendar for recurring weekly availability and deadlines, and personal insights
* Admin back office — Dashboard, Requests (+ request detail), Volunteers (+ volunteer profile), Users (roles & permissions), Chats oversight, Approval queue, Directory CRUD, an admin-managed Categories taxonomy, and Insights
* Private document viewing — request documents are never public; Storage denies all client reads, and admins or the assigned volunteer view a document only via a short-lived (~1h) server-minted signed URL
* Admin Insights dashboard — requests over time, by category, by status, average resolution days, and per-volunteer workload (recharts)

## Team

| Member | GitHub | Vertical-slice owner |
|---|---|---|
| Abdullah Abu Lafi (lead) | `abdullahabulafi` | UC-05 Admin Approval |
| Muhammad Marmash | `MuhammadMarmash` | UC-01 Submit Request |
| Mhammad Siag | `mhammadsiag` | UC-04 Internal Chat |
| Hamza Karaky | `hamzakaraky` | UC-02 + UC-03 Directories |

## Getting Started
1. Read [Project Overview](Project‐Overview) for background and scope.
2. Review [System Requirements](System‐Requirements) for functional and non-functional requirements.
3. Study [Architecture & Design](Architecture-and-Design) for the 3-tier architecture and the Firestore domain model (13 collections).
4. Read [Use Case Documentation](Use‐Case‐Documentation) for the 5 use cases (UC-01..UC-05).
5. Review [Risk Assessment](Risk‐Assessment) for the 19 documented risks and their mitigations.
6. See the [Test Plan](Test‐Plan) for the 25 documented test cases (TC-01..TC-25) covering UC-01..UC-05 plus the volunteer/chat extensions; execution pending.
7. For deployment and operations, see the [Client Handover & Installation Guide](Client-Handover-and-Installation-Guide).

## Contact
For questions or to flag a defect, please open an issue in the GitHub repository.

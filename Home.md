# Push for Fulfillment – Community Platform
Welcome to the project wiki.

A smart community platform for the Ethiopian-Israeli community: connects beneficiaries, NGOs, volunteers, and Ethiopian-community businesses. Supports request management, community directories, internal chat, admin approvals, and impact insights.

## Project Status
**Semester 2 — implementation largely complete.** All 5 use cases (UC-01..UC-05) are built and live end-to-end — none are mocked. The React + Next.js frontend, the Express + Firebase Admin SDK backend, and the Firebase project (Firestore + Auth + Storage) are all in place. Remaining work is polish, testing, and demo preparation for the end-of-semester demo.

## Quick Navigation
* [Project Overview](Project‐Overview)
* [System Requirements](System‐Requirements)
* [Architecture & Design](Architecture‐&‐Design)
* [Use Case Documentation](Use‐Case‐Documentation)
* [Risk Assessment](Risk‐Assessment)
* [Test Plan](Test‐Plan)

## Project Tracking
* [Issues](https://github.com/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/issues)
* [Milestones](https://github.com/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/milestones)

## Tech Stack
* **Frontend:** React 18 + Next.js (Pages Router) + Tailwind CSS in `frontend/`
* **Backend:** Node.js + Express + Firebase Admin SDK in `backend/`
* **Data / Auth / Storage:** Firebase — Firestore + Firebase Auth + Firebase Storage
* **Bilingual:** HE / EN switch across every screen

## Key Features
* Registration & roles (Beneficiary / Volunteer / Admin) — Firebase Auth custom claims; admin is a superset that satisfies any role check
* Assistance Requests (UC-01) — 4-step smart form with draft autosave, document upload, email-verify reminder, and a 6-state lifecycle (`pending → in_progress → awaiting_review → closed`, plus terminal `rejected` and `referred`); `archived` is a separate boolean flag
* Volunteer on-behalf submission (UC-01 A2) — a volunteer submits for a low-digital-literacy beneficiary; the request records `onBehalf` + `submittedBy` and shows an "on behalf" badge for admins
* Suggest alternatives (UC-01 A1) — after submitting, My Requests surfaces up to 3 approved answers in the same category via a simple If-Then rule (not AI)
* Community Answers catalog (UC-02) + Businesses directory (UC-03) — list/filter, business self-registration, detail modal with optional website
* Internal Chat (UC-04) — realtime, participant-only; shows both participants' photo + name via short-lived signed avatar URLs (initials fallback)
* Admin Approval Workflow (UC-05) — businesses, answers, and organizations only become public after admin approval; every action audit-logged
* Lifecycle admin controls — assign volunteer, status transitions, refer-to-partner (pick an answer from the catalog → `referred`), archive, internal notes; volunteer "mark as done"; beneficiary sees statuses + referral and rates on close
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
3. Study [Architecture & Design](Architecture‐&‐Design) for the 3-tier architecture and the 10-entity data model.
4. Read [Use Case Documentation](Use‐Case‐Documentation) for the 5 use cases (UC-01..UC-05).
5. Review [Risk Assessment](Risk‐Assessment) for the 14 documented risks and their mitigations.
6. See the [Test Plan](Test‐Plan) for the test approach (target: ≥10 test cases by 2026-05-24).

## Contact
For questions or to flag a defect, please open an issue in the GitHub repository.

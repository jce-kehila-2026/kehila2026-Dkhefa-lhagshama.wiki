# Push for Fulfillment – Community Platform
Welcome to the project wiki.

A smart community platform for the Ethiopian-Israeli community: connects beneficiaries, NGOs, volunteers, and Ethiopian-community businesses. Supports request management, community directories, internal chat, admin approvals, and impact insights.

## Project Status
**Semester 2 — implementation phase.** Wiki and design are aligned; React + Next.js frontend is being ported from the prototype; Express backend is being scaffolded; Firebase project is set up. All 5 use cases must be live end-to-end by the end-of-semester demo.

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
* Registration & roles (Beneficiary / Business Owner-NGO Rep / Volunteer / Admin) — Firebase Auth custom claims
* Assistance Requests (UC-01) — smart form, document upload, 7-state lifecycle
* Volunteer-on-behalf submission (alternate flow on UC-01)
* Community Answers catalog + Organizations directory + Businesses directory (UC-02, UC-03)
* Internal Chat (UC-04) — restricted to beneficiary + assigned staff
* Admin Approval Workflow (UC-05) — profiles only public after admin approval, every action audit-logged
* Referrals tracking — internal vs external referrals recorded per request for impact dashboards
* Admin Dashboard — impact insights, audit log viewer, taxonomy management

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
3. Study [Architecture & Design](Architecture‐&‐Design) for the 3-tier architecture and the 12-entity data model.
4. Read [Use Case Documentation](Use‐Case‐Documentation) for the 5 use cases (UC-01..UC-05).
5. Review [Risk Assessment](Risk‐Assessment) for the 14 documented risks and their mitigations.
6. See the [Test Plan](Test‐Plan) for the test approach (target: ≥10 test cases by 2026-05-24).

## Contact
For questions or to flag a defect, please open an issue in the GitHub repository.

# Overview

## Background
"Push for Fulfillment" (עמותת דחיפה להגשמה) is an NGO that supports the Ethiopian community in Israel through education, employment, personal empowerment, and social integration, and also provides humanitarian support for Ethiopians in need in Ethiopia.

Today, the organization needs **one digital community platform** that centralizes:
- Submitting a request to the association through a **smart form** (personal details, category, region, urgency, optional documents).
- Searching for **community responses** — a catalog of NGOs, initiatives, public bodies, and the concrete community offerings ("answers") they provide. Filterable by field, region, and target audience.
- A directory of **Ethiopian community businesses**, with free registration and admin approval before public visibility.
- An internal management area where each request receives a **status**, is assigned to staff or volunteer, and is documented for impact measurement (internal-vs-external referrals, geographic split, need categories).

## Goals
- Build a smart community platform that connects beneficiaries, volunteers/staff, businesses, and partner NGOs in one place.
- Enable beneficiaries to submit requests digitally and track them through an internal workflow (status + assignment).
- Enable a volunteer to submit a request on behalf of a beneficiary with low digital literacy.
- Provide searchable directories (community responses + community answers + businesses) with filtering, so users find the right support quickly.
- Track every request referral (internal vs external) so the NGO can measure impact and make data-driven decisions.
- Support the NGO's management with basic impact / insight data (request counts, need categories, geographic segmentation, referral split).

## Scope

### In Scope
- User roles: Community Member (Beneficiary), Business Owner / NGO Representative, Volunteer, Admin. Roles enforced via Firebase Auth custom claims.
- Smart Request Form (UC-01): submission, category + region + urgency selects, document upload, request lifecycle in 7 states.
- Volunteer-on-behalf flow (alternate UC-01).
- Internal request management: status transitions, assignment, audit logging on every state change.
- Community Answers Catalog (UC-02): a catalog of community offerings distinct from the NGO directory.
- Organizations / NGO directory.
- Businesses Directory (UC-03): self-registration, admin approval, search and filter.
- Internal Chat (UC-04): direct communication between beneficiary and assigned staff/volunteer.
- Admin Approval Workflow (UC-05): pending → approved/rejected/needs-changes for businesses and answers.
- Referrals tracking and impact dashboards (counts, needs, geography, internal-vs-external split).
- Suggest Alternatives: simple If-Then rules when a request does not fit the association.
- Bilingual (HE/EN) UI across every screen.

### Out of Scope
- Full AI/ML smart-routing engine (beyond simple rule-based suggestions).
- Native mobile apps (iOS / Android) — web platform only.
- Payments / donations processing.
- Multilingual support beyond Hebrew and English.
- Deep integrations with external government systems or third-party NGO systems.

## Target Users
- **Community Members / Beneficiaries** — submit requests, browse community responses, view businesses, chat with staff.
- **Business Owners (Ethiopian community businesses)** — register and manage business profile after admin approval.
- **Partner NGOs / Organizations / Public bodies** — appear in the community responses directory and provide answers (offerings) under their profile.
- **Volunteers / Staff** — handle assigned requests, communicate with beneficiaries via chat, may submit requests on behalf of beneficiaries.
- **Admin** — approve profiles and answers, manage requests, manage taxonomies (categories / regions), view impact insights and audit logs.

## Tech Stack
- **Frontend:** React 18 + Next.js (Pages Router) + Tailwind CSS in `frontend/`.
- **Backend:** Node.js + Express + Firebase Admin SDK in `backend/`.
- **Data / Auth / Storage:** Firebase — Firestore (DB), Firebase Auth (with custom claims for roles), Firebase Storage (uploads).
- **Deploy target:** Firebase Hosting for the frontend; Cloud Run or Vercel for the Express backend (final decision in M5).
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
- **Semester B (current):** implement the MVP — all 5 use cases live end-to-end, deployed to Firebase Hosting, end-to-end demo with the customer (NGO).

### Hard deadlines confirmed with the professor
- **2026-05-24** — wiki Test Plan filled with at least 10 test cases.
- **End of semester** — fully working app + complete wiki documentation. All 5 use cases must be live in the demo (none mocked). Demo must work in both HE and EN.

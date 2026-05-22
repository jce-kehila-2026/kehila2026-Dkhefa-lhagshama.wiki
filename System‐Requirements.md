## Functional Requirements

- **Registration & Roles** — multi-user access for Beneficiaries, Business Owners / NGO Representatives, Volunteers, and Admins. Roles are enforced via Firebase Auth custom claims (`beneficiary | businessOwner | volunteer | admin`).
- **Assistance Requests (UC-01)** — beneficiaries submit a Smart Request Form (category, region, urgency, description, optional attachments). The system validates inputs, uploads attachments to Firebase Storage, and creates a `requests` document with `status: pending`. The request lifecycle has 7 states: `pending → inReview → assigned → inProgress → resolved` (with branches to `needsChanges` and `rejected`).
- **Volunteer-on-Behalf Submission** — a volunteer can fill the request form on behalf of a beneficiary with low digital literacy. The submission is recorded with `submittedBy: volunteer` and `beneficiaryId: <beneficiary>`. Mitigates Risk #4 (Low Digital Literacy).
- **Community Answers Catalog (UC-02)** — a catalog of community offerings (`answers`), each with description, target audience, external link, and an optional "apply via site" action when `acceptsInAppRequest = true`. Distinct from the organizations/NGO directory: an organization can provide multiple answers. Filterable by category, region, and target audience.
- **Organizations / NGO Directory** — profile pages for partner organizations (NGOs, initiatives, public bodies). Filterable by field, region, and target audience. Used as the source of community answers.
- **Businesses Directory (UC-03)** — Ethiopian community businesses with self-registration, admin approval before public visibility, search, and filtering by category and region.
- **Internal Chat (UC-04)** — direct communication between a beneficiary and the assigned volunteer/staff for an open request. Restricted to the request's `beneficiaryId` and `assignedTo` participants. Mitigates Risk #5 (Chat Abuse).
- **Approval Workflow (UC-05)** — the system shall prevent any Business / NGO / Answer profile from appearing publicly until an Admin approves it. Approve / reject / request-changes actions are gated by the `admin` role.
- **Referrals & Impact Tracking** — every request can be referred internally (to a staff member or volunteer) or externally (to another NGO, business, or community answer). Each referral is recorded in a `referrals` collection with `targetType` (`internal_staff | external_org | external_business | answer`), `outcome` (`pending | accepted | declined | completed`), `createdBy`, and `notes`. Used for impact dashboards (counts, need categories, geographic segmentation, internal-vs-external referral split).
- **Audit Logging** — every approval action, state transition, and admin write is recorded in an immutable `auditLogs` collection. Supports rollback investigation and accountability. Mitigates Risk #2 (Edit-Everything Site Breakage).
- **Suggest Alternatives** — when a request does not fit the association, the system suggests alternative organizations or community answers based on simple If-Then rules (MVP). Smart routing / AI is intentionally out of scope (see Risk #1).

## Non-Functional Requirements

- **Security & Privacy** — access control is enforced server-side via Firebase Auth custom claims and Firestore Security Rules (deny-by-default; per-collection allow-rules). All Firestore writes that need server trust go through the Express backend (Firebase Admin SDK). Sensitive document uploads are stored in an isolated Firebase Storage bucket. Audit logs record every admin write.
- **Bilingual (HE / EN)** — every user-facing screen must work in both Hebrew and English. The HE/EN switch is wired across the app and the demo must function in both languages.
- **Accessibility** — large fonts, high contrast, keyboard navigation, screen-reader-friendly labels. The Volunteer-on-Behalf flow is itself an accessibility mitigation for users with low digital literacy.
- **File Safety** — uploads restricted by MIME type and size. Antivirus scanning runs on every uploaded file. Executable file types are rejected. Mitigates Risk #8 (Malicious / Unsafe File Uploads).
- **Admin Dashboard** — Admin has access to: pending profiles queue, request management board, impact insights (counts, geographic split, need categories, referral split), audit log viewer.
- **Reliability** — daily backups of Firestore data; rollback supported via the audit log + version history on critical collections (Risk #2 mitigation).
- **Scalability** — built on Firebase managed services (Firestore + Storage + Hosting); the Express backend is stateless and can run on Cloud Run / Vercel.
- **Maintainability** — vertical slicing per use case (one owner per UC, end-to-end). Patterns documented in `backend/docs/patterns.md` so any teammate can pick up a new slice.

## System Boundary

In scope of this MVP: the 5 use cases UC-01..UC-05 with the data model documented in the Class Diagram (12 entities). Out of scope: native mobile apps, payments / donations, full multilingual beyond HE/EN, AI smart-routing beyond simple rules, and deep integrations with government or external NGO systems.

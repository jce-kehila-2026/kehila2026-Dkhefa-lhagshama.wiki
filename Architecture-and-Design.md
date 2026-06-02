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

<img width="1887" height="735" alt="image" src="https://github.com/user-attachments/assets/8061c60a-b0e9-49dc-b775-9159c6138f3a" />

**Presentation Layer** — user-facing screens, grouped by section
- **Home Screen** — landing page with live impact numbers and the two primary calls to action (request help from Push for Fulfillment / find community answers)
- **Auth** — Login, Register
- **Requests** — Smart Request Form, My Requests, Request Detail
- **Community** — Answers Directory, Organizations Directory, Businesses Directory
- **Business Registration** — free-registration form for community businesses
- **Chat** — Chat List, Chat Window (staff ↔ beneficiary on an open case)
- **Admin** — Admin Dashboard, Approval Queue, Request Management Board, Notifications
- **Language Switcher** — HE / EN toggle available across the app

**Logic Layer** — application services, grouped by concern
- **Identity** — AuthService, ValidationService
- **Requests** — RequestService, ReferralService, ApprovalWorkflowService
- **Directory** — DirectoryService, BusinessRegistrationService
- **Messaging** — ChatService, NotificationService
- **Cross-cutting** — AuditLogService, InsightsService

**Data Layer** — stored domain entities (grouped by aggregate)
- **Identity** — Users, Audit Logs
- **Cases** — Requests, Referrals, Attachments
- **Catalog** — Organizations, Answers, Businesses
- **Messaging** — Chats, Messages
- **Taxonomy** — Categories, Regions

### Class Diagram

The data model covers the 12 entities of the platform — `users`, `requests`, `referrals`, `organizations`, `answers`, `businesses`, `chats`, `messages`, `attachments`, `auditLogs`, and the shared taxonomies `categories` and `regions` — with their attributes, operations, and associations.

<img width="1636" height="1625" alt="image" src="https://github.com/user-attachments/assets/5358d161-b918-4b92-8547-5c818ab49eed" />

Layout convention: hub entities (`users`, `requests`, `referrals`, `chats`) are placed in the center column, reference/catalog data (`categories`, `regions`, `organizations`, `answers`) on the left, and leaf entities (`businesses`, `attachments`, `messages`, `auditLogs`) on the right. Association lines are orthogonal to keep relationships readable.

`referrals.targetId` is a typed polymorphic reference resolved through `targetType` (`internal_staff` | `external_org` | `external_business` | `answer`); it is intentionally not drawn as an association to avoid four overlapping arrows from the same class. The structural edges — `requests → referrals` and `users → referrals` (createdBy) — are drawn.

### Recent schema additions

Three attribute additions extend the model beyond the base entities; all are defined in `generate_mdj.py` and reflected in the regenerated `db-design.mdj`:

- **`users.photoURL`** — an optional profile photo, stored as a Firebase Storage path and served to chat participants through a short-lived signed URL, so a beneficiary sees the name and face of the volunteer handling their case.
- **`businesses.website`** — an optional external website for a community business, surfaced in the directory's detail view.
- **`requests`** — the case lifecycle is now explicit: a refined `status` enum, an `archived` flag, a structured `attachments` array (`{ name, path, type, size, uploadedBy }`), and an embedded `referral` (`{ answerId, partnerName, note, referredAt, referredBy }`) that records a hand-off to a partner organisation.

### Request Lifecycle

A request moves through a small set of states governed by a **server-side transition map** — illegal moves are rejected by the API. Every transition is timestamped as a `requestEvents` record, which is what powers the admin Insights dashboard (volume over time, average resolution time, per-volunteer workload).

| State | Meaning | Set by |
|---|---|---|
| `pending` | Submitted, awaiting triage | beneficiary (on submit) |
| `in_progress` | Assigned to a volunteer / handler | admin |
| `awaiting_review` | Volunteer marked the case done | assigned volunteer |
| `closed` | Admin confirmed resolution (beneficiary rating opens) | admin |
| `referred` | Handed off to a partner organisation from the Answers catalog | admin |
| `rejected` | Cannot be handled | admin |

`archived` is a separate boolean flag rather than a state, so `closed` and `referred` cases stay queryable for statistics while dropping out of the active queues. The admin may **reopen** a closed case (`closed → in_progress`) or **send back** one that is awaiting review. Uploaded documents are private: admins and the assigned volunteer view them only through a re-minted short-lived signed URL, never a public link.

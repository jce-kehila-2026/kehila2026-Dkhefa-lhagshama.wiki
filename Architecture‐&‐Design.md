---

---

# Overview

**Push for Fulfillment** is a web community platform that connects beneficiaries of the NGO (עמותת דחיפה להגשמה) with staff/volunteers, partner organizations, and Ethiopian-community businesses. Beneficiaries submit assistance requests, search a directory of community responses and businesses, and chat with the staff/volunteer assigned to their request. Admins approve public profiles, assign requests, and review impact data.

The system is organized as a **classic 3-Tier Architecture** — Presentation, Logic, and Data. A 3-tier layout fits our context: a small team, a single client type (web), an MVP scope, and clear separation between UI, business rules, and persistence.

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Presentation [Presentation Layer - Web Client]
      UI1[Login / Register]
      UI2[Smart Request Form]
      UI3[My Requests]
      UI4[Community Responses Directory]
      UI5[Businesses Directory]
      UI6[Internal Chat]
      UI7[Admin Dashboard]
      UI8[Profile Approval Queue]
      UI9[Language Switcher HE/EN]
    end

    subgraph Logic [Logic Layer - Cloud Functions / Client SDK]
      L1[AuthService]
      L2[RBAC Guard]
      L3[RequestService]
      L4[DirectoryService]
      L5[BusinessRegistrationService]
      L6[ApprovalWorkflowService]
      L7[ChatService]
      L8[UploadValidator]
      L9[NotificationService]
      L10[AuditLogService]
      L11[InsightsService]
    end

    subgraph Data [Data Layer - Firebase]
      D1[(Cloud Firestore)]
      D2[(Firebase Auth)]
      D3[(Firebase Storage)]
      D4[(Firebase Cloud Messaging)]
    end

    Presentation --> Logic
    Logic --> Data
```

<br>

# Presentation Layer

The Presentation Layer manages all user interactions. It displays pages, captures user input, and shows feedback or errors.

## Key Components:

| Component | Responsibility |
|---|---|
| Login / Register Page | Account creation and sign-in for all roles (Beneficiary, Business Owner, Volunteer, Admin). |
| Smart Request Form | Digital assistance request (category, region, urgency, description, document upload). Implements UC-01. |
| My Requests | Beneficiary view of their submitted requests, status, and assigned staff/volunteer. |
| Community Responses Directory | Browsable list of partner NGOs / initiatives / public bodies with filters (field, region, target audience). Implements UC-02. |
| Businesses Directory | Browsable list of approved Ethiopian-community businesses with category/region filters. Implements UC-03. |
| Internal Chat UI | Conversation view between a beneficiary and the assigned volunteer/staff, scoped to a specific request. Implements UC-04. |
| Business Registration Page | Self-service form where a business owner submits a profile for admin approval. |
| Admin Dashboard | Overview of pending approvals, open requests, and impact insights (counts by category/region). |
| Profile Approval Queue | Admin review screen for pending Business / NGO profiles with Approve / Reject / Needs-Changes actions. Implements UC-05. |
| Request Management Board | Admin/volunteer view for assigning, updating status, and adding notes to requests. |
| Notifications Panel | In-app surface for status updates, new chat messages, and admin decisions. |
| Language Switcher | HE/EN toggle. Stored per-user and applied across the UI. |

<br>

# Logic Layer

The Logic Layer enforces business rules, validates input, orchestrates workflows between UI and data, and guards access according to user role. In our deployment these services run partly in the client SDK and partly in Firebase Cloud Functions (for anything privileged or shared).

## Key Components:

| Component | Responsibility |
|---|---|
| AuthService | Registration, login, session, and password reset. Wraps Firebase Authentication. |
| RBAC Guard | Role-based access check on every protected action. Uses Firebase Auth custom claims (`beneficiary` / `businessOwner` / `volunteer` / `admin`). Mitigates Risk #6 (RBAC misconfiguration). |
| RequestService | Validates the Smart Request Form, saves requests, updates status, and runs the rule-based "suggest alternatives" step when a request is not a fit for the NGO. |
| DirectoryService | Filters and paginates the community-responses and businesses directories (by category, region, audience). |
| BusinessRegistrationService | Accepts business-profile submissions and routes them to the approval queue in Pending state. |
| ApprovalWorkflowService | Handles state transitions for business and NGO profiles (Pending → Approved / Rejected / Needs Changes) and publishes approved profiles to the public directory. |
| ChatService | Authorizes chat access (only beneficiary + assigned volunteer/staff), stores and retrieves messages, updates delivery status. Mitigates Risk #5 (chat abuse). |
| UploadValidator | Checks file type, size, and triggers antivirus scanning of attachments before they are usable. Mitigates Risk #8 (malicious uploads). |
| NotificationService | Sends in-app notifications (via Cloud Messaging) and emails when request status changes or a profile is approved. |
| AuditLogService | Records every admin/volunteer action (approve, reject, assign, edit) for traceability and rollback support. Mitigates Risk #2 and #6. |
| InsightsService | Aggregates anonymized counts (requests per category, per region, over time) to feed the Admin Dashboard. |
| ValidationService / Exception Handler | Central input validation and error-to-message translation for the UI. |

<br>

# Data Layer

The Data Layer stores and retrieves all system data and manages media uploads.

## Key Components:

| Component | Responsibility |
|---|---|
| Cloud Firestore | Primary NoSQL data store. Holds users, requests, organizations, businesses, chats, messages, attachments metadata, audit logs, and lookup data. |
| Firebase Authentication | Identity store: credentials, email/phone verification, and role assignment via custom claims. |
| Firebase Storage | Binary storage for uploaded documents attached to requests. Access controlled by Firebase Security Rules, not public folders. |
| Firebase Cloud Functions | Server-side triggers for privileged logic (approvals, scans, notifications, audit writes). |
| Firebase Cloud Messaging | Delivery channel for in-app/push notifications. |
| Backup & Version History | Daily Firestore exports plus per-document version snapshots for admin-editable content. Supports rollback after mistakes (Risk #2). |

# Database Design

We use **Cloud Firestore** (document-oriented NoSQL). The schema below lists every collection, its fields, their types, and the logical relationships to other collections. References use document IDs.

## Collections

### `users`
Stores all accounts regardless of role. Document ID = Firebase Auth UID.

| Field | Type | Notes |
|---|---|---|
| userId | string (PK) | Firebase Auth UID |
| role | enum | `beneficiary` / `businessOwner` / `volunteer` / `admin` |
| fullName | string | |
| email | string | unique |
| phone | string | optional |
| language | enum | `he` / `en`, default `he` |
| status | enum | `active` / `suspended` |
| createdAt | timestamp | |

### `requests`
Assistance requests submitted by beneficiaries (UC-01).

| Field | Type | Notes |
|---|---|---|
| requestId | string (PK) | |
| beneficiaryId | string (FK → `users`) | |
| category | string (FK → `categories`) | |
| region | string (FK → `regions`) | |
| urgency | enum | `low` / `medium` / `high` |
| description | string | |
| attachments | array&lt;string&gt; | IDs referencing `attachments` |
| status | enum | `pending` / `inReview` / `assigned` / `inProgress` / `resolved` / `rejected` / `needsChanges` |
| assignedTo | string (FK → `users`) | nullable |
| suggestedAlternatives | array&lt;string&gt; | IDs from `organizations`, filled by rule-based engine |
| createdAt | timestamp | |
| updatedAt | timestamp | |

### `organizations`
The community-responses directory (partner NGOs, initiatives, public bodies).

| Field | Type | Notes |
|---|---|---|
| orgId | string (PK) | |
| name | string | |
| field | string (FK → `categories`) | |
| region | string (FK → `regions`) | |
| targetAudience | string | |
| description | string | |
| contactInfo | map | `{ email, phone, website }` |
| status | enum | `pending` / `approved` / `rejected` / `needsChanges` |
| approvedBy | string (FK → `users`) | nullable |
| approvedAt | timestamp | nullable |
| createdAt | timestamp | |

### `businesses`
Ethiopian-community business directory.

| Field | Type | Notes |
|---|---|---|
| businessId | string (PK) | |
| ownerId | string (FK → `users`) | |
| name | string | |
| category | string | |
| region | string (FK → `regions`) | |
| description | string | |
| contact | map | `{ phone, email, address }` |
| status | enum | `pending` / `approved` / `needsChanges` / `rejected` |
| approvedBy | string (FK → `users`) | nullable |
| approvedAt | timestamp | nullable |
| createdAt | timestamp | |

### `chats`
One chat per request (UC-04).

| Field | Type | Notes |
|---|---|---|
| chatId | string (PK) | |
| requestId | string (FK → `requests`) | 1:1 |
| participants | array&lt;string&gt; | beneficiary + assigned staff/volunteer |
| lastMessageAt | timestamp | |

### `messages` (subcollection of `chats`)

| Field | Type | Notes |
|---|---|---|
| messageId | string (PK) | |
| senderId | string (FK → `users`) | |
| content | string | |
| timestamp | timestamp | |
| status | enum | `pending` / `sent` / `delivered` / `read` |

### `attachments`
Metadata for files stored in Firebase Storage.

| Field | Type | Notes |
|---|---|---|
| attachmentId | string (PK) | |
| requestId | string (FK → `requests`) | |
| filename | string | original name |
| storagePath | string | Firebase Storage path |
| mimeType | string | |
| size | number | bytes |
| scanStatus | enum | `pending` / `clean` / `infected` |
| uploadedBy | string (FK → `users`) | |
| uploadedAt | timestamp | |

### `auditLogs`
Append-only record of sensitive actions.

| Field | Type | Notes |
|---|---|---|
| logId | string (PK) | |
| actorId | string (FK → `users`) | |
| action | string | e.g. `approve_business`, `assign_request`, `edit_profile` |
| entityType | string | `business` / `request` / `organization` / `profile` |
| entityId | string | |
| timestamp | timestamp | |
| details | map | free-form before/after values |

### `categories` (lookup)

| Field | Type | Notes |
|---|---|---|
| categoryId | string (PK) | |
| nameHe | string | |
| nameEn | string | |

### `regions` (lookup)

| Field | Type | Notes |
|---|---|---|
| regionId | string (PK) | |
| nameHe | string | |
| nameEn | string | |

## Entity Relationships

```mermaid
erDiagram
    USERS ||--o{ REQUESTS : "submits"
    USERS ||--o{ BUSINESSES : "owns"
    USERS ||--o{ AUDITLOGS : "performs"
    USERS ||--o{ MESSAGES : "sends"
    REQUESTS ||--o{ ATTACHMENTS : "has"
    REQUESTS ||--|| CHATS : "has"
    CHATS ||--o{ MESSAGES : "contains"
    CATEGORIES ||--o{ REQUESTS : "classifies"
    CATEGORIES ||--o{ ORGANIZATIONS : "classifies"
    REGIONS ||--o{ REQUESTS : "locates"
    REGIONS ||--o{ ORGANIZATIONS : "locates"
    REGIONS ||--o{ BUSINESSES : "locates"
```

# Quality Attributes

How each cross-cutting concern is addressed across the layers. Risk numbers refer to the [Risk Assessment](Risk‐Assessment) page.

| Concern | Where it lives | How we address it |
|---|---|---|
| Security & Privacy | Logic + Data | Firebase Auth for identity; custom claims for role; Firestore Security Rules + RBAC Guard on every protected action; sensitive fields encrypted. Mitigates Risk #3. |
| Data Integrity | Logic | ApprovalWorkflowService enforces state transitions; AuditLogService records every admin/volunteer action; daily backups + version history. Mitigates Risk #2. |
| Upload Safety | Logic + Data | UploadValidator checks type/size; Cloud Function triggers antivirus scan; isolated Storage bucket with strict rules. Mitigates Risk #8. |
| Abuse Prevention (chat, registrations) | Logic | Chat access limited to beneficiary + assigned volunteer/staff; report/block actions; rate limiting on registrations; admin approval of public profiles. Mitigates Risk #5, #7. |
| Accessibility / Digital Literacy | Presentation | Simple UI, large fonts, high contrast, "volunteer fills on behalf" mode, short onboarding. Mitigates Risk #4. |
| Internationalization (HE/EN) | Presentation + Data | `language` field on each user; UI i18n dictionaries; lookup collections store names in both languages. |
| Scalability | Data | Firestore scales horizontally; heavy queries avoided via denormalized lookup fields and pagination. |

# Proposed Technology Stack

| Layer | Technology | Reason |
|---|---|---|
| Frontend | React (web) | Matches the `npm run dev` setup in the repo; team familiarity; strong i18n tooling for HE/EN. |
| Hosting | Firebase Hosting | Integrates natively with the rest of the stack and provides HTTPS + CDN out of the box. |
| Authentication | Firebase Authentication | Handles email/password, session, and role via custom claims. |
| Database | Cloud Firestore (NoSQL) | Flexible schema for evolving request forms; real-time updates for chat and dashboards; small-team friendly. |
| File Storage | Firebase Storage | Direct integration with Firebase Auth rules; per-user path isolation. |
| Server-side Logic | Firebase Cloud Functions | Hosts privileged workflows (approvals, audit writes, file scans, notifications). |
| Notifications | Firebase Cloud Messaging + email (SMTP) | In-app push + email for status changes and approvals. |

---

---

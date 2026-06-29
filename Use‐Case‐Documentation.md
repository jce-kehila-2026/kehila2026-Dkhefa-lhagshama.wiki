## System Actors

\- Community Member (Beneficiary)

\- Business Owner

\- Volunteer

\- Admin

\- Database (Secondary Actor)

> The platform implements four roles as Firebase Auth custom claims: Beneficiary, Volunteer, Business Owner, and Admin (a superset). Any signed-in user may submit a business for approval, so the Business Owner capability is open to all authenticated members.

## Use-Case UML

<img width="1884" height="1239" alt="usecase" src="https://github.com/user-attachments/assets/a19c6bfc-251b-41a2-9eff-46163f1643ca" />

> Note: `usecase.png` predates the operational, chat, and notification use cases. It should be re-exported to reflect UC-06 through UC-13 and the full actor set (Beneficiary, Volunteer, Business Owner, Admin, plus the System/NotificationService and Database secondary actors).

# Use-Case Templates

## User Use cases:
## UC-01: Submit Assistance Request
**Name:** Submit Assistance Request  
**Brief Description:** A community member submits a digital assistance request through a smart form and can attach documents. A volunteer may submit on behalf of a beneficiary with low digital literacy.  
**Actors:** Primary: Community Member<br>Alternate Primary: Volunteer (when filling on behalf)<br>Secondary: Database  
**Preconditions:**
- User is logged in.
- System is available.
**Basic Flow:**
1. User selects “Submit Assistance Request”.
2. System displays the Smart Request Form.
3. User fills request details (category + region + urgency).
4. User uploads documents (if needed).
5. User submits the request.
6. System validates fields and uploads.
7. System saves the request in the database with status “Pending”.
8. System shows confirmation and notifies Admin.
**Alternate Flow:**
- A1 (Suggest alternatives — implemented): after the request is submitted, the "My Requests" view surfaces up to 3 approved answers in the same category, fetched via the public `GET /api/suggestions?category=`. This is a simple If-Then rule (not AI) so the member sees relevant community responses immediately.
- A2 (Volunteer fills on behalf — implemented, extends UC-01): a volunteer authenticates with their account, selects "submit on behalf of <beneficiary>", and completes the form for the beneficiary. The request is recorded with `onBehalf: true` and `submittedBy: <volunteer-uid>` (with `submittedByRole`); the volunteer acts as steward and the admin detail view shows an "on behalf" badge. Mitigates Risk #4 (Low Digital Literacy).
**Exception Flows:**
- E1: Missing/invalid required fields → system shows errors and blocks submission.
- E2: Invalid file type/size → system rejects file and asks for a valid upload.
- E3: Database error → system shows failure message and saves as draft if possible.
**Postconditions:**
- Request is stored and visible to Admin for review and assignment.
- Request lifecycle starts in `pending` and transitions through `pending → in_progress → awaiting_review → closed`, with terminal branches to `rejected` and `referred` (a hand-off to a partner from the answers catalog; `referred` sets `archived = true`). `archived` is a separate boolean flag — archived requests leave the active queues but remain in statistics. (The full state list matches the `requests.status` enum on the class diagram.)

---

## UC-02: Find Community Response
**Name:** Find Community Response  
**Brief Description:** A community member browses the community response directory (NGOs/initiatives/public bodies) and filters results.  
**Actors:** Primary: Community Member<br>Secondary: Database  
**Preconditions:**
- Directory data exists in the system.
**Basic Flow:**
1. User opens “Find Community Response”.
2. System displays directory and filters.
3. User selects filters (category/region/target audience).
4. System queries the database.
5. System shows matching results.
6. User opens a profile to view details and contact options.
**Alternate Flow:**
- A1: No results found → system suggests changing filters or related categories.
**Exception Flows:**
- E1: Database query fails → system shows retry message.
**Postconditions:**
- User finds relevant organizations and their details.

---

## UC-03: View Businesses Directory
**Name:** View Businesses Directory  
**Brief Description:** A community member browses Ethiopian-community businesses and filters by category/region.  
**Actors:** Primary: Community Member<br>Secondary: Database  
**Preconditions:**
- Approved business profiles exist.
**Basic Flow:**
1. User opens “View Businesses Directory”.
2. System displays businesses list and filters.
3. User selects filter/sort options.
4. System retrieves results from database.
5. System displays business profiles.
6. User opens a business profile to view services and contact details.
**Exception Flows:**
- E1: Database query fails → system shows retry message.
**Postconditions:**
- User views business services and contact information.

---

## UC-04: Use Internal Chat
**Name:** Use Internal Chat  
**Brief Description:** The beneficiary communicates with assigned volunteer/staff through an internal chat linked to a request.  
**Actors:** Primary: Community Member<br>Secondary: Volunteer/Staff<br>Secondary: Database  
**Preconditions:**
- A request exists.
- A volunteer/staff member is assigned to the request (`assignedVolunteerId` is set).
**Basic Flow:**
1. User opens the request.
2. User selects “Use Internal Chat”.
3. System displays chat history.
4. User sends a message.
5. System stores the message in the database.
6. Assigned volunteer/staff replies.
7. System stores the reply and updates the conversation.
**Exception Flows:**
- E1: User not authorized (not assigned) → system blocks chat access.
- E2: Message delivery fails → system retries and marks as pending.
**Postconditions:**
- Messages are saved and linked to the request.

---

## UC-05: Approve Directory Entry (Business / Answer)
**Name:** Approve Directory Entry (Business / Answer)  
**Brief Description:** Admin reviews submitted directory entries and approves them before they appear publicly. There are two approvable entity types: a **Business** (a community-owned business in the `businesses` collection) and an **Answer** (a partner organization, initiative, or public body in the `answers` collection). Partner organizations are modeled as answers; there is no separate organizations collection.  
**Actors:** Primary: Admin<br>Secondary: Business Owner / submitter, Database  
**Preconditions:**
- Admin is logged in.
- A business or answer entry exists with status “Pending”.
**Basic Flow:**
1. Admin opens the approval queue (pending businesses and answers).
2. Admin selects a pending entry.
3. Admin reviews the entry's details.
4. Admin approves the entry.
5. System updates the entry's status to “Approved” in the database (`businesses` or `answers`).
6. System publishes the entry in the corresponding public directory (Businesses Directory or Community Responses).
7. System logs the action to the admin audit log.
**Alternate Flow:**
- A1: Admin rejects the entry → system sets its status to rejected and notifies the submitter.
**Exception Flows:**
- E1: Database update fails → system shows error and does not publish.
**Postconditions:**
- The approved business or answer becomes visible publicly in its directory.

**Related admin capabilities:** Beyond profile approval, the admin governs the request lifecycle — assigning a volunteer (`assignedVolunteerId`), driving status transitions, and **referring a request to a partner** (picking an answer from the live catalog, which moves the request to `referred`). The admin (and the assigned volunteer) can **view a request's private documents**: attachments are not public — Storage denies all client reads, so a document is opened only through a short-lived (~1h) server-minted signed URL (`GET /api/requests/:id/attachments/:name`). Every governing action is written to the admin-only audit log.

---

## Volunteer Operational Use Cases

These use cases cover the **Volunteer Operational Hub** (`/volunteer-hub`) and the admin operations that govern it. They extend the request lifecycle defined in UC-01 / UC-05 — a request now also moves between the **available pool** and a volunteer's **assigned** list.

## UC-06: Browse Pool and Claim a Request
**Name:** Browse Pool and Claim a Request  
**Brief Description:** A volunteer browses the available request pool and claims a request they want to handle. The admin later approves one claimant from the claim list (UC-10).  
**Actors:** Primary: Volunteer<br>Secondary: Admin (approves the claim), Database  
**Preconditions:**
- Volunteer is logged in (role `volunteer` or `admin`).
- One or more requests are in the available pool (`poolStatus` = available).
**Basic Flow:**
1. Volunteer opens the Volunteer Operational Hub and selects "Available pool".
2. System displays the pool, **priority-sorted** (urgency → deadline → previously-taken) via `GET /api/volunteer/pool`.
3. Volunteer opens a request to review its details.
4. Volunteer claims the request and adds a short note (`POST /api/volunteer/pool/:id/claim`).
5. System records a `claims[]` entry (`{ volunteerId, note, claimedAt }`) and sets `hasClaims = true`.
6. System shows confirmation; the request stays in the pool until an admin assigns it (UC-10).
**Alternate Flow:**
- A1: A request flagged `wasPreviouslyTaken` (returned to the pool by a self-drop, UC-08) appears in the pool with a "previously taken" indicator so it is not orphaned.
**Exception Flows:**
- E1: Request already assigned/removed from the pool → system reports it is no longer available.
- E2: Volunteer has already claimed this request → system blocks a duplicate claim.
**Postconditions:**
- The volunteer's claim is recorded for admin review; the request remains in the pool.

---

## UC-07: Edit Urgency / Deadline on an Assigned Request
**Name:** Edit Urgency / Deadline on an Assigned Request  
**Brief Description:** A volunteer adjusts the urgency or deadline of a request assigned to them as the situation changes. The change takes effect immediately and is logged.  
**Actors:** Primary: Volunteer<br>Secondary: Database  
**Preconditions:**
- Volunteer is logged in.
- The request is assigned to this volunteer (appears in `GET /api/volunteer/assigned`).
**Basic Flow:**
1. Volunteer opens "My assigned requests" in the hub.
2. Volunteer opens an assigned request and edits `urgency` and/or `deadline`.
3. Volunteer saves (`PATCH /api/volunteer/requests/:id`).
4. System applies the change immediately and writes an audit-log entry.
5. System reflects the new urgency/deadline (which also affects pool prioritization if the request later returns to the pool).
**Exception Flows:**
- E1: Volunteer is not the assignee → system blocks the edit.
- E2: Invalid value (e.g. past deadline) → system shows an error and does not save.
**Postconditions:**
- The request's urgency/deadline are updated and the change is recorded in the audit log.

---

## UC-08: Self-Drop a Stuck Request with a Report
**Name:** Self-Drop a Stuck Request with a Report  
**Brief Description:** A volunteer who cannot continue with an assigned request drops it with a report describing the outcome; the request returns to the pool flagged "previously taken".  
**Actors:** Primary: Volunteer<br>Secondary: Database  
**Preconditions:**
- Volunteer is logged in.
- The request is assigned to this volunteer.
**Basic Flow:**
1. Volunteer opens an assigned request and selects "drop".
2. Volunteer writes a report and picks an outcome: `done`, `reached`, or `stuck` (`POST /api/volunteer/requests/:id/drop`).
3. System appends a `dropReports[]` entry (`{ volunteerId, outcome, note, droppedAt }`).
4. System returns the request to the available pool, sets `wasPreviouslyTaken = true`, and clears the assignment.
5. System shows confirmation; the request reappears in the pool (UC-06) with a "previously taken" flag.
**Exception Flows:**
- E1: Volunteer is not the assignee → system blocks the drop.
- E2: Missing report/outcome → system blocks submission.
**Postconditions:**
- The request is back in the pool, flagged as previously taken, with the drop report retained for admin visibility.

---

## UC-09: Admin Creates a Task Request (Per-File Privacy)
**Name:** Admin Creates a Task Request  
**Brief Description:** An admin authors an operational task request for volunteers to pick up, controlling per-file whether attachments are visible to volunteers.  
**Actors:** Primary: Admin<br>Secondary: Volunteer (will claim it), Database  
**Preconditions:**
- Admin is logged in.
**Basic Flow:**
1. Admin opens the operational dashboard and selects "create task request".
2. Admin fills the task details (title, category, urgency, deadline).
3. Admin attaches files; for each file the admin sets `volunteerVisible` (uploads use `?volunteerVisible=`). Task attachments default to **private**.
4. Admin submits (`POST /api/admin/requests/task`).
5. System creates the request with `origin = admin`, `requestType = task`, badged "from admin".
6. System places the task in the available pool for volunteers to claim (UC-06); only files marked `volunteerVisible` are projected into volunteer-facing responses.
**Exception Flows:**
- E1: Missing required fields → system blocks creation.
- E2: Invalid file type/size → system rejects the file.
**Postconditions:**
- An admin-authored task request is available in the pool, with private files withheld from volunteers by default. (See Risk #15.)

---

## UC-10: Admin Reviews Multiple Claimants and Assigns
**Name:** Admin Reviews Multiple Claimants and Assigns  
**Brief Description:** When several volunteers have claimed the same request, the admin reviews the claim list and assigns one volunteer.  
**Actors:** Primary: Admin<br>Secondary: Database  
**Preconditions:**
- Admin is logged in.
- A request has one or more claims (`hasClaims = true`, surfaced in the admin "needs-attention" queue / `requestsWithClaims`).
**Basic Flow:**
1. Admin opens the request from the operational dashboard.
2. System displays the `claims[]` list with each claimant and their note.
3. Admin selects one volunteer to assign.
4. System assigns the request to that volunteer, **clears the other claims**, and removes it from the pool.
5. System logs the assignment to the admin audit log.
**Alternate Flow:**
- A1 (Matcher-assisted assignment — implemented): instead of (or alongside) reviewing self-claimants, the admin opens a ranked list of suggested volunteers via `GET /api/admin/requests/:id/candidates`. A transparent, rule-based matcher (`backend/src/lib/matchVolunteers.ts`) scores volunteers by category fit, current workload, day-aware availability, and language, and each candidate card shows **reason chips** explaining why they ranked where they did. This is an explainable If-Then ranking, not AI. The admin assigns directly from this ranking, after which the flow continues as in step 4.
- A2: Admin reviews and approves a volunteer's category request (`requestedCategories[]` → `approvedCategories[]`), an informational permission (see Architecture).
**Exception Flows:**
- E1: Request already assigned → system reports it is no longer claimable.
**Postconditions:**
- The request is assigned to one volunteer; competing claims are cleared.

---

## Chat Collaboration Use Cases

These use cases extend the internal chat (UC-04). They cover ending a case by mutual agreement, exchanging files inside the chat, and keeping the beneficiary informed by email. See the **Architecture & Design** page ("Chat collaboration: consent-close, attachments, notifications") for the data model and endpoints.

## UC-11: Close a Request/Chat by Mutual Consent
**Name:** Close a Request/Chat by Mutual Consent  
**Brief Description:** Either the beneficiary or the assigned volunteer proposes closing the request/chat; the other party must confirm before the case is actually closed, so no side can end an open case unilaterally.  
**Actors:** Primary: Community Member or Volunteer (either may initiate)<br>Secondary: Database  
**Preconditions:**
- The request is open and a volunteer is assigned to it.
- Both parties are participants on the request's chat.
**Basic Flow:**
1. One party (beneficiary or assigned volunteer) opens the request/chat and selects "close".
2. System records a pending close proposal on the request (`closeRequest = { requestedBy, requestedAt, status: pending }`) via `POST /api/requests/:id/close` (beneficiary) or `POST /api/volunteer/requests/:id/close` (volunteer).
3. System notifies the other party that a close has been proposed.
4. The other party opens the request and confirms the close (the same endpoint, acting as confirmation).
5. System transitions the request to `closed`, sets `chats.active = false`, and writes the propose/confirm steps to the audit log.
6. System shows confirmation; the beneficiary rating opens (as in the `closed` lifecycle state).
**Alternate Flow:**
- A1: The other party declines the proposal → system clears the pending `closeRequest` and the request stays open.
- A2: The proposer cancels their own pending proposal before it is confirmed → system clears `closeRequest`; no state change.
**Exception Flows:**
- E1: A non-participant attempts to propose/confirm a close → system blocks the action.
- E2: A party tries to confirm a close that was never proposed → system reports there is nothing to confirm.
**Postconditions:**
- The request is `closed` and its chat is inactive only after both parties agreed; otherwise the request remains open and the proposal is cleared.

---

## UC-12: Upload / Download a File in a Chat
**Name:** Upload / Download a File in a Chat  
**Brief Description:** Either participant (beneficiary or assigned volunteer) attaches a file to the chat, and either party can download files the other shared, through a participant-gated signed link.  
**Actors:** Primary: Community Member and Volunteer (both can upload and download)<br>Secondary: Database / Storage  
**Preconditions:**
- A chat exists for the request and the user is a participant on it.
**Basic Flow:**
1. Participant opens the chat window and selects "attach file".
2. Participant chooses a file and sends it (`POST /api/chats/:id/attachments`).
3. System validates the file type (PDF / JPEG / PNG / DOCX) and size (≤ 10 MB), stores it under `chats/{chatId}/{file}` in Storage, and posts a message carrying `messages.attachment = { name, path, type, size, uploadedBy }`.
4. The other participant sees the message with the attached file.
5. To open it, a participant requests a download link (`GET /api/chats/:id/attachments/:name`); the system verifies the caller is a chat participant and returns a short-lived signed URL.
6. Participant downloads the file via the signed URL.
**Exception Flows:**
- E1: Disallowed file type or a file larger than 10 MB → system rejects the upload (see Risk #17).
- E2: A non-participant requests a download link → system denies access (Storage denies all direct client reads).
- E3: Upload/storage failure → system reports the error and does not post the message.
**Postconditions:**
- The file is stored privately, linked to a chat message, and downloadable only by chat participants through a signed URL.

---

## UC-13: Notify Beneficiary by Email on Case Activity
**Name:** Notify Beneficiary by Email on Case Activity  
**Brief Description:** The system emails the beneficiary when their case progresses — when the assigned volunteer replies in the chat, when a volunteer is assigned/accepts the request, and when the request is closed.  
**Actors:** Primary: System (NotificationService)<br>Secondary: Beneficiary (recipient), Email Provider (SendGrid)  
**Preconditions:**
- The beneficiary has an email on file.
- A case event has occurred (volunteer reply, assignment/accept, or close).
**Basic Flow:**
1. A trigger event fires: an assigned volunteer posts a chat reply, a volunteer is assigned/accepts the request, or the request is closed.
2. NotificationService composes a minimal-content notification email for the beneficiary.
3. For a volunteer reply, the system checks the throttle (`chats.lastReplyNotifyAt`) and only sends if the last reply notification was more than ~15 minutes ago; it then updates `lastReplyNotifyAt`.
4. If a provider is configured, the system sends the email via the SendGrid REST API; otherwise (default) it logs the message in development and sends nothing.
5. The beneficiary receives (or, in dev, the system logs) the notification.
**Alternate Flow:**
- A1 (no provider configured — default): the service is environment-gated, so it falls back to logging the notification rather than sending; no PII leaves the system (see Risk #18).
**Exception Flows:**
- E1: Provider request fails → the case action still succeeds; the notification failure is logged and does not block the workflow.
- E2: Repeated volunteer replies within the throttle window → only the first reply within the window triggers an email.
**Postconditions:**
- The beneficiary is informed of relevant case activity by email when a provider is enabled; otherwise the intended notification is logged, with reply notifications rate-limited.

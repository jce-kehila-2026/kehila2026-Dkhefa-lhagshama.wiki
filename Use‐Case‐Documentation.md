## System Actors

\- Community Member (Beneficiary)

\- Business Owner / NGO Representative

\- Volunteer

\- Admin

\- Database (Secondary Actor)

## Use-Case UML

<img width="1884" height="1239" alt="usecase" src="https://github.com/user-attachments/assets/a19c6bfc-251b-41a2-9eff-46163f1643ca" />

# Use-Case Templates

## Global Use Case: ......

**Name:**
**Brief Description:**

**Actors:**
**Preconditions:**
---

**Basic Flow:**



**Exception Flows:**

**Postconditions:**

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

## UC-05: Approve Profile (Business/NGO)
**Name:** Approve Profile (Business/NGO)  
**Brief Description:** Admin reviews submitted business/NGO profiles and approves them before they appear publicly.  
**Actors:** Primary: Admin<br>Secondary: Database  
**Preconditions:**
- Admin is logged in.
- A profile exists with status “Pending”.
**Basic Flow:**
1. Admin opens pending profiles list.
2. Admin selects a profile.
3. Admin reviews profile details.
4. Admin approves the profile.
5. System updates profile status to “Approved” in the database.
6. System publishes the profile in the public directory.
7. System logs the action.
**Alternate Flow:**
- A1: Admin rejects the profile → system sets the profile status to rejected and notifies the submitter.
**Exception Flows:**
- E1: Database update fails → system shows error and does not publish.
**Postconditions:**
- Approved profile becomes visible publicly.

**Related admin capabilities:** Beyond profile approval, the admin governs the request lifecycle — assigning a volunteer (`assignedVolunteerId`), driving status transitions, and **referring a request to a partner** (picking an answer from the live catalog, which moves the request to `referred`). The admin (and the assigned volunteer) can **view a request's private documents**: attachments are not public — Storage denies all client reads, so a document is opened only through a short-lived (~1h) server-minted signed URL (`GET /api/requests/:id/attachments/:name`). Every governing action is written to the admin-only audit log.

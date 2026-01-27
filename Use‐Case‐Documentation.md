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

\## UC-01: Submit Assistance Request

\*\*Name:\*\* Submit Assistance Request  

\*\*Brief Description:\*\* The community member submits a digital request for help using a smart form and optional document uploads.  

\*\*Actors:\*\* Primary: Community Member<br>Secondary: Database  

\*\*Preconditions:\*\*

\- User is logged in.

\- System is available.

\*\*Basic Flow:\*\*

1\. User clicks “Submit Assistance Request”.

2\. System displays the smart request form.

3\. User fills in request details (category, region, urgency).

4\. User uploads supporting documents (optional/required).

5\. User submits the form.

6\. System validates inputs and files.

7\. System saves the request in the database with status “Pending”.

8\. System confirms submission to the user.

\*\*Alternate Flows:\*\*

\- A1: User skips document upload → system allows submission if documents are not mandatory for that category.

\- A2: Request not suitable for the association → system suggests alternative organizations (extend).

\*\*Exception Flows:\*\*

\- E1: Missing/invalid fields → system shows validation errors and blocks submission.

\- E2: File too large/invalid type → system rejects file and asks for a valid upload.

\- E3: Database failure → system shows an error and keeps the request as draft.

\*\*Postconditions:\*\*

\- Request is stored and visible to admin/assigned staff for review.



\## UC-02: Find Community Response

\*\*Name:\*\* Find Community Response  

\*\*Brief Description:\*\* The community member searches the community directory (NGOs/initiatives/public bodies) using filters.  

\*\*Actors:\*\* Primary: Community Member<br>Secondary: Database  

\*\*Preconditions:\*\*

\- Directory data exists in the system.

\*\*Basic Flow:\*\*

1\. User opens “Find Community Response”.

2\. System shows directory + filters.

3\. User selects filters (category/region/target audience).

4\. System queries the database.

5\. System displays matching organizations.

6\. User opens a profile to view details and contact options.

\*\*Alternate Flows:\*\*

\- A1: No results → system suggests changing filters or close categories.

\*\*Exception Flows:\*\*

\- E1: Database query error → system shows retry message.

\*\*Postconditions:\*\*

\- User successfully views relevant organizations and their contact details.



\## UC-03: Register Business / NGO Profile

\*\*Name:\*\* Register Business / NGO Profile  

\*\*Brief Description:\*\* A business owner or NGO representative registers a profile describing services offered to the community.  

\*\*Actors:\*\* Primary: Business Owner / NGO Rep<br>Secondary: Database<br>Supporting: Admin  

\*\*Preconditions:\*\*

\- User is logged in.

\*\*Basic Flow:\*\*

1\. User selects “Register Business - NGO”.

2\. System displays registration form.

3\. User enters profile details (name, contact, category, target audience, services).

4\. System validates inputs.

5\. System saves the profile in the database with status “Pending”.

6\. System notifies admin for approval.

7\. System shows confirmation to the user.

\*\*Alternate Flows:\*\*

\- A1: User edits profile before approval → system updates saved data but keeps status “Pending”.

\*\*Exception Flows:\*\*

\- E1: Invalid/missing data → system blocks submission and shows errors.

\- E2: Database failure → system shows error and keeps draft.

\*\*Postconditions:\*\*

\- Profile is stored as “Pending” and is not visible publicly.



\## UC-04: Approve Profile (Business/NGO)

\*\*Name:\*\* Approve Profile  

\*\*Brief Description:\*\* Admin reviews submitted profiles and approves them to become publicly visible in the directory.  

\*\*Actors:\*\* Primary: Admin<br>Secondary: Database  

\*\*Preconditions:\*\*

\- Admin is logged in.

\- A profile exists with status “Pending”.

\*\*Basic Flow:\*\*

1\. Admin opens pending profiles list.

2\. Admin selects a profile to review.

3\. Admin approves the profile.

4\. System updates status to “Approved” in the database.

5\. System publishes the profile in the public directory.

6\. System logs the action.

\*\*Alternate Flows:\*\*

\- A1: Admin rejects or requests changes → system sets status “Needs Changes” and notifies the submitter.

\*\*Exception Flows:\*\*

\- E1: Database update fails → system shows error and does not publish profile.

\*\*Postconditions:\*\*

\- Approved profiles are visible publicly; decision is stored and logged.



\## UC-05: Use Internal Chat

\*\*Name:\*\* Use Internal Chat  

\*\*Brief Description:\*\* Beneficiary communicates with assigned staff/volunteer through an internal chat related to a specific request.  

\*\*Actors:\*\* Primary: Community Member<br>Secondary: Volunteer/Staff<br>Secondary: Database  

\*\*Preconditions:\*\*

\- A request exists.

\- User is authorized (assigned handler exists).

\*\*Basic Flow:\*\*

1\. User opens the request.

2\. User clicks “Use Internal Chat”.

3\. System displays chat history.

4\. User sends a message.

5\. System stores message in the database.

6\. Assigned handler receives message and replies.

7\. System stores reply and updates the conversation.

\*\*Alternate Flows:\*\*

\- A1: Handler not available → system allows message but marks it as “pending response”.

\*\*Exception Flows:\*\*

\- E1: Unauthorized access → system blocks chat.

\- E2: Delivery failure → system retries and shows “pending delivery”.

\*\*Postconditions:\*\*

\- Chat messages are saved and linked to the request.


# Client Handover and Installation Guide: Push for Fulfillment (עמותת דחיפה להגשמה)

> **Client handover and installation guide.** This page is the operating manual the NGO keeps after the project is delivered. It explains what the platform is, how to reach it, and (in detail, with screenshots) how the staff **administrator** runs and maintains it day to day, including how to manage user permissions. It also documents step by step what each other type of user does.
>
> The application is bilingual. Hebrew is the default and English is available. This guide and its screenshots use the **English** interface. The Hebrew interface has the same screens and controls, mirrored for right‑to‑left reading. Switch between the two at any time with the language control in the top bar (a globe‑icon dropdown that shows the current language, English or עברית). Where a control matters, the Hebrew label is given in brackets so it is easy to find when the app is running in Hebrew.
>
> **A note on the web‑address shorthand used below:** the three dots "…" stand for the website address. So "…/admin/users" means the page `https://push-for-fulfillment-staging.web.app/admin/users`. In normal use you do not type these. You click the menu items, and the address bar fills in for you.

**Live application:** **https://push-for-fulfillment-staging.web.app**

---

## Table of contents

1. [Introduction](#1-introduction)
2. [System requirements](#2-system-requirements)
3. [Installation and access](#3-installation-and-access)
4. [User guide](#4-user-guide)
   - [4.1 The four roles at a glance](#41-the-four-roles-at-a-glance)
   - [4.2 Signing in](#42-signing-in)
   - [4.3 Administrator guide (the maintenance role)](#43-administrator-guide-the-maintenance-role)
   - [4.4 Managing permissions and accounts (most important)](#44-managing-permissions-and-accounts-most-important)
   - [4.5 Step by step for the other users](#45-step-by-step-for-the-other-users)
5. [FAQ and troubleshooting](#5-faq-and-troubleshooting)
6. [Support](#6-support)
7. [Appendix: for the technical maintainer](#7-appendix-for-the-technical-maintainer)

---

## 1. Introduction

### Purpose
**Push for Fulfillment** is a bilingual (Hebrew and English) web platform for the NGO *עמותת דחיפה להגשמה*, which supports the Ethiopian‑Israeli community. It handles the NGO's aid‑request intake and case management, routes each request to a volunteer who handles it through to completion, gives staff a back office for approvals and impact reporting, and publishes two public directories of community organizations and businesses.

### Target audience
- **Community members (beneficiaries)** who need help.
- **Volunteers** who handle requests.
- **Business owners** who want their business listed in the community directory.
- **NGO staff (administrators)** who run and maintain the platform. This is the most important audience for this guide. See sections 4.3 and 4.4.

---

## 2. System requirements

There is nothing to install and no special hardware. The platform is a standard web application used in a browser.

| Item | Requirement |
|---|---|
| **Device** | Any desktop, laptop, tablet or smartphone. The layout is responsive and works from small phone screens up to large desktops. |
| **Browser** | A current version of **Chrome, Edge, Firefox or Safari**. Internet Explorer is not supported. |
| **Internet** | An internet connection is required (the platform is cloud‑hosted). |
| **Languages** | **Hebrew** (default, right‑to‑left) and **English** (left‑to‑right). Every screen works in both. No other languages are supported. |
| **Account** | Browsing the home page and the public directory needs no account. Submitting a request, chatting, volunteering or any administration requires a (free) email and password account. |

There is **no mobile app to download**. The website itself works on phones.

---

## 3. Installation and access

Because this is a hosted web application, the **website address is the "installation."** To use it, open this link in a browser:

> **https://push-for-fulfillment-staging.web.app**

No setup, plug‑in or app‑store download is required. Bookmark the link and share it with community members.

- To **create an account:** open the link, choose **Register**, and enter an email and password. Every new self‑service account is created as a **Beneficiary**. Becoming a Volunteer is a separate step (apply on the Volunteer page and wait for staff approval, see section 4.5). Administrators are appointed by existing staff (see section 4.4).
- To **switch language:** use the language control in the top navigation bar (the globe‑icon dropdown that shows the current language, English or עברית).

> **Note on the web address:** the live site currently runs on a Firebase "staging" project, which is the NGO's working environment for the handover. Before a formal public go‑live, confirm whether to keep this address or move the app to a dedicated production project and/or the NGO's own domain name. If the address changes, only the link above changes; everything else in this guide still applies. The technical steps to deploy a new version are in the [Appendix](#7-appendix-for-the-technical-maintainer).

---

## 4. User guide

### 4.1 The four roles at a glance

The platform has four roles. A person's role decides what they can see and do. An **Administrator** runs the whole back office and can also reach the volunteer tools, but does not file or rate personal aid requests (administrators manage and create requests from the back office instead).

| Role | Who it is | What they can do | Where they land after sign‑in |
|---|---|---|---|
| **Beneficiary** (נעזר) | A community member who needs help | Submit and track requests, chat with the assigned volunteer, agree to close, rate the help | Request Help page (…/requests) |
| **Volunteer** (מתנדב) | An approved helper | Everything a beneficiary can, plus the Volunteer Hub: set availability, claim requests, manage assigned requests, mark work done | Volunteer Hub (…/volunteer-hub) |
| **Business owner** (בעל עסק) | Owner of a community business | The same as a beneficiary. The role is mainly a label; see the note below | Request Help page (…/requests) |
| **Administrator** (מנהל) | NGO staff | The full back office: approvals, requests, assignment, volunteers, **users and permissions**, chats, categories, directory, insights | Admin back office (…/admin) |

> **About "Business owner":** any signed‑in user (of any role) can submit a business to the directory, so the Business‑owner role does not unlock extra screens. It is essentially a Beneficiary whom you have labeled as a business owner. Use it for record‑keeping; it grants no additional permissions.
>
> **How roles are stored (plain language):** a person's role is a secure label attached to their account on the server. The browser can never change it. Only an administrator (through the **Users** screen, section 4.4) or a developer can. This is what keeps the system safe.

### 4.2 Signing in

Open the link, choose **Sign In** (or go to …/login), and enter the account's email and password.

![Sign‑in screen](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/01-login.png)

After signing in, each role lands on its own screen (see the table above). An administrator can reach the back office at any time at **…/admin**.

---

### 4.3 Administrator guide (the maintenance role)

This is the part the NGO uses to **run and maintain** the platform. Sign in with an administrator account and the back office opens at **…/admin**.

Navigation is a dark menu listing every administration screen. On a wide screen it runs down the side (the **left** in English, the **right** in Hebrew, as shown in the screenshots below). On a phone or narrow window it moves to the **bottom** of the screen. Either way it lists the same items:

| Menu item (EN / HE) | What it is for |
|---|---|
| **Dashboard** (לוח בקרה) | The daily "what needs attention" overview |
| **Requests** (בקשות) | Every aid request; triage, assign, drive to completion |
| **Volunteers** (מתנדבים) | Approve applications, manage the volunteer roster |
| **Users** (משתמשים) | **Manage roles, permissions and account access** (see section 4.4) |
| **Chats** (צ׳אטים) | Oversight of every conversation |
| **Approval queue** (תור אישורים) | Approve businesses and organizations submitted by the public |
| **Directory** (ניהול מאגר) | Add, edit or remove directory entries directly |
| **Categories** (קטגוריות) | Maintain the shared list of help categories |
| **Insights** (תובנות) | Impact analytics and charts |

> The screen‑by‑screen walkthrough below groups related screens together (for example, the Approval queue is described next to Requests) rather than following the menu order exactly.

> **About the audit log:** almost every change an administrator makes (approve, assign, change status, change a role, edit the directory, and so on) is recorded automatically in an internal **audit log**, so there is always a record of who did what.

#### 4.3.1 Dashboard, …/admin
The landing screen. The top section, **"What needs attention,"** lists only the things that need action right now (requests awaiting assignment or review, volunteer applications, pending approvals). Each item is a link straight to the relevant list. Below it, **"Live numbers"** shows the current counts, and every tile is also a link.

![Administrator dashboard](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/02-admin-dashboard.png)

#### 4.3.2 Approval queue, …/admin/approvals
When a member of the public submits a **business** or an **organization** for the directory, it waits here for a decision. To process the queue:
1. Open **Approval queue** from the menu.
2. (Optional) filter by **All / Businesses / Answers** (on this screen, "Answers" is the app's name for the organizations and partners catalog).
3. Read the submission card (owner, phone, category, city, description).
4. Choose **Approve** (אשר) to publish it, **Request changes** (בקש שינויים) to send it back to the submitter, or **Reject** (דחה) to keep it unpublished.
5. Confirm in the dialog.

![Approval queue](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/05-admin-approvals.png)

> Entries that **you** create directly in the **Directory** screen (section 4.3.8) are published immediately. The approval queue is only for items submitted by the public.

#### 4.3.3 Requests list, …/admin/requests
The triage console for every aid request. Filter by status (All, Pending, In progress, Awaiting review, Closed, Rejected, Referred, Archived), sort by **Newest** or **Priority**, and search by requester, description, city, category or volunteer. The **Interested volunteer** column shows when volunteers have asked to take a request. Use **Create task request** (top right) to open a staff‑created task that goes straight into the volunteer pool. Click **Manage** on any row to open it.

![Administrator requests list](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/06-admin-requests-list.png)

#### 4.3.4 Request detail: assigning a volunteer, …/admin/requests/{id}
This is the control room for one request. The left column shows the case (requester, category, city, the volunteers who asked for it, and a timeline). The right column, **"Recommended volunteers,"** is a **transparent, rule‑based** ranking of who fits best. It shows a match percentage, current workload, and plain‑language reason chips such as *Same category*, *Currently free*, and **"Speaks the language"** (language fit). The ranking is rule‑based, with no hidden "black‑box AI."

**To assign:** read the recommendations (or search by name), then click **Assign** (הקצאה) on the chosen volunteer. Assigning automatically starts the work, creates the beneficiary‑and‑volunteer chat, and notifies the beneficiary. If volunteers already asked for the request, you can instead click **Assign** next to one of them in the left column.

![Request detail with the volunteer matcher](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/07-admin-request-detail-assign.png)

#### 4.3.5 Request detail: moving a request through its life cycle
Only the legal next steps for the current status are shown under **"Change status."** The normal path is:

1. **Pending:** a new request waits for assignment.
2. You **assign a volunteer**, which moves it to **In progress**.
3. The volunteer **marks the work done**, which moves it to **Awaiting review**.
4. You **Close** it.

You can also **Reject** a request while it is still Pending or In progress, or (while it is In progress) **Refer it to a partner organization**. A request can also close on its own when both the beneficiary and the volunteer agree to close it in the chat. The screen only ever shows the moves that are valid for the current status, so from the right column you will see whichever of these apply: **Start handling**, **Close request**, **Send back**, **Reopen**, **Reject request**, **Refer to partner**, and **Archive**. (**Start handling** simply moves a request to In progress without assigning anyone, which is useful for a staff‑created task you will handle yourself; assigning a volunteer does this automatically, so you normally do not need it.) You can also add an internal **note** (never shown to the beneficiary) and view attached documents (each opens with a short‑lived secure link). When a beneficiary or volunteer has proposed closing the request, a **"Pending close request"** panel appears so you can finish the closure on behalf of the other side.

![Request detail life‑cycle actions](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/08-admin-request-lifecycle.png)

#### 4.3.6 Volunteers, …/admin/volunteers
Two tabs: **Pending** (new volunteer applications) and **Active** (the current roster). On **Pending**, click **Approve** to make the applicant a volunteer (this grants the volunteer role and adds them to the roster) or **Reject**. A **Category permission requests** section at the top lets you approve or reject a volunteer's request to handle a new category. On **Active**, **Deactivate** removes a volunteer, which also returns all their in‑progress requests to the pool. Click a name to open that volunteer's profile.

![Volunteers roster](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/10-admin-volunteers.png)

The **volunteer profile** (drill‑down) shows their details, weekly working hours and availability, and their full assigned‑request history.

![Volunteer profile](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/13-admin-volunteer-detail.png)

#### 4.3.7 Categories, …/admin/categories  (the shared list the NGO maintains over time)
This one list of help categories feeds the request form, the volunteer permissions, the directory filters and the insights charts. Each category has a Hebrew name and an English name.

- **New category** (קטגוריה חדשה): add a category (enter the Hebrew and English names).
- **Edit** (עריכה): change the names.
- **Archive** (לארכיון) and **Restore** (שחזור): archiving is the recommended way to remove a category. It hides the category from new forms but keeps old requests readable. Restore brings it back.
- **Delete** (מחיקה): permanent, and allowed only if no request uses the category. If it is in use you will be asked to archive it instead.

![Categories management](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/04-admin-categories.png)

> Rule of thumb: to retire a category, **Archive** it. Only **Delete** a category that was created by mistake and never used.

#### 4.3.8 Directory, …/admin/directory
Full management of the two public catalogs (tabs: **Organizations** and **Businesses**), across all statuses. The **Organizations** tab is the same catalog that appears as "Answers" in the approval queue and as "nonprofits and partners" on the public directory. Use **New organization** or **New business** to add an entry (published immediately), **Edit** to change one, and **Delete** to remove it. Organization entries are bilingual, with Hebrew and English fields.

![Directory management](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/09-admin-directory.png)

#### 4.3.9 Chats, …/admin/chats
Oversight of every conversation (request chats and staff chats). **Open** lets you view a chat. **Pause** makes a conversation read‑only for its participants, and **Resume** re‑opens it.

To take part in a conversation, you must add yourself to it first: click **Open** on the chat, then in the participant panel of the chat window click **Add person** and add yourself. Once you appear in the participant list, the message box becomes active and you can post.

![Chats oversight](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/11-admin-chats.png)

#### 4.3.10 Insights, …/admin/insights
A read‑only analytics dashboard. Choose a time range (7 days through All, or Custom) and read the KPI strip (total requests, open, closed this month, closure rate, average resolution time, average age) and the charts (requests over time, by category, by status, volunteer workload, age distribution).

![Insights dashboard](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/12-admin-insights.png)

---

### 4.4 Managing permissions and accounts (most important)

This is the most important maintenance task: deciding **who can do what**. It all happens on **Users** (משתמשים), at **…/admin/users**.

![Users: roles and access](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/03-admin-users-roles.png)

The screen lists every account with its role and state (Active or Disabled), plus a search box and summary counts. *(The screenshot above is filtered to the demo and test accounts for clarity.)*

> Your NGO's first administrator is set up once by the development team at handover (a technical step, see Appendix section 7.5). After that, any existing administrator can appoint others here, with no developer needed.

#### Change someone's role (grant or remove permissions)
1. Open the **Users** screen.
2. Find the person (use the search box, which matches name, email or role).
3. In that person's row, look in the **Actions** column and open the drop‑down (it shows their current role). Choose the new role: **Beneficiary, Business owner, Volunteer,** or **Admin**. (The colored "Role" badge in the middle of the row is only a label; the drop‑down under "Actions" is what changes it.)
4. The change is saved immediately.

> **Important:** a person who is already signed in keeps their old permissions until their session refreshes. Ask them to **sign out and sign back in** to pick up the new role. New sign‑ins get it right away.

#### Make someone a new administrator
This is the supported, self‑service way to add NGO staff, with no developer needed:
1. The person first **creates a normal account** through **Register** (so the account exists).
2. An existing administrator opens **Users**, finds that person, and sets their role to **Admin** (in the Actions drop‑down).
3. The new administrator **signs out and back in**. They can now reach …/admin.

> **Removing an administrator** cannot be done from this screen, on purpose, so that administrators cannot lock each other out. To demote an administrator, a developer runs a short server command (see the [Appendix](#7-appendix-for-the-technical-maintainer)).

#### Enable or disable an account
- **Disable** (השבתה): blocks the person from signing in (a confirmation is asked first). Use this to suspend an account. A disabled user is signed out immediately and sees an "account disabled" page.
- **Enable** (הפעלה): restores access.
- Note: re‑enabling a former volunteer does not automatically put them back on the volunteer roster. Set their role back to **Volunteer** if they should be assignable again.

#### What is protected
Administrator accounts (and your own account) show a **"Protected"** (מוגן) lock instead of the controls. Administrators cannot change or disable other administrators or themselves from this screen. This is a deliberate safety guard.

#### What each role can do (permission summary)
| Capability | Beneficiary | Volunteer | Business owner | Admin |
|---|:---:|:---:|:---:|:---:|
| Browse home and public directory | Yes | Yes | Yes | Yes |
| Submit, track and rate personal requests | Yes | Yes | Yes | No* |
| Submit a business to the directory | Yes | Yes | Yes | Yes |
| Volunteer Hub (claim and handle requests, availability) | No | Yes | No | Yes |
| Full back office (approvals, assignment, users, and so on) | No | No | No | Yes |

\* Administrators work through the back office (managing requests and creating task requests) rather than submitting or rating personal aid requests. They can take part in any chat by joining it (see section 4.3.9).

---

### 4.5 Step by step for the other users

#### Beneficiary: get help
1. **Register or sign in.** A new account is a Beneficiary by default.
2. **Submit a request** from **Request Help** (…/requests). It is a four‑step form:
   - **Step 1, Personal details:** name, ID type and number (an Israeli ID is checked for validity), phone, email, city, and optional age and gender.
   - **Step 2, Request type:** pick a category, write a description, and choose urgency, an optional deadline and a preferred language. Matching community organizations may be suggested.
   - **Step 3, Documents:** upload an ID document, and optional supporting files. Allowed types are JPG, PNG, PDF and DOCX, up to 10 MB each. (The ID‑upload box may display "up to 5 MB" on screen; the limit the system actually enforces is 10 MB.)
   - **Step 4, Confirm:** review, tick the consent box, and submit. Each request gets a friendly reference such as **REQ‑0001**. The form auto‑saves a draft as you type.

   ![Request form](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/15-request-form.png)

3. **Track requests** at **My Requests** (…/my-requests). It is a board with three columns: **Open / needs work** (new and referred requests), **In progress**, and **Done** (completed, closed and rejected requests, so a Rejected card appearing under Done is expected). Each card shows the status, a timeline and a chat shortcut.

   ![My Requests](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/16-my-requests.png)

4. **Chat** with the assigned volunteer. The chat opens automatically once a volunteer is assigned. From the chat you can also propose closing the request.

   ![Chat window](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/19-chat-window.png)

5. **Close and rate.** When the work is done, both sides agree to close, and then the beneficiary can give a 1‑to‑5 star rating.

#### Volunteer: handle requests
1. **Apply.** Open the public **Volunteer** page (…/volunteer) and click **Apply to volunteer**, which opens the two‑step application form (it also collects your areas of help, languages and weekly availability). Submit it; the application then waits for an administrator to approve it (section 4.3.6), and the account becomes a Volunteer on approval.
2. Once approved, use the **Volunteer Hub** (…/volunteer-hub):
   - **Dashboard:** set your work status (Free, Working, or Unavailable) and see your load and categories.

     ![Volunteer Hub dashboard](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/18-volunteer-hub.png)
   - **Available pool:** browse open requests and **claim** the ones you can take. An administrator then assigns the handler.
   - **My requests:** for assigned requests, edit urgency and deadline, **Mark as done**, or **Drop** a request back to the pool with a short report.
   - **Calendar:** set recurring weekly availability and see request deadlines.

     ![Volunteer calendar and availability](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/20-volunteer-calendar.png)
   - **Insights:** your personal statistics.

#### Business owner: list a business
1. **Sign in**, open the **Community Directory** (…/directory), and click **Register Your Business**.
2. Fill in the business name, owner, phone, category, city, description and optional website, then submit for approval.
3. The business appears publicly once an administrator approves it (section 4.3.2).

#### Anonymous visitor: what is public without an account
The **home page**, the **Community Directory** (businesses, nonprofits and partners, all free to browse and filter), and the **Volunteer** recruitment page are all public. Submitting anything requires signing in.

![Public home page](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/14-home.png)

![Public community directory](https://raw.githubusercontent.com/wiki/jce-kehila-2026/kehila2026-Dkhefa-lhagshama/images/handover/17-public-directory.png)

---

## 5. FAQ and troubleshooting

**A volunteer or administrator I just promoted still cannot see their new screens.**
A role change only takes effect after the person signs out and signs back in (their session needs to refresh).

**I disabled a user but they were in the middle of something.**
Disabling signs the person out immediately and blocks further sign‑in. Re‑enable them from the Users screen. Re‑enabling a former volunteer does not restore them to the volunteer roster, so set their role back to Volunteer if needed.

**I cannot change or disable another administrator.**
That is intentional. Administrator accounts are Protected so administrators cannot remove each other or lock themselves out. Demoting an administrator requires a developer (see the Appendix).

**The approval queue is empty.**
That is normal when there is nothing waiting. It only lists businesses and organizations submitted by the public. To add entries yourself, use the Directory screen (section 4.3.8), where new entries are published immediately.

**I cannot delete a category.**
A category that is used by existing requests cannot be deleted. Archive it instead. It then disappears from new forms but old requests stay readable.

**I assigned a volunteer but the chat did not appear, or the request did not start.**
Assigning a volunteer automatically starts the request and creates the chat. If it did not, refresh the page. If it still fails, check that the volunteer is on the active roster, because a deactivated volunteer cannot be assigned.

**A beneficiary says they cannot submit a request, with a message about verifying their email.**
Email verification can be required in production. Ask the beneficiary to open the verification email and click the link (a **Resend** button is on the form). Whether verification is enforced is a server setting, see the Appendix.

**The login page or the data is not loading.**
First check the internet connection and refresh. If a specific action fails repeatedly, the technical maintainer can check the server logs (see the Appendix).

**We updated the code but the live site looks the same.**
Publishing new code is a separate deploy step. A code update does not change the live site until someone runs the deploy command (see the Appendix).

---

## 6. Support

For help with the platform, contact the NGO. The contact details currently shown in the application footer are:

| | |
|---|---|
| **Organization** | עמותת דחיפה להגשמה / Push for Fulfillment |
| **Phone** | 054‑672‑0113 |
| **Email** | info@push4ful.org.il |
| **Address** | Avraham Olitzur 4, Arnona, Jerusalem |
| **Hours** | Sun to Thu, 9:00 to 18:00 |

> **For the NGO:** these details are taken from the application footer; please confirm they are correct and current. The official support email is **info@push4ful.org.il**. (The "account disabled" page previously displayed a different address; it has been aligned to `info@push4ful.org.il` in the code and will match on the live site after the next deploy. This text lives in the site's code, not in an admin screen, so changing it is a developer task, see Appendix section 7.6.)

The project code and the full project wiki (architecture, requirements, use cases, test plan, risk assessment) are maintained by the development team. See the wiki **[Home](Home)** page for links.

---

## 7. Appendix: for the technical maintainer

This section is for a developer who maintains the platform after handover. Day‑to‑day NGO operation does not require any of it.

### 7.1 How it is hosted
Everything runs in a single **Firebase** project (`push-for-fulfillment-staging`):
- **Website:** Firebase **Hosting** serves the Next.js front end at `https://push-for-fulfillment-staging.web.app`.
- **Server and API:** **Cloud Functions** (2nd‑gen function `api`, Node.js 22), reached from the site at `/api/**` through a same‑origin rewrite (no CORS).
- **Database:** **Firestore**. **Login:** **Firebase Authentication** (email and password, with role custom claims). **Files:** **Firebase Storage** (private).

### 7.2 Run locally
```bash
# Front end (http://localhost:3000)
cd frontend && npm install && npm run dev
# Back end  (http://localhost:3001, needs serviceAccountKey.json + .env)
cd backend  && npm install && npm run dev
```
Environment templates: `frontend/.env.example`, `backend/.env.example`.

### 7.3 Deploy a new version
A `git push` does not redeploy. From the app repo root:
```bash
# Everything (functions + hosting + Firestore rules/indexes + Storage rules)
npx firebase deploy --project push-for-fulfillment-staging

# Or selectively:
npx firebase deploy --only hosting   --project push-for-fulfillment-staging   # front end
npx firebase deploy --only functions --project push-for-fulfillment-staging   # back end
npx firebase deploy --only firestore:indexes --project push-for-fulfillment-staging
npx firebase deploy --only firestore:rules   --project push-for-fulfillment-staging
```

### 7.4 View logs
```bash
npx firebase functions:log --only api --project push-for-fulfillment-staging
```
Or use the Firebase Console, under **Functions, api, Logs**. Front‑end issues show in the browser's developer‑tools console.

### 7.5 Create or promote an administrator from the server
Day to day, add administrators through the **Users** screen (section 4.4). For the **first** administrator, or to **demote** one (which the screen deliberately blocks), the person must already have an account, then a developer runs:
```bash
cd backend
npm run set-admin -- their-email@example.com        # grant admin
# npm run set-roles -- their-email@example.com:beneficiary   # demote back to beneficiary
```
The person then signs out and back in. (These scripts are safety‑guarded to refuse running against a non‑staging project unless `--allow-nonstaging` is passed.)

### 7.6 Other notes
- **Email verification** can be enforced for content writes via the back‑end setting `ENFORCE_EMAIL_VERIFICATION=true` (off by default for the demo; turn it on for production).
- **File uploads** are limited to JPG, PNG, PDF and DOCX, 10 MB each, up to 5 per request. Uploaded documents are private and only opened through short‑lived secure links. (One UI hint on the ID‑upload field still reads "5 MB"; align it with the real 10 MB limit when convenient.)
- **Footer contact text** (phone, email, address and hours) lives in the front‑end translations and footer component. Update it there and redeploy the front end. The support email is `info@push4ful.org.il`; the footer and the account‑disabled page are both aligned to it in the code (redeploy for it to take effect on the live site).
- After any deploy, re‑check the site in both Hebrew and English.

---

*This guide reflects the platform as delivered. The companion wiki pages, namely [Project Overview](Project‐Overview), [System Requirements](System‐Requirements), [Architecture & Design](Architecture-and-Design), [Use Case Documentation](Use‐Case‐Documentation), [Risk Assessment](Risk‐Assessment) and [Test Plan](Test‐Plan), cover the design and engineering detail.*

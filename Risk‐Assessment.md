## Risk Table

|#|Description / Impact|Prob (%)|Impact (L, M, H, VH)|Risk Code|Mitigation Plan / Contingency Plan|Status (to be checked periodically)|
|-|-|-|-|-|-|-|
| 1 | Scope Creep (זליגת תחולה) - Smart Routing:<br>The routing algorithm becomes too complex to finish in Semester B, causing failure to submit on time. | 80% | H | 1 (Red) | Mitigate/Avoid: Define a strict MVP. Implement simple “If-Then” routing rules first. Add smart routing only if time permits. | Open |
| 2 | "Edit Everything" Site Breakage:<br>Admin accidentally deletes/overwrites critical content, breaking public pages and reducing trust. | 60% | H | 2 (Orange) | Mitigate: Limit edits to controlled text fields only. Add Preview + version history (rollback) + daily backups. | Open |
| 3 | Sensitive Data Leakage (זליגת מידע):<br>Private legal/medical/personal data is exposed, violating privacy laws and damaging the NGO’s reputation. | 20% | VH | 3 (Yellow) | Mitigate: Encrypt sensitive fields + secure file storage (no public folders), enforce RBAC, strong passwords, access/audit logs. | Open |
| 4 | Low Digital Literacy (אוריינות דיגיטלית נמוכה):<br>Some community members struggle to use the digital platform, reducing adoption and impact. | 40% | H | 3 (Yellow) | Mitigate: Simple UI, large fonts, high contrast, “Volunteer fills on behalf” mode, short onboarding guide. | Open |
| 5 | Chat Abuse / Harassment:<br>Unsafe communication in internal chat harms beneficiaries and reduces trust in the system. | 35% | VH | 1 (Red) | Mitigate: Chat only between beneficiary and assigned volunteer/staff. Add report/block, moderation review, and chat audit logs. | Open |
| 6 | RBAC Misconfiguration:<br>Wrong permissions allow users (e.g., volunteer/NGO) to access restricted data or requests. | 30% | H | 2 (Orange) | Mitigate: Predefined role templates, least privilege, approval for sensitive role changes, periodic permission review checklist. | Open |
| 7 | Fake Business/NGO Registrations (Spam/Scam):<br>Fraud profiles appear and mislead users, harming credibility. | 50% | H | 2 (Orange) | Mitigate: Admin approval workflow, basic verification (email/phone), rate limiting, and manual review checklist. | Open |
| 8 | Malicious / Unsafe File Uploads:<br>Uploaded documents contain malware or invalid content, risking users and infrastructure. | 25% | VH | 2 (Orange) | Mitigate: Restrict file types + size, antivirus scanning, isolate storage, reject executables. | Open |
| 9 | Repo Divergence (Personal vs Team Repo):<br>Working prototype lives in a single member's personal GitHub repo, not in the team monorepo. Causes code drift, bus-factor, reduced grading visibility, and merge friction later. | 70% | H | 2 (Orange) | Mitigate: Merge prototype into the team monorepo this week (`frontend/`). From then on, all work happens on feature branches in the team repo with PR review; personal repo is archived. | Open |
| 10 | Firebase Security Rules Misconfiguration:<br>Firestore/Storage rules left too permissive (e.g., `if request.auth != null`) expose user data, chat history, or attachments. More specific than risk #6 (RBAC). | 50% | VH | 1 (Red) | Mitigate: Per-collection rules from day 1, deny by default, automated rules unit tests with `@firebase/rules-unit-testing`, rule diff reviewed on every PR, periodic permission review. | Open |
| 11 | Bus Factor on Frontend (Single Owner):<br>Only one team member knows the React prototype's structure deeply. If they become unavailable, frontend progress stalls. | 60% | H | 2 (Orange) | Mitigate: Pair-program at least one feature per teammate, document file structure in CLAUDE.md, all PRs reviewed by a second teammate, rotate frontend tasks across the team. | Open |
| 12 | Backend Not Started:<br>Backend is at zero today. If Node.js + Firebase setup slips, the team hits an integration cliff late in the semester and cannot deliver an end-to-end app. | 60% | H | 1 (Red) | Mitigate: Backend health endpoint + Firebase init are P0 issues (#2, #3) due this week; weekly milestone review; first end-to-end "submit request" flow live before mid-semester. | Open |



## Monitoring \& Review

* **Weekly** review of high-risk items
* **Monthly** review of medium-risk items
* **Immediate** review upon incident occurrence

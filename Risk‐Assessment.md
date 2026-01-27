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



## Monitoring \& Review

* **Weekly** review of high-risk items
* **Monthly** review of medium-risk items
* **Immediate** review upon incident occurrence

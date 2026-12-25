# 🏗️ System Architecture: Data Retention Policy, Collection Minimization & Least-Privilege Visibility

Today, I turned our community platform's privacy decisions into concrete rules: how long each type of personal data is kept, which data we will not collect at all, and who can see what. These were added to both the KVKK (Turkish data protection law) privacy notice draft and the backend plan.

### 🚀 Key Technical Deliverables
* **Retention Table per Data Type:** Instead of one general period, each record has its own rule and its own action when the time is up:

  | Data | When the period ends |
  |---|---|
  | Answers of a decided application | Emptied 6 months after the decision, even if the membership continues |
  | Application never decided | Row deleted 6 months after it was sent |
  | Rejected application | Row deleted 6 months after the decision |
  | Ended membership | Row deleted 1 year after leaving |
  | Event registration | After 1 year the user link is cleared; the row stays only for counts |
  | Notification | Row deleted after 1 year |

* **Schema Impact Noted Up Front:** Keeping event rows for statistics without the person means the user column must become nullable (a migration), and the registration list must switch to a `LEFT JOIN`. I wrote this down so the cleanup job can be built correctly later.
* **Not Collecting at All:** The team decided that phone number and city will not be collected from users. The two fields will be removed in a separate PR. Data that is never stored never needs a retention rule.
* **Least-Privilege Visibility:** The data-access table now shows the updated rule: admins with only the admin-management permission can see members' role and join date, but not their application answers. Answers stay visible only to admins with the member-management permission.
* **Backups and Inbound Email:** Proposed a 30-day backup retention, since deleted data still lives in backups for that long. A shared contact address was set up for questions and deletion requests. Its emails may be stored abroad, so I added this to the notice, flagged it for a legal check, and proposed a retention period for incoming email.
* **Pilot Decision Shipped:** The "request a new community" form was replaced with contact information and merged, closing that decision task.

### 💡 Insight
A retention policy is only useful when it says *what happens* to each record (delete the row, empty a column, or cut the link to the person) and what that means for the schema. Writing these effects down early turns a legal requirement into a clear engineering task.

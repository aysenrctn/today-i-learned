# 📢 Engineering Management: Content Moderation Runbook, Least-Privilege Temporary Access & Privacy Notice Updates

Today, I finished the content-reporting work for our community platform. The terms of use and the "Report" links were merged, and I wrote a step-by-step runbook for what the team does when someone reports inappropriate content.

### 🚀 Key Technical Deliverables
* **Moderation Runbook with Response Targets:**
  * The person who reads a report sends the first reply within **3 days**. This also shows the other inbox owner that the report is being handled.
  * If the content contains a threat or personal information, it is checked **the same day**.
  * The reported page is opened, and a screenshot is kept as evidence.
  * If the content breaks the rules, the community's admins are asked to fix it. They are told only *what* the content is and *why*; the reporter's name and words are never passed on.
  * The reporter is told the result. Emails and screenshots are deleted one year after the case is closed.
* **Least-Privilege Temporary Admin Access:** If a community does not remove the content, a team member can be added as a temporary admin. But a newly added admin gets **all** permissions at once, including member lists and application answers. The runbook therefore says:
  1. Add the person (all of the community's admins are notified).
  2. Right away, remove every permission except the one needed for the content (announcements, events, or the community page). The events permission also opens the registration list, so the runbook says not to look at it.
  3. Remove the content.
  4. Remove the admin role.
  5. Leave the community if the person was not a member before.
* **Reaching Community Admins:** The platform panel shows admins' names but not their emails, so the runbook explains how to reach them through the shared inbox. Once community contact fields are added, those will be checked first.
* **Privacy Notice Kept in Sync:** Two new uses of personal data came from this work, and both were added to the privacy notice for the legal review:
  * A team member may temporarily see admin-level data while removing content.
  * A screenshot of reported content may contain someone's name or photo. It is kept on the basis of legitimate interest and deleted one year after the case is closed.
* **Open Legal Question:** The team has a 3-day internal target, and we asked the lawyer whether the law sets a deadline for replying to reports.
* **Reviews:** Merged a teammate's small UI fix (button text in announcements and a narrow-screen layout problem in the weekly planner).

### 💡 Insight
Every "emergency" access path should follow least privilege. When the system can only grant full access, the runbook has to make up for it by reducing permissions right away and naming what *not* to look at. And every new process that touches personal data, even a screenshot in an inbox, belongs in the privacy notice.

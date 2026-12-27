# 📢 Engineering Management: Shared Inbox Runbook, Response Templates & Privacy Backlog Planning

Over the last two days, I turned our community platform's privacy decisions into processes and tasks. We set up how the shared contact inbox will be handled, wrote response templates with checklists, merged the privacy notice as a draft, and split the remaining privacy work into clear backlog tasks.

### 🚀 Key Technical Deliverables
* **Shared Inbox Ownership:** The shared contact address receives community requests, questions and data-protection requests. Two people own it together, and incoming emails are deleted one year after the topic is closed. This rule is also written in the privacy notice. Data-protection requests must be answered within 30 days by law, so having more than one owner is important.
* **Response Templates with Pre-Send Checklists:** Wrote two templates, both approved by the team, with placeholders to fill in each time:
  * *"Your community is open":* first steps for the new admin, a limit of five application questions, and a reminder to use member data only for club work and to delete downloaded lists afterwards. **Before sending:** the first admin must already have an account with a verified email, otherwise they cannot be assigned.
  * *"We received your deletion request":* what will be deleted, what happens to memberships and past event records, the deadline, and how to cancel. **Before sending:** the request must come from the email address on the account (a basic identity check); if not, the person is asked to write from that address. If the person is the only admin of a community, an extra sentence about that is added.
* **Privacy Notice Merged as a Draft:** After the final team notes, the privacy notice was merged into the repository as a draft. It is not published on the site yet. The task stays open for the data controller, hosting country, backup period, legal review and the site page.
* **Policy → Backlog:** Wrote the remaining work as tasks that must be done **before any real student data is collected**:
  * A scheduled cleanup job that applies each retention rule, with tests. It also needs a schema change so event registrations can lose their user link and still appear in counts.
  * Account deletion by anonymization: close old sessions, withdraw pending applications, end memberships and future registrations, empty all application answers, delete notifications, and block deleting the last admin of a community.

### 💡 Insight
A privacy notice is a promise; templates, checklists and backlog tasks are how the team keeps it. Adding a small "before you send" checklist to each template (Is the sender really the account owner? Is this person the last admin?) catches the risky cases that a friendly reply text alone would miss.

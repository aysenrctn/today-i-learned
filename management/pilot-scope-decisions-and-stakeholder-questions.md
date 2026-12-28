# 📢 Engineering Management: Pilot Scope Decisions, Privacy-Aware Notification Specs & Stakeholder Questions

Today, together with a teammate, I made the open product decisions for our community platform's pilot, wrote the remaining work as clear tasks, and prepared questions for the university office whose answers will shape the next steps.

### 🚀 Key Technical Deliverables
* **Decisions on Removing a Member:**
  * The removed person's future registrations for members-only events are cancelled and the spots are freed; registrations for public events stay.
  * The person receives a short, neutral notification.
  * They may apply again, and the admin decides as usual.
* **Notification Specs Written with Privacy in Mind:**
  * *New application → admins:* sent only to admins with the member-management permission, created in the **same transaction** as the application (no application, no notification). The email does **not** include the applicant's name or answers, only the community name and a link to the panel.
  * *New announcement or event → members:* in-site only, no email. Sent only on the **first** publish (drafts, edits and re-publishing do not notify) and never to the person who published it. This changes an earlier rule in the plan ("every notification goes by email too"), so the plan sections to update are listed in the task.
  * *Reminder one day before an event:* in-site only for now. Must be sent once per person even if the server restarts, must follow date changes, and must skip cancelled registrations. Cancellation and date/place changes are already emailed.
* **Safe Input by Design:** For community contact details, the backend stores only an Instagram **username** (with a format check) instead of a free URL, so no link to another site can be added. The contact email is validated and is never filled in automatically from the admin's own account.
* **Questions for the University Office:** Prepared a meeting note with five questions, each with *why we ask* and *what the answer changes*: whether the student-club regulation on the website is current, whether event and term reports are required (and in what form), whether the university can be the data controller for the pilot, whether online applications replace the club's official member register, and whether permission is needed to use the platform and mention the university's name. The answer about reports will decide the first post-pilot feature.
* **Re-planning Work:** Moved the data-retention cleanup job to a teammate so another teammate can focus on server setup. The job uses rules similar to account deletion, so I suggested building them one after the other, and asked the owner of the affected modules to review the schema change. The community logo feature was moved to after the pilot.
* **Privacy Notice on Main:** Merged the privacy notice page and listed what is still needed before it goes live: data controller, provider names and countries, transfer basis, backup period and legal review.

### 💡 Insight
A good task does more than name a feature; it states the edge cases (first publish only, not to yourself, same transaction, survive restarts) and the privacy limits (no names or answers in emails). Writing questions to stakeholders with "what the answer changes" makes the meeting short and turns each answer directly into a decision.

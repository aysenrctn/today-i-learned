# 🌐 Frontend Engineering: Event Management Panel, Optimistic Attendance & Closing an Access-Control Gap

Over the last two days, I finished connecting our community platform's admin panels to the real backend. I merged the chain of stacked pull requests, connected the platform admin panel, and built the event management section: creating, editing, publishing and cancelling events, the registration list and attendance.

### 🚀 Key Technical Deliverables
* **Access-Control Gap in the Platform Panel:** A teammate's review found that the platform panel was open to *any* signed-in user (it only showed mock data). While connecting it to the real API, I made it open only to platform admins, and added a screen for removing a community admin's permissions one by one. Moving from mock data to real data is a good moment to check who can open which page.
* **Event Form with Server-Matching Rules:**
  * Added an end date for events that pass midnight or last several days.
  * Client-side validation follows the same rules as the backend (registration deadline, publish conditions), and the server still checks again with its own clock.
  * Dates and times in the form are treated as Turkey time (UTC+3 all year) before being sent.
  * Only the changed fields are sent, so one admin does not overwrite another admin's edit.
* **Publishing as a Separate Step:** Saving and publishing are two requests. If publishing fails, the changes stay safely in the draft instead of being lost. Pressing Enter while the publish confirmation is open does not save a draft by mistake.
* **Optimistic Attendance Marking:** In the attendance list, the button is marked right away without waiting for the server, and it goes back to its old state if the save fails. Pressing it again removes the mark. "Attended" and "not attended" use different styles so they can be told apart quickly in a long list.
* **Keeping Forms Correct While Data Changes:**
  * When returning to the page, the event is reloaded so the form shows its current state (the event may have started, been cancelled, or received new registrations).
  * Reloading never overwrites an edit that has not been saved yet.
  * After saving, the form shows the saved version, including changes made by others at the same time.
* **Accessibility During Save:** Fields are locked while saving, so focus can be lost. After the save, focus goes to the field the server rejected, or else back to where the user was. Cancelling a dialog returns focus to the button that opened it.
* **Review Loop on Stacked PRs:** Reviewed and merged the account page, panel basics, and admins & page-form PRs in order. Before the last one was merged, I fixed a bug found in review: the page form stayed editable while saving, so anything typed at that moment was lost.
* **API Gaps Turned into Tasks:** While reviewing a teammate's event-list PR, I saw that events whose registration had closed still looked open in lists, because the list response has no registration deadline. I opened a backlog task with the exact field, the endpoints and the tests needed. I also noted that the overview response has no event ID, so those rows cannot link to the event yet.

### 💡 Insight
Optimistic UI makes a list of many quick actions (like attendance) feel instant, but only if every action can be undone cleanly when the server says no. The same applies to multi-step saves: put the step that may fail last and in its own request, so a failure leaves the user with a safe draft instead of a half-saved event.

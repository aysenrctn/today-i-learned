# 🌐 Frontend Engineering: Admin Panel API Integration, Safe Partial Updates & Stacked Pull Requests

Today, I continued moving our community platform's frontend from mock data to the real backend. I connected the "My Account" page and most of the community admin panel, and split the work into a chain of small, reviewable pull requests.

### 🚀 Key Technical Deliverables
* **Account Page:** The user's communities and applications now come from the API, and an application can be withdrawn directly from there.
* **Admin Panel:** Connected the overview, applications (accept/reject), member list, CSV downloads, admins and permissions, stepping down as admin, and the community page form with its application questions. The member list was also opened to admins with the admin-management permission, following the backend's updated access rules.
* **Sending Only Changed Fields:** The community page form compares the original data with the edited data and sends only the fields that changed. If two admins edit the page at the same time, one cannot silently overwrite a field the other just changed.
* **Ordering Requests to Avoid Half-Done States:** Changing an admin's permissions takes one request per permission. The only permission the backend can refuse is the admin-management one (the "last admin" rule), so it is sent **first**. If it fails, nothing else has changed yet. If another admin already removed the same permission in the meantime, the error is treated as success, because the wanted state already exists.
* **Validation Errors Mapped to Form Fields:** Backend validation errors are turned into the matching input name, including dynamic question fields (keyed by question ID), so the error shows next to the right box.
* **`useAction` Hook for Buttons:** A small hook for one-button actions:
  * It blocks double submission while a request is running.
  * It shows the error under the button.
  * It refreshes the session if the user was signed out.
  * It clears old errors when leaving the page, because Next.js keeps the previous page hidden and an old error could show up again on return.
* **Stacked Pull Requests:** Split the remaining work into a chain of PRs (account page → panel basics → admins and page form), each built on the previous one and each with a short "connected / remaining" note. This keeps every review small.
* **Review Loop:** Merged the first PR after fixing a bug a teammate found in review: an admin who was blocked from leaving got stuck on the screen. The backend fix that adds the user's role to the community list was also merged, so club admins now see the right label in the list.

### 💡 Insight
When one user action needs several API calls, decide the order on purpose: run the step most likely to be refused first, so a failure leaves nothing half-changed. When saving a form, sending only what changed is a simple way to avoid overwriting another person's edits, without building a full locking system.

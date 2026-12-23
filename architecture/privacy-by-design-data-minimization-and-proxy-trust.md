# 🏗️ System Architecture: Privacy by Design, Data Minimization in Exports & Reverse-Proxy IP Trust

Today, while preparing our community platform for its first real users, I worked on the privacy side of the system: a KVKK (Turkish data protection law) privacy notice, retention decisions, a data-minimization fix in file exports, and a deployment requirement I found while reviewing the frontend's API layer.

### 🚀 Key Technical Deliverables
* **Privacy Notice & Data Inventory:** Revised the draft privacy notice with the team's feedback. It lists which personal data is kept (account, application answers, event registration and attendance), why, and who can see it. Open questions (data controller, whether club membership counts as special-category data, hosting country, retention periods) are tracked as explicit decisions instead of being guessed.
* **Retention Decisions:**
  * Deleting an account also deletes all of the person's application answers.
  * After the retention period, the link between an event registration and the person is removed.
* **Data Minimization in CSV Export:** Removed free-text application answers from the downloadable applicant list. Once a file is downloaded, the platform can no longer delete it, so the export only contains name, dates and status. Unit tests make sure answers never appear in the export. The existing CSV formula-injection guard (prefixing cells that start with `=`, `+`, `-`, `@`) stays in place for user-entered names.
* **`X-Forwarded-For` Trust Problem:** While reviewing the frontend's request layer, I tested how the client IP reaches the backend. Requests are proxied through Next.js, which does **not** add `X-Forwarded-For` itself but passes on a header the visitor writes by hand. This leads to two failure modes:
  * Proxy trust off → every user looks like the same IP, so rate limits hit everyone at once.
  * Proxy trust on with Next.js directly exposed → anyone can fake their IP and bypass rate limits.
  * **Requirement written for deployment:** put a reverse proxy (e.g. Caddy or nginx) in front that *overwrites* the header, keep app ports closed to the outside, set the trusted-proxy setting to match, and test it with a fake header.
* **Hosting Location as a Legal Input:** Noted that choosing servers and an email provider abroad adds cross-border transfer obligations, and that server log retention must be known before the privacy notice can be finished.
* **Open-Source License:** Added the MIT license after every team member approved it in the PR.

### 💡 Insight
Privacy is not only a legal text; it shapes code and infrastructure. Every export is a copy you can no longer delete, so the safest data in a file is data that was never put there. And for client IPs, a forwarded header is only as trustworthy as the *last* proxy you control; if nothing in front of the app overwrites it, the user controls it.

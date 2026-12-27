# 🏗️ System Architecture: Pre-Pilot System Review, Abuse Cases, Email Reliability & Launch Readiness

Today, before our community platform's pilot, I reviewed the whole system on the test environment. I did not only read the code: I tried things that could go wrong, such as stopping the mail server, abusing form fields, and checking response headers. Each finding became a clear task marked "must be done before the pilot".

### 🚀 Key Technical Deliverables
* **Notification Emails Lost After a Short Outage:** I stopped the mail server on the test environment. The email worker retried once a minute, only three times, so after about 3 minutes the notification was marked as failed and was **not** sent again when the server came back. The same would happen if the daily sending limit ran out, so an "event cancelled" email might never arrive (in-site notifications were not affected). The task asks for:
  * retries with growing gaps, spread over at least 24 hours;
  * a documented way to put failed emails back in the queue;
  * a decision on whether to still send a notification after it is out of date (e.g. after the event is over);
  * a test for an outage and for sending after it.
* **Phishing Through Our Own Verification Email:** The full-name field accepted links. Someone could sign up with *another person's* email and a name like "You won a prize https://…". That person would then get a verification email from **our** address starting with "Hello You won a prize https://…". Names made only of invisible characters were also accepted. Fix: reject links and invisible or text-direction characters, and require at least one letter, while still accepting real names with Turkish letters, hyphens and apostrophes.
* **Inbox Flooding:** Resending the verification email was limited per minute but had no hourly limit, so someone's inbox could be flooded and our daily sending quota used up. I proposed an hourly limit, as already exists for password reset.
* **Monitoring & Security Headers:** Nobody would be told if the site went down or started returning server errors. The frontend also did not send `Content-Security-Policy`, `X-Frame-Options` or `X-Content-Type-Options` (the backend already had them). The task covers:
  * external health checks with alerts;
  * error alerts with no personal data in the logs;
  * frame blocking, `nosniff`, CSP and HSTS in production;
  * turning off `X-Powered-By`;
  * if an external error-tracking service is chosen, adding it to the privacy notice.
* **Missing Feature Found:** Admins could not remove a member from a community. I opened a task for the endpoint and its permission rules (admins cannot be removed this way, and another community's member returns 404). It also lists the open product questions: what happens to the person's future members-only event registrations, whether they are notified, and whether they can apply again.
* **Launch Readiness Clean-Up:**
  * Removed made-up sample numbers from the home page, because there is no backend endpoint for real numbers yet.
  * Connected the email-notification switch to the account. It goes back to its old position if saving fails.
  * Updated the design rules to match the final home page.
* **Design Decision from Review:** Event programs must have increasing times, so an event from 22:00 to 01:00 could not have a "00:30 closing" step. We decided that if the event ends on the next day, the times may wrap past midnight **once**. Steps after the wrap belong to the next day, and the check uses the event's local time zone. The backend must check this against the event's final state even when a partial update sends only the dates or only the program.
* **Reviews & Merges:** Merged my event-management PR after review, and reviewed and merged a teammate's PR that connects announcements and the notification menu to the API.

### 💡 Insight
Code review shows what the code *says*; a system review on a real environment shows what it *does*. Turning off a dependency, typing harmful text into a harmless-looking field, or looking at response headers finds problems that tests written for the happy path never will. Every outgoing email is part of the attack surface too: if users control any text in it, it can be used to send phishing from your domain.

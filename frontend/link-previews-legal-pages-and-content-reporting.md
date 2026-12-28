# 🌐 Frontend Engineering: Server-Side Link Previews, Gated Legal Pages & a Lightweight "Report" Flow

Today, I worked on three pre-launch features for our community platform: correct titles when an event or community link is shared, the privacy notice and terms-of-use pages, and a simple way to report inappropriate content.

### 🚀 Key Technical Deliverables
* **Link Previews That Show the Real Title:**
  * **Problem:** A shared link showed only "Event" or "Community" as its title in messaging apps. The real name was set later in the browser, and preview bots do not run JavaScript.
  * **Fix:** The title and short description (page title and Open Graph) are now built on the server from the public API response, read at request time instead of build time, so a renamed event shows its current name.
  * **Privacy:** The request is made **as a guest**, without the user's cookies. A preview is visible to anyone who receives the link, so it never includes members-only details such as the location.
  * **Robustness:** If the record is not found or the API is down, the page falls back to a general title instead of breaking. Long descriptions are cut at a word boundary, and an emoji is never cut in half.
* **Legal Pages Behind a "Published" Switch:** The privacy notice and terms-of-use pages are ready in the code, with links in the footer and on the sign-up form. They are controlled by a config file that holds the facts still waiting for a decision (data controller, hosting and email provider and their countries, legal basis for cross-border transfer, backup period) and a "legally reviewed" flag. Until the text is reviewed, the pages and their links show only in development. In development, any missing fact is highlighted, so gaps cannot be missed.
* **Shared Legal-Page Component:** Both legal texts use one layout. On wide screens the table of contents stays fixed on the left; on narrow screens it becomes a collapsible menu above the text.
* **"Report" Link Without a Backend:** For the pilot, community pages, event pages and announcements have a "Report" link. It opens an email draft to the project's shared address with the page's address already filled in. Since a device without a mail app would open nothing, the address is also written as plain text on the page.
* **Terms of Use Draft:** Wrote a short terms text: what may not be shared, who is responsible for content, and what happens after a report. The questions for the legal review, including obligations under Turkey's internet law, are kept in a separate document.
* **Reviews:** Merged a teammate's PR that connects announcements in the admin panel, and reviewed the backend PR that extended the sample data and added the website to Docker. I listed the small response gaps that were left, each with its own task or decision.

### 💡 Insight
Anything rendered for link previews is effectively **public**, even if the page itself is personalized. Fetching preview data as a guest keeps members-only details out of it automatically. For legal pages, a "published" flag plus visible placeholders lets the code ship early without ever showing an unfinished legal text to real users.

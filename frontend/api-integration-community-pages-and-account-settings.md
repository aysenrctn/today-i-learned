# 🌐 Frontend Engineering: Replacing Mock Data with a Real API, Data Loading Hook & Account Settings

Today, I started moving our community platform's frontend from mock data to the real backend: the community list, community page, applying, withdrawing and leaving are now connected to the API, and I built the account settings screen for changing name and password.

### 🚀 Key Technical Deliverables
* **API Mapping Layer:** Wrote typed response types that match the backend DTOs and small mapping functions (`toClubSummary`, `toClub`, `toMembership`) that turn API responses into the shapes the UI already uses. This let me swap mock data for real data without rewriting the components.
* **Deriving Instead of Storing:** The UI used fields (short name, initials) that the API does not return. Instead of asking for new backend fields, I derived them from the community name. The short name drops suffixes like "Topluluğu"/"Kulübü", and the initials skip connector words and use Turkish-aware upper-casing (`toLocaleUpperCase("tr-TR")`). Tests cover these rules.
* **Reading All Pages Safely:** Search and filtering run in the browser, so the list reads every page of the API in parallel after the first one. The results are deduplicated by `slug` because a community can appear on two pages if the order changes while reading.
* **Reusable `useLoad` Hook:** Built a small client-side data-loading hook with `retry`, a `reload` that keeps the current screen visible while refetching, and an optimistic `update` that reflects an action's result without another request. Responses for an old key are ignored and requests are cancelled with `AbortSignal`. Skeleton and error states were added for loading pages.
* **Account Settings Screen:** Built the name and password change screen on existing endpoints. It tells the user that changing the password will sign them out on other devices.
* **Integration Testing with the Backend:** Tested the connected screens against the current backend and found one gap: the list endpoint returns membership status but not the user's role, so a club admin is shown as "member" in the list (the detail page is correct). I reported it with the exact field needed.
* **Pilot Scope Decision:** For the pilot, we decided as a team to show contact information instead of a "request a new community" form. There was no backend endpoint for this form, and communities will be opened by the platform admin. The unused admin section is hidden in the pilot.
* **Reviews:** Reviewed a teammate's PR that adds the shared request layer, error messages and real session handling, and approved it for merging.

### 💡 Insight
A thin mapping layer between API types and UI types makes the move from mocks to a real backend safe and gradual. When the UI needs a field the API lacks, first check whether it can be *derived*; it keeps the backend contract small and avoids storing the same information twice.

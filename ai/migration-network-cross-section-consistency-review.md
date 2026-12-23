# 🤖 Artificial Intelligence: Cross-Section Consistency Review & Careful Causal Wording in Our SNA Report

Today, I reviewed and merged several pull requests for our migration-network (SNA) project and checked that numbers, years and claims matched across the report sections, the slide notes and the figures.

### 🚀 Key Technical Deliverables
* **PR Reviews & Merges:** Merged the earthquake-results section, the small-world analysis, the network-structure section, an interactive migration map for the presentation, and two follow-up fixes.
* **Timeline Correction Across Sections:** The community analysis said that three provinces that left their regional basin after the 2023 earthquake returned in **2025**, but the yearly community assignments show they returned in **2024**. The correction was applied in the network-structure section, the community section, the slide notes and the map title. A note was also added that the fourth province had already been in the southern basin in an earlier year.
* **Avoiding a Causal Claim in a Figure Title:** Removed "earthquake-induced" from the 2023 excess-migration map title. The map shows *observed − counterfactual ("no-earthquake") prediction*, which is an estimate of excess flow, not proof of cause. The title now describes what is measured.
* **Separating Two Sources of Improvement:** Reworded the gravity-model conclusion so it no longer gives all the R² gain to the network features. Part comes from switching to a non-linear model on the same gravity inputs (`0.769 → 0.903`), and part from adding network features (`0.903 → 0.924`).

### 💡 Insight
In a multi-author report, the same fact often appears in many places: text, slide notes, figure titles and code that draws the figures. A good review checks the claim against the data in *every* place it appears. Wording matters as much as numbers: "excess" and "earthquake-induced" are not the same claim, and a gain should be credited to the change that actually caused it.

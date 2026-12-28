# 🗄️ Data Analysis: Removing Synthetic Values, Fixing 32-bit Overflow & Rebuilding a Popularity Metric

Today, I revisited an older Spotify trends analysis project and fixed problems with the data itself, not only with the code.

### 🚀 Key Technical Deliverables
* **Removing Fabricated Data:** The cleaning script replaced the real total and daily stream counts with **random numbers** and also created random likes and followers columns (with a fixed seed). The charts looked fine but showed nothing real. I removed all random generation so the analysis uses only the real values from the dataset.
* **Integer Overflow:** Stream counts were cast with `astype(int)`. The most-streamed songs are above the 32-bit limit (~2.1 billion), and the default `int` can be 32-bit on some platforms (for example Windows), so these values could overflow. I switched to an explicit `int64`.
* **Rebuilding the Popularity Score:** The old score mixed four columns, and after the overwrite all four were random. The new 0–100 score uses only real data: min-max normalized total streams and daily streams, weighted 2/3 and 1/3. The README explains the score, the "popularity efficiency" metric (score relative to total streams, which highlights songs that are rising now), and the fact that artist popularity is an average, so an artist with one big hit can rank high.
* **Reproducible Outputs:** All charts are saved to a `figures/` folder and were regenerated from the corrected data. The README setup steps now match the real scripts and dependencies (the old notebook instructions were outdated).

### 💡 Insight
Synthetic values added "to make the analysis richer" quietly turn real conclusions into random ones, and a fixed seed makes this look reproducible, which hides the problem. When a project uses large counts, choose the integer type on purpose: a platform-dependent default `int` can overflow without any warning.

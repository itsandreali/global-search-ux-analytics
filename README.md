# Global Search UX Redesign: Behavioral Impact & Statistical Validation

## 1. Business Context & Problem Statement
On a B2B creator marketing SaaS platform, **Global Search** is the primary navigation bar users rely on to find influencers across the platform. 

Through qualitative analysis of **Mixpanel Session Replays**, I observed three major usability bottlenecks in the user workflow:
* **Cross-Entity Result Clutter:** Search results mixed influencers with secondary entities (lists and campaigns), creating visual noise.
* **Cross-Platform Ambiguity:** When searching for common names or handles, results from all social channels appeared mixed together, forcing users to open multiple profiles just to verify the correct platform.
* **Unsupported URL Queries:** Users frequently pasted exact social media profile URLs into the search bar, which failed to resolve directly and forced users to manually retype handles or keywords.

## 2. UX Design Intervention
To streamline the creator discovery workflow, I redesigned the Global Search experience with three targeted improvements:
1. **Platform Pre-Filtering:** Added a social platform selector prior to query execution.
2. **Noise Reduction:** Removed list and campaign entities from Global Search results.
3. **Direct URL Search Support:** Enabled native parsing and matching for pasted social media profile URLs.

## 3. Data Scope & Methodology
Standard analytics funnel reports could not measure the cumulative time users spent across repeated search attempts. Therefore, I built a custom Python analysis pipeline (`pandas`, `scipy`, `statsmodels`) using anonymized Mixpanel event logs:
* **Business-Day Alignment & Transition Exclusion:** Compared **14 business days Pre-Redesign** against **14 business days Post-Redesign**, excluding weekends, holidays, and the deployment launch day to eliminate transition noise and B2B cyclical bias.
* **Data Hygiene:** Isolated the `platform` property strictly to search initiation events to prevent cross-event property contamination from downstream profile interactions.
* **5-Minute Session Attribution Model:** Grouped consecutive search events by `user_id` within a 300-second window to calculate total task duration and search attempts until a creator profile was opened.

## 4. Key Findings & Statistical Results

![Global Search Redesign Analysis](global-search.png)

* **Primary Goal Achieved (21.5% Faster Completion):** Median search-to-profile completion time decreased significantly from **4.37s to 3.43s** (Mann-Whitney U test, **p = 0.0015**), confirming that platform pre-filtering and direct URL support accelerated creator discovery.
* **Guardrail Metric Validated (No Drop-Off):** Search-to-click conversion rate (CTR) increased slightly from **84.7% to 88.4%** (two-proportion Z-test, **p = 0.1738**), proving that removing list and campaign results eliminated clutter without causing user abandonment.
* **Major Gains in URL & Keyword Queries:** Completion times improved substantially for **Keyword** (`4.9s → 3.8s`) and newly supported **URL** (`3.2s → 2.7s`) queries.
* **Platform Filter Performance:** Post-redesign searches showed strong efficiency across primary social platforms, led by **Instagram (3.3s)**, followed by **TikTok (4.2s)** and **Facebook (6.0s)**.

## 5. Limitations
* **Small Sample Size Filtering:** Niche platforms with minimal search volume (< 5 sessions) and low-volume `@handle` queries exhibited higher variance due to small sample sizes. Niche platforms were filtered from Panel D to prevent scale distortion.

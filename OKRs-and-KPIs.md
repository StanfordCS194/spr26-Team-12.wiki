# OKRs and KPIs — Veritas

| Field | Details |
|-------|---------|
| **Product** | Veritas — AI Voice Authentication Platform |
| **Last Updated** | May 3, 2026 |
| **Status** | Active — updated weekly |

---

## Score Key

| Score | Meaning |
|-------|---------|
| 0 | Not Started |
| 0.3 | To Be Determined |
| 0.5 | On Track |
| 0.7 | Delivered |
| 1.0 | Beyond Expectations |

---

## Objectives and Key Results (OKRs)

### Objective 1
**Prove that Veritas can reliably detect AI-generated political speech for journalists and fact-checkers before the end of the semester.**

Deepfake audio of political figures is an emerging threat to public trust. Our core product bet is that a five-tier detection ensemble can catch synthetic speech at a rate that is useful in a real newsroom workflow. This OKR proves whether that bet is correct.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** — Achieve ≥ 85% detection accuracy on a labeled test set | Build and evaluate a held-out set of ≥ 50 labeled clips (real + AI-generated political audio). Run each through `/analyze` and record accuracy, precision, recall, and F1. | 0.5 | Wav2Vec2 + acoustic ensemble currently active. Need to assemble labeled test set and run evaluation. |
| **KR2** — Complete Politician Identity Matching (Feature 4) | Ship speaker-verification against the reference voice index so reporters know *who* is being impersonated alongside the AI probability score. | 0 | Feature design complete in README; ECAPA-TDNN integration not yet started. |
| **KR3** — Onboard 3+ journalists or fact-checkers as beta testers | Each beta tester uploads at least one real-world clip and exports a shareable report. Collect qualitative feedback on verdict trust and usability. | 0.3 | Outreach not yet initiated. Report export (Feature 5) is complete and ready for demo. |

---

### Objective 2
**Ship a trustworthy, self-explanatory detection experience that non-technical users can independently interpret and share.**

Detection accuracy alone is not enough. If a journalist cannot read the result and defend it to an editor, the tool fails. This OKR measures whether our heatmap, plain-English summary, and shareable report do their jobs.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** — Zero critical bugs across the core user flow in a live demo | The full flow — file upload → analysis → heatmap → PDF download → shareable link — must succeed without errors in a recorded end-to-end demo. | 0.7 | Features 1–3 and 5 are shipped. URL ingest (1.2) and report sharing (5.2) are fully working. Heatmap interactive hover is live. |
| **KR2** — ≥ 80% of usability-test participants correctly identify the verdict | Run a 5-person usability test where participants see only the plain-English summary and heatmap (no prompting). Score whether each person correctly labels the clip as human or AI-generated. | 0.3 | Usability test not yet run. Summary generation is implemented. |
| **KR3** — Average end-to-end analysis time ≤ 45 seconds for a 60-second clip | Time the full pipeline from file-upload submission to verdict displayed in the browser for a 60-second audio clip across 10 runs. | 0.5 | Resemble AI + AI or Not fire in parallel. Wav2Vec2 lazy-loads on first request. Formal timing measurement pending. |

---

## Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes |
|-----|---------|---------------------------|
| **Detection accuracy (%)** | Percentage of clips in the labeled test set correctly classified as human or AI-generated. Measured by running held-out clips through `/analyze` and comparing the binary verdict to ground truth. | Leading indicator of core product value. Target: ≥ 85%. Current baseline: not yet formally measured on a labeled set. Wav2Vec2 alone reports 94% accuracy on its public benchmark; our ensemble should match or exceed that on political audio. |
| **False positive rate (%)** | Percentage of *real* human audio clips incorrectly flagged as AI-generated. Computed from the same labeled test set (real clips only). | Critical trust metric — journalists cannot afford to falsely accuse a public figure. Target: ≤ 10% FPR. A single high-profile false positive would undermine credibility. Tracked separately from overall accuracy. |
| **Average end-to-end analysis time (seconds)** | Wall-clock time from the moment the user submits a file to the moment the verdict and heatmap are rendered in the browser. Measured with browser DevTools and backend timestamps across a 60-second test clip. | Performance leading indicator. Target: ≤ 45 s. Resemble AI + AI or Not fire in parallel; Wav2Vec2 is the slowest tier (~15–25 s on CPU). Reducing this improves the likelihood of real-world adoption by deadline-driven journalists. |
| **# of unique audio files analyzed per week** | Count of distinct files submitted to `/analyze` per 7-day window. Pulled from the backend database (Supabase or SQLite `analyses` table). | Adoption and usage leading indicator. Starts at 0; target is 5+ per week by mid-May (team + external testers). Tracks whether the tool is being used at all, independent of accuracy. |
| **% of completed analyses resulting in a PDF download or shared link** | `(# of /reports POST calls + # of /shared/* GET calls by non-authors) / # of successful /analyze calls`, expressed as a percentage. Logged passively from endpoint hit counts. | Engagement and utility indicator. If users export or share results, they found the verdict credible and actionable. Target: ≥ 30% of completed analyses. Currently unmeasured; infrastructure (Feature 5) is in place. |
| **% of heatmap sessions with at least one segment hover** | Proportion of frontend sessions that load the heatmap and include at least one hover event on a timeline segment. Tracked with a lightweight in-memory counter or a simple analytics call on the hover handler. | Explainability engagement indicator. Hovering a segment shows the top-3 contributing features (e.g. "Unusual pitch stability"). If users engage with this, they are reading beyond the top-line verdict — a signal of trust in the detail. Target: ≥ 50% of heatmap views. |

---

## Weekly Progress Log

| Week | Date | OKR1 Score | OKR2 Score | Notes |
|------|------|-----------|-----------|-------|
| 1 | May 3, 2026 | See KR scores above | See KR scores above | Initial OKR/KPI baseline established. |

*Update this table every week before your SGM.*

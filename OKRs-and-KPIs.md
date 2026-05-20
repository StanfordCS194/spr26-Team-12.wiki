# OKRs and KPIs — Veritas

| Field | Details |
|-------|---------|
| **Product** | Veritas — Your Fitness Bro Fact Checker |
| **Last Updated** | May 15, 2026 |
| **Status** | Active — updated weekly |
| **Revision** | v2 — incorporates Demo 2 user feedback |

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

## What Changed in v2

Demo 2 produced the first real external-user signal on Veritas, and it forced three concrete revisions to this page:

1. **Chrome extension is now a first-class surface, not a stretch goal.** Ji Qi explicitly preferred the extension over the web app. OKR2 now reflects that the "experience users can act on" is the extension flow, not just the web report.
2. **Source relevance is a new measurable quality dimension.** Ji Qi flagged sources as tangentially related rather than specifically supporting the claim. Verdict accuracy alone is no longer sufficient — we are now tracking source-relevance as a distinct KPI.
3. **Verdict taxonomy needs work, especially `Mixed` vs `Contradicted`.** Ji Qi tested "obesity is entirely based on genetic factors and unrelated to lifestyle choices" and got `Mixed` when `Contradicted` was the correct call. A new KR under Objective 1 directly targets fixing the verdict category logic.

Demo 2 also provided the first real data points: **6 of 8 extracted claim ratings agreed with the user (75%)** and **7 of 8 claims were conclusive (87.5%)**. These are now baseline numbers in the relevant scores.

---

## Objectives and Key Results (OKRs)

### Objective 1
**Prove that Veritas can reliably extract and fact-check broscience claims from real fitness content by end of semester.**

Fitness content is flooded with confident, unverified claims. Our core product bet is that a two-agent LLM pipeline — one to extract claims, two independent models to search sources and agree on a verdict — can catch misinformation at a rate that is genuinely useful to a fitness consumer. This OKR proves whether that bet is correct with real influencer content.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** — Extract ≥ 3 distinct, verifiable claims per clip with ≥ 80% precision | Build a test set of 5 real fitness influencer transcripts. Run each through the extraction endpoint. Have a team member review each extracted claim and mark whether it is a genuine, verifiable fitness claim. Precision = correct extractions / total extractions. | 0.5 | Demo 2 produced a real-user data point: Ji Qi observed 8 extracted claims from a fitness video and agreed with the rating on 6 of them (75%). Below the 80% target but close. Formal 5-transcript test set still pending. |
| **KR2** — Achieve ≥ 70% two-agent verdict agreement on a 20-claim labeled test set | Build a labeled set of 20 fitness claims with ground-truth verdicts (ok / contradicted / no_evidence). Run both LLM verifiers independently. Measure how often they agree with each other and with ground truth. | 0.3 | Two-verifier pipeline is in `clip_checker.py`. Labeled test set and formal agreement measurement not yet run. Test set should now include at least 3 "should-be-contradicted" claims like the obesity/genetics example to stress-test the verdict category logic (see KR4). |
| **KR3** — Ship at least one influencer credibility profile backed by ≥ 3 checked clips | Build the influencer profile feature: create a handle, attach 3+ checked clip reports, compute and display a credibility score with a breakdown by claim verdict. | 0.3 | Demo 2 validated that the underlying credibility score concept is sound — Ji Qi thought the credibility scores were accurate. Profile feature itself still Phase 3 in the roadmap, but the signal it surfaces is trusted by at least one external user. |
| **KR4** *(new)* — Resolve the `Mixed` vs `Contradicted` verdict taxonomy and validate on 5 known-contradicted claims | Audit when the pipeline returns `Mixed` versus `Contradicted`. Define a precise rule for each (e.g., `Contradicted` = ≥ N high-quality sources directly refute; `Mixed` = sources genuinely split). Re-run 5 claims that have an established scientific consensus against them (including "obesity is entirely genetic and unrelated to lifestyle") and confirm all 5 return `Contradicted`. | 0.3 | Net-new KR added in response to Demo 2. Ji Qi tested the obesity/genetics claim and the tool returned `Mixed` — the consensus is that lifestyle is a major contributor, so the correct verdict is `Contradicted`. This suggests our `Mixed` threshold is too permissive. |

---

### Objective 2
**Deliver a fact-checking experience that fitness consumers can independently understand, trust, and act on — in the surface they actually want to use.**

Detecting misinformation only matters if users can read the result, follow the evidence, and make a decision *in the place they encounter the claim*. Demo 2 showed clearly that for at least one user, that place is the Chrome extension, not the web app. This OKR tests whether our claim cards, verdict labels, cited sources, and agent-agreement indicators do that job for a non-expert audience across both surfaces, with the extension prioritized.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** — Zero critical bugs across the full clip-to-report flow in a live demo, on **both** web app and Chrome extension | The full flow — paste or upload content → transcribe → extract claims → two-agent fact-check → verdict cards with sources → Veritas rating → exportable report — must run end-to-end without errors in a recorded demo on the web app **and** in the Chrome extension. | 0.5 | UI tabs, audio upload, single-claim extraction, and demo cache are working. Multi-claim flow and agreement judge are built but not yet fully integrated into the frontend. Extension parity is now part of this KR (was previously web-only). |
| **KR2** — ≥ 80% of usability-test participants correctly identify a contradicted claim and its source | Run a 5-person usability test with real fitness consumers (not the team). Show them one completed fact-check report with a contradicted claim. Score whether each person can identify which claim was contradicted and name the source used. | 0.3 | Usability test not yet run. Verdict card UI (`VerdictCard.jsx`) and source display are implemented. Test should be run in the Chrome extension surface first, since Demo 2 indicated that's the preferred surface. |
| **KR3** — Demo ≥ 3 real influencer claims with non-obvious verdicts that users find surprising | Identify 3 real claims from fitness influencer content that produce `no_evidence` or `contradicted` verdicts. Present them to at least 2 people outside the team and collect a thumbs-up/down on whether the result was informative. | 0.5 | Demo cache has 6 showcase claims. Three of them (BCAAs, creatine hair loss, tongkat ali) produce non-obvious verdicts. Live pipeline on new claims partially validated by Demo 2: of 8 live claims tested, 7 were conclusive (87.5%) — above target. |
| **KR4** *(new)* — Ship Chrome extension parity with the web app for the core fact-check flow | The extension must support: claim extraction from page content, verdict cards with sources, Veritas rating display, and at least one share/export action. Parity is defined as: a user can complete the same fact-check task in the extension without falling back to the web app. | 0.3 | Net-new KR added in response to Demo 2. Ji Qi explicitly preferred the extension over the web app. Extension currently has a subset of features; full parity is the gap. |

---

## Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes |
|-----|---------|---------------------------|
| **Claim extraction precision (%)** | Percentage of claims returned by `/api/claims/extract` that a human reviewer marks as a genuine, distinct, verifiable fitness claim (not a vague statement, opinion, or duplicate). Measured by running a 5-transcript test set and reviewing each extracted claim manually. | Leading indicator of pipeline quality. Target: ≥ 80%. **First real-user data point: 75% (6/8 ratings agreed with Ji Qi in Demo 2).** Close to target but below it; formal test set still pending. |
| **Inter-agent verdict agreement rate (%)** | Percentage of claims in a labeled test set where the primary verifier and secondary verifier independently reach the same verdict category (ok / contradicted / no_evidence / out_of_scope / mixed). Measured from the `agreement` field in `/api/clip-report` responses. | Core reliability signal. Target: ≥ 70%. When agents disagree, the system should surface uncertainty rather than fabricate confidence. Tracked in `clip_checker.py` agreement judge logic. |
| **Verdict category correctness on adversarial set (%)** *(new)* | Of a curated set of 10 claims with known consensus verdicts (5 should be `Contradicted`, 3 `Ok`, 2 genuinely `Mixed`), the percentage where the pipeline returns the correct category. Specifically tracks `Mixed` vs `Contradicted` confusion. | New KPI driven by Demo 2 feedback. Target: ≥ 80%. The obesity/genetics false-`Mixed` case is the canonical failure to fix. This is a stronger test than inter-agent agreement because agents can agree on the wrong category. |
| **Source-relevance score (1–5, avg)** *(new)* | For each verdict, the cited source is rated 1–5 on whether it directly supports the verdict on this specific claim (5 = directly supports, 1 = only tangentially related). Rated by a reviewer on a sample of 20 verdict cards per week. | New KPI driven by Demo 2 feedback. Target: avg ≥ 4.0. Ji Qi pointed out that some sources felt unrelated — tangentially related to the claim but not specifically enough. A correct verdict with an irrelevant source still erodes trust. |
| **% of claims receiving a definitive verdict (ok or contradicted)** | Of all claims that complete the pipeline, the share that receive an `ok` or `contradicted` verdict rather than `no_evidence`, `out_of_scope`, or `mixed`. Calculated from backend verdict logs. | Measures pipeline coverage. Too many `no_evidence` or `mixed` results means our search isn't finding relevant studies, or our verdict taxonomy is too cautious. Target: ≥ 50% definitive verdicts. **Demo 2 baseline: 87.5% (7/8 claims conclusive)** — well above target, but this needs to be balanced against the verdict-correctness KPI above so we aren't conclusive *and wrong*. |
| **# of unique clips or transcripts analyzed per week** | Count of distinct submissions to `/api/claims/extract` or `/api/clip-report` per 7-day window. Pulled from backend database logs. Counts submissions from both the web app and the Chrome extension. | Adoption and usage leading indicator. Starts at 0; target is 5+ per week once beta testers are onboarded. Tracks whether anyone outside the team is using the product. Passively captured from endpoint hit counts. |
| **% of fact-check sessions where user clicks ≥ 1 source link** | Proportion of frontend sessions that complete a fact-check and include at least one click on a cited source URL. Tracked with a lightweight frontend event counter on the source link `onClick` handler, on both web and extension. | Engagement and trust indicator. If users click sources, they found the verdict credible enough to verify themselves. Target: ≥ 40% of completed fact-check sessions. Low click rate may mean sources are not visible or — per Demo 2 — not relevant-looking. Should be cross-referenced with source-relevance score. |
| **Chrome extension fact-check completion rate (%)** *(new)* | Of sessions started in the Chrome extension (claim selected or page submitted), the percentage that reach a rendered verdict card. Tracked via extension-side telemetry. | New KPI driven by Demo 2 feedback. Target: ≥ 70%. If the extension is the preferred surface, completion rate there matters more than on the web app. Currently unmeasured. |
| **Avg time from content submission to full claim report (seconds)** | Wall-clock time from when the user submits text or audio to when all verdict cards are rendered in the browser. Measured across 10 runs of a 3-claim transcript using browser DevTools and backend timestamps. | Performance and reliability leading indicator. Target: ≤ 60 seconds for a 3-claim transcript. Two-agent calls are the bottleneck; parallel execution is already designed in `clip_checker.py`. Formal measurement pending. |

---

## Weekly Progress Log

| Week | Date | OKR1 Score | OKR2 Score | Notes |
|------|------|-----------|-----------|-------|
| 1 | May 5, 2026 | See KR scores in v1 | See KR scores in v1 | Rewritten for fitness bro fact-checker pivot. Initial baseline established. |
| 2 | May 15, 2026 | See KR scores above | See KR scores above | Demo 2 with Ji Qi. First real external-user signal. Added KR4 to both objectives, two new KPIs (verdict-category correctness, source-relevance). First real data points: 75% extraction precision, 87.5% conclusive verdicts, credibility scores validated as accurate by external user. Surfaced taxonomy issue (`Mixed` vs `Contradicted` on obesity claim) and surface preference (Chrome extension over web app). |
| 3 | May 22, 2026 | See KR scores above | See KR scores above | We’re tightening what we extract (precision/recall on claims), when we call a verdict conclusive (agreement‑gated), and whether retrieval actually supports that verdict (Recall@tier‑style evals)—so the leaderboard and demos rest on measurable quality, not vibes. |

*Update this table every week before your SGM.*
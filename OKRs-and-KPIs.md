# OKRs and KPIs — Veritas

| Field | Details |
|-------|---------|
| **Product** | Veritas — Your Fitness Bro Fact Checker |
| **Last Updated** | May 5, 2026 |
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
**Prove that Veritas can reliably extract and fact-check broscience claims from real fitness content by end of semester.**

Fitness content is flooded with confident, unverified claims. Our core product bet is that a two-agent LLM pipeline — one to extract claims, two independent models to search sources and agree on a verdict — can catch misinformation at a rate that is genuinely useful to a fitness consumer. This OKR proves whether that bet is correct with real influencer content.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** — Extract ≥ 3 distinct, verifiable claims per clip with ≥ 80% precision | Build a test set of 5 real fitness influencer transcripts. Run each through the extraction endpoint. Have a team member review each extracted claim and mark whether it is a genuine, verifiable fitness claim. Precision = correct extractions / total extractions. | 0.5 | Single-claim extraction endpoint exists. Multi-claim extraction (`/api/claims/extract`) is wired. Precision measurement not yet formally run. |
| **KR2** — Achieve ≥ 70% two-agent verdict agreement on a 20-claim labeled test set | Build a labeled set of 20 fitness claims with ground-truth verdicts (ok / contradicted / no_evidence). Run both LLM verifiers independently. Measure how often they agree with each other and with ground truth. | 0.3 | Two-verifier pipeline is in `clip_checker.py`. Labeled test set and formal agreement measurement not yet run. |
| **KR3** — Ship at least one influencer credibility profile backed by ≥ 3 checked clips | Build the influencer profile feature: create a handle, attach 3+ checked clip reports, compute and display a credibility score with a breakdown by claim verdict. | 0 | Phase 3 in the roadmap. Core clip checking must be stable first (Phase 1 and 2). |

---

### Objective 2
**Deliver a fact-checking experience that fitness consumers can independently understand, trust, and act on.**

Detecting misinformation only matters if users can read the result, follow the evidence, and make a decision. This OKR tests whether our claim cards, verdict labels, cited sources, and agent-agreement indicators actually do that job for a non-expert audience.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** — Zero critical bugs across the full clip-to-report flow in a live demo | The full flow — paste or upload content → transcribe → extract claims → two-agent fact-check → verdict cards with sources → Veritas rating → exportable report — must run end-to-end without errors in a recorded demo. | 0.5 | UI tabs, audio upload, single-claim extraction, and demo cache are working. Multi-claim flow and agreement judge are built but not yet fully integrated into the frontend. |
| **KR2** — ≥ 80% of usability-test participants correctly identify a contradicted claim and its source | Run a 5-person usability test with real fitness consumers (not the team). Show them one completed fact-check report with a contradicted claim. Score whether each person can identify which claim was contradicted and name the source used. | 0.3 | Usability test not yet run. Verdict card UI (`VerdictCard.jsx`) and source display are implemented. |
| **KR3** — Demo ≥ 3 real influencer claims with non-obvious verdicts that users find surprising | Identify 3 real claims from fitness influencer content that produce `no_evidence` or `contradicted` verdicts. Present them to at least 2 people outside the team and collect a thumbs-up/down on whether the result was informative. | 0.5 | Demo cache has 6 showcase claims. Three of them (BCAAs, creatine hair loss, tongkat ali) produce non-obvious verdicts. Live pipeline on new claims not yet validated. |

---

## Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes |
|-----|---------|---------------------------|
| **Claim extraction precision (%)** | Percentage of claims returned by `/api/claims/extract` that a human reviewer marks as a genuine, distinct, verifiable fitness claim (not a vague statement, opinion, or duplicate). Measured by running a 5-transcript test set and reviewing each extracted claim manually. | Leading indicator of pipeline quality. Target: ≥ 80%. If precision is low, the extraction prompt or LLM needs tuning before we can trust any downstream verdicts. Currently unmeasured on a formal test set. |
| **Inter-agent verdict agreement rate (%)** | Percentage of claims in a labeled test set where the primary verifier and secondary verifier independently reach the same verdict category (ok / contradicted / no_evidence / out_of_scope). Measured from the `agreement` field in `/api/clip-report` responses. | Core reliability signal. Target: ≥ 70%. When agents disagree, the system should surface uncertainty rather than fabricate confidence. Tracked in `clip_checker.py` agreement judge logic. |
| **% of claims receiving a definitive verdict (ok or contradicted)** | Of all claims that complete the pipeline, the share that receive an `ok` or `contradicted` verdict rather than `no_evidence` or `out_of_scope`. Calculated from backend verdict logs. | Measures pipeline coverage. Too many `no_evidence` results means our search isn't finding relevant studies or papers. Target: ≥ 50% definitive verdicts once source search is live. Passively captured from existing verdict schema. |
| **# of unique clips or transcripts analyzed per week** | Count of distinct submissions to `/api/claims/extract` or `/api/clip-report` per 7-day window. Pulled from backend database logs. | Adoption and usage leading indicator. Starts at 0; target is 5+ per week once beta testers are onboarded. Tracks whether anyone outside the team is using the product. Passively captured from endpoint hit counts. |
| **% of fact-check sessions where user clicks ≥ 1 source link** | Proportion of frontend sessions that complete a fact-check and include at least one click on a cited source URL. Tracked with a lightweight frontend event counter on the source link `onClick` handler. | Engagement and trust indicator. If users click sources, they found the verdict credible enough to verify themselves. Target: ≥ 40% of completed fact-check sessions. Low click rate may mean sources are not visible or credible-looking. |
| **Avg time from content submission to full claim report (seconds)** | Wall-clock time from when the user submits text or audio to when all verdict cards are rendered in the browser. Measured across 10 runs of a 3-claim transcript using browser DevTools and backend timestamps. | Performance and reliability leading indicator. Target: ≤ 60 seconds for a 3-claim transcript. Two-agent calls are the bottleneck; parallel execution is already designed in `clip_checker.py`. Formal measurement pending. |

---

## Weekly Progress Log

| Week | Date | OKR1 Score | OKR2 Score | Notes |
|------|------|-----------|-----------|-------|
| 1 | May 5, 2026 | See KR scores above | See KR scores above | Rewritten for fitness bro fact-checker pivot. Initial baseline established. |

*Update this table every week before your SGM.*

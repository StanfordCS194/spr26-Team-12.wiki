# OKRs and KPIs - Veritas

| Field | Details |
|-------|---------|
| **Product** | Veritas - Your Fitness Bro Fact Checker |
| **Last Updated** | June 10, 2026 |
| **Status** | Active - updated weekly |
| **Revision** | v3 - incorporates Demo Day external feedback |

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

## What Changed in v3

Demo Day brought a wider set of external voices - including visitors from Google and Anthropic - and three new strategic directions surfaced:

1. **Computer vision is now a planned modality, not just transcription.** A Google attendee suggested extracting "motion points" from video - e.g., analyzing exercise form, on-screen supplement labels, or visual claims that never appear in the audio transcript. This opens a wider range of checkable content beyond what the speaker says. OKR1 now includes a KR targeting a CV-assisted claim extraction prototype.
2. **Clinical trials as a first-class source tier.** An Anthropic attendee raised the idea of grounding verdicts in clinical trial databases (e.g., ClinicalTrials.gov, PubMed Central). This would strengthen the source-relevance KPI by surfacing primary research rather than secondary health articles. A new KR under Objective 1 targets integrating clinical trial search into the verification pipeline.
3. **Knowledge base for repeat queries - users are lazy and that's fine.** Multiple attendees pointed out that users re-encounter the same claims across different creators. Rather than re-running the full pipeline every time, Veritas should build a persistent knowledge base of previously verified claims and serve cached verdicts instantly when a sufficiently similar claim appears. This reduces latency, saves API costs, and makes the extension feel instant for common broscience. A new KR under Objective 2 targets this caching layer.

---

## What Changed in v2

Demo 2 produced the first real external-user signal on Veritas, and it forced three concrete revisions to this page:

1. **Chrome extension is now a first-class surface, not a stretch goal.** Ji Qi explicitly preferred the extension over the web app. OKR2 now reflects that the "experience users can act on" is the extension flow, not just the web report.
2. **Source relevance is a new measurable quality dimension.** Ji Qi flagged sources as tangentially related rather than specifically supporting the claim. Verdict accuracy alone is not sufficient - we are now tracking source-relevance as a distinct KPI.
3. **Verdict taxonomy needs work, especially `Mixed` vs `Contradicted`.** Ji Qi tested "obesity is entirely based on genetic factors and unrelated to lifestyle choices" and got `Mixed` when `Contradicted` was the correct call. A new KR under Objective 1 directly targets fixing the verdict category logic.

Demo 2 also provided the first real data points: **6 of 8 extracted claim ratings agreed with the user (75%)** and **7 of 8 claims were conclusive (87.5%)**. These are now baseline numbers in the relevant scores.

---

## Objectives and Key Results (OKRs)

### Objective 1
**Prove that Veritas can reliably extract and fact-check broscience claims from real fitness content by end of semester.**

Fitness content is flooded with confident, unverified claims. Our core product bet is that a two-agent LLM pipeline - one to extract claims, two independent models to search sources and agree on a verdict - can catch misinformation at a rate that is genuinely useful to a fitness consumer. This OKR proves whether that bet is correct with real influencer content.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** - Extract ≥ 3 distinct, verifiable claims per clip with ≥ 80% precision | Build a test set of 5 real fitness influencer transcripts. Run each through the extraction endpoint. Have a team member review each extracted claim and mark whether it is a genuine, verifiable fitness claim. Precision = correct extractions / total extractions. | 0.5 | Demo 2 produced a real-user data point: Ji Qi observed 8 extracted claims from a fitness video and agreed with the rating on 6 of them (75%). Below the 80% target but close. Formal 5-transcript test set still pending. |
| **KR2** - Achieve ≥ 70% two-agent verdict agreement on a 20-claim labeled test set | Build a labeled set of 20 fitness claims with ground-truth verdicts (ok / contradicted / no_evidence). Run both LLM verifiers independently. Measure they agree with each other and with ground truth. | 0.3 | Two-verifier pipeline is in `clip_checker.py`. Labeled test set and formal agreement measurement not yet run. Test set should now include at least 3 "should-be-contradicted" claims like the obesity/genetics example to stress-test the verdict category logic (see KR4). |
| **KR3** - Ship at least one influencer credibility profile backed by ≥ 3 checked clips | Build the influencer profile feature: create a handle, attach 3+ checked clip reports, compute and display a credibility score with a breakdown by claim verdict. | 0.5 | Credibility store restored and wired to influencers.py. Influencer API routes fixed and re-deployed. Demo 2 validated that the underlying credibility score concept is sound - Ji Qi thought the credibility scores were accurate. Profile page accessible from report view. |
| **KR4** - Resolve the `Mixed` vs `Contradicted` verdict taxonomy and validate on 5 known-contradicted claims | Audit when the pipeline returns `Mixed` versus `Contradicted`. Define a precise rule for each (e.g., `Contradicted` = ≥ N high-quality sources directly refute; `Mixed` = sources genuinely split). Re-run 5 claims that have an established scientific consensus against them (including "obesity is entirely genetic and unrelated to lifestyle") and confirm all 5 return `Contradicted`. | 0.3 | Added in v2 in response to Demo 2. Ji Qi tested the obesity/genetics claim and the tool returned `Mixed` - the consensus is that lifestyle is a major contributor, so the correct verdict is `Contradicted`. This suggests our `Mixed` threshold is too permissive. |
| **KR5** *(new)* - Prototype CV-assisted claim extraction from video frames | Build a proof-of-concept pipeline that samples key frames from a short-form video and uses a vision-language model to extract visual claims (e.g., on-screen supplement labels, exercise form demonstrations, before/after graphics). Demonstrate at least 1 additional verifiable claim extracted from video frames that was not present in the audio transcript, on 3 test videos. | 0 | Net-new KR added from Demo Day. Google attendee suggested "motion points from video" - visual information carries claims that transcription misses entirely (e.g., a creator showing a product label or demonstrating an exercise with bad form). This expands the surface area of checkable content beyond audio. |
| **KR6** *(new)* - Integrate clinical trial databases as a source tier for verdict grounding | Add ClinicalTrials.gov and/or PubMed Central as searchable source backends in the verification pipeline. When a claim relates to a supplement, exercise intervention, or health outcome, the pipeline should prioritize peer-reviewed trial evidence over secondary health articles. Validate on 5 claims where a relevant clinical trial exists and confirm the trial is surfaced as a top-3 source. | 0 | Net-new KR added from Demo Day. Anthropic attendee suggested clinical trials as a grounding source. Currently our source search relies on general web search which returns health blogs and news articles - clinical trial data would significantly improve source authority and relevance scores. |

---

### Objective 2
**Deliver a fact-checking experience that fitness consumers can independently understand, trust, and act on - in the surface they actually want to use.**

Detecting misinformation only matters if users can read the result, follow the evidence, and make a decision *in the place they encounter the claim*. Demo 2 showed clearly that for at least one user, that place is the Chrome extension, not the web app. Demo Day reinforced that users want instant answers and don't want to wait for re-verification of claims they've seen before. This OKR tests whether our claim cards, verdict labels, cited sources, and agent-agreement indicators do that job for a non-expert audience across both surfaces, with the extension prioritized.

| Key Result | Description | Score | Notes |
|------------|-------------|-------|-------|
| **KR1** - Zero critical bugs across the full clip-to-report flow in a live demo, on **both** web app and Chrome extension | The full flow - paste or upload content → transcribe → extract claims → two-agent fact-check → verdict cards with sources → Veritas rating → exportable report - must run end-to-end without errors in a recorded demo on the web app **and** in the Chrome extension. | 0.5 | UI tabs, audio upload, single-claim extraction, and demo cache are working. ReportView bug fixes applied (UNVERIFIED fallback + source dedup). Edge middleware removed in favor of vercel.json rewrites for cleaner proxy. YouTube transcription hardened via SerpAPI with yt-dlp fallback. Multi-claim flow and agreement judge are built but not yet fully integrated into the frontend. Extension parity is now part of this KR. |
| **KR2** - ≥ 80% of usability-test participants correctly identify a contradicted source | Run a 5-person usability test with real fitness consumers (not the team). Show them one completed fact-check report with a contradicted claim. Score whether each person can identify which claim was contradicted and name the source used. | 0.3 | Usability test not yet run. Verdict card UI (`VerdictCard.jsx`) and source display are implemented. Test should be run in the Chrome extension surface first, since Demo 2 indicated that's the preferred surface. |
| **KR3** - Demo ≥ 3 real influencer claims with non-obvious verdicts that users find surprising | Identify 3 real claims from fitness influencer content that produce `no_evidence` or `contradicted` verdicts. Present them to at least 2 people outside the team and collect a thumbs-up/down on whether the result was informative. | 0.5 | Demo cache has 6 showcase claims. Three of them (BCAAs, creatine hair loss, tongkat ali) produce non-obvious verdicts. Live pipeline on new claims partially validated by Demo 2: of 8 live claims tested, 7 were conclusive (87.5%) - above target. Demo Day provided additional external validation from multiple attendees. |
| **KR4** - Ship Chrome extension parity with the web app for the core fact-check flow | The extension must support: claim extraction from page content, verdict cards with sources, Veritas rating display, and at least one share/export action. Parity is defined as: a user can complete the same fact-check task in the extension without falling back to the web app. | 0.5 | Added in v2 in response to Demo 2. Extension aesthetics and UX polished. Side panel and popup CSS overhauled. Live scanner JS significantly refactored. Extension-to-API alignment hardened. Investigated TikTok support across surfaces: desktop Chrome overlay on tiktok.com works (same architecture as YouTube); native mobile app is a dead end (no third-party injection). Designed iOS Share Sheet flow as the mobile path - implementation plan produced, not yet built. |
| **KR5** *(new)* - Build a persistent knowledge base of verified claims to eliminate redundant pipeline runs | Implement a claim-similarity cache: when a new claim enters the pipeline, check it against previously verified claims using embedding similarity. If a match above a confidence threshold is found, serve the cached verdict instantly. Target: ≥ 50% cache hit rate on a second pass through 10 previously analyzed videos, with < 2 second response time for cached verdicts. | 0 | Net-new KR added from Demo Day. Multiple attendees noted that users are lazy - they re-encounter the same claims across creators (e.g., "creatine causes hair loss" appears in dozens of videos). Re-running the full two-agent pipeline every time is wasteful. A knowledge base that grows with usage makes the extension faster and cheaper over time, and creates a defensible data asset. |

---

## Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes |
|-----|---------|---------------------------|
| **Claim extraction precision (%)** | Percentage of claims returned by `/api/claims/extract` that a human reviewer marks as a genuine, distinct, verifiable fitness claim (not a vague statement, opinion, or duplicate). Measured by running a 5-transcript test set and reviewing each extracted claim manually. | Leading indicator of pipeline quality. Target: ≥ 80%. **First real-user data point: 75% (6/8 ratings agreed with Ji Qi in Demo 2).** Close to target but below it; formal test set still pending. |
| **Inter-agent verdict agreement rate (%)** | Percentage of claims in a labeled test set where the primary verifier and secondary verifier independently reach the same verdict category (ok / contradicted / no_evidence / out_of_scope / mixed). Measured from the `agreement` field in `/api/clip-report` responses. | Core reliability signal. Target: ≥ 70%. When agents disagree, the system should surface uncertainty rather than fabricate confidence. Tracked in `clip_checker.py` agreement judge logic. |
| **Verdict category correctness on adversarial set (%)** | Of a curated set of 10 claims with known consensus verdicts (5 should be `Contradicted`, 3 `Ok`, 2 genuinely `Mixed`), the percentage where the pipeline returns the correct category. Specifically tracks `Mixed` vs `Contradicted` confusion. | Added in v2. Target: ≥ 80%. The obesity/genetics false-`Mixed` case is the canonical failure to fix. This is a stronger test than inter-agent agreement because agents can agree on the wrong category. |
| **Source-relevance score (1–5, avg)** | For each verdict, the cited source is rated 1–5 on whether it directly supports the verdict on this specific claim (5 = directly supports, 1 = only tangentially related). Rated by a reviewer on a sample of 20 verdict cards per week. | Added in v2. Target: avg ≥ 4.0. Ji Qi pointed out that some sources felt unrelated - tangentially related to the claim but not specifically enough. A correct verdict with an irrelevant source still erodes trust. Clinical trial integration (KR6) is expected to improve this metric. |
| **% of claims receiving a definitive verdict (ok or contradicted)** | Of all claims that complete the pipeline, the share that receive an `ok` or `contradicted` verdict rather than `no_evidence`, `out_of_scope`, or `mixed`. Calculated from backend verdict logs. | Measures pipeline coverage. Too many `no_evidence` or `mixed` results means our search isn't finding relevant studies, or our verdict taxonomy is too cautious. Target: ≥ 50% definitive verdicts. **Demo 2 baseline: 87.5% (7/8 claims conclusive)** - well above target, but this needs to be balanced against the verdict-correctness KPI above so we aren't conclusive *and wrong*. |
| **# of unique clips or transcripts analyzed per week** | Count of distinct submissions to `/api/claims/extract` or `/api/clip-report` per 7-day window. Pulled from backend database logs. Counts submissions from both the web app and the Chrome extension. | Adoption and usage leading indicator. Starts at 0; target is 5+ per week once beta testers are onboarded. Tracks whether anyone outside the team is using the product. Passively captured from endpoint hit counts. |
| **% of fact-check sessions where user clicks ≥ 1 source link** | Proportion of frontend sessions that complete a fact-check and include at least one click on a cited source URL. Tracked via a lightweight frontend event counter on the source link `onClick` handler, on both web and extension. | Engagement and trust indicator. If users click sources, they found the verdict credible enough to verify themselves. Target: ≥ 40% of completed fact-check sessions. Low click rate may mean sources are not visible or - per Demo 2 - not relevant-looking. Should be cross-referenced with source-relevance score. |
| **Chrome extension fact-check completion rate (%)** | Of sessions started in the Chrome extension (claim selected or page submitted), the percentage that reach a rendered verdict card. Tracked via extension-side telemetry. | Added in v2. Target: ≥ 70%. If the extension is the preferred surface, completion rate there matters more than on the web app. Currently unmeasured. |
| **Knowledge base cache hit rate (%)** *(new)* | Of claims entering the pipeline, the percentage that match a previously verified claim in the knowledge base above the similarity threshold. Measured from cache lookup logs. | Added in v3. Target: ≥ 50% on second-pass analysis. 0% until the knowledge base is implemented. This KPI tracks whether the system is learning from its own usage and getting faster over time. High cache hit rate directly reduces avg response time and API costs. |
| **Avg time from content submission to full claim report (seconds)** | Wall-clock time from when the user submits text or audio to when all verdict cards are rendered in the browser. Measure 10 runs of a 3-claim transcript using browser DevTools and backend timestamps. | Performance and reliability leading indicator. Target: ≤ 60 seconds for a 3-claim transcript. Two-agent calls are the bottleneck; parallel execution is already designed in `clip_checker.py`. Knowledge base cache hits (once implemented) should bring cached claims to < 2 seconds. Formal measurement pending. |

---

## Weekly Progress Log

| Week | Date | OKR1 Score | OKR2 Score | Notes |
|------|------|-----------|-----------|-------|
| 1 | May 5, 2026 | See KR scores in v1 | See KR scores in v1 | Rewritten for fitness bro fact-checker pivot. Initial baseline established. |
| 2 | May 15, 2026 | See KR scores in v1 | See KR scores in v1 | Demo 2 with Ji Qi. First real external-user signal. Added KR4 to both objectives, two new KPIs (verdict-category correctness, source-relevance). First real data points: 75% extraction precision, 87.5% conclusive verdicts, credibility scores validated as accurate by external user. Surfaced taxonomy issue (`Mixed` vs `Contradicted` on obesity claim) and surface preference (Chrome extension over web app). |
| 3 | May 22, 2026 | See KR scores in v2 | See KR scores in v2 | Tightened extraction precision/recall on claims, agreement-gated conclusive verdicts, and Recall@tier-style evals for retrieval quality. Influencer tab routed to credibility API. Frontend replaced 0-100 clip scores with plain-English verdict labels. Chrome extension README and live scanner docs updated. |
| 4 | May 28, 2026 | See KR scores above | See KR scores above | See details below. |
| 5 | June 10, 2026 | See KR scores above | See KR scores above | See details below. |

### Week 4 - May 28, 2026

- Backend hardening and report-hero edge-case fixes
- Investigated TikTok real-time fact-checking across surfaces:
  - Confirmed desktop Chrome extension can overlay on tiktok.com (same architecture as YouTube)
  - TikTok's native mobile app blocks all third-party injection: no extension access, no screen overlay, no audio capture inside the app
  - Explored iOS Safari extension path but hit Apple's extension sandbox restrictions on sustained network calls
- Researched iOS Share Sheet as the viable mobile path:
  - User taps Share in TikTok, selects Veritas, extension parses URL, backend scans, result card returns in ~5-12s
  - Produced a developer-ready implementation plan for an iOS Share Extension (App Group storage, deep-link handoff, `NSExtensionActivationRule` for `public.url`)
- Prototyped `tiktok_scanner.py` backend pipeline locally (URL to audio download to Whisper to claim extraction, optimized for 15-60s clips) but not merged
- No code shipped this week. This was architecture and feasibility research

### Week 5 - June 10, 2026

- Stability and deployment sprint ahead of Demo Day
- Restored `credibility_store.py` that was accidentally dropped in a prior branch merge (required by `influencers.py`)
- Fixed YouTube transcription to use SerpAPI transcript endpoint with yt-dlp as fallback (yt-dlp alone was flaky on age-restricted / embedded videos)
- Removed Next.js Edge middleware in favor of `vercel.json` rewrites for cleaner API proxy
- Applied ReportView bug fixes: UNVERIFIED verdict fallback display and source deduplication
- Restored influencer API routes and `readApiError` helper that were dropped during the Feature 1 branch merge
- Demo Day held:
  - Google feedback: CV / motion points from video
  - Anthropic feedback: clinical trial grounding
  - Multiple attendees: knowledge base for repeat claims
- Three new KRs added in v3
- Demo page and marketing website scaffolded

*Update this table every week before your SGM.*

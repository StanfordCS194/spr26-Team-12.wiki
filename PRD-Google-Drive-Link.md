# VERITAS
## Fitness Influencer Fact-Checker
### Product Requirements Document

---

## Version History

| Version | Date | Author(s) | Notes |
|---|---|---|---|
| 0.1 | 1/16/2026 | CS194W Team | Template created |
| 1.0 | 4/12/2026 | CS194W Team | Initial PRD — AI voice authentication direction |
| 2.0 | 4/28/2026 | CS194W Team | Pivot: fitness influencer fact-checker |

---

## Related Documents / Links
- PRODUCT_PIVOT_SPEC.md — full feature spec for the pivot
- VERIFICATION_LOG.md — manual accuracy evaluations against real fitness content
- USER_TEST_PLAN.md — user testing protocol and observed results
- DEPLOY.md — Vercel + Render deployment instructions

---

## Overview

### Mission & Vision

Our mission is to give fitness consumers a fast, evidence-backed way to evaluate the claims made by influencers and supplement brands. In a landscape where confident broscience spreads through TikTok, YouTube Shorts, and Instagram Reels, the average intermediate lifter has no practical tool for separating real science from marketing hype.

Veritas is an AI-powered fitness fact-checker that transcribes influencer clips, extracts individual health claims, verifies them against credible scientific sources using multiple independent LLM agents, and aggregates the results into credibility scores for influencers and brands. Long-term, we envision Veritas as an always-on layer embedded in how fitness consumers discover, evaluate, and act on health information online.

### Imagined Press Release Headline

*"Veritas Instantly Fact-Checks Every Claim In A Fitness Video — So You Don't Have To Read The Studies"*

---

## Product Context

Fitness content is among the most claim-dense and least-cited media consumed online. A single 10-minute YouTube video may contain a dozen confident assertions about supplements, training science, nutrition, and hormones — none cited, many exaggerated, and some actively harmful. The creators making these claims often have millions of followers and financial relationships with the brands whose products they recommend.

Existing fact-checking tools are built for political or general-purpose misinformation and are not trained on the domain of fitness science. Search engines return the same influencer-created content that contains the original claims. PubMed requires research literacy most users don't have.

Veritas fills this gap: a web app and Chrome extension that converts fitness content directly into source-backed claim verdicts, delivered in under 30 seconds with no technical expertise required.

---

## Problem / Benefit

### Core User Pain Points

- Fitness claims spread as video content with no citations, making individual claim verification practically impossible for non-researchers.
- Influencers have financial incentives to overstate the efficacy of supplements and products they promote.
- No existing consumer tool aggregates an influencer's track record of claim accuracy into a single credibility score.
- Supplement brands routinely use proprietary blends and vague marketing language ("supports performance," "ignites metabolism") that obscures whether a product is dosed or evidenced at all.
- The Chrome extension gap: users encounter fitness claims on the web with no lightweight tool to check them in context.

### Benefits of Solving This

- Gives everyday fitness consumers a practical check on influencer-driven purchasing decisions.
- Creates accountability for influencers by surfacing their historical claim accuracy in one place.
- Provides supplement buyers a fast product credibility signal before purchase.
- Establishes a citation chain: every verdict links to the sources it relied on.

---

## Opportunity

### Impact Opportunities

- The fitness supplement market exceeds $50B globally. Purchasing decisions are heavily influenced by content creators whose claim accuracy is not independently audited anywhere.
- Fitness misinformation has documented harm: extreme cutting protocols, unlicensed steroid/SARM claims, and misleading hormone supplement claims cause real health consequences.
- Creators themselves have a use case: evidence-backed creators can use Veritas to document their credibility versus peers who overclaim.
- The Chrome extension distribution path allows Veritas to reach users at the point of consumption, not requiring them to leave the platform.

### Targets Achievable by June 2026

- A deployed web application capable of fact-checking fitness clips via audio upload, YouTube link, text paste, or screenshot
- Overall verdict accuracy above 85% measured against a manually labeled set of real fitness content
- Influencer credibility scores computed from verified claim history, with at least 10 seeded influencer profiles
- Brand and product credibility scoring covering supplement and fitness product claims
- Chrome extension for in-browser clip scanning and side-panel report display
- At least 3 real user tests completed with think-aloud feedback recorded

---

## Total Addressable Market (TAM)

There are approximately 200 million active gym-goers in the United States and Europe who regularly consume fitness content. The global sports nutrition market exceeds $50B and is projected to reach $85B by 2030, with purchasing decisions heavily influenced by social media creators. The fitness content creator economy — the direct target of Veritas's credibility scoring — generates an estimated $10B+ annually in affiliate and sponsorship revenue.

---

## User Segments

| Segment | Who They Are | Primary Need | Use Case |
|---|---|---|---|
| Intermediate Lifters | Active gym-goers (6+ months training) who follow fitness content | Know whether a claim or supplement is legit | Paste a YouTube link or claim and get a verdict before buying |
| Fitness Consumers | Anyone evaluating a supplement purchase or diet protocol | Trust a brand or influencer before spending money | Look up a brand or influencer credibility score |
| Coaches & Trainers | Personal trainers auditing claims made by competitors or brands | Evidence-backed content creation | Verify claims before referencing them with clients |
| Students / Researchers | Health and nutrition students studying fitness misinformation | Methodologically transparent, source-backed verdicts | Analyze patterns in fitness misinformation |
| Content Creators | Influencers who want to prove their own credibility | Differentiate themselves from low-credibility peers | Run their own clips through Veritas to show score |

---

## Value Prop / Differentiators

### Unique Value Proposition

Veritas is the only fitness-specific fact-checker that converts influencer clips into source-backed claim verdicts, aggregates those verdicts into long-running credibility scores, and delivers results in under 30 seconds with no research literacy required.

### Three Headline Features

**1. Clip Fact-Checking With Dual-Agent Verification**
Veritas transcribes fitness content (audio upload, YouTube link, text paste, screenshot), extracts individual health claims, and checks each one using two independent LLM search agents. A verdict is only issued as strong when both agents reach the same conclusion from overlapping credible sources. When agents disagree, the UI surfaces the disagreement rather than hiding it.

**2. Influencer Credibility Scores**
Every clip checked for a named creator contributes to that influencer's running credibility score (0–100). Scores are computed from verified claim history, weighted by claim accuracy, evidence quality, and risk level. Users can inspect the score to see exactly which claims drove it up or down — not a black-box rating.

**3. Brand & Product Credibility Scores**
Supplement and fitness brands are scored on the accuracy of their marketing claims, ingredient dose transparency, label clarity, and the credibility of the influencers promoting them. A brand's score updates automatically as new product claims are checked.

---

## Competitive Comparison

| Feature | Veritas | PolitiFact / Snopes | ChatGPT / Perplexity | Examine.com |
|---|---|---|---|---|
| Fitness-specific claim extraction | Yes | No | No | Partial |
| Dual-agent source agreement | Yes | No | No | No |
| Influencer credibility score | Yes | No | No | No |
| Brand / product score | Yes | No | No | No |
| Works from YouTube link / audio clip | Yes | No | No | No |
| Chrome extension | Yes | No | No | No |
| No account required | Yes | Yes | Partial | Yes |
| < 30s verdict | Yes | No | Yes | N/A |
| Source citations per claim | Yes | Yes | Partial | Yes |

---

## Functional Requirements

### Feature Summary Table

| Feature | Lifters | Consumers | Coaches | Researchers | User Story | Priority |
|---|---|---|---|---|---|---|
| Clip Fact-Check (audio/link/text/screenshot) | Yes | Yes | Yes | Yes | As a user, I submit a fitness clip and get per-claim verdicts with sources | P0 |
| Dual-Agent Claim Verification | Yes | Yes | Yes | Yes | As a user, I see whether multiple AI agents agreed on a verdict | P0 |
| Influencer Credibility Score | Yes | Yes | Yes | Yes | As a user, I look up an influencer and see their claim accuracy track record | P0 |
| Brand / Product Credibility Score | Yes | Yes | No | Yes | As a buyer, I look up a supplement brand and see whether its claims are evidenced | P1 |
| Chrome Extension | Yes | Yes | No | No | As a user, I scan a fitness video in my browser without leaving the page | P1 |
| Source Citations Per Claim | Yes | No | Yes | Yes | As a user, I can click through to the studies behind each verdict | P0 |
| Agent Agreement Display | Yes | No | Yes | Yes | As a researcher, I see when agents disagreed and why | P1 |

---

### Feature 1: Clip Fact-Checking

Allow users to submit fitness content in any of four input modes and receive a structured report of extracted claims and per-claim verdicts.

**Feature 1.1 — Audio / Video Upload**
Users can drag-and-drop or select an audio or video file (MP3, MP4, WAV, M4A, OGG) up to the configured size limit. Groq Whisper transcribes the file. Upload shows progress. Unsupported formats return a clear error before upload begins.

**Feature 1.2 — URL Input**
Users paste a YouTube, TikTok, Instagram, or direct media URL. The backend extracts audio and transcribes it. SerpAPI is used as a primary transcript source for YouTube links; yt-dlp is the fallback. URL must be HTTPS. Failed extraction returns a clear error message.

**Feature 1.3 — Text / Transcript Paste**
Users paste a transcript, caption, or claim text directly. Accepted as-is without a transcription step. Any length of text is accepted.

**Feature 1.4 — Screenshot**
Users upload an image of a supplement label, social media post, or product page. OCR or vision model extracts the text. Extracted text proceeds into the standard claim pipeline.

**Feature 1.5 — Claim Extraction and Verification**
The transcript is passed to a claim extraction model that produces atomic, normalized fitness claims. Each claim is tagged with a category (supplement, training, nutrition, weight loss, muscle gain, hormones, recovery, sleep, injury, product marketing). Two independent LLM search agents (Groq + OpenAI) each search for sources and produce a verdict. A final judge compares both agent outputs and produces a combined verdict with agreement level.

**Feature 1.6 — Clip Report Output**
The final report contains: original transcript, extracted claims (with ability to edit/remove before checking), per-claim verdict cards, per-claim source list, agent agreement status, overall clip credibility summary, and optional creator name attribution.

---

### Feature 2: Influencer Credibility Scores

Each clip report linked to a named creator updates that influencer's rolling credibility score.

**Feature 2.1 — Influencer Profile**
Profile contains: name, handle, platforms, credibility score (0–100), letter grade (A–F), total claims checked, breakdown by verdict direction, and list of checked clips with timestamps.

**Feature 2.2 — Score Computation**
Score is derived from the verified claim history using weighted direction values: supports (+1.0), partially_supports (+0.5), mixed (0.0), weak (−0.5), contradicts (−1.0), insufficient (excluded from denominator). Formula: `score = (sum + verified) / (2 × verified) × 100`.

**Feature 2.3 — Score Grades**

| Score | Grade | Label |
|---|---|---|
| 90–100 | A | Highly credible |
| 75–89 | B | Generally reliable |
| 60–74 | C | Mixed |
| 40–59 | D | Low credibility |
| 0–39 | F | High misinformation risk |

**Feature 2.4 — Score Updates**
Score recalculates automatically whenever a new clip report is attributed to that influencer. Score is traceable — users can click into each contributing claim.

---

### Feature 3: Brand / Product Credibility Scores

Score supplement brands and fitness products on the accuracy of their marketing claims.

**Feature 3.1 — Brand Profile**
Profile contains: brand name, website, overall credibility score, claims checked, product list, evidence quality summary, label transparency indicators, and associated influencer network.

**Feature 3.2 — Product Credibility Cards**
Each product shows: claim count, verdict breakdown, dose transparency rating (clinically dosed vs underdosed vs proprietary blend), and third-party testing status.

**Feature 3.3 — Score Components**

| Component | Weight |
|---|---|
| Claim accuracy | 35% |
| Dose transparency | 20% |
| Evidence quality | 15% |
| Safety disclosure | 10% |
| Influencer partner credibility | 10% |
| Label / ingredient transparency | 10% |

---

### Feature 4: Chrome Extension

Allow users to fact-check fitness content directly in their browser without navigating away from the source page.

**Feature 4.1 — Popup Quick Scan**
Extension popup accepts a pasted URL or selected text. Returns a quick scan verdict summary.

**Feature 4.2 — Side Panel Report**
Full clip report viewable in a persistent side panel alongside the source video or page. Mirrors the web app report UI.

**Feature 4.3 — Handoff to Web App**
Users can open the full report in the Veritas web app from the extension.

---

## Go to Market Plan

### Launch Strategy

Veritas will be available as a free, public web app and Chrome extension targeting the fitness content consumer community. Initial reach will be through fitness communities on Reddit (r/fitness, r/moreplatesmoredates), Twitter/X, and through direct outreach to fitness content creators who are known for evidence-based content.

### Distribution Channels

- **Content creator outreach** — reach out to evidence-based fitness creators (Jeff Nippard community, RP Strength community) as potential early adopters and validators
- **Reddit fitness communities** — post verification results for viral fitness claims in relevant subreddits
- **Chrome Web Store** — organic discovery from gym-goers installing the extension
- **Product Hunt** — launch to tech-adjacent fitness audience
- **Twitter/X** — share notable claim verdicts and influencer scores as shareable cards

### User Education

- In-app tooltips explaining verdict labels (Supported / Mixed / Contradicted / Insufficient) on first use
- About page explaining the dual-agent methodology and source quality criteria
- Public accuracy log (VERIFICATION_LOG.md) showing how verdicts performed against manually verified ground truth

---

## Metrics for Success

### Objective Function

Generate accurate, source-backed claim verdicts for fitness content that users trust and act on — whether by skipping a supplement purchase, sharing a result, or reconsidering an influencer they follow.

### Goals

| Metric | Target (by June 2026) | Aspirational (12 months) |
|---|---|---|
| Verdict accuracy (vs. manual ground truth) | > 85% | > 93% |
| End-to-end clip report time | < 30 seconds | < 15 seconds |
| Seeded influencer profiles | 10 | 50+ |
| Seeded brand / product profiles | 5 | 30+ |
| Real user tests completed | 3+ | 25+ |
| Chrome extension installs | 10 | 500+ |

**Current measured accuracy: 88.2% (45/51 claims correct across 7 test runs)**

---

## Timeline

| Milestone | Target Date | Owner |
|---|---|---|
| Pivot spec finalized; Ollama replaced with Groq + OpenAI | Week 4 | Engineering |
| Clip fact-check flow end-to-end (text → claims → verdicts → UI) | Week 5 | Engineering |
| Audio upload + Groq Whisper transcription | Week 6 | Engineering |
| YouTube link ingestion (SerpAPI + yt-dlp fallback) | Week 6 | Engineering |
| Influencer credibility score + profile page | Week 7 | Engineering |
| Brand / product credibility score + profile page | Week 7 | Engineering |
| Chrome extension popup + side panel | Week 8 | Engineering |
| User testing (3+ participants, think-aloud) | Week 8 | Product / UX |
| Accuracy verification log (5+ test runs) | Week 9 | Product |
| Public beta on Vercel + Render | Week 9 | Full team |
| Demo Day | Week 10 | Full team |

---

## Design Considerations

- Input friction is the primary latency bottleneck, not model inference. Reduce steps between arriving at the app and seeing a verdict.
- Verdict labels must be self-explanatory without tooltips. "Supported," "Mixed," "Contradicted," and "Insufficient Evidence" were validated in user testing.
- Agent disagreement is a feature, not a failure state. Surface it rather than collapsing to a single verdict.
- Do not show a score of 0 or 100 for influencers with very few claims — label as "too few claims to score" below a threshold.
- The Chrome extension side panel should feel like a companion, not a pop-up interrupt.
- Mobile-responsive layout — many users will use Veritas on their phone while watching fitness content.

---

## Technical Considerations

### Platform

Web application (React/Vite frontend, Python/FastAPI backend). Chrome extension (Manifest V3). Frontend deployed on Vercel; backend deployed on Render. No native mobile app for MVP.

### Provider Stack

| Task | Provider | Notes |
|---|---|---|
| Audio transcription | Groq Whisper | Fast, cheap, already integrated |
| Claim extraction | OpenAI GPT-4o | Structured JSON output |
| Search Agent A | Groq | Required for dual-agent setup |
| Search Agent B | OpenAI | Independent model family |
| Web search | Tavily / SerpAPI | Tavily primary; SerpAPI for YouTube transcripts |
| Judge / verdict synthesis | OpenAI | Better JSON reliability for complex verdicts |

### Key Technical Challenges

- **Dual cold starts on Render free tier** — Vercel edge middleware previously timed out waiting for Render to wake. Resolved by removing edge middleware and using `vercel.json` rewrites instead.
- **YouTube bot detection** — yt-dlp blocked by YouTube's bot detection. Resolved by using SerpAPI as the primary transcript source with yt-dlp as fallback.
- **Credibility score persistence** — influencer history stored in a flat JSON file (`influencer_history.json`). Adequate for class project scale; would need database migration for production.
- **Multi-claim latency** — checking 8–10 claims with dual agents sequentially takes 30–60 seconds. Parallel execution per claim reduces this to under 30 seconds with sufficient API concurrency.
- **Chrome extension cross-origin** — extension side panel communicates with the same Vercel-hosted backend using the existing REST API; no separate extension backend needed.

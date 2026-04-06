# Pipeline Phases

The campaign agent runs a 7-phase pipeline on every cycle. Each phase has a single responsibility, makes explicit decisions, and passes structured data to the next phase. The pipeline is sequential - Phase 2 cannot run without Phase 1's output, Phase 4 cannot launch without Phase 3's leads.

This document covers what each phase does, why it exists, what decisions it makes, and what it hands off.

---

## Phase 0: Capacity Rebalance

**What it does**

Scans all active campaigns in the workspace and identifies ones that are near-complete - 95% or more of their leads have already been contacted. It pauses those campaigns to free up sender capacity. It also detects senders that are still in warmup mode past their expected graduation date, flagging wasted send volume.

**Why it exists**

Without capacity rebalancing, completed campaigns sit active and consume daily send slots even though they have almost no leads left to contact. This blocks new campaigns from launching because sender capacity is fully allocated. Warmup waste compounds the problem - senders stuck in ramp-up mode burn sends on test emails instead of real prospects. Phase 0 clears the deck before any new work begins.

**Key decisions**

- Which campaigns to pause, based on what percentage of leads have been contacted
- Which senders to flag, based on how long they have been in warmup relative to expected ramp duration

**What it passes forward**

Freed capacity count, list of campaigns that were paused, and warmup warnings. Phase 1 uses this to understand the workspace's true available capacity.

---

## Phase 1: Audit

**What it does**

Pulls all campaign data from the email platform API. Classifies every campaign into segments based on client-defined rules - industry verticals, geographic regions, persona types, or whatever segmentation scheme the client uses. Computes workspace health metrics: active campaign count, reply rate, interest rate, and bounce rate.

**Why it exists**

You cannot make decisions about what to do next without understanding what is happening now. The audit creates the ground truth for the rest of the pipeline. It answers fundamental questions: which segments are active, which are idle, how is each performing, and is the workspace healthy enough to launch new campaigns. Every downstream phase depends on this snapshot.

**Key decisions**

- How to classify each campaign into a segment (rule-based matching against client config)
- Which health metrics to compute and how to aggregate them
- Whether any bounce rate violations exist that should block new launches

**What it passes forward**

Segment-level statistics (send counts, reply counts, interest counts, active/paused status per segment) and a workspace health summary. Phase 2 consumes the segment stats to decide what to campaign next.

---

## Phase 2: Rank

**What it does**

Scores every idle segment - segments with no currently active campaign - on multiple factors: historical performance, time since the last campaign, audience saturation, seasonal relevance, and available lead supply. Produces a ranked list of candidate segments ordered by composite score.

**Why it exists**

Not all segments are equal. Some have proven interest rates from prior campaigns. Others are untested. Some audiences have been contacted recently and need time to cool off. Others have not been touched in months. The ranking model prioritizes segments with the best risk-adjusted return, balancing exploitation (proven performers) with exploration (untested segments that might outperform).

**Key decisions**

- How to weight each scoring factor against the others (performance vs freshness vs saturation vs seasonality)
- Which segments qualify as "idle" and eligible for a new campaign
- Where to draw the cutoff - how many segments to advance to the next phase

**What it passes forward**

A ranked list of candidate segments with their composite scores and factor breakdowns. Phase D picks up this list and pairs each segment with an offer.

---

## Phase D: Ideation

**What it does**

Selects the best offer for each candidate segment from the client's configured offer library. Each client defines a set of offers with priority ordering and segment targeting rules. The ideation phase matches offers to segments while respecting cooldown periods - if an offer was recently used for a segment, it gets skipped in favor of the next-best option.

**Why it exists**

Sending the same offer to the same audience repeatedly kills response rates. People notice when they get the same pitch twice. The ideation phase ensures variety while keeping the best-performing offers in heavy rotation. It encodes the simple principle that what you say matters as much as who you say it to.

**Key decisions**

- Which offer best fits each segment, based on segment targeting rules and priority ordering
- Which offers are on cooldown for a given segment because they were recently used
- How to break ties when multiple offers have equal priority

**What it passes forward**

Segment-offer pairings - each candidate segment now has a specific offer attached. Phase 3 uses this to know what kind of leads to acquire and for which audience.

---

## Phase 3: Scrape + Enrich

**What it does**

Acquires leads for the top-ranked segment-offer pairings from configured data sources. The data source varies by client: Google Maps for local businesses, LinkedIn-based enrichment for B2B, pre-built lead lists for niche verticals. After acquisition, an optional enrichment layer adds verified business emails and additional company metadata.

**Why it exists**

Campaigns need leads, and different clients need different kinds of leads from different sources. A plumbing company targeting local homeowners needs a fundamentally different acquisition pipeline than a SaaS company targeting VP-level buyers. Separating acquisition from enrichment allows mixing and matching strategies per client without changing the core pipeline.

**Key decisions**

- Which data source to use for each segment (determined by client configuration)
- Whether to run enrichment at all (some sources provide verified emails natively, others do not)
- Whether the budget gate passes (skip enrichment if the per-lead cost exceeds the configured threshold)

**What it passes forward**

A lead file with verified emails, a lead count, and enrichment status (enriched, skipped, or partial). Phase 4 uses this to create and populate the actual campaigns.

---

## Phase 4: Launch + Activate

**What it does**

Creates campaigns in the email platform - uploading leads, attaching sender accounts and send schedules, and configuring sequence steps. Then evaluates activation rules to decide each campaign's fate: launch immediately, hold for human review, or flag for manual approval.

**Why it exists**

Campaign creation is mechanical, but activation is judgment. A proven segment with strong historical interest rates can safely launch without human intervention. A brand-new segment with no track record should probably be reviewed first. A segment that just barely clears safety thresholds might launch but with a shorter hold window. The activation engine encodes graduated trust - the more evidence the system has, the more autonomy it earns.

**Key decisions**

- Which activation mode to use: auto-launch, auto-with-hold (launches after a delay), or manual review
- Whether safety gates pass: minimum number of prior campaigns in the segment, minimum historical interest rate, bounce rate ceiling
- How long to hold campaigns that are in the hold state before auto-activating

**What it passes forward**

A list of actions taken - campaigns created, campaigns activated, campaigns held, campaigns sent for review - along with lead counts and the offer used for each. Phase 5 consumes this to generate the cycle report.

---

## Phase 5: Report

**What it does**

Generates a structured report of everything the cycle did. Creates project management issues for visibility and tracking. Saves cycle logs that capture the full decision chain - what was ranked, what was selected, what was launched, and why.

**Why it exists**

Autonomous does not mean invisible. Every decision the agent makes needs to be visible and auditable. The reports serve two purposes: accountability (operators can see exactly what happened and why) and intelligence (the logged decision history feeds back into future cycles, improving ranking accuracy and ideation quality over time).

**Key decisions**

- What to highlight in the report - which actions are routine and which are noteworthy
- What to log for future intelligence compounding (performance data, offer usage, segment outcomes)
- Which actions warrant their own project management issues versus being grouped into a summary

**What it passes forward**

The cycle log with full decision history feeds back into the next cycle. Phase 0 uses capacity data to rebalance. Phase 2 uses performance data to re-rank. Phase D uses offer usage data to manage cooldowns. The loop closes.

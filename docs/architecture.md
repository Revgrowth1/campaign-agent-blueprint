# Architecture

## The Problem

Cold email campaigns require a long chain of dependent decisions: audit sender capacity, evaluate which segments are underserved, pick the right offer for each segment, acquire and verify leads, build campaigns, decide whether to launch automatically or hold for review, and generate reports. Each of these steps depends on the output of the one before it.

At one or two clients, a human operator can manage this weekly. At three or more, it breaks down. Not because any single step is hard, but because the operator becomes the bottleneck. The work is sequential and high-context - you need the full picture of a workspace's health before you can make a good segment decision, and you need the segment decision before you can select an offer. Skip a step and you get campaigns targeting saturated audiences with stale offers, burning sender reputation for nothing.

The tools exist. Email platforms, lead databases, enrichment APIs, project management systems - none of them are the constraint. The constraint is the human sitting between them, making the same category of decisions every week, degrading in quality as client count grows.

The campaign agent replaces that human decision layer. Not the strategy - humans still define what segments matter, what offers are approved, what safety thresholds apply. The agent replaces the weekly execution: the auditing, scoring, selecting, scraping, launching, and reporting that follows from those strategic choices.

## Design Philosophy

The agent operates under a principle we call "autonomous with rails."

**Autonomous** means the agent makes real decisions. It decides which segments to target, which offers to pair with them, whether a campaign should launch immediately or be held for review. These are not suggestions in a dashboard. They are executed actions that create campaigns, upload leads, and activate sends.

**With rails** means every decision is bounded by human-defined configuration. The strategy layer is entirely external to the agent. Client config files define the segment taxonomy, the approved offer library, the safety thresholds, the activation mode, and the budget limits. The agent cannot invent a new segment, create an unapproved offer, or exceed a budget cap. It operates within the space defined by config, and it operates aggressively within that space.

Three properties follow from this:

1. **Every action is logged.** Cycle logs capture the full decision chain - which segments scored highest, why, what offers were selected, what leads were acquired, what campaigns were created, what activation decisions were made. If a campaign underperforms, the log tells you exactly what the agent saw and why it made the choices it did.

2. **Every decision is explainable.** Segment scores decompose into named factors. Offer selection follows a deterministic priority-plus-cooldown algorithm. Activation decisions evaluate a known set of rules and report which passed and which failed. There are no opaque models. A human reading the cycle log can reconstruct the agent's reasoning without access to the source code.

3. **Every launch creates a project management issue.** Whether a campaign is auto-activated, held for review, or flagged for manual approval, the agent creates an issue in the project management system. This closes the visibility gap. The operator doesn't need to watch the agent work - the work comes to them as structured issues they can review, approve, or override.

## Pipeline Architecture

The agent runs a 7-phase sequential pipeline. Each cycle processes one client at a time, flowing from capacity rebalancing through reporting.

```
Phase 0: Capacity Rebalance
    |
    v
Phase 1: Audit
    |
    v
Phase 2: Rank
    |
    v
Phase D: Ideation
    |
    v
Phase 3: Scrape + Enrich
    |
    v
Phase 4: Launch + Activate
    |
    v
Phase 5: Report
```

### Phase 0 - Capacity Rebalance

**Input:** Live campaign data from the email platform.
**Output:** Freed sender capacity. Paused campaigns. Warmup waste flags.

Before the agent can create new campaigns, it needs send capacity. Phase 0 identifies active campaigns that have delivered nearly all their leads - campaigns consuming sender slots with diminishing returns. It pauses them to free capacity for fresh campaigns. It also flags sender accounts stuck in warmup mode past their ramp-up window, where daily sends are being spent on warmup traffic instead of real prospects.

### Phase 1 - Audit

**Input:** All campaigns from the email platform. Segment classification rules. Performance benchmark data.
**Output:** Segment-level statistics. Workspace health metrics.

Phase 1 pulls every campaign in the workspace and classifies each one into client-defined segments based on configurable rules. It computes per-segment statistics - reply rates, interest rates, bounce rates, send volume, audience saturation - and rolls them up into workspace health metrics. This is the foundation for every decision that follows.

### Phase 2 - Rank

**Input:** Segment statistics from Phase 1. Scoring configuration. Historical performance data.
**Output:** Ranked list of candidate segments with per-factor score breakdowns.

Phase 2 scores every idle segment across multiple factors: historical performance, time since last campaign, audience saturation, seasonal relevance, and lead availability. The output is a ranked list, highest-opportunity segments first, with a breakdown of why each segment scored the way it did. Segments with active campaigns are excluded - the agent doesn't stack campaigns on segments already being worked.

### Phase D - Ideation

**Input:** Ranked segments from Phase 2. Client offer library. Offer usage history.
**Output:** Segment-offer pairings ready for lead acquisition.

Phase D selects the best offer for each candidate segment from the client's pre-approved offer library. Offers are matched to segments, filtered by cooldown windows to prevent repetition, and ranked by priority. The result is a pairing: this segment gets this offer, with this copy and this call-to-action. The agent does not write copy - it selects from approved options.

### Phase 3 - Scrape + Enrich

**Input:** Segment-offer pairings from Phase D. Lead source configuration. Budget limits.
**Output:** Verified lead lists ready for campaign upload.

Phase 3 acquires leads for each top-ranked segment from the client's configured data sources. Sources vary by client - LinkedIn enrichment, local business databases, or pre-built lists. An optional enrichment layer adds verified business emails, phone numbers, and company metadata. Budget gates prevent overspending. If a scrape produces too few leads to meet the minimum list size, the leads are banked for accumulation across future cycles rather than wasted on an undersized campaign.

### Phase 4 - Launch + Activate

**Input:** Verified leads from Phase 3. Campaign configuration. Activation rules.
**Output:** Created campaigns. Activation decisions (auto-activate, hold, or manual review).

Phase 4 creates campaigns in the email platform, uploads leads, attaches sender accounts and send schedules. Then it evaluates activation rules to determine the campaign's fate. Three outcomes are possible:

- **Auto-activate** - all safety rules pass and the segment has proven history. The campaign goes live immediately.
- **Hold** - all rules pass but the configuration calls for a review window. The campaign is held for a defined period, then auto-activated unless the operator intervenes.
- **Manual review** - one or more rules failed, or the segment is new. The campaign stays in draft and a review issue is created for the operator.

### Phase 5 - Report

**Input:** All actions taken during the cycle. Workspace health. Safety gate log.
**Output:** Structured cycle report. Project management issues. Persisted cycle log.

Phase 5 generates a report of everything the cycle did - campaigns created, leads uploaded, activation decisions, safety gate events, and banked recommendations. It creates issues in the project management system for visibility. It saves a cycle log to disk that captures the full decision chain, which feeds back into future cycles as historical context.

### Why Sequential

The pipeline is sequential because the phases have hard dependencies. You cannot rank segments without first auditing them. You cannot select offers without first ranking segments. You cannot create campaigns without first acquiring leads. Each phase gates the next.

A parallel architecture would require speculative execution - scraping leads for segments that might not rank highest, selecting offers before knowing which segments need them. This wastes budget on leads that don't get used and creates coordination complexity that doesn't pay for itself. The pipeline runs once per week. The total execution time is measured in minutes, not hours. Parallelism would add complexity without meaningful time savings.

## Multi-Client Architecture

The agent serves multiple clients from a single deployment. It processes clients sequentially - one full pipeline cycle per client, then the next.

### Registry

A client registry tracks all clients with metadata: display name, API credentials reference, project management links, and an active/inactive flag. The `list_clients()` function reads the registry and returns only active clients. Inactive clients are skipped entirely - no API calls, no processing, no reporting. This makes onboarding and offboarding a config change, not a code change.

### Per-Client Configuration

Each client has its own YAML configuration file that defines:

- **Segments** - the taxonomy of audiences (industry verticals, geographies, personas) with scrape queries and seasonality tags.
- **Offers** - the approved offer library with priority ordering, segment targeting, and copy variables.
- **Lead sources** - which data providers to use and how to query them.
- **Safety overrides** - client-specific thresholds for budget limits, list sizes, bounce ceilings, and idle periods.
- **Activation mode** - whether campaigns auto-activate, hold for review, or require manual approval.
- **Enrichment settings** - whether to run email verification, cost caps per segment.

A defaults file provides baseline values for every setting. Client configs override only what they need to. This means a new client can launch with a minimal config - just segments, offers, and a lead source - and inherit sensible defaults for everything else.

### Isolation

Clients share the agent runtime but nothing else. Each client has its own email platform workspace, its own API credentials, its own project management project, its own cycle logs. A failure in one client's cycle does not affect another. The agent catches exceptions per-client and continues to the next.

## Intelligence Feedback Loop

The agent gets smarter with each cycle. This is not machine learning in the traditional sense - there is no model being trained. It is structured feedback: the outcomes of past campaigns directly influence the scoring of future segments.

### How It Works

Phase 5 saves a cycle log after every run. This log contains the full decision chain: segment scores, offers selected, campaigns created, activation decisions, workspace health at the time of the run.

Phase 1 pulls campaign performance data from the email platform on every cycle. This data includes reply rates, interest rates, and bounce rates at the campaign level, which Phase 1 aggregates to the segment level.

Phase 2 uses these segment-level performance metrics as the strongest signal in its scoring model. A segment with a high historical interest rate scores higher than one with mediocre performance, all else being equal. A segment with infrastructure-level problems (flagged by the performance benchmarking system) gets zeroed out entirely.

The effect is compounding. Early cycles operate with limited data - the agent makes reasonable guesses based on recency and saturation. As campaigns run and generate performance data, the scoring becomes increasingly informed. Segments that perform well get re-targeted. Segments that underperform sink in the rankings. The agent allocates send capacity toward what works and away from what doesn't.

### Performance Benchmarking Integration

The agent integrates with an external performance benchmarking system that computes efficiency metrics across all campaigns in a workspace - and across all workspaces in the agency. This gives the agent two reference points: how is this segment performing relative to this client's other segments, and how is it performing relative to the agency's overall benchmarks. Segments that underperform both benchmarks get penalized. Segments that outperform get boosted.

### What the Agent Does Not Do

The agent does not modify its own scoring weights. It does not generate new copy. It does not create new segments or offers. It does not change safety thresholds based on performance. These are all strategic decisions that remain with the human operator. The agent compounds intelligence within the boundaries it's given, not by expanding those boundaries.

## State Management

The agent maintains four categories of persistent state across cycles.

### Cycle Logs

Every cycle writes a JSON log to disk containing the complete decision record: segment scores, actions taken, banked recommendations, safety gate events, and workspace health at the time of the run. These logs serve two purposes - they feed the intelligence loop by providing historical context, and they provide an audit trail for debugging underperforming campaigns.

### Banked Leads

When a scrape produces fewer leads than the minimum list size threshold, the agent banks those leads to disk rather than creating an undersized campaign. On future cycles, the agent checks for banked leads before scraping. If the cumulative count meets the threshold, it launches a campaign from the banked pool. This prevents waste - leads that would otherwise be discarded accumulate across cycles until they reach critical mass.

### Offer Cooldowns

The offer engine tracks when each offer was last used for each segment. This state persists across cycles so the agent does not send the same offer to the same audience too frequently. Cooldown periods are configurable. When all eligible offers for a segment are in cooldown, the agent skips that segment rather than repeating a pitch. This prevents offer fatigue and forces the offer library to be used in rotation.

### Held Campaigns

When the activation engine decides to hold a campaign for review, it writes a hold record with a time-bounded activation window. A separate process checks held campaigns on a schedule. If the hold period expires without operator intervention (pausing or canceling), the campaign auto-activates. If the operator pauses the campaign before the hold expires, the auto-activation is canceled. This creates a "launch unless vetoed" workflow that keeps momentum without removing human oversight.

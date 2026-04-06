# Campaign Agent Blueprint

Architecture blueprint for an autonomous cold email campaign agent.

## What This Is

This is the design document for a production campaign agent that runs cold email operations autonomously - from capacity planning through lead acquisition to campaign launch and reporting.

It covers architecture, phases, config design, and safety philosophy. There is no source code in this repo. This is the blueprint, not the implementation.

The agent described here runs weekly cycles across multiple client workspaces, making decisions about what to campaign, who to target, what offer to send, and whether to launch automatically or hold for review.

## Pipeline Overview

The agent runs a 7-phase pipeline. Each cycle flows top to bottom, with intelligence from Phase 5 feeding back into the next cycle's Phase 0.

```mermaid
graph TD
    P0["Phase 0: Capacity Rebalance"] --> P1["Phase 1: Audit"]
    P1 --> P2["Phase 2: Rank"]
    P2 --> PD["Phase D: Ideation"]
    PD --> P3["Phase 3: Scrape + Enrich"]
    P3 --> P4["Phase 4: Launch + Activate"]
    P4 --> P5["Phase 5: Report"]
    P5 -.->|"intelligence loop"| P0

    style P0 fill:#2d3436,stroke:#636e72,color:#dfe6e9
    style P1 fill:#2d3436,stroke:#636e72,color:#dfe6e9
    style P2 fill:#2d3436,stroke:#636e72,color:#dfe6e9
    style PD fill:#2d3436,stroke:#636e72,color:#dfe6e9
    style P3 fill:#2d3436,stroke:#636e72,color:#dfe6e9
    style P4 fill:#2d3436,stroke:#636e72,color:#dfe6e9
    style P5 fill:#2d3436,stroke:#636e72,color:#dfe6e9
```

## Phase Summary

### Phase 0 - Capacity Rebalance

Frees sender capacity before the cycle begins. Detects near-complete campaigns that are consuming send slots with diminishing returns and pauses them. Also identifies warmup waste - senders stuck in warmup mode past their ramp-up window, burning daily sends on test emails instead of real prospects.

### Phase 1 - Audit

Pulls all campaign data from the email platform. Classifies every campaign into client-defined segments (industry, geography, persona) and computes workspace health metrics - active campaigns, sender utilization, reply rates, and lead pipeline depth.

### Phase 2 - Rank

Scores every idle segment on multiple factors: historical reply performance, time since last campaign, audience saturation, seasonal relevance, and available lead supply. Produces a ranked list of the best segments to campaign next, with explanations for why each scored the way it did.

### Phase D - Ideation

Selects the best offer for each candidate segment from the client's configured offer library. Offers have priority ordering and cooldown periods to prevent the same audience from receiving the same pitch repeatedly. The output is a segment-offer pairing ready for lead acquisition.

### Phase 3 - Scrape + Enrich

Acquires leads for top-ranked segments from configured data sources. Sources vary by client - some use LinkedIn-based enrichment, others use local business databases, others use pre-built lead lists. Optional enrichment layers add verified business emails, phone numbers, and company metadata.

### Phase 4 - Launch + Activate

Creates campaigns in the email platform, uploads enriched leads, attaches sender accounts and send schedules. Then evaluates activation rules to decide the campaign's fate: launch immediately if all safety gates pass, hold for review if thresholds are borderline, or require manual approval if the segment or offer is new.

### Phase 5 - Report

Generates a structured report of everything the cycle did - campaigns created, leads uploaded, campaigns activated, campaigns held, and why. Creates project management issues for visibility and accountability. Saves cycle logs that feed back into future ranking and ideation decisions, closing the intelligence loop.

## Why Open-Source the Blueprint?

Most agencies run campaigns manually and hit a wall at 3-5 clients. Each new client adds linear operational load - more spreadsheets, more manual sends, more things to forget. The ceiling is the operator's attention span.

The architecture patterns here took months of production iteration to get right. Capacity rebalancing, segment ranking, offer cooldowns, activation safety gates - none of these are obvious on day one. They emerge from running campaigns at scale and watching what breaks.

Sharing the design helps others think about autonomous campaign operations as a systems problem rather than a process problem. The goal is to move the conversation from "how do I send more emails" to "how do I build a system that makes good campaign decisions."

The implementation details - scoring algorithms, activation logic, the offer engine, enrichment orchestration - remain proprietary. This repo is the architectural thinking, not the production code.

**Want early access to the starter kit?** Star this repo and watch for updates.

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/architecture.md) | System design and philosophy |
| [Phases](docs/phases.md) | Phase-by-phase breakdown |
| [Config Schema](docs/config-schema.md) | Configuration design |
| [Safety](docs/safety.md) | Safety gates and guardrails |

## Visual Walkthrough

See the [visual architecture walkthrough](https://slides-kappa-rosy.vercel.app) for an interactive version.

## License

MIT - see [LICENSE](LICENSE).

# Segment Scoring Guide

How the ranking engine decides which segments to campaign next.

## The Five Factors

Every idle segment gets scored on five weighted factors. The agent campaigns the highest-scoring segments first.

### 1. Interest Rate (default weight: 0.30)

Historical reply and interest performance for this segment across all past campaigns.

**What it measures:** When we've campaigned this segment before, what percentage of leads showed interest?

**How to think about it:** This is your strongest signal. Segments that have produced interested replies in the past are more likely to produce them again. If you've never campaigned a segment, it gets a neutral score (not penalized, not rewarded).

**When to increase this weight:** When you have 3+ completed campaigns per segment and trust the data.

**When to decrease:** When you're in exploration mode and want the agent to try new segments, not just repeat winners.

### 2. Recency (default weight: 0.25)

How long since this segment was last campaigned.

**What it measures:** Days since the last campaign was created for this segment. Segments idle longer get higher recency scores, up to a cap (`recency_max_days`, default 90 days).

**How to think about it:** This prevents the agent from over-campaigning one hot segment while ignoring others. Even if "HVAC Contractors" has the best interest rate, if we just campaigned them 10 days ago, recency pulls their score down.

**When to increase this weight:** When you have many segments and want even rotation.

**When to decrease:** When you want the agent to double down on proven winners regardless of timing.

### 3. Saturation (default weight: 0.20)

What percentage of the available audience has already been reached.

**What it measures:** (Total leads sent to in this segment) / (Estimated total addressable leads). Higher saturation = lower score.

**How to think about it:** A segment that's been mailed 3 times has less fresh audience left. The agent prefers segments with untouched audience. This prevents "audience exhaustion" - diminishing returns from hitting the same people repeatedly.

**When to increase this weight:** When your segments have limited audience size (niche verticals, small geographies).

**When to decrease:** When your segments are large enough that saturation takes many cycles to matter.

### 4. Seasonality (default weight: 0.15)

Whether this segment is currently in its peak season.

**What it measures:** Does the current month fall within the segment's configured `seasonality` window? In-season segments get a boost. Out-of-season segments get a zero.

**How to think about it:** Landscaping companies in January shouldn't be prioritized over HVAC companies in January. Seasonality ensures the agent respects natural buying cycles.

**When to increase this weight:** When your segments have strong seasonal patterns (e.g., tax services, holiday retail).

**When to decrease:** When most of your segments are `year-round` and seasonality doesn't meaningfully differ.

### 5. List Availability (default weight: 0.10)

Whether leads are ready to go for this segment.

**What it measures:** Are there enough pre-scraped, verified leads in the pipeline for this segment? If leads are already banked from a previous cycle, the segment scores higher (lower acquisition cost and faster launch).

**How to think about it:** Some segments require expensive or slow lead acquisition. If another segment has leads ready to go, the agent should prefer the path of least resistance (all else being equal).

**When to increase this weight:** When lead acquisition is your bottleneck (expensive APIs, slow enrichment).

**When to decrease:** When lead acquisition is fast and cheap for all segments.

## Calibrating Your Weights

Weights must sum to 1.0. Start with the defaults and adjust after 3-5 cycles.

**Common adjustments:**

| Situation | Adjustment |
|-----------|-----------|
| New client, no historical data | Lower interest_rate (0.20), raise recency and seasonality |
| Mature client, 10+ campaigns | Raise interest_rate (0.40), lower list_availability |
| Niche verticals, small TAM | Raise saturation (0.30), lower recency |
| Strong seasonal patterns | Raise seasonality (0.25), lower list_availability |
| Exploration mode (testing new segments) | Even weights across all five (0.20 each) |

## Reading the Ranked Output

After scoring, the agent produces a ranked list like:

```
Rank  Segment              Score   Interest  Recency  Saturation  Season  Leads
----  -------------------  ------  --------  -------  ----------  ------  -----
1     HVAC Contractors     0.78    0.92      0.85     0.65        1.00    0.40
2     Plumbing Companies   0.71    0.80      0.70     0.55        1.00    0.80
3     Landscaping Svcs     0.43    0.60      0.50     0.30        0.00    0.60
```

In this example:
- HVAC ranks first because it has strong historical performance, hasn't been campaigned recently, and is in season
- Landscaping ranks last despite decent metrics because it's out of season (seasonality = 0.00), which zeroes out 15% of its potential score
- Plumbing has more leads ready (0.80 vs 0.40) but HVAC's interest rate advantage outweighs it

The agent campaigns the top N segments (limited by `max_campaigns_per_cycle`).

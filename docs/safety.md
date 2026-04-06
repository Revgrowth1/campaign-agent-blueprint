# Safety and Guardrails

An autonomous agent with API access to your email platform can do real damage. Send too many emails, bounce rates spike, domains get blacklisted, sender reputation craters. Recovery from domain reputation damage takes weeks or months - sometimes the domain never recovers. Every safety gate in this system exists because of a real failure mode that happened in production.

This document explains the guardrails philosophy: what gates exist, why they exist, and how the system graduates from cautious to confident without ever losing the ability to stop.

---

## The "Autonomous With Rails" Philosophy

Full autonomy is dangerous. An unconstrained agent optimizing for throughput will happily launch 30 campaigns in one cycle, exhaust your sender pool, and crater your deliverability before anyone notices.

Full manual control does not scale. If every campaign requires human approval at every step, you are back to doing the work yourself with extra steps. The operational ceiling stays at 3-5 clients.

The middle ground: the agent operates autonomously within defined boundaries. When it hits a boundary, it stops and reports rather than pushing through. It never silently degrades - every blocked action produces a visible record with the reason it was blocked.

The boundaries are configurable per client. A new client with an unproven sender infrastructure runs tight. An established client with months of clean sending history runs looser. The system adapts, but always within explicit limits that a human set.

---

## Gate Types

The pipeline has four categories of safety gates. Each one targets a specific failure mode.

### Budget Gate

**Failure mode it prevents:** Runaway API costs from data acquisition.

Lead scraping and enrichment cost money per record. A segment with a large total addressable market could trigger thousands of API calls in a single cycle if unconstrained. The budget gate caps spend on data acquisition per cycle.

If a scrape would exceed the configured budget, the segment is not skipped entirely - it is banked for the next cycle. The leads acquired so far are saved to disk, and acquisition resumes where it left off in the next run. This prevents runaway costs while ensuring no opportunity is permanently lost. The budget resets each cycle, so acquisition spreads across multiple runs instead of spiking in one.

### Bounce Gate

**Failure mode it prevents:** Irreversible sender reputation damage.

Bounce rate damage is the most dangerous failure mode in cold email operations. High bounces signal to email providers that you are sending to invalid addresses, which triggers spam classification not just for the bouncing campaign but for your entire sending infrastructure. The damage compounds and is difficult to reverse.

The bounce gate monitors bounce rates on active campaigns. When a campaign exceeds the configured ceiling, it is auto-paused immediately and a project management issue is created with urgent priority. Speed matters here - every additional send to a bouncing list makes the reputation damage worse. The gate does not wait for the next cycle. It acts as soon as the threshold is crossed.

### Campaign Cap

**Failure mode it prevents:** Overwhelming monitoring capacity and sender pool exhaustion.

Even if 20 segments are ranked and ready, launching all of them at once creates problems. Each new campaign draws from the sender pool, and spreading senders too thin reduces per-campaign send volume below effective thresholds. It also overwhelms the operator's ability to monitor early performance. The first 48 hours of a campaign are critical for catching problems.

The campaign cap limits how many new campaigns launch per cycle. When the cap is reached, the agent prioritizes the highest-ranked segments and banks the rest for the next cycle. Banked segments retain their scores and get re-evaluated in the next run - they do not lose their place, but they also do not get stale priority. Fresh ranking data always takes precedence.

### List Size Gate

**Failure mode it prevents:** Launching thin campaigns that exhaust in hours.

A campaign with too few leads burns through its list quickly, gives the sender pool nothing to send to, and produces statistically meaningless performance data. If the list is small enough, the campaign completes before you can even evaluate whether the segment works.

The list size gate requires a minimum number of verified leads before a campaign can launch. If a scrape produces too few leads, they are banked to disk and accumulate across cycles. When the threshold is finally met - maybe after two or three cycles of acquisition - the leads launch together as a properly sized campaign. This is the budget gate's complement: the budget gate prevents acquiring too many leads at once, and the list size gate prevents launching too few.

---

## Activation as Safety

The activation engine is the most nuanced safety system in the pipeline. It is not a binary gate - it is a graduated trust model that determines how much autonomy each campaign launch gets.

### Auto Mode

All safety rules pass, and the segment has prior campaign history with good performance. The agent launches the campaign immediately with no human involvement. This mode is reserved for segments where the system has strong evidence that launching is safe: the audience has been contacted before, bounce rates were clean, and reply rates met minimum thresholds.

### Auto-With-Hold Mode

All safety rules pass, but the campaign includes a time-bounded review window before activation. The campaign is created in draft state, a notification is sent, and a countdown begins. If no one cancels within the hold period, the campaign activates automatically. If someone cancels, it stays in draft for manual review.

This is the default mode for established segments. It gives operators a window to catch anything the automated checks might miss - a bad subject line, a mismatched offer, a timing conflict with another campaign - without requiring active approval for every launch. The hold duration is configurable per client.

### Manual Mode

Any safety rule fails, or the segment-offer combination is untested. The agent creates the campaign in draft, creates a project management issue for human review, and stops. The campaign stays in draft until a human explicitly approves it.

Triggers for manual mode include: first campaign ever in a segment, an offer that has never been paired with this segment before, bounce rates that are elevated but not yet at the pause threshold, or any client-specific rule that requires review.

### Trust Graduation

New clients start on manual for everything. Every campaign gets human review. As the track record builds - clean bounce rates, consistent reply performance, no domain issues - segments graduate to auto-with-hold. High-confidence segments with months of clean history can be set to full auto.

The graduation is not automatic. A human decides when to loosen the constraints. The system only recommends - it never promotes itself to a higher trust level without explicit configuration.

---

## Observability

Autonomous does not mean invisible. Every action the agent takes creates a record that a human can audit after the fact. If you cannot explain why the agent made a specific decision, the system has failed regardless of whether the decision was correct.

**Cycle logs** capture the full decision chain for every run. What campaigns were audited, how segments scored in ranking, what offers were paired, what was launched, what was banked, and - critically - why. The "why" is as important as the "what." A cycle log that says "banked segment X" is useless. A cycle log that says "banked segment X because list size was 47 and minimum is 100" is auditable.

**Project management issues** are created for every launch, every hold, and every investigation trigger. These are not optional logging - they are the primary interface between the agent and the humans who oversee it. An operator who checks their project board in the morning can see exactly what happened in the overnight cycle without reading raw logs.

**Learnings files** are updated automatically with campaign performance data after each cycle. These create a persistent record of what works and what does not for each client, which feeds back into ranking and ideation in future cycles.

**The audit test:** A human should be able to pick any campaign the agent launched, trace back through the cycle log to see how it was ranked, what offer was selected and why, where the leads came from, what safety checks it passed, and what activation mode was applied. If any link in that chain is missing, the observability is incomplete.

---

## The Override Principle

Safety configuration exists at two levels: global defaults and client-specific overrides. When both exist, the agent always respects the most restrictive constraint.

If the global bounce ceiling is set at one threshold but a client configures a tighter one, the agent uses the client's value. If a client sets a higher campaign cap than the global default, the global default wins. The system never loosens a constraint through override - it only tightens.

This design lets cautious clients run with tighter guardrails than the system default while ensuring that no client can accidentally configure themselves into dangerous territory by exceeding the global safety floor. The global defaults represent the minimum acceptable safety posture. Client config can only add restrictions on top.

The same principle applies to activation modes. If a client's config specifies manual activation for a segment but global rules would allow auto-with-hold, the client's more restrictive setting takes precedence. Trust is earned per-client, not inherited from system defaults.

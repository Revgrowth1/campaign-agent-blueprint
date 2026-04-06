# Config Schema

How the campaign agent is configured, what each section controls, and why the design works this way.

## Config Philosophy

Configuration is the human's interface to the agent. It encodes strategy: which segments to target, which offers to send, how aggressive to be with activation. The agent executes tactics within these strategic boundaries.

This matters because the agent makes dozens of decisions per cycle - which segments to campaign, which offer to pair with each segment, whether to launch immediately or hold for review. Every one of those decisions is bounded by config. If the config says a client has three approved segments, the agent will never campaign a fourth. If the config says activation mode is `manual`, the agent will never auto-launch.

Config files are YAML, version-controlled, and diffable. Every strategic change is tracked in git history. When a client approves a new segment or you raise a safety threshold, that shows up as a reviewable diff - not a setting buried in a dashboard somewhere.

## File Structure

Three levels, from broadest to most specific:

### 1. `config/defaults.yaml` - Global Defaults

Safety thresholds, scoring weights, enrichment settings, activation rules, and capacity management parameters. Every client inherits these. Change a default and it ripples across all clients unless they override it.

```yaml
safety:
  max_budget_per_run: 50
  min_list_size: 1000
  max_campaigns_per_cycle: 5
  bounce_ceiling: 0.05
  min_days_idle: 30
  email_verification: true

scoring:
  weights:
    interest_rate: 0.35
    recency: 0.25
    saturation: 0.20
    seasonality: 0.10
    list_availability: 0.10
  recency_max_days: 90

enrichment:
  enabled: false
  max_cost_per_segment: 25
  skip_if_emails_present: true

activation:
  mode: manual
  hold_hours: 24
  min_prior_campaigns: 1
  min_interest_rate: 0.005
  bounce_ceiling: 0.05
  require_enrichment: true

capacity:
  completion_threshold: 0.95
  warning_threshold: 0.90
  warmup_max_age_days: 14
  min_sends_for_completion: 100
```

Notice that the default activation mode is `manual`. New clients start conservative. You explicitly opt into automation.

### 2. `config/clients/{slug}.yaml` - Per-Client Config

Defines the client's segments, offers, lead sources, messaging, and any overrides. This is where strategy lives. Each client gets one file, named by slug.

### 3. `client_registry.json` - Workspace Registry

Maps client slugs to workspace credentials, project tracking IDs, and active/inactive status. Only active clients are processed during a cycle run.

```json
{
  "clients": {
    "acme": {
      "display_name": "Acme Corp",
      "env_var": "EMAILBISON_ACME_API_KEY",
      "linear_project_id": "...",
      "active": true
    },
    "oldclient": {
      "display_name": "Old Client",
      "env_var": "EMAILBISON_OLDCLIENT_API_KEY",
      "linear_project_id": "...",
      "active": false,
      "note": "Contract ended - no longer processing"
    }
  }
}
```

The `active` flag is the kill switch. Set it to `false` and the agent skips the client entirely. No campaigns created, no API calls made, no budget spent. The config and history stay intact for when you need to reference past campaigns or reactivate.

## Why YAML

YAML was chosen over JSON, TOML, or environment variables for specific reasons:

- **Human-readable.** Non-engineers can open a client config and understand what segments are being targeted and what offers exist. Strategy discussions happen around the YAML file, not around a code walkthrough.
- **Nested structures.** Client configs have meaningful hierarchy - segments contain approved angles, offers contain variables, lead sources contain provider-specific settings. YAML handles this naturally without the noise of JSON brackets.
- **Diffable.** When you change a client's bounce ceiling from 0.05 to 0.03, that shows up as a single-line diff in a pull request. The team can review strategic changes before they take effect.
- **Comments.** YAML supports inline comments. You can annotate why a threshold was set to a specific value, when an override was added, or what the reasoning was behind a segment definition. JSON does not support this.

The registry is JSON because it is machine-oriented - credential mapping, IDs, boolean flags. No comments needed, no complex nesting.

## Client Config Schema

A complete sanitized example:

```yaml
# config/clients/acme.yaml
client:
  name: "Acme Corp"
  slug: "acme"
  emailbison_workspace: "acme"
  linear_project_id: "..."

lead_sources:
  primary: google_maps
  fallback: null
  google_maps:
    zip_mode: true
    max_results_per_zip: 20
    enrich_owners: true

segments:
  - name: "Target Vertical A"
    query: "relevant business type"
    seasonality: "year-round"
    approved_angles: ["primary_offer", "secondary_offer"]
    employee_range: "11-200"
  - name: "Seasonal Vertical"
    query: "seasonal business type"
    seasonality: "q2-q3"
    approved_angles: ["seasonal_offer", "primary_offer"]
    employee_range: "5-50"

segment_rules:
  - keywords: ["keyword1", "keyword2"]
    segment: "Target Vertical A"
  - keywords: ["seasonal_kw"]
    segment: "Seasonal Vertical"

offers:
  - id: primary_offer
    name: "Primary Value Proposition"
    segments: ["Target Vertical A", "Seasonal Vertical"]
    sequence: default
    variables:
      SEGMENT_SITUATION: "the pain point this audience faces day-to-day"
      SEGMENT_HOOK: "your differentiated angle on solving it"
    cta: "demo"
    priority: 1
    last_used: null

  - id: secondary_offer
    name: "Secondary Angle"
    segments: ["Target Vertical A"]
    sequence: default
    variables:
      SEGMENT_SITUATION: "a different problem the same audience has"
      SEGMENT_HOOK: "your unique approach to this adjacent problem"
    cta: "demo"
    priority: 2
    last_used: null

  - id: seasonal_offer
    name: "Seasonal Push"
    segments: ["Seasonal Vertical"]
    sequence: default
    variables:
      SEGMENT_SITUATION: "the time-sensitive pressure this segment feels in peak season"
      SEGMENT_HOOK: "how you help them capitalize on the window"
    cta: "free_assessment"
    priority: 1
    last_used: null

messaging:
  sender_personas:
    - name: "Sales Rep Name"
      role: "Head of Partnerships"
  templates_path: "path/to/client/context.md"
  max_sequence_steps: 2
  cta: "demo"
  campaign_name_template: "Acme v{version} | {angle} | {segment}"

activation:
  mode: auto_with_hold

safety:
  max_budget_per_run: 50
  bounce_ceiling: 0.05
  max_campaigns_per_cycle: 5
```

## Key Design Decisions

### Segments

```yaml
segments:
  - name: "Target Vertical A"
    query: "relevant business type"
    seasonality: "year-round"
    approved_angles: ["primary_offer", "secondary_offer"]
    employee_range: "11-200"
```

Segments are named verticals with search queries, seasonality windows, and lists of approved offer angles. The agent only campaigns segments that are defined here. If a segment is not in the config, it does not exist to the agent.

`seasonality` controls when a segment is eligible for campaigns. A segment marked `q2-q3` will only be scored and campaigned during April through September. The seasonality map in defaults.yaml translates these labels to month ranges. `year-round` means always eligible.

`approved_angles` is the whitelist. Even if the agent has an offer defined, it cannot pair that offer with this segment unless the offer's ID appears in this list. This gives the human precise control over which messages reach which audiences.

`employee_range` filters leads during acquisition. A segment targeting small local businesses uses `"5-50"`. A segment targeting mid-market uses `"50-5000"`. The agent respects these bounds during scraping and enrichment.

### Segment Rules

```yaml
segment_rules:
  - keywords: ["keyword1", "keyword2"]
    segment: "Target Vertical A"
```

Segment rules classify incoming campaign data into segments during the audit phase. When the agent pulls existing campaigns from the email platform, it uses these keyword rules to determine which segment each campaign belongs to. This bridges the gap between campaign names (which are freeform strings) and the structured segment definitions the scoring engine needs.

### Offers

```yaml
offers:
  - id: primary_offer
    name: "Primary Value Proposition"
    segments: ["Target Vertical A", "Seasonal Vertical"]
    variables:
      SEGMENT_SITUATION: "the pain point"
      SEGMENT_HOOK: "your angle"
    priority: 1
    last_used: null
```

Offers are pre-approved messaging angles. Each offer targets specific segments, carries template variables that get injected into email copy, and has a priority ranking.

**Priority** controls selection order. Lower number means higher priority. When multiple offers are eligible for a segment, the agent picks the one with the lowest priority number (that has not been used within the cooldown window).

**Cooldown** prevents repetition. The `last_used` field tracks when an offer was last deployed to a segment. The agent enforces a cooldown period (default 14 days) - if an offer was used within the cooldown window, it is skipped in favor of the next eligible offer. This prevents the same audience from receiving the same pitch cycle after cycle.

**Variables** are the bridge between strategy and copy. `SEGMENT_SITUATION` describes the pain point. `SEGMENT_HOOK` describes the differentiated angle. These get injected into email templates at send time, so the same template structure can produce different messages for different segments and offers.

### Activation Modes

```yaml
activation:
  mode: auto_with_hold
```

Three modes control what happens after a campaign is created:

- **`manual`** - The agent creates the campaign, uploads leads, attaches senders, but does NOT activate. Instead, it creates a project management issue for human review. The human inspects everything and manually launches. This is the default for all new clients.

- **`auto_with_hold`** - The agent evaluates activation safety gates (bounce rate history, minimum prior campaigns, interest rate thresholds). If all gates pass, the campaign is activated but enters a hold window (default 24 hours) before sends begin. If any gate fails, it falls back to manual review. This is the standard mode for established clients with a track record.

- **`auto`** - Same safety gate evaluation, but no hold window. Campaigns that pass all gates begin sending immediately. Reserved for mature clients with proven sender reputation and consistent performance history.

The progression is intentional: `manual` -> `auto_with_hold` -> `auto`. Trust is earned through data. The activation config in defaults.yaml also includes secondary gates:

```yaml
activation:
  min_prior_campaigns: 1     # Must have at least 1 completed campaign
  min_interest_rate: 0.005   # Historical segment interest rate floor
  bounce_ceiling: 0.05       # Bounce rate must be below this
  require_enrichment: true   # Leads must be email-verified
```

All of these must pass before auto-activation proceeds. Any single failure triggers a hold or manual review.

### Safety Overrides

```yaml
safety:
  max_budget_per_run: 50
  bounce_ceiling: 0.05
  max_campaigns_per_cycle: 5
```

The safety section in a client config overrides the corresponding defaults. This exists because clients have different risk profiles:

- A client with expensive, hard-to-replace leads might need a higher `max_budget_per_run` to cover enrichment costs, or a lower `max_campaigns_per_cycle` to be more conservative with audience consumption.
- A client with sender reputation issues might need a tighter `bounce_ceiling` (e.g., 0.03 instead of the default 0.05).
- A client with many segments and high volume might raise `max_campaigns_per_cycle` above the default.

The principle is that defaults are safe for everyone, and overrides are explicit decisions documented in version control.

### Lead Sources

```yaml
lead_sources:
  primary: google_maps
  fallback: null
  google_maps:
    zip_mode: true
    max_results_per_zip: 20
    enrich_owners: true
```

Lead sources are configured per-client because different businesses need different data. A client targeting local service businesses uses `google_maps` with zip-code-based scraping. A client targeting mid-market SaaS companies uses `blitzapi` with company search filters.

The `primary`/`fallback` pattern means the agent tries the primary source first and falls back to the secondary if the primary returns insufficient results. Each source has its own provider-specific configuration nested under its key.

## Override Pattern

Client config merges on top of defaults using a shallow-per-section merge. The merge logic:

```
merged["safety"]      = {**defaults.safety, **client.safety}
merged["enrichment"]  = {**defaults.enrichment, **client.enrichment}
merged["activation"]  = {**defaults.activation, **client.activation}
merged["scoring"]     = defaults.scoring          # not client-overridable
merged["seasonality_map"] = defaults.seasonality_map   # not client-overridable
```

Anything the client does not specify falls back to defaults. This means adding a new client requires only defining what is different - their segments, offers, lead sources, and any safety or activation overrides.

Scoring weights and the seasonality map are intentionally locked to defaults. These are system-level parameters that should be consistent across all clients. If one client had different scoring weights, it would make cross-client performance comparisons meaningless.

The practical effect: a minimal client config can be just the `client` block, `segments`, and `offers`. Everything else inherits sensible defaults.

```yaml
# Minimal viable client config
client:
  name: "New Client"
  slug: "newclient"
  emailbison_workspace: "newclient"
  linear_project_id: "..."

segments:
  - name: "Primary Vertical"
    query: "their target market"
    seasonality: "year-round"
    approved_angles: ["main_pitch"]

offers:
  - id: main_pitch
    name: "Core Value Prop"
    segments: ["Primary Vertical"]
    variables:
      SEGMENT_SITUATION: "the problem"
      SEGMENT_HOOK: "the solution"
    priority: 1
```

This client inherits all safety thresholds, manual activation mode, default enrichment settings, and standard scoring. The only things defined are what makes this client unique: who they target and what they say.

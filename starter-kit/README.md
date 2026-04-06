# Starter Config Templates

Ready-to-use configuration templates for the campaign agent. Copy, customize, and start running.

## What's Included

| File | Description |
|------|-------------|
| `defaults.yaml` | Global agent configuration - safety gates, scoring weights, activation rules, capacity management |
| `client-local-services.yaml` | Template for local/SMB service businesses (HVAC, plumbing, landscaping, dental) |
| `client-b2b-saas.yaml` | Template for B2B SaaS and mid-market targeting |
| `scoring-guide.md` | How segment scoring works - what each factor measures, when to adjust weights |

## Quick Start

1. Copy `defaults.yaml` to your `config/` directory
2. Pick the client template closest to your use case
3. Copy it to `config/clients/your-client-slug.yaml`
4. Customize: client name, segments, offers, lead sources
5. Leave safety and activation settings conservative until you have data

## Customization Priority

Start with these (required):
- Client name and slug
- Segments (your target verticals with search queries)
- Offers (your messaging angles with variables)

Then tune these (after 2-3 cycles):
- Scoring weights (based on what predicts success for your campaigns)
- Activation mode (manual -> auto_with_hold -> auto)
- Safety thresholds (based on your risk tolerance)

## Questions?

See the [full architecture blueprint](https://github.com/Revgrowth1/campaign-agent-blueprint) for context on how these configs drive the agent's decisions.

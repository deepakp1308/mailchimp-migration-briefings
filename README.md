# Mailchimp Migration Briefings

Combined executive briefings on Mailchimp's two parallel migrations:
1. **Email Editor** — NEA (legacy/classic) → NUNI (new)
2. **Automations** — Classic Automations → Customer Journey Builder (CJB)

**Live briefing:** https://deepakp1308.github.io/mailchimp-migration-briefings/

## What's in this briefing

A single GitHub Pages site with a top-level tab toggle to switch between the two migrations. Each brief includes its own SCQR (Situation–Complication–Question–Recommendation) narrative, executive summary, and detailed appendix. Both briefs share a Paid-only / Free+Paid sub-view toggle.

### Tab 1 — Email Editor (NEA → NUNI)

| Metric | Value |
|---|---|
| Paid NUNI adoption | 58.1% (532,884) |
| Paid NEA stayer ARR | $566M |
| HVC NEA ARR | $281M |
| HVC reverter rate | 8–10% |
| Editor-cited churn ARR (24mo) | $1.32M floor / $3.96M upper bound |
| Recommendation | 3-phase migration playbook ($60M / $182M / $281M cumulative ARR) |

### Tab 2 — Automations (Classic → CJB)

| Metric | Value |
|---|---|
| Paid CJB adoption | **95.0%** |
| Paid Classic stayer ARR | $31.3M |
| HVC Classic stayer ARR | $21.2M |
| HVC reverter rate | **28.6%** (3× higher than editor) |
| Paid no-automation ARR opportunity | **$730M** ($271M HVC slice) |
| Recommendation | Cleanup + GTM pivot to convert non-automation HVCs |

## Why one site?

These two migrations are happening in parallel and **they affect overlapping customers**. Reading them side-by-side surfaces three insights that neither standalone brief makes obvious:

1. The editor migration has 18× more ARR exposure ($566M vs $31M)
2. The automation migration's residual is sticker per-user (28.6% vs 8–10% revert)
3. The automation migration has a much bigger "growth play" lurking ($271M HVC GTM opportunity for non-automation users)

## Source briefs

This site is the canonical combined view. The two source briefs remain available:
- [Editor Migration (standalone)](https://deepakp1308.github.io/mailchimp-email-editor-analysis/)
- [Automation Migration (standalone)](https://deepakp1308.github.io/mailchimp-automations-migration-analysis/)

## Data sources

- `mc-business-intelligence.bi_marketing.lcm_marketing_account_base` (pipeline 2026-05-11)
- `mc-business-intelligence.bi_activities.users_activities` (24mo of editor and automation events)
- `mc-business-intelligence.bi_aggregate.mbr_monthly` — gross churn baselines
- `mc-business-intelligence.qualtrics.survey_responses` — Exit Survey, CES, Nuni Feedback Badge
- Slack: `#hvc_feedback`, `#mc-hvc-escalations`, `#mc-reporting-analytics-feedback` — 1,551 editor + 104 automation negative VOCs after dedup

## File layout

- `index.html` — single-file standalone briefing. No build, no JS dependencies. Auto light/dark mode. Tab state persists to localStorage.
- `README.md` — this file.

## How to read

The briefing has **two layers of tabs**:
- **Primary**: Editor brief vs Automation brief (top of page)
- **Secondary**: Paid-only vs Free+Paid (within each brief)

Both selections persist across page reloads via localStorage.

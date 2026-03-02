# Customer Health Scheduler - Design Document

**Date:** March 2, 2026
**Status:** Design Complete - Ready for Implementation

## Overview

Automated weekly customer health tracking system that surfaces customer sentiment, product usage, Falcon migration progress, and support health. Runs every Monday via Co-Work scheduler, pulls data from HubSpot, PostHog, Fireflies, and Slack, stores results in Notion, and sends a concise Slack digest highlighting accounts needing attention.

## Architecture

### Approach: Leverage Existing + Thin Orchestration Layer

Reuse the proven `account-plan` skill (which already gathers Fireflies, Slack, HubSpot data and assesses health) and add a lightweight `weekly-health-digest` skill that:

1. Queries HubSpot for strategic accounts (filter by Strategic Account field)
2. Loops through each account and runs health check logic
3. Aggregates results and calculates health status (🟢/🟡/🔴)
4. Creates/updates Notion database entries
5. Sends consolidated Slack message highlighting at-risk/critical accounts

## Data Sources

### HubSpot Company Fields

**Core Properties:**
- `name` - Company name
- `strategic_account` - Values: "Yes - Agentic" / "Yes - Non Agentic" / "TBC" / "No"
- `falcon_migration_stage` - Values: Informed / Demo Booked/Complete / PoC/Testing / Migrating / Migrated / Disqualified
- `actual_customer_decision` - Values: Deciding / Migrate Falcon / Slow churn/churned
- `organization_id` - Used to link to PostHog data
- `total_current_arr__usd_` - Annual recurring revenue
- `current_contract_end_date` - Contract renewal date
- Notes - Additional context about the customer

**Filter:** Only include companies where `strategic_account` is NOT "No" (include "Yes - Agentic", "Yes - Non Agentic", "TBC")

### PostHog (via Organization ID)

**API Volume Trend (3-month lookback):**
- Last 30 days: API call count
- Days 31-60: API call count
- Days 61-90: API call count
- Calculate trend: Growing / Flat / Declining

**Usage Metrics:**
- Number of linked accounts (total)
- Number of unique connectors enabled
- Last sign-in date / frequency
- Daily active users count

### Fireflies

**Timeframe:** Last quarter (90 days) of meeting transcripts, prioritizing most recent

**Extract:**
- Tone (Excellent / Positive / Neutral / Frustrated / Negative)
- Direct quotes (concerns, excitement, requests)
- Expansion opportunities mentioned
- General qualitative health assessment

### Slack

**Channel Pattern:** `ext-stackone-[customername]` (e.g., `ext-stackone-drata`)

**Extract:**
- Recent activity (last 14 days message count)
- Unanswered questions or escalations

### Pylon

**Status:** Excluded for now (connector not built)

Will add later:
- Open ticket count
- Priority breakdown
- Average age of tickets

## Falcon Migration Stage Mappings

Display conversational versions of HubSpot dropdown values:

| HubSpot Value | Display Text |
|---------------|--------------|
| Informed | Informed about Falcon |
| Demo Booked/Complete | Demo booked/completed |
| PoC/Testing | Testing Falcon |
| Migrating | Migrating to Falcon |
| Migrated | Migrated to Falcon |
| Disqualified | Disqualified |

## Health Status Logic

Each customer is classified as:
- 🟢 **Healthy** (70-100 points)
- 🟡 **At Risk** (40-69 points)
- 🔴 **Critical** (0-39 points)

**Scoring Components:**

1. **Sentiment (30 points)** - From Fireflies transcripts
   - Excellent/Positive: 25-30pts
   - Neutral: 15-24pts
   - Frustrated/Negative: 0-14pts

2. **Falcon Progress (25 points)** - From HubSpot + transcript signals
   - Migrating/Migrated: 20-25pts
   - Testing/Demo: 10-19pts
   - Informed/Deciding: 5-9pts
   - Disqualified/No signals: 0-4pts

3. **Product Usage (25 points)** - From PostHog
   - Growing usage, daily sign-ins: 20-25pts
   - Flat/stable usage: 10-19pts
   - Declining usage: 0-9pts

4. **Support Health (20 points)** - From Slack activity
   - Low activity, quick responses: 15-20pts
   - Moderate activity: 8-14pts
   - High volume or unanswered questions: 0-7pts

## Output Format

### Weekly Slack Digest (Sent to Charlie Mostyn)

```
🏥 Weekly Customer Health Check
Week of [Date]

📊 Overview: [X] strategic accounts tracked
🟢 Healthy: [X]  |  🟡 At Risk: [X]  |  🔴 Critical: [X]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔴 NEEDS ATTENTION

┌─ [Company] · Strategic: [Yes - Agentic/Non Agentic/TBC] · ARR: $[amount]
│ [😍/😊/😐/😟/😡] Sentiment: [description from Fireflies]
│ 📊 Usage: [↑/→/↓] [Growing/Flat/Declining] · [X] API calls/mo (30d) · [Y] accounts · [Z] connectors · Last sign-in: [X]d ago
│ 📊 Trend: [Month 1: X calls] → [Month 2: Y calls] → [Month 3: Z calls]
│ 🚀 Falcon: [mapped stage from HubSpot]
│ 💬 Slack: [activity summary or "No channel found"]
│ 📅 Contract: Ends [date]
└─ [View full report in Notion →]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🟡 WATCH CLOSELY

• [Brief one-line summary per customer]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🟢 HEALTHY & GROWING

┌─ [Company] · Strategic: [value] · ARR: $[amount]
│ [emoji] Sentiment: [summary]
│ 📊 Usage: [trend] · [metrics]
│ 🚀 Falcon: [stage]
│ 💬 Slack: [activity]
│ 📅 Contract: Ends [date]
└─ [View full report in Notion →]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 Full Report: [Notion Customer Health DB →]
```

**Format Rules:**
- **Critical section:** Full detail for each customer
- **At Risk section:** One-line summaries (brief, scannable)
- **Healthy section:** Full detail with emphasis on positive signals

### Notion Database

**Database Name:** Customer Health Tracker

**Properties:**
- Company (Title)
- Strategic Account (Select)
- ARR (Number)
- Health Status (Select: 🟢 Healthy / 🟡 At Risk / 🔴 Critical)
- Health Score (Number 0-100)
- Sentiment (Select: Excellent / Positive / Neutral / Frustrated / Negative)
- Sentiment Notes (Text - quotes/context)
- API Volume Last 30d (Number)
- API Volume Trend (Select: Growing / Flat / Declining)
- Linked Accounts (Number)
- Unique Connectors (Number)
- Last Sign-in (Date)
- Falcon Stage (Select - mapped values)
- Slack Activity (Text)
- Contract End Date (Date)
- Expansion Opportunities (Text)
- Last Updated (Date - auto)
- Full Report (URL - link to detailed page)

**Storage Strategy:**
- One page per customer
- Update existing page if found, create new if not
- Store full transcript analysis and raw data in page body

## Scheduler Configuration

**Tool:** Co-Work Scheduled Tasks

**Frequency:** Weekly (every Monday morning)

**Setup:**
1. Navigate to Co-Work → Scheduled → + New task
2. Name: "Weekly Customer Health Check"
3. Frequency: Weekly (Mondays)
4. Prompt: "Run the weekly-health-digest skill to check all strategic customer accounts"
5. Model: Sonnet (for speed and cost efficiency)
6. Working folder: None required (all data from APIs)

**Requirements:**
- Computer must be awake
- Claude Desktop must be open
- Runs as its own Co-Work session each Monday

## Skills Architecture

### Existing Skills (Reuse)

**account-plan skill** - Already exists, provides:
- Fireflies transcript gathering and analysis
- Slack channel search and analysis
- HubSpot deal and company data
- Health metric assessment
- Falcon classification logic

**Modifications needed:**
- Return structured data object alongside formatted output
- Accept organization_id for PostHog lookups

### New Skills

**weekly-health-digest skill:**
1. Query HubSpot for strategic accounts
2. For each account:
   - Run account-plan logic
   - Query PostHog for usage metrics
   - Calculate health score
   - Store in Notion
3. Aggregate results by health status
4. Generate and send Slack digest

## Implementation Phases

### Phase 1: Core Health Check (MVP)
- Extend account-plan skill for structured output
- Build PostHog integration (API volume, accounts, connectors)
- Build Notion database creation and updates
- Build weekly-health-digest orchestration skill
- Generate Slack digest with consistent formatting

### Phase 2: Automation
- Set up Co-Work scheduled task
- Test weekly runs
- Refine scoring thresholds based on real data

### Phase 3: Enhancements (Future)
- Add Pylon ticket integration
- Add HubSpot write-back for "Next Steps" field
- Add contract renewal alerts (30/60/90 day warnings)
- Add expansion opportunity tracking

## Future Features (Deferred)

**HubSpot Write-back:**
- Write proposed action to "Next Steps" field
- Trigger when health status changes
- Property name TBD

**Pylon Integration:**
- Open ticket count
- Priority breakdown
- Average age of tickets
- Include in support health scoring

**Advanced Notifications:**
- Separate Slack alerts for urgent items (contract expiring, critical health drop)
- Weekly summary for all accounts
- Monthly executive report

## Data Quality Notes

**No Hallucination Policy:** All data must come from actual API responses. If data is missing:
- Show "No data available" or "Unknown"
- Do NOT infer or estimate values
- Flag in Notion as "Insufficient data"

**PostHog Reliability:** Data taken "with a pinch of salt" - prioritize sentiment and Falcon progress over usage metrics when they conflict.

## Success Criteria

1. Weekly digest runs automatically every Monday
2. All strategic accounts included (no manual list maintenance)
3. Consistent data format across all customers
4. Notion database successfully created and updated
5. Slack digest highlights critical/at-risk accounts clearly
6. Can manually run health check for individual customers using existing account-plan skill

## Open Questions

None - all requirements clarified.

## Next Steps

1. Invoke writing-plans skill to create implementation plan
2. Build/extend skills
3. Test with sample accounts
4. Set up Co-Work scheduler
5. Monitor first few weekly runs and adjust thresholds

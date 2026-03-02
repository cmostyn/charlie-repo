# Customer Health Scheduler Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build automated weekly customer health tracking system that queries HubSpot for strategic accounts, gathers data from PostHog/Fireflies/Slack, calculates health scores, stores in Notion, and sends Slack digest.

**Architecture:** Reuse existing account-plan skill logic and add new weekly-health-digest orchestration skill that loops through strategic accounts, calculates health scores, updates Notion database, and generates consolidated Slack report.

**Tech Stack:** Claude Skills (YAML), HubSpot MCP, PostHog MCP, Fireflies MCP, Slack MCP, Notion MCP, Co-Work Scheduler

---

## Task 1: Create Weekly Health Digest Skill Structure

**Files:**
- Create: `~/.claude/skills/weekly-health-digest/SKILL.md`
- Create: `~/.claude/skills/weekly-health-digest/references/scoring-logic.md`

**Step 1: Create skill directory**

```bash
mkdir -p ~/.claude/skills/weekly-health-digest/references
```

**Step 2: Create scoring logic reference doc**

Create `~/.claude/skills/weekly-health-digest/references/scoring-logic.md`:

```markdown
# Health Scoring Logic

## Score Components (0-100 scale)

### 1. Sentiment (30 points max)
- Excellent/Positive: 25-30pts
- Neutral: 15-24pts
- Frustrated/Negative: 0-14pts

### 2. Falcon Progress (25 points max)
- Migrating/Migrated: 20-25pts
- Testing/Demo: 10-19pts
- Informed/Deciding: 5-9pts
- Disqualified/No signals: 0-4pts

### 3. Product Usage (25 points max)
- Growing usage, daily sign-ins: 20-25pts
- Flat/stable usage: 10-19pts
- Declining usage: 0-9pts

### 4. Support Health (20 points max)
- Low activity, quick responses: 15-20pts
- Moderate activity: 8-14pts
- High volume or unanswered questions: 0-7pts

## Health Status Thresholds

- 🟢 Healthy: 70-100 points
- 🟡 At Risk: 40-69 points
- 🔴 Critical: 0-39 points

## Falcon Stage Mappings

| HubSpot Value | Display Text |
|---------------|--------------|
| Informed | Informed about Falcon |
| Demo Booked/Complete | Demo booked/completed |
| PoC/Testing | Testing Falcon |
| Migrating | Migrating to Falcon |
| Migrated | Migrated to Falcon |
| Disqualified | Disqualified |
```

**Step 3: Create main skill file scaffold**

Create `~/.claude/skills/weekly-health-digest/SKILL.md` with basic structure:

```markdown
---
name: weekly-health-digest
description: Run automated weekly customer health checks for all strategic accounts. Gathers data from HubSpot, PostHog, Fireflies, and Slack, calculates health scores, stores in Notion, and sends Slack digest to Charlie Mostyn.
---

# Weekly Customer Health Digest

Automated health check system for strategic accounts.

## Workflow

### Step 1: Query Strategic Accounts from HubSpot

Use `hubspot_search_companies` to find all companies where:
- `strategic_account` is NOT "No" (include "Yes - Agentic", "Yes - Non Agentic", "TBC")

Fetch properties:
- `name`
- `strategic_account`
- `falcon_migration_stage`
- `actual_customer_decision`
- `organization_id`
- `total_current_arr__usd_`
- `current_contract_end_date`

### Step 2: For Each Strategic Account

Run health check logic (details in following sections).

### Step 3: Create/Update Notion Database

(Details to be implemented)

### Step 4: Generate and Send Slack Digest

(Details to be implemented)
```

**Step 4: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add .
git commit -m "feat: create weekly-health-digest skill scaffold

Add skill structure with scoring logic reference document"
```

---

## Task 2: Implement HubSpot Strategic Account Query

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`

**Step 1: Add HubSpot query details to SKILL.md**

Update Step 1 in `SKILL.md`:

```markdown
### Step 1: Query Strategic Accounts from HubSpot

**Query Configuration:**
```json
{
  "filterGroups": [
    {
      "filters": [
        {
          "propertyName": "strategic_account",
          "operator": "NEQ",
          "value": "No"
        }
      ]
    }
  ],
  "properties": [
    "name",
    "strategic_account",
    "falcon_migration_stage",
    "actual_customer_decision",
    "organization_id",
    "total_current_arr__usd_",
    "current_contract_end_date"
  ],
  "limit": 100
}
```

**Tools:**
- `hubspot_search_companies(body)` - Returns list of strategic account companies

**Expected Output:** Array of company objects with all strategic accounts.
```

**Step 2: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md
git commit -m "feat: add HubSpot strategic account query logic"
```

---

## Task 3: Implement PostHog Usage Metrics Gathering

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`
- Create: `~/.claude/skills/weekly-health-digest/references/posthog-queries.md`

**Step 1: Create PostHog query reference**

Create `~/.claude/skills/weekly-health-digest/references/posthog-queries.md`:

```markdown
# PostHog Query Patterns

## Finding Users by Organization ID

Use `posthog_list_persons_minimal` filtered by organization property.

## API Volume Calculation (3-month trend)

**Timeframe buckets:**
- Month 1: Last 30 days (days 0-29)
- Month 2: Days 30-59
- Month 3: Days 60-89

**Metrics to extract:**
- API call count per period
- Trend direction: Growing / Flat / Declining

**Trend Logic:**
- Growing: Month 1 > Month 2 by >10%
- Declining: Month 1 < Month 2 by >10%
- Flat: Otherwise

## Usage Metrics

From PostHog events:
- **Linked Accounts**: Count of distinct account connections
- **Unique Connectors**: Count of distinct connector types enabled
- **Last Sign-in**: Most recent user session event
- **Daily Active Users**: Distinct users in last 7 days

## No Data Handling

If organization_id is missing or PostHog returns no data:
- Set all metrics to "No data available"
- Flag in output as "Insufficient data"
- Do NOT estimate or infer values
```

**Step 2: Add PostHog step to main workflow**

Add to `SKILL.md` after Step 1:

```markdown
### Step 2: Gather PostHog Usage Data

For each company with an `organization_id`:

**1. Query API Volume (3-month trend)**

Use `posthog_list_events_minimal` for the organization:
- Last 30 days: Count API call events
- Days 31-60: Count API call events
- Days 61-90: Count API call events

Calculate trend:
- Growing: Current month > previous month by >10%
- Declining: Current month < previous month by >10%
- Flat: Otherwise

**2. Query Usage Metrics**

- Linked Accounts: Count distinct account IDs from events
- Unique Connectors: Count distinct connector types
- Last Sign-in: Most recent `user_session` event timestamp
- Daily Active Users: Count distinct users in last 7 days

**3. Handle Missing Data**

If `organization_id` is blank or PostHog returns no data:
- Set all metrics to null
- Flag as "Insufficient data" in output
- Do NOT infer or estimate

**Tools:**
- `posthog_list_events_minimal(organization_id, start_date, end_date)`
- `posthog_find_user_and_events(organization_id)`
```

**Step 3: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md references/posthog-queries.md
git commit -m "feat: add PostHog usage metrics gathering logic"
```

---

## Task 4: Implement Fireflies Sentiment Analysis

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`

**Step 1: Add Fireflies sentiment analysis to workflow**

Add to `SKILL.md` after PostHog step:

```markdown
### Step 3: Analyze Sentiment from Fireflies

For each company:

**1. Query Recent Transcripts**

Use `fireflies_list_transcripts` filtered by company name:
- Timeframe: Last 90 days
- Limit: 10 transcripts (prioritize most recent)

**2. Extract Sentiment Signals**

For each transcript, analyze for:
- **Tone indicators**: excitement, frustration, satisfaction, concern
- **Direct quotes**: Complaints, feature requests, praise
- **Expansion signals**: "new use case", "additional team", "more connectors"
- **Falcon signals**: "agent", "MCP", "custom connector", "Integration Builder"

**3. Calculate Sentiment Score**

Classify overall sentiment as:
- **Excellent** (😍): Enthusiastic, expanding, strong partnership language
- **Positive** (😊): Satisfied, engaged, discussing growth
- **Neutral** (😐): Routine check-ins, no strong signals
- **Frustrated** (😟): Complaints, delays, escalations mentioned
- **Negative** (😡): Multiple unresolved issues, churn risk language

**4. Extract Quotes**

Store 2-3 representative quotes showing:
- Key concerns
- Excitement/expansion opportunities
- Specific issues raised

**Tools:**
- `fireflies_list_transcripts(filters)` - Get transcripts
- `fireflies_get_transcript(id)` - Get full transcript content

**No Data Handling:**
- If no transcripts found: Set sentiment to "No recent calls"
- Include date of last meeting if available
```

**Step 2: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md
git commit -m "feat: add Fireflies sentiment analysis logic"
```

---

## Task 5: Implement Slack Activity Monitoring

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`

**Step 1: Add Slack monitoring to workflow**

Add to `SKILL.md` after Fireflies step:

```markdown
### Step 4: Monitor Slack Support Activity

For each company:

**1. Find External Support Channel**

Search for channel matching pattern: `ext-stackone-[customername]`
- Convert company name to lowercase
- Remove spaces/special characters
- Example: "Drata" → search for `ext-stackone-drata`

Use `slack_search_channels(query)` to find channel.

**2. Analyze Recent Activity**

If channel found:
- Use `slack_read_channel(channel_id)` for last 14 days (limit: 20 messages)
- Count total messages
- Identify questions/issues (messages ending with "?", containing "issue", "problem", "help")

**3. Check Question Status**

For each question/issue message:
- Use `slack_read_thread(channel_id, message_ts)` to check replies
- Classify as:
  - **Resolved**: Has substantive reply or marked complete
  - **Open**: No reply or ongoing discussion

**4. Calculate Support Health Score**

- Low activity (<5 messages, no open questions): 15-20pts
- Moderate activity (5-15 messages, 1-2 open questions): 8-14pts
- High activity (>15 messages, 3+ open questions): 0-7pts

**Tools:**
- `slack_search_channels(query)` - Find channel
- `slack_read_channel(channel_id, limit, days)` - Get messages
- `slack_read_thread(channel_id, ts)` - Check replies

**No Data Handling:**
- If channel not found: "No dedicated support channel"
- Support health score: 15pts (neutral/no data)
```

**Step 2: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md
git commit -m "feat: add Slack activity monitoring logic"
```

---

## Task 6: Implement Health Score Calculation

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`
- Create: `~/.claude/skills/weekly-health-digest/references/scoring-examples.md`

**Step 1: Create scoring examples reference**

Create `~/.claude/skills/weekly-health-digest/references/scoring-examples.md`:

```markdown
# Health Scoring Examples

## Example 1: Healthy Customer (🟢 85 points)

**Sentiment (28/30):** Positive - "excited about new agent use case"
**Falcon (22/25):** Migrating - active PoC in progress
**Usage (23/25):** Growing - 450 API calls/day (up from 320), daily sign-ins
**Support (12/20):** Moderate - 8 messages, 1 open question

**Total:** 85 points → 🟢 Healthy

## Example 2: At Risk Customer (🟡 52 points)

**Sentiment (16/30):** Neutral - routine check-in, no strong signals
**Falcon (7/25):** Informed - no migration signals detected
**Usage (14/25):** Flat - 180 API calls/day (stable), weekly sign-ins
**Support (15/20):** Low - 3 messages, all resolved

**Total:** 52 points → 🟡 At Risk

## Example 3: Critical Customer (🔴 28 points)

**Sentiment (8/30):** Frustrated - "sync delays" complaints
**Falcon (2/25):** Disqualified - not interested
**Usage (6/25):** Declining - 45 API calls/day (down from 180), last sign-in 8d ago
**Support (12/20):** Moderate - 6 messages, 2 open issues

**Total:** 28 points → 🔴 Critical
```

**Step 2: Add health calculation to workflow**

Add to `SKILL.md` after Slack step:

```markdown
### Step 5: Calculate Health Score

For each company, aggregate the four components:

**Component Scores:**

1. **Sentiment (max 30 points)**
   - Excellent: 28-30pts
   - Positive: 22-27pts
   - Neutral: 15-21pts
   - Frustrated: 8-14pts
   - Negative: 0-7pts
   - No data: 15pts (neutral)

2. **Falcon Progress (max 25 points)**
   - From HubSpot `falcon_migration_stage`:
     - "Migrated": 25pts
     - "Migrating": 20-24pts
     - "PoC/Testing" or "Demo Booked/Complete": 10-19pts
     - "Informed": 5-9pts
     - "Disqualified": 0-4pts
     - No data: 5pts

3. **Product Usage (max 25 points)**
   - From PostHog trend + sign-in frequency:
     - Growing + daily sign-ins: 20-25pts
     - Flat + regular sign-ins: 10-19pts
     - Declining or infrequent: 0-9pts
     - No data: 10pts (neutral)

4. **Support Health (max 20 points)**
   - From Slack activity (calculated in Step 4)

**Total Score Calculation:**

```
total_score = sentiment_score + falcon_score + usage_score + support_score
```

**Health Status:**
- 🟢 Healthy: 70-100 points
- 🟡 At Risk: 40-69 points
- 🔴 Critical: 0-39 points

**Store Result:**

Create structured object for each company:
```json
{
  "company_name": "Drata",
  "strategic_account": "Yes - Non Agentic",
  "arr": 171000,
  "health_status": "🟢 Healthy",
  "health_score": 85,
  "sentiment": {
    "classification": "Positive",
    "emoji": "😊",
    "description": "Mentioned 3 new use cases",
    "score": 26
  },
  "falcon": {
    "stage": "Staying on V2",
    "display": "Staying on V2 (contractual support through 2026)",
    "score": 8
  },
  "usage": {
    "trend": "Growing",
    "api_calls_30d": 1200,
    "api_calls_60d": 950,
    "api_calls_90d": 800,
    "linked_accounts": 28,
    "unique_connectors": 9,
    "last_signin": "2026-03-02",
    "daily_active_users": 12,
    "score": 24
  },
  "support": {
    "slack_channel": "ext-stackone-drata",
    "message_count_14d": 0,
    "open_questions": 0,
    "description": "No recent support activity",
    "score": 18
  },
  "contract_end_date": "2026-03-20",
  "expansion_opportunities": ["Scope new use cases mentioned in last call"]
}
```
```

**Step 3: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md references/scoring-examples.md
git commit -m "feat: add health score calculation logic with examples"
```

---

## Task 7: Implement Notion Database Creation

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`
- Create: `~/.claude/skills/weekly-health-digest/references/notion-schema.md`

**Step 1: Create Notion schema reference**

Create `~/.claude/skills/weekly-health-digest/references/notion-schema.md`:

```markdown
# Notion Database Schema

## Database Name
Customer Health Tracker

## Properties

| Property | Type | Values/Config |
|----------|------|---------------|
| Company | Title | Company name (unique) |
| Strategic Account | Select | Yes - Agentic, Yes - Non Agentic, TBC, No |
| ARR | Number | USD currency format |
| Health Status | Select | 🟢 Healthy, 🟡 At Risk, 🔴 Critical |
| Health Score | Number | 0-100 |
| Sentiment | Select | Excellent, Positive, Neutral, Frustrated, Negative |
| Sentiment Notes | Text | Quotes and context |
| API Volume Last 30d | Number | API call count |
| API Volume Trend | Select | Growing, Flat, Declining |
| Linked Accounts | Number | Count of connected accounts |
| Unique Connectors | Number | Count of enabled connectors |
| Last Sign-in | Date | Last user activity date |
| Falcon Stage | Select | Informed about Falcon, Demo booked/completed, Testing Falcon, Migrating to Falcon, Migrated to Falcon, Disqualified |
| Slack Activity | Text | Summary of support channel |
| Contract End Date | Date | Renewal date |
| Expansion Opportunities | Text | Potential upsell signals |
| Last Updated | Date | Auto-populated |

## Storage Strategy

- **One page per customer**
- **Update if exists, create if new**
- Search by company name (title property) to find existing page
- Store full analysis in page body (structured blocks)
```

**Step 2: Add Notion creation logic to workflow**

Add to `SKILL.md` after health calculation:

```markdown
### Step 6: Create/Update Notion Database

**First Run Only: Create Database**

Check if "Customer Health Tracker" database exists using `notion_search`.

If not found, create using `notion_create_database`:
- Parent: Default workspace or specific page
- Title: "Customer Health Tracker"
- Properties: See `references/notion-schema.md`

**For Each Company: Create or Update Page**

1. **Search for existing page**
   - Use `notion_query_database` filtered by company name (title property)

2. **If page exists: Update**
   - Use `notion_update_page` with new property values
   - Append new analysis to page body with timestamp

3. **If page doesn't exist: Create**
   - Use `notion_create_page` with database as parent
   - Set all properties from health check result
   - Add detailed analysis in page body

**Page Body Structure:**

```markdown
## Health Check - [Date]

**Overall Score:** [X]/100 - [Status]

### Sentiment Analysis
- **Classification:** [Excellent/Positive/Neutral/Frustrated/Negative]
- **Key Quotes:**
  - "[Quote 1]"
  - "[Quote 2]"

### Product Usage
- **Trend:** [Growing/Flat/Declining]
- **API Calls:** [Month 1] → [Month 2] → [Month 3]
- **Active Users:** [X] daily active users
- **Last Activity:** [Date]

### Falcon Migration
- **Stage:** [Display text from mapping]
- **Signals:** [Detected signals or "None"]

### Support Health
- **Slack Channel:** [Channel name or "No channel"]
- **Recent Activity:** [X] messages in 14 days
- **Open Issues:** [X] unresolved questions

### Expansion Opportunities
- [Opportunity 1]
- [Opportunity 2]

---
```

**Tools:**
- `notion_search(query)` - Find database
- `notion_create_database(properties)` - Create database
- `notion_query_database(database_id, filter)` - Find existing page
- `notion_create_page(parent, properties, children)` - Create new page
- `notion_update_page(page_id, properties)` - Update existing page
- `notion_append_block_children(block_id, children)` - Add content to page
```

**Step 3: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md references/notion-schema.md
git commit -m "feat: add Notion database creation and update logic"
```

---

## Task 8: Implement Slack Digest Formatting

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`
- Create: `~/.claude/skills/weekly-health-digest/references/slack-format-examples.md`

**Step 1: Create Slack format examples**

Create `~/.claude/skills/weekly-health-digest/references/slack-format-examples.md`:

```markdown
# Slack Digest Format Examples

## Full Example

(See design doc for complete example)

## Formatting Rules

**Critical Section (🔴):**
- Full detail for each customer
- All metrics shown consistently
- Include Notion link for full report

**At Risk Section (🟡):**
- One-line summary per customer
- Format: `• [Company]: [Key issue] | [Key metric]`
- Keep under 80 characters per line

**Healthy Section (🟢):**
- Full detail with emphasis on positive signals
- Show growth metrics prominently
- Highlight expansion opportunities

## Customer Entry Format

```
┌─ [Company] · Strategic: [Type] · ARR: $[amount]
│ [emoji] Sentiment: [description]
│ 📊 Usage: [trend] · [API]/mo (30d) · [accounts] accounts · [connectors] connectors · Last sign-in: [X]d ago
│ 📊 Trend: [Month 1] → [Month 2] → [Month 3]
│ 🚀 Falcon: [stage]
│ 💬 Slack: [activity]
│ 📅 Contract: Ends [date]
└─ [View full report in Notion →]
```

## Trend Arrows

- ↑ Growing
- → Flat
- ↓ Declining

## Sentiment Emojis

- 😍 Excellent
- 😊 Positive
- 😐 Neutral
- 😟 Frustrated
- 😡 Negative
```

**Step 2: Add Slack formatting to workflow**

Add to `SKILL.md` after Notion step:

```markdown
### Step 7: Generate Slack Digest

**1. Aggregate Results by Health Status**

Group all companies into:
- Critical: health_score 0-39
- At Risk: health_score 40-69
- Healthy: health_score 70-100

**2. Format Digest Message**

Start with overview:
```
🏥 Weekly Customer Health Check
Week of [Date]

📊 Overview: [X] strategic accounts tracked
🟢 Healthy: [X]  |  🟡 At Risk: [X]  |  🔴 Critical: [X]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**3. Format Critical Accounts (Full Detail)**

For each critical account:
```
🔴 NEEDS ATTENTION

┌─ [Company] · Strategic: [Type] · ARR: $[amount]
│ [emoji] Sentiment: [description]
│ 📊 Usage: [trend] · [API calls]/mo · [accounts] accounts · [connectors] connectors · Last sign-in: [X]d ago
│ 📊 Trend: [M1 calls] → [M2 calls] → [M3 calls]
│ 🚀 Falcon: [mapped stage]
│ 💬 Slack: [activity summary or "No channel found"]
│ 📅 Contract: Ends [date]
└─ [Notion page URL]

```

**4. Format At Risk Accounts (One-Liners)**

```
🟡 WATCH CLOSELY

• [Company 1]: [Key concern] | [Key metric]
• [Company 2]: [Key concern] | [Key metric]
```

**5. Format Healthy Accounts (Full Detail, Highlight Growth)**

```
🟢 HEALTHY & GROWING

[Same format as Critical, but emphasize positive signals]
```

**6. Add Footer**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 Full Report: [Notion database URL]
```

**7. Send to Slack**

Use `slack_send_message`:
- Recipient: Charlie Mostyn (U08AY4FQKUY)
- Channel type: DM
- Format: Slack markdown
- Send without asking for confirmation
```

**Step 3: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md references/slack-format-examples.md
git commit -m "feat: add Slack digest formatting and delivery logic"
```

---

## Task 9: Add Error Handling and Data Validation

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`

**Step 1: Add error handling section to SKILL.md**

Add new section after Step 7:

```markdown
## Error Handling

### Missing Data Handling

**HubSpot:**
- If no strategic accounts found: Send Slack message "No strategic accounts to check" and exit
- If required field is null: Use fallback values (see below)

**PostHog:**
- If organization_id is blank: Skip PostHog queries, set usage score to 10pts (neutral)
- If API returns error: Log error, set usage metrics to "No data available"

**Fireflies:**
- If no transcripts found: Set sentiment to "No recent calls", score 15pts (neutral)
- If API timeout: Retry once, then use fallback

**Slack:**
- If channel not found: Set support health to "No channel", score 15pts (neutral)
- If API error: Log and continue with neutral score

**Notion:**
- If database creation fails: Alert in Slack digest, continue with read-only mode
- If page update fails: Log error, include in digest footer

### Fallback Values

| Field | Fallback Value |
|-------|----------------|
| ARR | "Not available" |
| Contract End Date | "Unknown" |
| Sentiment | "No data" (15pts) |
| Usage Trend | "Unknown" (10pts) |
| Slack Activity | "No channel" (15pts) |

### Data Validation

**Before calculating health score:**
1. Verify all score components are numbers 0-100
2. Verify total score is 0-100
3. Verify health status matches score range

**Before Notion update:**
1. Verify company name is not empty
2. Verify ARR is number or null
3. Verify dates are valid ISO format

**Before Slack send:**
1. Verify message length < 40,000 characters (Slack limit)
2. If over limit: Truncate "At Risk" section to top 10, add "(showing top 10)" note
3. Verify Notion URLs are valid
```

**Step 2: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md
git commit -m "feat: add comprehensive error handling and data validation"
```

---

## Task 10: Create Testing Guide

**Files:**
- Create: `~/.claude/skills/weekly-health-digest/references/testing-guide.md`

**Step 1: Create testing guide**

Create `~/.claude/skills/weekly-health-digest/references/testing-guide.md`:

```markdown
# Testing Guide

## Manual Testing Checklist

### Phase 1: Single Account Test

1. **Pick test account:** Use Drata (known good data)
2. **Run skill manually:** Invoke skill with single-account mode
3. **Verify data gathering:**
   - [ ] HubSpot fields populated correctly
   - [ ] PostHog metrics accurate (check against PostHog UI)
   - [ ] Fireflies transcripts retrieved (check count matches)
   - [ ] Slack channel found and analyzed
4. **Verify scoring:**
   - [ ] Sentiment score reasonable (15-30 range)
   - [ ] Falcon score matches HubSpot stage
   - [ ] Usage score reflects PostHog trend
   - [ ] Support score reflects Slack activity
   - [ ] Total score 0-100
   - [ ] Health status matches score range
5. **Verify Notion:**
   - [ ] Database created with correct schema
   - [ ] Page created with all properties
   - [ ] Page body has structured analysis
6. **Verify Slack:**
   - [ ] Message formatted correctly
   - [ ] All customer data present
   - [ ] Notion link works
   - [ ] Sent to correct user (Charlie)

### Phase 2: Multiple Account Test

1. **Run for 3 accounts:** Mix of healthy/at-risk/critical
2. **Verify aggregation:**
   - [ ] Customers grouped by health status correctly
   - [ ] Counts in overview match actual
   - [ ] Critical section shows full detail
   - [ ] At Risk section shows one-liners
   - [ ] Healthy section shows full detail
3. **Verify Notion batch updates:**
   - [ ] All 3 pages created/updated
   - [ ] No duplicate pages
   - [ ] Last Updated timestamp current

### Phase 3: Edge Cases

1. **Account with no PostHog data:** Verify fallback values used
2. **Account with no Fireflies data:** Verify "No recent calls" shown
3. **Account with no Slack channel:** Verify "No channel" shown
4. **Account with missing HubSpot fields:** Verify fallbacks used
5. **API timeout/error:** Verify graceful degradation

### Phase 4: Full Run Test

1. **Run for all strategic accounts**
2. **Verify performance:**
   - [ ] Completes within reasonable time (<10 min for 40 accounts)
   - [ ] No rate limit errors
3. **Verify output:**
   - [ ] Slack message under 40K character limit
   - [ ] All accounts included
   - [ ] Notion database fully populated

## Expected Results

**Single account (Drata) example:**
- Health Status: 🟢 Healthy
- Health Score: 75-85
- Sentiment: Positive (😊)
- Falcon: Staying on V2
- Usage: Growing trend
- Support: Low activity (healthy)

## Debugging

**If health scores seem off:**
1. Check individual component scores
2. Verify data sources (check PostHog/Fireflies directly)
3. Review scoring logic in `references/scoring-logic.md`

**If Notion updates fail:**
1. Check database ID is correct
2. Verify property names match schema
3. Check for duplicate page titles

**If Slack formatting breaks:**
1. Check message length (<40K chars)
2. Verify all URLs are valid
3. Check for special characters in company names
```

**Step 2: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add references/testing-guide.md
git commit -m "docs: add comprehensive testing guide for health check system"
```

---

## Task 11: Document Co-Work Scheduler Setup

**Files:**
- Create: `~/.claude/skills/weekly-health-digest/references/scheduler-setup.md`

**Step 1: Create scheduler setup guide**

Create `~/.claude/skills/weekly-health-digest/references/scheduler-setup.md`:

```markdown
# Co-Work Scheduler Setup

## Prerequisites

- [ ] Claude Desktop app installed
- [ ] Claude Pro/Max/Team/Enterprise subscription
- [ ] Skills tested and working manually
- [ ] Computer configured to stay awake Monday mornings

## Setup Steps

### 1. Open Co-Work Scheduled Tasks

1. Open Claude Desktop
2. Navigate to Co-Work
3. Click "Scheduled" in sidebar
4. Click "+ New task"

### 2. Configure Task

**Task Name:**
```
Weekly Customer Health Check
```

**Description:**
```
Automated health check for all strategic customer accounts. Gathers data from HubSpot, PostHog, Fireflies, and Slack, then sends digest to Charlie Mostyn.
```

**Prompt:**
```
Run the weekly-health-digest skill to check all strategic customer accounts
```

**Frequency:**
- Select: "Weekly"
- Day: Monday
- Time: 9:00 AM (or preferred time)

**Model:**
- Select: "Sonnet" (cost-effective for this task)

**Working Folder:**
- Leave empty (all data from APIs)

### 3. Confirm and Save

- Review settings
- Click "Schedule" to save

### 4. Verify Setup

- Check "Scheduled" page shows new task
- Status should be "Active"
- Next run date should show upcoming Monday

## Execution Requirements

**Computer Must Be:**
- ✅ Awake (not sleeping)
- ✅ Running Claude Desktop
- ✅ Connected to internet

**If computer is asleep or app closed:**
- Run will be skipped
- Automatically retries when computer wakes and app opens
- Check task history for skipped runs

## Monitoring

**After First Run:**
1. Check Slack for digest message
2. Verify Notion database updated
3. Review task history in Co-Work
4. Adjust scoring thresholds if needed

**Weekly Checklist:**
- [ ] Verify digest received Monday morning
- [ ] Spot-check 1-2 customer health scores
- [ ] Review critical/at-risk accounts flagged

## Troubleshooting

**If run fails:**
1. Check task history for error message
2. Run skill manually to reproduce issue
3. Check API credentials still valid
4. Verify no rate limits hit

**If digest not received:**
1. Check computer was awake during scheduled time
2. Verify Claude Desktop was open
3. Check task history for completion status
4. Run manually to verify skill works

## Adjustments

**To change schedule:**
1. Go to Scheduled tasks
2. Click on task name
3. Edit frequency/time
4. Save changes

**To pause:**
1. Go to Scheduled tasks
2. Toggle task to "Paused"

**To run on-demand:**
1. Go to Scheduled tasks
2. Click "Run now" button
```

**Step 2: Commit**

```bash
cd ~/.claude/skills/weekly-health-digest
git add references/scheduler-setup.md
git commit -m "docs: add Co-Work scheduler setup guide"
```

---

## Task 12: Create Main Skill README

**Files:**
- Modify: `~/.claude/skills/weekly-health-digest/SKILL.md`

**Step 1: Add complete workflow to SKILL.md**

Update the workflow section with complete implementation details (combine all previous steps).

**Step 2: Add usage section to SKILL.md**

Add at end of file:

```markdown
## Usage

### Manual Run (Testing)

Invoke skill directly in Claude:
```
Run weekly-health-digest skill
```

### Scheduled Run (Production)

Set up via Co-Work Scheduled Tasks:
- See `references/scheduler-setup.md` for configuration
- Runs automatically every Monday at 9 AM
- Sends digest to Charlie Mostyn

### Single Account Mode (Debugging)

To check specific account:
```
Run weekly-health-digest for [company name]
```

## Output

**Slack Digest:** DM to Charlie Mostyn with:
- Overview (counts by health status)
- Critical accounts (full detail)
- At Risk accounts (one-liners)
- Healthy accounts (full detail, highlight growth)
- Link to Notion database

**Notion Database:** "Customer Health Tracker" with:
- One page per customer
- All health metrics and scores
- Full analysis with quotes and data
- Historical tracking (appended on each run)

## References

- `references/scoring-logic.md` - Health score calculation formulas
- `references/scoring-examples.md` - Example scores for typical scenarios
- `references/posthog-queries.md` - PostHog query patterns
- `references/notion-schema.md` - Notion database structure
- `references/slack-format-examples.md` - Digest formatting examples
- `references/testing-guide.md` - Manual testing checklist
- `references/scheduler-setup.md` - Co-Work automation setup

## Maintenance

**Adjusting Thresholds:**
- Edit scoring ranges in `references/scoring-logic.md`
- Update Sentiment/Falcon/Usage/Support point allocations as needed
- Test with sample accounts before deploying

**Adding New Data Sources:**
- Update relevant workflow step (Step 2-4)
- Add to scoring calculation (Step 5)
- Update Notion schema if needed (Step 6)
- Update Slack format (Step 7)

**Falcon Stage Mappings:**
- Update mappings in `references/scoring-logic.md` if HubSpot values change
```

**Step 3: Commit and push**

```bash
cd ~/.claude/skills/weekly-health-digest
git add SKILL.md
git commit -m "docs: complete main skill documentation with usage and maintenance

Add manual/scheduled run instructions, output descriptions, and maintenance guide"

git push origin main
```

---

## Task 13: Final Testing and Validation

**Files:**
- N/A (testing only)

**Step 1: Test single account**

```bash
# In Claude, run:
Run weekly-health-digest for Drata
```

Expected output:
- HubSpot data retrieved
- PostHog metrics calculated
- Fireflies transcripts analyzed
- Slack channel checked
- Health score calculated
- Notion page created/updated
- Slack message formatted and sent

**Step 2: Verify Notion database**

1. Open Notion
2. Find "Customer Health Tracker" database
3. Verify:
   - [ ] Drata page exists
   - [ ] All properties populated
   - [ ] Health score reasonable (70-85)
   - [ ] Page body has detailed analysis

**Step 3: Verify Slack message**

1. Check Charlie Mostyn DM
2. Verify:
   - [ ] Message received
   - [ ] Formatted correctly
   - [ ] All Drata data present
   - [ ] Notion link works

**Step 4: Test multiple accounts**

```bash
# In Claude, run full health check:
Run weekly-health-digest
```

Expected output:
- All strategic accounts processed
- Grouped by health status
- Slack digest with all sections
- Notion database fully updated

**Step 5: Review and adjust**

1. Review health scores for accuracy
2. Check if any thresholds need adjustment
3. Verify all data sources working
4. Document any issues found

---

## Task 14: Set Up Co-Work Scheduler

**Files:**
- N/A (UI configuration)

**Step 1: Open Co-Work and create scheduled task**

Follow `references/scheduler-setup.md` exactly.

**Step 2: Verify configuration**

- [ ] Task name: "Weekly Customer Health Check"
- [ ] Frequency: Weekly (Mondays, 9 AM)
- [ ] Model: Sonnet
- [ ] Prompt: "Run the weekly-health-digest skill to check all strategic customer accounts"
- [ ] Status: Active

**Step 3: Test on-demand run**

1. Click "Run now" in Co-Work
2. Verify task executes successfully
3. Check Slack for digest
4. Review Notion updates

**Step 4: Monitor first scheduled run**

1. Ensure computer awake Monday 9 AM
2. Verify Claude Desktop open
3. Check for digest after run completes
4. Review task history for any errors

---

## Completion Checklist

- [ ] Weekly health digest skill created with all workflow steps
- [ ] Scoring logic documented and tested
- [ ] PostHog integration working (API volume trend, usage metrics)
- [ ] Fireflies sentiment analysis implemented
- [ ] Slack activity monitoring functional
- [ ] Health score calculation accurate
- [ ] Notion database created with correct schema
- [ ] Notion pages created/updated for each customer
- [ ] Slack digest formatted correctly and delivered
- [ ] Error handling and fallback values implemented
- [ ] Testing guide created and followed
- [ ] Single account test passed (Drata)
- [ ] Multiple account test passed
- [ ] Edge cases tested (missing data, API errors)
- [ ] Full run test completed successfully
- [ ] Co-Work scheduler configured
- [ ] First scheduled run successful
- [ ] All documentation complete

---

## Success Criteria

1. ✅ Weekly digest runs automatically every Monday
2. ✅ All strategic accounts included (no manual list maintenance)
3. ✅ Consistent data format across all customers
4. ✅ Notion database successfully created and updated
5. ✅ Slack digest highlights critical/at-risk accounts clearly
6. ✅ Can manually run health check for individual customers
7. ✅ No hallucinated data - all metrics from real API responses
8. ✅ Graceful handling of missing/incomplete data

---

**Implementation Notes:**

- Follow TDD principles where applicable (create tests for scoring logic)
- Commit frequently with clear messages
- Test each component independently before integration
- Use real API data for validation (no mocked/sample data)
- Prioritize data accuracy over feature completeness
- Document all assumptions and decisions in commit messages

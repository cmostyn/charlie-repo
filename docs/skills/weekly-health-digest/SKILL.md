---
name: weekly-health-digest
description: Run automated weekly customer health checks for all strategic accounts. Gathers data from HubSpot, PostHog, Fireflies, Gmail, and Slack, calculates health scores, stores in Notion, and sends Slack digest to Charlie Mostyn.
---

# Weekly Customer Health Digest

Automated health check system for strategic accounts.

## Workflow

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

**5. Extract Expansion Opportunities**

From transcripts, identify specific use cases mentioned:
- New integrations requested (e.g., "HiBob", "Workday HRIS")
- New workflows discussed (e.g., "user deprovisioning", "webhook automation")
- Additional teams/departments mentioned as potential users
- Feature requests that indicate expansion (e.g., "compliance automation", "agentic workflows")

Store as detailed bullet points, NOT generic descriptions.

### Step 3.5: Check Email Context (Gmail)

For each company, search for recent email threads:

**1. Query Emails by Customer Domain**

Use `gmail_list_messages` with search:
- `from:@[customer-domain]` (e.g., `from:@drata.com`)
- Timeframe: Last 30 days
- Limit: 10 most recent

**2. Extract Context**

From email threads, look for:
- Support requests or escalations
- Meeting follow-ups with action items
- Feature discussions or requirements
- Renewal/contract discussions
- Expansion signals

**3. Merge with Fireflies Sentiment**

Combine email context with call sentiment:
- If emails show frustration but calls are positive: Flag as "Mixed signals"
- If emails confirm positive sentiment: Strengthen confidence
- If no emails: Note "No recent email activity"

**Tools:**
- `gmail_list_messages(query)` - Search emails
- `gmail_get_message(id)` - Get full email content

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

**4. Analyze Slack Sentiment**

From message content, determine overall tone:
- **Positive**: Thanks, appreciation, successful resolutions
- **Neutral**: Routine questions, status updates
- **Frustrated**: Repeated questions, escalations, urgency language

**5. Calculate Support Health Score**

- Low activity (<5 messages, no open questions): 15-20pts
- Moderate activity (5-15 messages, 1-2 open questions): 8-14pts
- High activity (>15 messages, 3+ open questions): 0-7pts

**6. Format Slack Output**

Instead of "Active Support Channel", output should show:
- **Open Issues**: Count of unresolved questions/tickets
- **Recent Topics**: Brief summary of discussion themes
- **Sentiment**: Positive/Neutral/Frustrated based on tone

Example: "Open Issues: 1 (Gong credentials) | Recent: Lever integration, Ramp interest | Sentiment: Neutral"

**Tools:**
- `slack_search_channels(query)` - Find channel
- `slack_read_channel(channel_id, limit, days)` - Get messages
- `slack_read_thread(channel_id, ts)` - Check replies

**No Data Handling:**
- If channel not found: "No dedicated support channel"
- Support health score: 15pts (neutral/no data)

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

**3. Format Critical Accounts (Full Detail with Action Items)**

For each critical account:
```
🔴 NEEDS ATTENTION

┌─ [Company] · Strategic: [Type] · ARR: $[amount]
│ [emoji] Sentiment: [description from Fireflies]
│ 📊 Usage: [trend] · [API calls]/mo · [accounts] accounts · [connectors] connectors · Last sign-in: [X]d ago
│ 🚀 Falcon: [mapped stage]
│ 💬 Slack: Open Issues: [X] | Recent: [topics] | Sentiment: [tone]
│ 📅 Contract: Ends [date]
│ 💡 Expansion: [specific use cases from calls/emails]
│ ⚡ Action Items:
│   • [Action 1 - specific to this customer]
│   • [Action 2 - specific to this customer]
└─ [Notion page URL]

```

**4. Format At Risk Accounts (Full Detail with Action Items)**

Same format as Critical - do NOT use one-liners. Include:
- All metrics
- Slack details (open issues, topics, sentiment)
- Specific expansion opportunities
- Action items per customer

**5. Format Healthy Accounts (Full Detail, Highlight Growth)**

```
🟢 HEALTHY & GROWING

[Same format as above, emphasize positive signals and expansion opportunities]
```

**6. Add Footer**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 Full Report: [Notion database URL]
```

**Important Format Rules:**
- NO generic action items at the bottom
- ALL action items belong in each customer's section
- Expansion opportunities must be SPECIFIC use cases (e.g., "HRIS integrations for HiBob/Workday", "Webhook automation for user provisioning"), NOT generic phrases
- Slack output must show issue counts and sentiment, NOT just "active channel"
- Remove quotes section - incorporate key signals into sentiment description instead

**7. Send to Slack**

Use `slack_send_message`:
- Recipient: Charlie Mostyn (U08AY4FQKUY)
- Channel type: DM
- Format: Slack markdown
- Send without asking for confirmation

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

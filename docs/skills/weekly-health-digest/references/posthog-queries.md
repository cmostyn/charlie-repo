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

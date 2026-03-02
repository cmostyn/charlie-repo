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

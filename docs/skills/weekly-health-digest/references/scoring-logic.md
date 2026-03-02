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

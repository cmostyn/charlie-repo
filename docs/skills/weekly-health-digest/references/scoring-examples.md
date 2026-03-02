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

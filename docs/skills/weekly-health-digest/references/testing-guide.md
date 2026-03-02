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

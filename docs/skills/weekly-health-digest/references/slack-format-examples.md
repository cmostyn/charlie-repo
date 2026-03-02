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

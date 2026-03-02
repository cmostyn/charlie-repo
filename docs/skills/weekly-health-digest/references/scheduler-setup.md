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
- Awake (not sleeping)
- Running Claude Desktop
- Connected to internet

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

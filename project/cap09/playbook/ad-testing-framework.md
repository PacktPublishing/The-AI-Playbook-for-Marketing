# Paid Advertising Testing Framework

## Creative Testing Matrix

### Search Ads

| # | Headline (30 char) | Description (90 char) | Approach | Audience | Status | CTR | Conv Rate |
|---|-------------------|----------------------|----------|----------|--------|-----|-----------|
| 1 | | | Benefit | | | | |
| 2 | | | Pain point | | | | |
| 3 | | | Social proof | | | | |
| 4 | | | Urgency | | | | |
| 5 | | | Data/numbers | | | | |

### Social Ads (Meta / LinkedIn / TikTok)

| # | Primary Text | Headline | Approach | Visual Concept | Audience | Spend | CPA | ROAS |
|---|-------------|----------|----------|---------------|----------|-------|-----|------|
| 1 | | | Storytelling | | | | | |
| 2 | | | Benefit-led | | | | | |
| 3 | | | Problem-solution | | | | | |
| 4 | | | Testimonial | | | | | |
| 5 | | | Curiosity | | | | | |

---

## Audience Targeting Hypotheses

| # | Segment Description | Why They'd Buy | Messaging Angle | Platform Targeting | Test Budget | Result |
|---|-------------------|---------------|----------------|-------------------|-------------|--------|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |

### AI Prompt for Audience Ideation
```
My product is [describe, including benefits and price].
Current primary audience: [describe].
Suggest 10 additional audience segments.
For each: (1) who they are, (2) why this appeals to them,
(3) messaging angle, (4) platform targeting criteria,
(5) potential objections.
```

---

## Landing Page Message Match Tracker

| Ad Variation | Ad Headline | Ad Promise | Landing Page Headline | Match Score (1-5) | Bounce Rate | Conv Rate |
|-------------|------------|-----------|---------------------|-------------------|-------------|-----------|
| | | | | | | |

### AI Prompt for Message-Matched Landing Pages
```
Ad driving traffic: [paste ad copy].
Write landing page copy maintaining message match.
Headline reinforcing same benefit.
Body expanding with 3-4 supporting points.
Clear CTA matching ad's action.
Section addressing 2-3 common objections.
```

---

## Budget Allocation Analysis

### Monthly Review

| Campaign | Platform | Spend | Impressions | Clicks | Conversions | CPA | ROAS | Action |
|----------|----------|-------|-------------|--------|-------------|-----|------|--------|
| | | | | | | | | Scale / Maintain / Pause |

### AI Prompt for Budget Analysis
```
Campaign performance data for past 30 days: [paste data].
Identify: (1) campaigns with room to scale,
(2) campaigns to pause/restructure,
(3) budget reallocation recommendations,
(4) patterns across platforms or audiences.
```

---

## Creative Refresh Schedule

Ad creative has a shelf life. Track fatigue signals:

| Campaign | Launch Date | Current CTR | CTR at Launch | Fatigue Signal? | New Creative Needed By |
|----------|------------|-------------|--------------|-----------------|----------------------|
| | | | | Y/N | |

**Rule of thumb:** When CTR drops 20%+ from launch, generate fresh creative variations.

---

## Testing Decision Criteria

- **Minimum test duration:** 5-7 days
- **Minimum budget per variation:** $20-50/day
- **Statistical confidence target:** 90%+
- **Scale trigger:** CPA below target for 7+ consecutive days
- **Pause trigger:** CPA above 2x target for 5+ consecutive days
- **Creative refresh trigger:** CTR decline of 20%+ from peak

# Marketing Automation Workflows

## Automation Readiness Checklist

Before automating any workflow, confirm:
- [ ] You have executed this workflow manually at least 5 times
- [ ] The workflow produces consistent, reliable results manually
- [ ] You can define the trigger clearly (what event starts it?)
- [ ] Each step follows a predictable pattern
- [ ] You have identified where AI adds value in the workflow
- [ ] You have defined what "success" looks like for the automation
- [ ] You have a plan for monitoring the automation's output

---

## Workflow Templates

### Workflow 1: Blog → Social Media Promotion
**Platform:** Zapier or Make
**Trigger:** New blog post published (RSS feed or CMS webhook)
**Steps:**
1. Extract blog post title, URL, and content
2. Send content to AI (OpenAI/Claude action) with prompt:
   "Based on this blog post, generate: 1 LinkedIn post (200 words), 1 X post (280 characters), 1 Instagram caption (100 words). Each should feel native to the platform and deliver standalone value."
3. Send LinkedIn post to Buffer/Hootsuite for scheduling
4. Send X post to Buffer/Hootsuite for scheduling
5. Log outputs in Google Sheet for review
6. Send Slack notification to reviewer

**Monitoring:** Check Google Sheet weekly. Review post quality monthly.

### Workflow 2: Lead Scoring and Routing
**Platform:** Zapier or Make + CRM
**Trigger:** Lead reaches engagement threshold (e.g., 3+ content interactions)
**Steps:**
1. Collect lead data from CRM (name, title, company, industry, activity history)
2. Send to AI with scoring prompt:
   "Score this lead 1-100 on conversion likelihood within 30 days. Consider: job title, company size, content engagement pattern, pricing page visits. Provide score and one-sentence justification."
3. Route based on score:
   - 70-100: Create task for sales rep + send Slack alert
   - 40-69: Add to nurture sequence
   - Below 40: Add to general newsletter list
4. Update CRM record with score and justification
5. Log in tracking spreadsheet

**Monitoring:** Monthly audit — compare AI scores to actual conversions. Adjust prompt if accuracy drops.

### Workflow 3: Weekly Report Generation
**Platform:** Zapier or Make
**Trigger:** Scheduled (every Monday at 8 AM)
**Steps:**
1. Pull data from Google Analytics / email platform / ad platforms (via API or spreadsheet)
2. Send aggregated data to AI with reporting prompt (from Chapter 10 playbook)
3. Format output as Google Doc or Notion page
4. Send Slack notification with report link
5. Log report generation in tracking sheet

**Monitoring:** Review report quality weekly. Refine prompt monthly.

### Workflow 4: Content Brief Generation
**Platform:** Zapier or Make
**Trigger:** New row added to content calendar spreadsheet
**Steps:**
1. Read topic, keyword, audience, and pillar from spreadsheet row
2. Send to AI with brief generation prompt (from Chapter 3 playbook)
3. Create Google Doc with the generated brief
4. Add link to brief back in the spreadsheet row
5. Notify assigned writer via Slack or email

**Monitoring:** Spot-check brief quality weekly.

---

## Automation Documentation Template

For each automation you build, document:

| Field | Details |
|-------|---------|
| **Name** | |
| **Purpose** | |
| **Platform** | Zapier / Make / HubSpot / Other |
| **Trigger** | |
| **Steps** | 1. ... 2. ... 3. ... |
| **AI prompts used** | |
| **Expected output** | |
| **Monitoring method** | |
| **Review frequency** | |
| **Owner** | |
| **Date created** | |
| **Last reviewed** | |

---

## Automation Health Dashboard

| Automation | Status | Last Run | Success Rate | Issues | Next Review |
|-----------|--------|----------|-------------|--------|------------|
| | Active / Paused | | | | |

---

## Quarterly Automation Review Checklist

- [ ] Are all automations still running?
- [ ] Do the AI prompts reflect current brand voice and strategy?
- [ ] Are the outputs meeting quality standards?
- [ ] Have any connected tools changed their APIs or features?
- [ ] Are the triggers still relevant to current workflows?
- [ ] Should any automations be retired or replaced?
- [ ] Are there new manual workflows that should be automated?

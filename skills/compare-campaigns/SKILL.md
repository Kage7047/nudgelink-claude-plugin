---
name: compare-campaigns
description: Compare the user's NudgeLink LinkedIn campaigns side by side and say which works best and why. Use when the user asks which campaign performs best, to compare campaigns, or where to focus their outreach.
---

# Compare campaigns

1. Call the NudgeLink connector's `list_campaigns` tool. It returns each campaign's status, number of leads and targeting (job titles, keywords, industries, locations).
2. For each campaign that has leads (at most 8, active ones first), call `get_campaign_stats` with its `campaign_id`.
3. If the user asks about a trend over time, call `get_results` with the campaign's id or exact name and `weeks: 8`.

Present the comparison:
- **A table:** campaign, status, invitations sent, accept rate, contacted, reply rate, positive replies. Show each rate with the counts it comes from, for example "11.8% (2 of 17)".
- **Best and weakest,** judged only on campaigns with enough data: at least 30 judged invitations for the accept rate, and at least 20 people contacted for the reply rate. Label the others "too early to judge".
- **Why,** based on the targeting each campaign uses (titles, industries, locations). Connect a difference in results to a difference in targeting only as a possibility, never as a proven cause.
- **What to try next:** one or two concrete changes the user can make in NudgeLink.

Rules:
- Use only numbers the tools returned.
- A reply is not a meeting, and positive replies are not deals.
- The connector cannot change campaigns. The user edits them in NudgeLink.

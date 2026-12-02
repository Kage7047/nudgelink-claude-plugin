---
name: do-not-contact
description: Add customers, partners or competitors to the user's NudgeLink do-not-contact list so outreach never reaches them. Use when the user wants to exclude companies, protect existing customers, or stop outreach to certain firms.
---

# Do-not-contact list

This is the only skill that changes data. It always takes two steps with an explicit "yes" in between.

1. Collect the companies from the user: names, websites or LinkedIn company pages, up to 50 at a time. Ask why they are excluded: `customer`, `partner`, `competitor`, or `manual`. Never guess companies from other data. Use only the ones the user gives you.
2. Call the NudgeLink connector's `exclude_companies` tool with the companies and the reason, **without** a confirmation. This call only returns a preview of exactly what would be added, plus a confirmation that is valid for 10 minutes.
3. Show the preview and explain the effect:
   - people at these companies are left out of future searches;
   - planned outreach to them stops;
   - entries stay until the user removes them in NudgeLink under Settings;
   - a stopped sequence is not restarted, even after removal.

   Ask the user to confirm.
4. Only after the user clearly says yes, call `exclude_companies` again with the **same** companies and reason plus the confirmation from step 2. If more than 10 minutes have passed, run step 2 again.
5. Report what was added.

Rules:
- Companies only. The tool refuses emails and personal LinkedIn profiles. If the user gives those, explain that and ask for the company instead.
- Never call the tool with a confirmation the user has not agreed to.
- This tool sends nothing and contacts no one.

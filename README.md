# NudgeLink for Claude

NudgeLink is a LinkedIn outreach workspace for B2B teams: it finds the right people for a campaign, writes each one a personal message and, by default, waits for your approval before anything is sent. This plugin connects Claude to your own NudgeLink account and adds five skills for reviewing that outreach in plain language.

## Skills

| Skill | What it does |
|---|---|
| `weekly-review` | This week's invitations, accepts, replies and positive replies against previous weeks, per campaign, with three suggestions tied to the numbers |
| `reply-triage` | Sorts the newest prospect replies by type and suggests a next step and a short answer for each human reply |
| `compare-campaigns` | A side-by-side table of your campaigns, which works best and why, with "too early to judge" for small samples |
| `first-messages` | Drafts first LinkedIn messages in your voice for your best-fitting, not-yet-contacted leads |
| `do-not-contact` | Adds customers, partners or competitors to your do-not-contact list, always as a preview first and a write only after you confirm |

## What it connects to

The plugin declares one remote MCP server, `https://api.nudgelink.co/mcp`: NudgeLink's own API, which you connect with your NudgeLink account (OAuth). It contains no other code, runs no scripts, fetches nothing else and stores no credentials.

The connector can read your campaigns, results, leads and the replies prospects sent you, and draft text. Its only write is adding companies to your do-not-contact list after you confirm. It cannot send, schedule, queue or approve any message, invitation or email, it does not search LinkedIn or the web for new people, and it never deletes data. You review and send everything in NudgeLink.

## Install

- **claude.ai and Cowork:** add NudgeLink from the plugin directory.
- **Claude Code:**

```
/plugin install nudgelink --marketplace Kage7047/nudgelink-claude-plugin
```

## Requirements

- A NudgeLink account (https://nudgelink.co). The connection is included on every plan.
- In Claude, open the plugin's Connectors tab and connect NudgeLink.

## Privacy and support

- Privacy policy: https://nudgelink.co/legal/privacy
- Terms: https://nudgelink.co/legal/terms
- Docs: https://nudgelink.co/docs/connect-claude-or-chatgpt
- Support: hello@nudgelink.co

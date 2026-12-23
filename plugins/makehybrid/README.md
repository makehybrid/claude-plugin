# MakeHybrid for Claude

The full MakeHybrid connector, LinkedIn included, as a Claude plugin. It adds one
MCP server, `https://makehybrid.com/mcp`, and nothing else: no skills, no hooks,
no commands, no files on your computer.

What it can do is what your MakeHybrid account can do: your LinkedIn accounts
(posts, comments, reactions, messages, invitations, search, company pages), your
shared inbox (WhatsApp, Telegram, email, SMS, LINE, Instagram, Facebook
Messenger), your website chat, your own WhatsApp number and X account, Slack,
Discord and ChatWoot, Asana, ClickUp, HubSpot and Jira, your project rooms, your
booking pages and your CRM.

## Install

In Claude Code:

```
/plugin marketplace add makehybrid/claude-plugin
/plugin install makehybrid@makehybrid
```

The marketplace is the public repository github.com/makehybrid/claude-plugin.
Where GitHub is not reachable, add it from makehybrid.com itself instead:
`/plugin marketplace add https://makehybrid.com/assets/claude/marketplace.json`.

Then run `/mcp`, choose **makehybrid** and sign in. A MakeHybrid page opens: you
choose which of your organizations it may act for, and it gets a key of its own,
which you can revoke from your dashboard at any time.

On claude.ai you do not need the plugin: add `https://makehybrid.com/mcp` as a
custom connector (Customize, Connectors, Add custom connector). On Team and
Enterprise an owner adds it once for everybody under Organization settings,
Connectors. The steps are at https://makehybrid.com/claude.

## Not the directory connector

MakeHybrid in Claude's directory (https://claude.ai/directory/makehybrid) is a
smaller connector, `https://makehybrid.com/apps/mcp`, without LinkedIn, your own
WhatsApp number or X. This plugin is the full one. You need only one of the two.

## Your account

A MakeHybrid account is needed: https://makehybrid.com. The LinkedIn API is
part of the MakeHybrid API plan, with a 30-day trial.

## Support

contact@makehybrid.com

Privacy policy: https://makehybrid.com/privacy.html
Terms: https://makehybrid.com/terms.html

# MakeHybrid for Claude

Everything MakeHybrid does, from Claude: LinkedIn (posts, comments, messages, search, company pages), your shared inbox, WhatsApp, X, Slack, Discord, your work trackers, your project rooms and your booking pages.

This repository is MakeHybrid's plugin for Claude: the MakeHybrid connector. It holds no code and no keys; signing in happens on makehybrid.com the first time the connector is used.

## Add it to Claude

Pick one. Use the plugin or the connector, not both.

**Claude Code**

```
/plugin marketplace add makehybrid/claude-plugin
/plugin install makehybrid@makehybrid
```

Then type `/mcp` and sign in. From GitLab: `/plugin marketplace add https://gitlab.com/makehybrid/claude-plugin.git`. From makehybrid.com itself: `/plugin marketplace add https://makehybrid.com/assets/claude/marketplace.json`.

**Claude on the web, desktop or phone: the plugin file**

Download [makehybrid.zip](https://makehybrid.com/assets/claude/makehybrid.zip), open your plugins in Claude, press **Add** and choose **Upload a file**.

**Claude on the web, desktop or phone: the connector**

Open [Add custom connector](https://claude.ai/new?modal=add-custom-connector#customize/connectors) in Claude, name it **MakeHybrid**, paste `https://makehybrid.com/mcp` and press **Continue**, then sign in. Every Claude plan can add a custom connector; on Free, one.

**A whole team (Team or Enterprise)**

An owner adds the connector once under **Organization settings → Connectors**, or uploads the plugin under **Organization settings → Plugins** and marks it **Installed by default**. Everybody else presses **Connect**.

Step by step, with pictures: https://makehybrid.com/claude

## ChatGPT

https://chatgpt.com/plugins/plugin_asdk_app_6ae7a26783dc8191a0792082a9622d1f

## Help

contact@makehybrid.com · [Privacy](https://makehybrid.com/privacy.html) · [Terms](https://makehybrid.com/terms.html)

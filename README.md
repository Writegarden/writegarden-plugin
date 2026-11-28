# Writegarden for AI assistants

Connect your AI assistant to [Writegarden](https://writegarden.com), the SEO content platform, and give it the know-how to use it well. This repository holds the Writegarden plugin: the connection to Writegarden's MCP server, and four skills that teach the assistant how to work with your workspaces.

## What the assistant can do

| Skill | Use it for |
|---|---|
| `writegarden` | "How is my site doing?", articles and drafts, keywords and topic clusters, the content calendar, live events, your catalogue and audits |
| `seo-research` | Search volumes and keyword ideas, competitors, keyword gaps, backlinks, page speed, Google results and rank tracking, with the cost shown before anything is bought |
| `social-studio` | Post ideas based on your own data, carousels and posts in your brand, images and videos, client approval links and planning |
| `ai-visibility` | How often AI assistants mention your brand, who they mention instead, and which questions Writegarden tracks every week |

## How it behaves

- **Nothing is published for you.** Articles stay drafts until you publish them in Writegarden.
- **It asks first.** Anything that uses your plan, a monthly allowance or your research budget waits for your go-ahead, and paid research shows an estimate before it runs.
- **You stay in control of access.** The first time, Writegarden asks you to sign in and to choose whether the assistant may make changes or only read. You can disconnect it at any time in Writegarden → Settings → Connected apps.

## Install

You need a Writegarden account. The plugin connects to `https://app.writegarden.com/mcp`.

### Claude Code

```
/plugin install writegarden --marketplace Writegarden/writegarden-plugin
```

### Claude on the web and desktop

Add Writegarden as a custom connector: Customize → Connectors → Add custom connector, with the address `https://app.writegarden.com/mcp`. The skills in this repository are for clients that install plugins.

### ChatGPT

In a ChatGPT workspace, an admin imports this repository as a plugin marketplace: Admin → Plugins → Add → Import marketplace.

### Codex CLI

```
codex plugin marketplace add Writegarden/writegarden-plugin
codex plugin add writegarden@writegarden-plugin
```

After Writegarden adds new tools, disconnect and connect again to see them.

## What is in this repository

- `plugins/writegarden/skills/`: the four skills, as plain Markdown you can read.
- `plugins/writegarden/`: the plugin's manifests and its connection to the Writegarden MCP server. There is no code to run and no credentials: you sign in with your own Writegarden account.

The skills send nothing anywhere by themselves. Everything goes through the Writegarden tools you connect.

## Help

- Support: https://writegarden.com/contact
- Privacy: https://writegarden.com/privacy
- Terms: https://writegarden.com/terms

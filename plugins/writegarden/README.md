# Writegarden plugin

Connects an AI assistant to Writegarden's MCP server and teaches it to use the tools well: pick the right workspace, keep results small, and ask before anything that uses your plan or your research budget.

## The skills

| Skill | Use it for |
|---|---|
| `writegarden` | Choosing the workspace, "how are we doing", articles and drafts, keywords and topic clusters, the calendar, live events, the catalogue, audits, autopublish |
| `seo-research` | Paid research from the workspace's monthly budget: volumes and ideas, competitors, keyword gaps, backlinks, page speed, Google results, clustering, cannibalisation, rank trackers. Every paid call is estimated with a dry run first, and anything beyond a small lookup you asked for waits for your yes |
| `social-studio` | Post ideas grounded in the workspace's data, carousels and posts, AI images and videos, approval links, planning, brand changes, getting photos in |
| `ai-visibility` | How AI assistants mention the brand, and adding, pausing or rewording the prompts tracked every week |

Each skill carries the same short ground rules, so it works when it loads by itself. Longer workflows are in `references/` and load only when a task needs them.

## Connecting Writegarden

The plugin points at `https://app.writegarden.com/mcp`. On first use your assistant opens Writegarden's approval page: sign in, choose whether the app may make changes, and allow. If you use two-factor sign-in, Writegarden asks for your code on that page. There is no client id or secret to configure.

After Writegarden adds tools, a connection shows them only after it is disconnected and connected again.

## Data

The skills send nothing anywhere by themselves. Everything goes through the Writegarden MCP tools you connect and, for images on your computer, through the upload links Writegarden returns. Articles stay drafts until a person publishes them in Writegarden.

Support: https://writegarden.com/contact · Privacy: https://writegarden.com/privacy · Terms: https://writegarden.com/terms

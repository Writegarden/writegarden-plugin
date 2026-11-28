<p align="center">
  <img src="assets/hero.png" alt="Pip, Bea and Lou, the Writegarden garden crew, wave from a finished garden, beside the words: Your assistant, at home in the garden." width="100%">
</p>

<h1 align="center">Writegarden for AI assistants</h1>

<p align="center">
  Connect Claude, ChatGPT or Codex to <a href="https://writegarden.com">Writegarden</a>, the SEO content platform,<br>
  and give your assistant the know-how to work in your garden.
</p>

<p align="center">
  <a href="#three-steps">Three steps</a> ·
  <a href="#meet-the-crew">Meet the crew</a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-behaves">How it behaves</a> ·
  <a href="#help">Help</a>
</p>

## Three steps

The pictures below are simplified screens, shown in Claude. ChatGPT and Codex take the same three steps; the exact lines for each are under [Install](#install).

### 01 · Add Writegarden

<p align="center">
  <img src="assets/01-add.gif" alt="A simplified Claude window. The pointer opens Customize, then the Connectors tab, clicks Add custom connector, types the name Writegarden and the address https://app.writegarden.com/mcp, and clicks Add. Writegarden appears in the list of connectors. Pip stands beside the screen holding a seed packet." width="100%">
</p>

Pip plants it. Open **Customize → Connectors → Add custom connector**, name it Writegarden and paste `https://app.writegarden.com/mcp`.

### 02 · Connect

<p align="center">
  <img src="assets/02-connect.gif" alt="Writegarden's approval page at app.writegarden.com: Connect Claude to Writegarden. It lists what the assistant will be able to read. The pointer unticks Let it make changes, and the button becomes Allow read-only access; it ticks the box again and clicks Allow access. The page then says Access allowed, returning to your app. Bea stands beside the screen with her magnifying glass." width="100%">
</p>

Bea checks who is asking. You sign in to Writegarden once and choose: read only, or free to make changes. It can't publish anything either way, and you can disconnect it at any time.

### 03 · Ask

<p align="center">
  <img src="assets/03-ask.gif" alt="A chat. The question How is my site doing this month is typed and sent. Three Writegarden tools run: list_workspaces, get_workspace_summary and get_content_calendar. The answer, with example data, lists articles published, drafts waiting for review, articles scheduled and AI visibility, and ends with what is worth doing next. Lou stands beside the screen with a pencil." width="100%">
</p>

Lou gets to work. Ask in your own words; the assistant asks you first for anything that uses your plan. The numbers in the picture are example data.

## Meet the crew

Three gardeners look after a Writegarden workspace. The plugin's four skills teach your assistant to work the way they do.

<table>
  <tr>
    <td width="120" align="center"><img src="assets/pip.svg" alt="Pip, a gardener in a straw hat holding a seed packet" width="104"></td>
    <td>
      <b>Pip, your topic gardener</b><br>
      Knows what is planted and what comes next: "How is my site doing?", articles and drafts, keywords and topic clusters, the content calendar, live events, your catalogue and audits.<br>
      Skill: <code>writegarden</code>
    </td>
  </tr>
  <tr>
    <td width="120" align="center"><img src="assets/bea.svg" alt="Bea, a gardener in a straw hat holding a magnifying glass" width="104"></td>
    <td>
      <b>Bea, your curious researcher</b><br>
      Looks before she plants: search volumes and keyword ideas, competitors, keyword gaps, backlinks, page speed, Google results and rank tracking, with the cost shown before anything is bought. She also checks how often AI assistants mention your brand, and who they mention instead.<br>
      Skills: <code>seo-research</code>, <code>ai-visibility</code>
    </td>
  </tr>
  <tr>
    <td width="120" align="center"><img src="assets/lou.svg" alt="Lou, a gardener in a straw hat holding a pencil" width="104"></td>
    <td>
      <b>Lou, your thoughtful writer</b><br>
      Turns what the garden knows into posts: ideas based on your own data, carousels and posts in your brand, images and videos, client approval links and planning.<br>
      Skill: <code>social-studio</code>
    </td>
  </tr>
</table>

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

## How it behaves

- **Nothing is published for you.** Articles stay drafts until you publish them in Writegarden.
- **It asks first.** Anything that uses your plan, a monthly allowance or your research budget waits for your go-ahead, and paid research shows an estimate before it runs.
- **You stay in control of access.** The first time, Writegarden asks you to sign in and to choose whether the assistant may make changes or only read. You can disconnect it at any time in Writegarden → Settings → Connected apps.

## What is in this repository

- `plugins/writegarden/skills/`: the four skills, as plain Markdown you can read.
- `plugins/writegarden/`: the plugin's manifests and its connection to the Writegarden MCP server. There is no code to run and no credentials: you sign in with your own Writegarden account.
- `assets/`: the pictures on this page.

The skills send nothing anywhere by themselves. Everything goes through the Writegarden tools you connect.

## Help

- Support: https://writegarden.com/contact
- Privacy: https://writegarden.com/privacy
- Terms: https://writegarden.com/terms

## License

The plugin's manifests and skills are released under the [MIT License](LICENSE). The Writegarden name and logo, and Pip, Bea and Lou and the other artwork in `assets/`, are not part of that license: they remain Writegarden's, all rights reserved.

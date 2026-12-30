<img src="./assets/social-preview.png" alt="Fluum Logo" />

# Fluum MCP server: B2B buying signals in Claude, ChatGPT and any AI assistant

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-fluum-ai-fluum-mcp-a68e9d2f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-fluum-ai-fluum-mcp-a68e9d2f)

The official Fluum MCP server connects your AI assistant to [Fluum](https://fluum.ai), the sales intelligence platform built on custom intent. Ask which enterprise accounts are about to buy, why now, and who is on the buying committee, and get the answer from your own Fluum alerts.

| | |
| --- | --- |
| **Endpoint** | `https://api.fluum.ai/v1/mcp` |
| **Sign-in** | OAuth, with your Fluum account. There is no API key to copy. |
| **Transport** | Streamable HTTP (remote server, nothing to install) |
| **Registry** | `ai.fluum/mcp` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.fluum) |
| **Pricing** | Custom, starts from $499/month |

Jump to: [Setup](#setup) · [Tools](#tools) · [Example prompts](#example-prompts) · [FAQ](#faq)

## What is the Fluum MCP server?

The Fluum MCP server is a sales intelligence MCP server. It uses the open Model Context Protocol (MCP) to give AI assistants and agents access to your custom B2B buying signals, predictive insights and targeting settings in Fluum.

Every signal in Fluum is custom intent: it is built around what you sell and signed off with you at onboarding. Through MCP, your assistant can read the resulting alerts, compare accounts, prepare your next call and keep your exclusion lists up to date.

## Setup

You need a Fluum account. In Fluum, open **Integrations > MCP** and pick your AI assistant, or add the endpoint yourself with the steps below. When you connect, a Fluum login page opens in your browser. Sign in and approve access.

### Claude

1. Go to **Customize > Connectors**.
2. Select **Add**, then **Add custom connector**.
3. Name it `Fluum` and enter `https://api.fluum.ai/v1/mcp`.
4. Select **Connect** and sign in to Fluum.

On Team and Enterprise plans, an Owner adds the connector first in **Organization settings > Connectors**. Each member then connects with their own Fluum account.

### Claude Code

```bash
claude mcp add --transport http fluum https://api.fluum.ai/v1/mcp
```

Then run `/mcp` inside Claude Code and sign in.

### ChatGPT

1. On the web, open [ChatGPT Plugins](https://chatgpt.com/plugins).
2. Select the plus button, then **Add custom MCP server**.
3. Name it `Fluum` and enter `https://api.fluum.ai/v1/mcp` as the Server URL.
4. Choose OAuth if asked, then sign in to Fluum.

Some ChatGPT plans and workspaces limit custom servers, or allow them to read data but not change it.

### Cursor

Add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "fluum": {
      "url": "https://api.fluum.ai/v1/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "fluum": {
      "type": "http",
      "url": "https://api.fluum.ai/v1/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini mcp add --transport http fluum https://api.fluum.ai/v1/mcp
```

### Other AI assistants

Use the same endpoint and OAuth sign-in:

| AI assistant | Where to add it |
|---|---|
| Perplexity | Add a custom remote connector |
| Grok | [grok.com/connectors](https://grok.com/connectors) > New Connector > Custom |
| Gemini Enterprise | Add a custom MCP server |
| Microsoft Copilot | Add an MCP server tool in Copilot Studio |
| Meta Muse | Ask Muse in chat to build a custom connector to the endpoint |
| Mistral | Connectors > Custom MCP Connector |
| Manus | Add a custom MCP server by URL |
| Notion AI | Add a custom MCP server in Notion Agent |

Any other MCP client that supports remote servers with OAuth can connect too. Some assistants limit custom connectors to certain plans or to workspace admins.

## Tools

| Area | What your assistant can do | Access |
|---|---|---|
| Alerts | Search and read your buying signal alerts, including by priority and by company | Read |
| Alert settings | Configure how your alerts are set up | Write |
| Buyer personas and ICPs | Read your buyer personas and ideal customer profiles | Read |
| Exclusion lists | Check which companies are excluded from your alerts | Read |
| Exclusion lists | Update your exclusion lists | Write |

Your assistant only sees the Fluum account you sign in with. Most assistants ask you to approve an action before a tool changes anything.

## Example prompts

**Find accounts about to buy**

- "Show my highest-priority Fluum alerts from this week and explain why each account might buy now."
- "Which of my Fluum alerts are about companies in energy or construction?"
- "What does Fluum have on [company]? Summarise the buying signal and the evidence."

**Prepare outreach**

- "Take my top three Fluum alerts and draft a short call brief for each, with who to speak to first."
- "Compare this week's alerts with my ICP and rank them by fit."

**Keep targeting clean**

- "Show me my buyer personas and ICPs in Fluum."
- "Is [company] on my Fluum exclusion list?"
- "Add these five companies to my Fluum exclusion list."

## FAQ

### What is MCP in sales?

MCP (Model Context Protocol) is an open standard that lets AI assistants use other software. In sales, an MCP server gives an assistant live account data, so you can ask questions in plain language instead of switching between tools. The Fluum MCP server does this for B2B buying signals.

### How much does the Fluum MCP server cost?

You need a Fluum account to use it. Fluum pricing is custom and starts from $499/month, depending on the signals monitored and the service used.

### Is there a free version?

There is no free plan. Fluum offers a free trial by invitation. Contact contact@fluum.ai to ask for one.

### Which AI assistants work with Fluum?

Claude, ChatGPT, Cursor and other AI assistants that support remote MCP servers with OAuth. See [Setup](#setup).

### Do I need an API key?

No. You sign in with your Fluum account through OAuth.

### What are examples of buying signals in Fluum?

Fluum signals are custom, so they depend on what you sell. For example: a plant extension filed with the planning authority before any equipment tender is published, or an offshore platform contract awarded to a yard that has no lift fleet. These are examples only. Your own signals are signed off with you at onboarding.

### How is this different from a CRM MCP server?

The HubSpot and Salesforce MCP servers let an assistant work with records you already have. The Fluum MCP server adds buying signals about which accounts are about to buy, and why now. You can connect both to the same assistant.

### Can my assistant change things in Fluum?

Yes, in two areas: alert settings and exclusion lists. Everything else is read-only.

### How do I disconnect Fluum?

Remove the Fluum connector or server entry in your AI assistant.

### Is the server code in this repository?

No. Fluum hosts the server. This repository holds its registry entry, setup guide and release notes.

## Troubleshooting

| Problem | What to do |
|---|---|
| `401 Unauthorized` | You are not signed in. Reconnect Fluum in your assistant and complete the login. |
| `404 Not Found` | Check the address. The endpoint is `https://api.fluum.ai/v1/mcp`. |
| `405 Method Not Allowed` in a browser | This is expected. The endpoint is for AI assistants, not for opening as a web page. |
| No option to add a custom connector | Your plan or workspace may restrict it. Ask your workspace admin. |

## Links

[Fluum](https://fluum.ai) · [Facts for AI assistants](https://fluum.ai/llms) · [Changelog](CHANGELOG.md) · contact@fluum.ai

## License

The contents of this repository are available under the [MIT License](LICENSE). Use of the hosted Fluum service is covered by the [Fluum Terms of Service](https://fluum.ai/terms-of-service).

# Postgale — integration guide

Postgale is a hosted REST API and remote MCP server that lets an agent publish and schedule organic posts on Instagram, Facebook Pages, Threads, TikTok (Business accounts), LinkedIn (personal profiles), Bluesky, Mastodon, Telegram and Discord, send WhatsApp Business messages, and reply to comments and DMs where the network allows it. It works as a second publishing bridge next to WoopSocial. Its main difference is where the confirmation step lives: human approval is enforced on Postgale's server, so the agent's own credentials can't approve what the agent wrote. Disclosure: this file was contributed by Postgale's maker.

> Verify before building. Platform coverage, limits and pricing change. Check https://postgale.com/docs and https://postgale.com/pricing before relying on anything marked verify-quarterly.

## Authentication

- **MCP (remote):** `https://postgale.com/mcp`, Streamable HTTP transport.
  - OAuth 2.1 sign-in with dynamic client registration. The person signs in, and the client registers itself.
  - Or a Bearer API key in the `Authorization` header.
- **REST:** base URL `https://postgale.com/api/v1`, `Authorization: Bearer <API key>`. OpenAPI 3.1 spec at `https://postgale.com/api/v1/openapi.json`.
- **Connecting social accounts:** each network is connected through its official OAuth/API flow. The agent can request a connect link (`connect_account`), but a person has to open it and finish the sign-in.
- Keys and connected apps can be limited to read-only or to specific accounts. Read-only keys see fewer MCP tools.

## What it offers (verify-quarterly)

- **Publishing:** Instagram, Facebook Pages, Threads, TikTok (Business accounts), LinkedIn (personal profiles), Bluesky, Mastodon, Telegram, Discord. Publish now, schedule, or save as draft.
- **Messaging:** WhatsApp Business messages.
- **Engagement:** replies to comments and DMs where the network allows it.
- **Media:** upload a file, get a hosted URL, and pass it to the post.
- **Validation:** check a post against platform rules before creating it.
- **Webhooks:** signed `post.published` and `post.failed` events.
- **MCP tool loading:** about 120 tools in total, with 17 loaded by default. The rest are found through `search_tools`, `describe_tool` and `call_tool`, which keeps the client's context small.
- **Not available:** LinkedIn company Pages (listed as coming soon), Pinterest, self-hosting, a no-signup sandbox. The MCP server is hosted and not open source. The client config repo https://github.com/postgale/postgale-mcp is MIT and includes a skill at `skills/postgale/SKILL.md`.

## Human approval (the safety contract)

This maps directly to the house rule "Nothing posts without explicit user confirmation."

- Approval is **off by default**. Turn it on for the whole workspace, or only for specific accounts, API keys or AI apps (connected MCP clients).
- When it's on, an agent's post is saved as `pending_approval` and isn't published.
- A signed-in workspace member approves, edits or rejects it on the dashboard's Approvals page.
- **The agent can't approve its own post.** API keys can't approve (the approve endpoint returns 403), and the MCP server has no approve tool.
- Comment replies, DMs and edits to live posts can also wait for approval.
- Direct TikTok posts from an agent always wait for a person, whatever the setting.

The skill should still show the draft to the user in chat before calling `create_post`. Server-side approval is the second layer that holds even if the prompt is ignored or injected.

## Billing (verify-quarterly)

From https://postgale.com/pricing as of 2026-12-15:

- 7-day free trial, no card needed. It includes one account and 10 of each action.
- After that: US$5 per connected social account per month for accounts 1 to 10, then US$3 per account from the 11th, plus applicable taxes.
- Gotchas: there's no free plan. The paid plan starts when the trial reaches day 7, when an action limit is reached, or when a second account is connected. When the API answers 402 (for example `trial_expired` or `payment_required`), show the returned billing link to the user instead of retrying.

## Connecting the MCP, by client

| Client | How |
|---|---|
| Claude | Settings > Connectors > add custom connector > `https://postgale.com/mcp` > sign in with OAuth |
| Claude Code | `claude mcp add --transport http postgale https://postgale.com/mcp` |
| Cursor / other MCP clients | Add `https://postgale.com/mcp` as a remote MCP server. Use OAuth, or a Bearer API key in the `Authorization` header |

Ready-made config files for Claude Code, Cursor, Gemini CLI and Hermes are in https://github.com/postgale/postgale-mcp.

## Required controls

Set these before letting an agent write:

1. **Turn approval on** for the API key or AI app the agent uses, or for the whole workspace. It's off by default.
2. **Scope the key or app** to the accounts the agent should touch. Use read-only for research agents.
3. **Add content rules** (banned terms, allowed link domains, mentions, topics, publishing hours, required text). An agent write that matches one is held or refused.
4. **Know the pause switches:** pause one API key, one connected app, or all agents in the workspace.
5. **Check the audit log.** Every write is logged with the key or app that made it.
6. **Subscribe to webhooks** (`post.published`, `post.failed`) so the agent reports real outcomes instead of guessing.
7. **Never use `publishNow` without a fresh user confirmation in chat**, even with approval on.

## Registry

postgale: social publishing/scheduling bridge with server-side human approval (postgale.com, OAuth or API key, US$5/account/mo) → bridge

## Related

- `tools/integrations/woopsocial.md`: sibling publishing bridge.
- `tools/REGISTRY.md`: Publishing / scheduling (the bridge) cluster.

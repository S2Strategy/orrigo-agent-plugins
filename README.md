# Orrigo agent plugins

Orrigo skills for investment-management firms, packaged for Claude. Each skill says what a
workflow is for and when to use it; the procedure itself is served at run time by the Orrigo MCP
server (`https://mcp.orrigo.ai/mcp`) to a signed-in Orrigo user.

## What the Claude plugin does

- **Runs:** nothing on your machine. The plugin is skills only; it ships no code, no hooks and no
  local commands.
- **Sends:** the context of your prompt (the question you ask and the text you are working on) to
  the Orrigo MCP server, under your own OAuth sign-in to Orrigo. No data is sent until you sign in.
- **Fetches:** approved Vault answers, RFP and DDQ data, firm figures and portfolio data, and the
  procedure text for the workflow you asked for, from your firm's Orrigo account.
- **Saves:** only when you ask it to import a document's question-and-answer pairs and confirm the
  upload. They are saved in Orrigo as drafts, for a person to review before they join the Vault.

Installing the plugin never signs anyone in. An organization Owner enables the Orrigo connector once;
each user then signs in to Orrigo from Claude before the first call. Without an Orrigo account the
skills do nothing.

## Install

In Claude Code:

```
/plugin install orrigo --marketplace S2Strategy/orrigo-agent-plugins
```

Or in two steps: `/plugin marketplace add S2Strategy/orrigo-agent-plugins` then
`/plugin install orrigo@orrigo`.

## License

Proprietary. See `LICENSE`: you may view these files and install and use the plugin with an Orrigo
account, and nothing else. Copyright S2 Strategy, Inc.

Orrigo and the Orrigo logo are trademarks of S2 Strategy, Inc.

## Support

Questions and support: https://www.orrigo.ai/contact

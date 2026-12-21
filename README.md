# Xellux plugins for Claude Code

The official Claude Code plugin marketplace of [Xellux](https://xellux.com), the all-in-one business app for small teams in Germany, Austria and Switzerland.

## Plugins

| Plugin | What it does |
| --- | --- |
| [`xellux`](plugins/xellux) | Connects Claude Code to your Xellux account through the remote MCP server `https://mcp.xellux.com/directory/mcp`: read customers, inbox, appointments, tasks and key figures, and file changes as proposals that you approve in Xellux. Includes the skills `xellux-tagesstart` (daily overview) and `xellux-crm-pflege` (CRM clean-up). |

## Install

```text
/plugin marketplace add XelluxStudio/claude-plugins
/plugin install xellux@xellux
```

Then open `/mcp`, pick `xellux` and sign in with Xellux ID (OAuth with PKCE). The plugin holds no credentials, scripts, hooks or executables.

## Links

- Connector docs: https://xellux.com/mcp
- Privacy policy: https://xellux.com/privacy (section 10, AI connectors)
- Terms: https://xellux.com/terms
- Support: support@xellux.com

The plugin files are MIT licensed (see `plugins/xellux/LICENSE`). The licence covers this configuration and the skills, not the Xellux app.

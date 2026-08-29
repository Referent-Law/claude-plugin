# Referent — Legal AI Native CRM

Claude Code plugin for [Referent](https://referent.law), the Legal AI Native CRM. Connects Claude to your firm's workspace over MCP: clients, matters, tasks, time tracking, calendar, documents, billing, and activity.

## Install

```
/plugin marketplace add referent-law/referent-claude-plugin
/plugin install referent@referent-law
```

On first use, Claude Code opens a browser window to sign in to your Referent account (OAuth 2.1). No API keys to manage.

## What it provides

A remote MCP server at `https://mcp.referent.law/mcp` exposing your firm's CRM tools. Access is scoped to your user and organization; every write is audited.

## Data handling

- Authentication is OAuth 2.1 against Referent's own authorization server; the plugin ships no code and stores no credentials.
- Do not use this integration to process PHI or payment card data.

## Support

https://referent.law

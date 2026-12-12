# Better Stack plugin for Grok Build

Connect [Grok Build](https://grok.com/product/build) to [Better Stack](https://betterstack.com): cloud hosting, observability, error tracking, real user monitoring and incident management. Ask your agent to create servers and databases, query logs, metrics and traces, fix errors, investigate incidents, or build dashboards.

## Install

### Terminal

```bash
grok plugin install BetterStackHQ/grok-plugin --trust
```

This installs the Better Stack MCP server and the [skills](#skills). Then start `grok`, run `/mcps`, select `betterstack` and press `i` to sign in with your Better Stack account in the browser.

To add only the MCP server, without the skills:

```bash
grok mcp add --transport http betterstack https://mcp.betterstack.com
```

Not connected yet? Ask your agent: *"Set up Better Stack."* With the plugin's **connect-betterstack** skill, your agent checks the connection and suggests what to set up next.

### Desktop app

This adds the Better Stack MCP server. The [skills](#skills) come with the plugin you install in the terminal.

[**Add Better Stack to Grok Build**](https://cursor.com/en/install-mcp?name=betterstack&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHBzOi8vbWNwLmJldHRlcnN0YWNrLmNvbSJ9)

Or add the MCP server to `~/.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "betterstack": {
      "type": "http",
      "url": "https://mcp.betterstack.com"
    }
  }
}
```

Sign in with your Better Stack account when Grok Build asks, then start a new chat so the tools load.

## What you can do

Try asking your agent things like:

- *"Create a PostgreSQL database in eu-central-1a for my staging app."*
- *"Which of my servers are stopped?"*
- *"Find HTTP 500 errors in the last hour."*
- *"Create a dashboard showing error rates for my API service."*
- *"What incidents occurred yesterday?"*
- *"Who's on-call right now?"*
- *"Show me all monitors that are currently down."*
- *"Acknowledge incident #1234 and add a comment about the fix."*

## Tools

- **Cloud**: servers, Kubernetes clusters, databases, load balancers, networks and firewalls.
- **Observability**: logs, metrics, traces, dashboards, charts and alerts.
- **Error tracking**: errors, releases and applications.
- **Real user monitoring**: sessions, users and web events.
- **Incident management**: incidents, on-call schedules, escalation policies, monitors, heartbeats and status pages.
- **Documentation**: search the Better Stack docs.

See [all Better Stack MCP tools](https://betterstack.com/docs/mcp/tools/), or the [MCP docs](https://betterstack.com/docs/getting-started/integrations/mcp/) for more example prompts.

## Skills

The plugin comes with skills that teach your agent how to work with Better Stack. Your agent loads each one when the task calls for it.

**Set up**

- **setup-cloud**: from nothing to a running server with its metrics in Better Stack.
- **setup-observability**: send logs, metrics and traces from your apps, hosts or clusters.
- **setup-errors**: send exceptions from your app.
- **setup-rum**: track page views, web vitals and sessions on your website.
- **setup-incidents**: monitor your sites and alert the right people.
- **connect-betterstack**: connect the MCP server and check that it works.

**Investigate**

- **investigate-incident**: investigate an incident or alert end to end: find it, check who is on call, pull the errors, logs, traces, metrics and releases around the start time, and get a short situation report in the chat.
- **health-check**: a quick health assessment of a server or service (CPU, memory, disk, network, log levels, dependencies) with charts.

**Query**

- **logs-query**, **spans-query**, **metrics-query**, **errors-query**: the SQL dialect for each data type, with the mistakes that make queries fail or return wrong numbers.
- **collector-queries**: proven host, container and service queries for Better Stack Collector sources.

**Dashboards and alerts**

- **dashboard-builder**, **dashboard-layout**: build dashboards that read well, with template variables and a clean grid.
- **chart-generation**, **chart-styling**, **map-hierarchy-charts**: chart types, units and settings.
- **chart-alerts**: threshold, relative and anomaly alerts on charts.
- **uptime-monitors**: monitor types, valid settings and escalation policies.

**Migrate**

- **grafana-import**: recreate Grafana dashboards in Better Stack.
- **migrate-terraform**: move from the `better-uptime` and `logtail` Terraform providers to the `betterstack` provider.

## Authentication

You sign in with OAuth in the browser, with no token to configure. To use a [global API token](https://betterstack.com/settings/global-api-tokens) instead, pass it in the `Authorization` header. Replace `$TOKEN` with your token:

```bash
grok mcp add --transport http betterstack https://mcp.betterstack.com --header "Authorization: Bearer $TOKEN"
```

In the desktop app, add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "betterstack": {
      "type": "http",
      "url": "https://mcp.betterstack.com",
      "headers": {
        "Authorization": "Bearer $TOKEN"
      }
    }
  }
}
```

## Limiting available tools

Restrict which tools the agent can use with one of these headers:

- `X-MCP-Tools-Only`: only the listed tools
- `X-MCP-Tools-Except`: all tools except the listed ones

The `documentation` and file upload tools are always available.

```bash
grok mcp add --transport http betterstack https://mcp.betterstack.com --header "X-MCP-Tools-Only: monitors,monitor,incidents,incident"
```

In the desktop app, add the header to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "betterstack": {
      "type": "http",
      "url": "https://mcp.betterstack.com",
      "headers": {
        "X-MCP-Tools-Only": "monitors,monitor,incidents,incident"
      }
    }
  }
}
```

## Links

- [Better Stack](https://betterstack.com)
- [MCP integration docs](https://betterstack.com/docs/getting-started/integrations/mcp/)

## Maintainers

- **One version for all four plugins.** The Claude ([claude-plugin](https://github.com/BetterStackHQ/claude-plugin)), Codex ([codex-plugin](https://github.com/BetterStackHQ/codex-plugin)), Grok Build ([grok-plugin](https://github.com/BetterStackHQ/grok-plugin)) and Antigravity ([antigravity-plugin](https://github.com/BetterStackHQ/antigravity-plugin)) plugins always release with the same version number. A change that bumps one plugin's version bumps all four to that same number, in PRs opened together, even when the others have nothing else to change. The version is set in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` (Claude), `.codex-plugin/plugin.json` (Codex), `.cursor-plugin/plugin.json` (Grok Build) and `plugin.json` (Antigravity).
- **Skills from AI SRE.** All skills except `investigate-incident` and `connect-betterstack` are built from AI SRE's skills in aisre-proxy with the sync tool in the maintainers' repository, `BetterStackHQ/mcp-plugins` (`sync-skills/`). Change them in aisre-proxy, then sync.

## License

MIT. See [LICENSE](LICENSE).

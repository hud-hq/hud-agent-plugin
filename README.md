![Hud](assets/Hud_logo.png)

# Hud plugin for Claude

The official [Hud](https://hud.io) plugin for Claude. It connects Claude to Hud's Runtime Code Sensor, so it can see how your code actually behaves in production (function-level invocations, latency, errors, deployments, forensics) while it writes and fixes code.

The plugin contains one thing: the configuration for Hud's hosted MCP server at `https://mcp.hud.io/mcp`. You sign in with your Hud account (OAuth). Nothing is installed or run on your machine.

**Prerequisites:** a [Hud account](https://app.hud.io) and the Hud SDK running in your services. To add the SDK, follow the [Hud docs](https://docs.hud.io).

## Install in Claude Code

```
/plugin install hud --marketplace hud-hq/hud-agent-plugin
```

Then run `/mcp`, select **hud** and sign in.

## Try it

- "Why is `/api/checkout` failing in production?"
- "Did the 14:00 deployment cause a regression?"
- "Which endpoints call the function I'm about to change?"

## What the plugin runs, reads and sends

- **Runs:** nothing on your machine. The plugin has no scripts, hooks, commands or local servers.
- **Reads:** nothing by itself. It does not read your files, environment variables or credentials.
- **Sends:** when Claude calls a Hud tool, the arguments of that call (for example a query over your Hud runtime data, or a function or service name) go to `https://mcp.hud.io/mcp`, and results from your Hud account come back. Results can include Hud's own guides for investigating an issue with these tools.
- **Access:** you only see data your Hud account can already access.

Hud's [privacy policy](https://www.hud.io/legal/privacy-policy/) and [terms of service](https://www.hud.io/legal/terms-of-service/) apply.

## Troubleshooting

- **Hud tools ask you to sign in:** run `/mcp`, select **hud** and sign in again.
- **No data for a service:** check that the Hud SDK is installed in that service and that it has had traffic. See the [Hud docs](https://docs.hud.io).

## Support

[docs.hud.io](https://docs.hud.io) · support@hud.io · [support chat](https://www.app.hud.io/?support_chat=true)

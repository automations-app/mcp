# Automations.app MCP

The official public documentation for [Automations.app](https://automations.app/), a unified API and Model Context Protocol (MCP) gateway for marketing data. Connect supported data sources in one workspace and give eligible AI agents controlled access to your marketing information.

## Connection URL

```text
https://mcp.automations.app/mcp
```

## Getting started

1. Sign in at [app.automations.app](https://app.automations.app/).
2. Create or select your workspace and add the data sources you want to use.
3. Open **Connect AI agent** and follow the setup guide for your AI client.
4. Add the connection URL above to a supported remote MCP client.
5. Sign in and review the requested workspace permissions before approving the connection.

The gateway exposes only the tools and sources that are available to your workspace and authorized for the connected client. Availability varies by integration, plan, and client. For the current connection options, use the guide in the app.

## Example requests

Depending on your connected sources and permissions, you can ask your AI agent to:

- Review your website's PageSpeed Insights results.
- Analyze marketing performance and identify opportunities from available reports.
- Use your authorized, workspace-specific business context to make recommendations more relevant.

## Resources

- [Website](https://automations.app/)
- [App](https://app.automations.app/)
- [Connector catalog and integration guides](https://github.com/automations-app/connectors)
- [Custom API connections](https://automations.app/data-sources/custom-api/)
- [Custom MCP connections](https://automations.app/data-sources/custom-mcp/)

This repository contains public documentation for the hosted service, not the production server implementation. Do not post credentials, access tokens, private analytics data, or security-sensitive details in public issues.

# Marketing Intelligence - Automations.app

**Connect your marketing data to AI agents through a unified API and Model Context Protocol (MCP) gateway.**

[Automations.app](https://automations.app/) is a marketing intelligence workspace for agencies, growth teams, SEO specialists, ecommerce businesses and founders. It helps teams organize their data sources in one place, understand performance and make better decisions with the AI tools they already use.

[Get started](https://app.automations.app/) · [Explore data sources](https://automations.app/data-sources/) · [Connect an AI agent](https://automations.app/ai-agents/) · [Compare plans](https://automations.app/pricing/)

<img width="1280" height="640" alt="image" src="https://github.com/user-attachments/assets/bdf37980-43ac-4ee4-b45f-c5ddf1eb1c04" />

## What is Automations.app?

Marketing teams often need to switch between analytics, search performance, website audits and campaign dashboards to answer a single question. Automations.app brings those workflows together in a workspace where authorized teammates can manage their connections and explore their marketing data.

The MCP gateway provides a common connection for eligible AI clients. Rather than giving an assistant separate credentials for every marketing platform, you connect the sources you are entitled to use, select a workspace and review the assistant's permissions. The client can then request the reports that are available to that workspace and approved for sharing.

This makes Automations.app useful for marketing analysis, reporting, research, troubleshooting and planning. It is not a general-purpose unrestricted proxy to third-party APIs, and read-only reports do not authorize an agent to make changes to an advertising account, website or other connected service.

## What you can do

| Workflow | How Automations.app helps |
| --- | --- |
| Marketing analytics | Explore metrics, compare time periods and investigate changes in performance using eligible reports. |
| SEO intelligence | Review search performance, identify pages or queries worth investigating, and combine reporting with site-performance checks. |
| Marketing reporting | Turn available numbers into concise weekly summaries, explanations and recommendations. |
| Website performance | Use available speed and experience measurements to prioritize optimization work. |
| Shared business context | Give your team and eligible agents a consistent understanding of business goals, priorities and terminology where the feature is enabled. |
| Custom connections | Bring supported read-only operations from your own API or MCP service into your workspace when self-service access is available. |

Explore the product: [Insights & Analytics](https://automations.app/insights/), [Business Context](https://automations.app/business-context/), [Team & Access Control](https://automations.app/access-control/).

## MCP connection URL

```text
https://mcp.automations.app/mcp
```

This is the official hosted endpoint. Use the same URL for compatible remote MCP clients; the available tool set depends on the workspace, connected sources, plan, client eligibility and current rollout.

This GitHub repository contains documentation for the hosted gateway, not runnable server source code. You do not need to clone it or install a local server to connect to the service.

## Getting started

1. Open [app.automations.app](https://app.automations.app/) and sign in or create your account.
2. Create or select your workspace. An agency or a team managing multiple brands can organize its workspaces separately as appropriate.
3. Open **Data sources**. Follow the setup instructions for a supported source and select the accounts or properties you actually need.
4. Choose **Connect AI agent** in the workspace and follow the instructions for your client.
5. Add the MCP URL above to a compatible client, then complete its authentication and workspace approval flow.
6. Ask a question about a source that your connection is authorized to read. Check the returned report's period and scope before making decisions.

If a source or agent is not enabled for your workspace, check the current availability in the app. Visit the [Help Center](https://automations.app/help-center/) for setup and troubleshooting.

### AI clients

Automations.app publishes setup guidance for [Claude](https://automations.app/ai-agents/claude/), [ChatGPT](https://automations.app/ai-agents/chatgpt/), [Claude Code](https://automations.app/ai-agents/claude-code/), [Codex](https://automations.app/ai-agents/codex/) and [other AI agents](https://automations.app/ai-agents/). A guide or listing does not guarantee that every tool or integration is enabled for that client. Use the available connection options in your workspace.

For Claude, add Automations.app using the remote MCP URL through the client's supported connector setup. Follow the sign-in and consent prompts, and approve only the workspace access you intend to share.

## Data sources and integrations

Explore the [full data-source catalog](https://automations.app/data-sources/) and [connector guides on GitHub](https://github.com/automations-app/connectors).

| Source or capability | Learn more |
| --- | --- |
| Google Analytics (GA4) | [Analytics integration](https://automations.app/data-sources/google-analytics/) |
| Google Search Console | [Search performance integration](https://automations.app/data-sources/google-search-console/) |
| PageSpeed Insights | [Website performance](https://automations.app/data-sources/pagespeed-insights/) |
| Business Context | [Workspace-specific context](https://automations.app/business-context/) |
| Custom API | [Connect your own API](https://automations.app/data-sources/custom-api/) |
| Custom MCP | [Connect your own MCP server](https://automations.app/data-sources/custom-mcp/) |

**Availability matters:** the catalog includes capabilities in different stages of release. A listed source is not automatically shared with an AI agent. Google Analytics and Search Console sharing requires an eligible recipient and the applicable owner consent. Custom API and MCP access is limited to supported, authorized read-only operations.

Google Ads and Google Tag Manager reports are intended for in-app reporting only at this stage. YouTube Analytics is planned for in-app reporting only; its API-derived data, including stored and aggregated reports, is not shared through the API gateway, MCP server or external AI agents. Do not infer agent access from the presence of an integration in the catalog.

## Example questions for marketing teams

These are illustrative requests, not a guarantee that the corresponding data source, metric or tool is enabled. Choose questions based on the actual tools available to your authorized connection.

**SEO and search visibility**
- Compare clicks and impressions for the latest completed period with the preceding period.
- Which pages have declining search clicks? Separate evidence from possible explanations.
- Which high-impression queries have low click-through rates and deserve a closer look?

**Analytics and conversion research**
- How did organic sessions and key events change over the selected period?
- Identify landing pages whose traffic and conversion trends differ.
- Summarize what is known, what is missing, and which additional reports would help investigate a decline.

**Site performance and reporting**
- Summarize the available PageSpeed results and prioritize the recommended improvements.
- Prepare a weekly marketing report with the period, source, key changes, caveats and next actions.
- Use the approved business context to make recommendations relevant to our goals, rather than assuming generic targets.

Ask the agent to distinguish missing data from genuine zero values, and avoid comparing metrics whose source definitions, time periods or account scopes differ.

## Built for marketing professionals

- [Agencies](https://automations.app/for/agencies/): organize client work and prepare evidence-based reporting.
- [SEO and content teams](https://automations.app/for/seo-content/): analyze search visibility, page performance and optimization opportunities.
- [SaaS and B2B teams](https://automations.app/for/saas/): investigate acquisition and conversion trends.
- [Ecommerce teams](https://automations.app/for/ecommerce/): understand marketing performance across relevant approved sources.
- [In-house marketing teams](https://automations.app/for/marketing-teams/): establish a shared reporting workflow and planning context.
- [Paid media teams](https://automations.app/for/paid-media/): explore in-app reporting and related marketing analysis, subject to source availability.

## Permissions, privacy and data handling

The gateway is designed for controlled, read-only marketing intelligence. In particular:

- Connect only accounts, properties and services that you are authorized to use.
- An AI client receives only supported reports for the workspace and sources approved for that client.
- Sources, account permissions, provider restrictions, plan limits and client eligibility can affect availability.
- Review approval requests and disconnect access in the app when it is no longer needed.
- Use public issue threads responsibly. Never post passwords, API keys, access tokens, private URLs, customer information or private reports.

For the applicable terms and data handling information, see the [Privacy Policy](https://automations.app/privacy/), [Terms of Service](https://automations.app/terms/) and [Security page](https://automations.app/security/).

## Free marketing tools and agent skills

You can also explore Automations.app's educational resources and reusable marketing skills. They complement the data gateway, but are separate from its connection and authorization model.

- [Free marketing skills](https://automations.app/free-skills/) for analytics, SEO, content, advertising, conversion optimization and more.
- [Marketing Brain](https://automations.app/marketing-brain/) for structured marketing decision-making.
- [SEO Optimizer](https://automations.app/seo-optimizer/) for website checks.
- [All free marketing tools](https://automations.app/free-tools/) and the [Automations.app blog](https://automations.app/blog/) for guides and practical workflows.

## Frequently asked questions

**Do I need an Automations.app account?**  
Yes, using workspace-connected marketing data requires an account and the appropriate workspace and source permissions. See the [app](https://app.automations.app/) and [pricing page](https://automations.app/pricing/) for current options.

**Can I use the same MCP URL as integrations are added?**  
Yes. The hosted connection URL remains `https://mcp.automations.app/mcp`. The server exposes the tools available to your current approved connection. A new source may require its own setup, additional consent or eligibility review.

**Does the MCP server change my campaigns or website?**  
The reporting connection described here is read-only. It does not authorize modifying campaigns, budgets, websites or external accounts.

**Why isn't a specific source or tool showing up?**  
Availability can depend on the rollout status, workspace plan, source setup and approved AI client. Review your workspace's Data sources and Connect AI agent screens, or consult the [Help Center](https://automations.app/help-center/).

## Official resources and support

- [Automations.app](https://automations.app/) · [Open the app](https://app.automations.app/)
- [Marketing data sources](https://automations.app/data-sources/) · [Connector catalog](https://github.com/automations-app/connectors)
- [AI agent guides](https://automations.app/ai-agents/) · [Help Center](https://automations.app/help-center/)
- [Privacy](https://automations.app/privacy/) · [Terms](https://automations.app/terms/) · [Security](https://automations.app/security/)

For support, contact [contact@automations.app](mailto:contact@automations.app). For documentation suggestions, use this repository's issue tracker without including sensitive information.

*Official public documentation for the Automations.app hosted MCP gateway.*

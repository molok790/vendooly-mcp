# Troubleshoot your first Vendooly connection

If you signed up but have not yet received a useful answer from your AI assistant, isolate the failed step before repeating the entire setup. This checklist applies to supported ChatGPT and Claude connections. It is not a request to change your Amazon configuration.

| Checkpoint | What to check | What success looks like |
| --- | --- | --- |
| 1. Vendooly | Sign in to your own Vendooly organization. | You can open the app. |
| 2. Amazon Seller / Vendor | Use the official Amazon authorization flow in the app; choose the correct seller or Vendor relationship and region. | Your intended connection appears in the app. |
| 3. Amazon Ads | Connect Ads separately if you need advertising data. | The intended Ads profile is available. |
| 4. AI client | Follow the relevant [Claude](connect-claude.md) or [ChatGPT](connect-chatgpt.md) instructions using the remote MCP endpoint. | The client has an authorized Vendooly connection. |
| 5. First useful read | Select the correct seller and marketplace; ask one narrow question. | Returned data identifies the intended outpost and time period. |

The endpoint is `https://mcp.vendooly.com/mcp`. Availability of custom connectors depends on your AI client's plan and configuration.

## Read-only diagnostic prompt

> Check the Vendooly connection only. Tell me whether you can discover tools and list my authorized seller accounts and marketplaces. If a step fails, distinguish authentication, scope/plan, unavailable Amazon data and a service error. Do not retry repeatedly or request a password, token, or API key. Do not write to Amazon. Ask me to select the correct outpost before accessing operational data.

Do not mistake successful public tool discovery for access to seller data. A successful health check is not sufficient either: you need a correctly scoped read.

## If you still cannot connect

- Can't see a connector in your AI client's menu? Verify that the client supports remote OAuth MCP connectors and follow its current instructions.
- Authorization denied? Check that you signed into the intended organization and that the Amazon administrator grants the relevant authorization. Never forward another organization's login.
- Seller data works but Ads data does not? Check the separate Ads authorization and profile; do not reconnect Seller Central blindly.
- Historical data absent? Ask which source and dates are synchronized. A missing result is not necessarily zero activity.
- Trial or subscription issue? Check your current billing status in the app. Consult [current pricing](https://vendooly.com/pricing.html); do not assume trial extension or free permanent access.

## What to send support

Email hello@vendooly.com with the AI client, approximate time and time zone, step number, non-sensitive error message, intended region/marketplace and whether the same read works in the app. Redact any bearer token, authorization code, credentials, buyer data and unrelated customer information. No screenshots containing secrets.

Once connected, use the [first-week evaluation](first-week.md) to choose one decision you can repeat next week. This is a self-service checklist, not a guarantee of tool availability or a live test of your connection.

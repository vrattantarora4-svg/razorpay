# razorpay-payments

A sample [Agent Plugins 1.0](https://agent-plugins.org) plugin for [Razorpay](https://razorpay.com): look up
payments, orders, refunds and settlements, and create payment links, through the Razorpay MCP server.

## Contents

| Path | Purpose |
|---|---|
| `plugin.json` | Plugin manifest |
| `mcp.json` | The Razorpay remote MCP server (`https://mcp.razorpay.com/mcp`) |
| `skills/razorpay-payment-lookup/` | Payment and order status lookups (read-only) |
| `skills/razorpay-payment-links/` | Create, send, find and update payment links (asks for confirmation before creating) |
| `skills/razorpay-refunds-settlements/` | Refunds, settlements and settlement reconciliation (read-only) |

Each skill folder name matches the `name` in its `SKILL.md`.

The Razorpay remote MCP server authenticates with a merchant token (see the
[Razorpay MCP server](https://github.com/razorpay/razorpay-mcp-server) documentation). Razorpay is a trademark
of its owner; this sample is not affiliated with or endorsed by Razorpay.

---
name: razorpay-refunds-settlements
description: Use when the user asks whether a payment was refunded, what refunds were issued, or when and how much money was settled to their bank account. Read-only lookups of Razorpay refunds, settlements and reconciliation.
---

# Razorpay refunds and settlements

1. Refunds:
   - for one payment, call `fetch_multiple_refunds_for_payment` with the `pay_…` id;
   - for a `rfnd_…` id, call `fetch_refund`;
   - for a period, call `fetch_all_refunds` with `from` / `to` and `count` of at most 10.
2. Settlements:
   - `fetch_all_settlements` for recent settlements (amount, fees, tax, UTR, status);
   - `fetch_settlement_with_id` for one `setl_…` id;
   - `fetch_settlement_recon_details` (year, month, optional day) when the user wants to know which payments
     and refunds made up a settlement.
3. Show amounts converted from the smallest currency unit, and the settlement date in the user's terms.
4. This skill only reads data. Refunds can't be created through the remote Razorpay MCP server; tell the user
   to issue them from the Razorpay Dashboard.

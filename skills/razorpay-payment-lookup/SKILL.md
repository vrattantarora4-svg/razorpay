---
name: razorpay-payment-lookup
description: Use when the user asks about a Razorpay payment or order - its status, amount, method, or the payments made against an order. Read-only lookups with fetch_payment, fetch_all_payments, fetch_order and fetch_order_payments.
---

# Razorpay payment lookup

1. If the user gives an id, call the matching tool directly:
   - `pay_…` → `fetch_payment`
   - `order_…` → `fetch_order`, then `fetch_order_payments` when they ask how it was paid.
2. Without an id, call `fetch_all_payments` (or `fetch_all_orders`) with a time window (`from` / `to` as Unix
   timestamps) and `count` of at most 10; widen only if the user asks.
3. Report status, amount, currency, method and created time. Amounts come back in the smallest currency unit
   (see `amounts.md`): convert them before answering.
4. Only call `fetch_payment_card_details` when the user explicitly asks about the card, and never repeat full
   card, contact or email details back; show the last 4 digits and network only.
5. These skills are read-only. Do not call `capture_payment`, `update_payment` or `initiate_payment` unless the
   user explicitly asks for that action and confirms the payment id and amount.

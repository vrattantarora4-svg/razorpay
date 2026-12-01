---
name: razorpay-payment-links
description: Use when the user wants to create, send, find or update a Razorpay payment link, including UPI links. Uses create_payment_link, create_payment_link_upi, send_payment_link, fetch_payment_link, fetch_all_payment_links and update_payment_link.
---

# Razorpay payment links

1. To find links, call `fetch_all_payment_links` (or `fetch_payment_link` with a `plink_…` id) and show the
   status, amount, short URL and customer reference.
2. To create a link, collect the amount, currency (default `INR`), description and, if given, the customer's
   name, email or phone. Convert the amount to the smallest unit (`50000` for ₹500).
3. **Before** calling `create_payment_link` (or `create_payment_link_upi` for UPI-only), show the user the
   amount, currency and description and ask them to confirm. Never create a link without confirmation.
4. After creating it, return the short URL. Call `send_payment_link` (SMS or email) only when the user asks to
   send it.
5. Use `update_payment_link` only for the fields the user asks to change, and confirm first.

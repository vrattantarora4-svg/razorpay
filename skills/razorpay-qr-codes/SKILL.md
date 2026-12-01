---
name: razorpay-qr-codes
description: Use when the user wants to create a Razorpay QR code for collecting payments, find existing QR codes, or see the payments received on a QR code. Uses create_qr_code, fetch_qr_code, fetch_all_qr_codes, fetch_qr_codes_by_customer_id and fetch_payments_for_qr_code.
---

# Razorpay QR codes

1. To find QR codes:
   - a `qr_…` id: call `fetch_qr_code`;
   - a customer: call `fetch_qr_codes_by_customer_id` with the `cust_…` id;
   - otherwise call `fetch_all_qr_codes` with `count` of at most 10.
   Show the name, usage (single or multiple use), fixed amount if any, status and image URL.
2. To see what was collected, call `fetch_payments_for_qr_code` and list the payments with amount, status and
   time. Convert amounts from the smallest currency unit (`50000` = ₹500).
3. To create a QR code, collect the name, whether it is single or multiple use, and whether it has a fixed
   amount. **Before** calling `create_qr_code`, show these values to the user and ask them to confirm.
4. After creating it, return the QR code id and image URL.
5. Closing a QR code isn't available on the remote Razorpay MCP server; tell the user to close it from the
   Razorpay Dashboard.

# Amounts

Razorpay amounts are integers in the currency's smallest unit:

| Currency | Unit | Example |
|---|---|---|
| INR | paise | `50000` = ₹500.00 |
| USD | cents | `1999` = $19.99 |

Divide by 100 when showing amounts to the user, and multiply by 100 when creating payment links or orders.

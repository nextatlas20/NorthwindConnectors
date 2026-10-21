# Stripe Billing

Replays invoices, credit notes and subscription events from the Stripe API
with a signed webhook backfill.

## Data handling

Payment method details are never requested; only invoice amounts, currency
and customer references are stored.

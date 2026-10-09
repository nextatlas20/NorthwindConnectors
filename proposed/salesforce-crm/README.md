# Salesforce CRM

Reads accounts, contacts and opportunities through the Revenue Cloud REST
API using an incremental cursor on `SystemModstamp`.

## Data handling

OAuth refresh tokens stay in the platform secret store. Only record ids,
timestamps and opportunity amounts are written to the lake.

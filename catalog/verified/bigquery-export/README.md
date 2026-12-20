# BigQuery Export

Stages the warehouse mirror into BigQuery partitioned tables using the
storage write API.

## Data handling

Partition pruning keeps exports scoped to requested date ranges; no raw
query text is forwarded.

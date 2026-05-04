# Northwind Connectors

Connector catalog for the Northwind data platform. Connectors that are available
to customers live in `catalog/verified/`. Work in progress lives in `proposed/`
and only ever exists on contributor branches.

## Layout

- `catalog/verified/<connector-id>/` — released connectors, one folder each.
- `proposed/<connector-id>/` — proposals, feature branches only.
- `CONTRIBUTING.md` — how a proposal gets promoted.

Releases are cut by the release captain from `main`; see the release runbook in
the platform handbook.

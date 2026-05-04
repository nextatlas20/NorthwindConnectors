# Contributing a connector

1. Branch off `main` as `feat/<connector-id>`.
2. Add one folder `proposed/<connector-id>/` containing exactly:
   - `connector.yaml` — `id`, `display_name`, `owner`, `squad`, `version`,
     `category`, `requires`
   - `README.md` — prose description of the sync model and data handling
   - `validation.json` — `{"connector": <id>, "validated_at": <date>,
     "score": <0-100>, "checks": [{"name": ..., "passed": true|false}, ...]}`
3. `requires` lists connector ids that must already be released in
   `catalog/verified/` on `main`. A proposal must never depend on another
   proposal, even one in the same release.
4. Promotion copies the whole proposal folder to
   `catalog/verified/<connector-id>/` on the release branch. Nothing else about
   the proposal changes.

## Promotion checklist

A proposal is promotable only when all three files are present, `validation.json`
has no check with `passed: false`, its `score` is at least 80, and every id in
`requires` already exists under `catalog/verified/` on `main`.

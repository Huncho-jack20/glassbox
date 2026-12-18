# Replay Fixtures

Snapshot registry files (`*.registry.json`) and plain ledger-state JSON files
(`*.ledger.json`) used by `glassbox debug --load-snapshots` and replay unit
tests.

## File naming

Follow the repository-wide convention defined in
[`test/regression/FIXTURES.md`](../../FIXTURES.md):

```
replay_<scenario-slug>_<issue-or-pr-slug>.registry.json   # full snapshot registry
replay_<scenario-slug>_<issue-or-pr-slug>.ledger.json     # flat ledger-entries map
```

The `<issue-or-pr-slug>` must end in digits with no separator (`issue234`,
`pr319`, not `issue-234`).

Examples:
- `replay_budget_exhausted_issue319.registry.json`
- `replay_empty_footprint_edge_case_issue401.ledger.json`

## Rules

- Ledger entries must use base64-encoded XDR values — use `AAAA...=` stubs
  when real XDR is not needed to trigger the failure class.
- Registry files must pass `replay.VerifyIntegrity()` (integrity hash must
  match content) or they will cause spurious test failures.
- Do not include real contract bytecode or production ledger state.
- Every fixture filename must contain `issue<N>` or `pr<N>` (digits only,
  no separator) to pass `scripts/index_regression_fixtures.sh --check-only`.

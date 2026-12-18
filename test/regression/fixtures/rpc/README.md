# RPC Fixtures

Minimal JSON files that stand in for Stellar RPC responses in unit and
regression tests.  No live network calls are made when these fixtures are used.

## File naming

Follow the repository-wide convention defined in
[`test/regression/FIXTURES.md`](../../FIXTURES.md):

```
<layer>_<scenario-slug>_<issue-or-pr-slug>.json
```

The `<layer>` prefix must be `rpc`.  The `<issue-or-pr-slug>` must end in
digits with no separator (`issue150`, `pr319`, not `issue-150` or `pr_offline`).

Examples:
- `rpc_gettransaction_notfound_issue150.json`
- `rpc_gethealth_truncated_missing_status_issue1531.json`
- `rpc_getledgerentries_entry_empty_xdr_issue1531.json`
- `rpc_sendtransaction_internal_error_offline_pr1531.json`

## Format

Each file is a single JSON object matching the shape of the relevant RPC
response struct in `internal/rpc`.  Only the fields required to exercise the
specific failure class need to be populated; all other fields may be omitted
or zero-valued.

Include `_comment`, `_failure_class`, `_issue`, and `_test` metadata keys so
the fixture is self-documenting and passes the index script without extra
context:

```json
{
  "_comment": "Reproduces issue #NNN: <one-line description>.",
  "_failure_class": "<slug>",
  "_issue": "NNN",
  "_test": "TestRegression_RPC_<Scenario>",
  "jsonrpc": "2.0",
  ...
}
```

## Rules

- No real transaction hashes from mainnet or testnet.  Use the canonical stub:
  `5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab`
- No authentication tokens, private keys, or bearer headers.
- Envelope XDR should be a minimal valid base64 string, or the constant
  `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=` for "empty envelope" stubs.
- Every fixture filename must contain `issue<N>` or `pr<N>` (digits only,
  no separator) to pass `scripts/index_regression_fixtures.sh --check-only`.

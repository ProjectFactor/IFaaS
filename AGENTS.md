# Working on IFaaS

This repository contains three Python RPC wrappers for FACTOR's Deadpool bounty protocol. Read [README.md](README.md), [workflow](doc/workflow.md) and [RPC examples](doc/rpc.md). The website supplies conceptual knowledge; Core source, applicable deployments and validated chain state establish technical behavior. Reviewed sources are collected in [llms.txt](llms.txt).

## Script map

- `create_deadpool_entry.py`: amount, decimal `N`; constructs, funds, signs and broadcasts.
- `announce.py`: burn amount, payout address, decimal `N`, decimal divisor; constructs, funds, signs and broadcasts.
- `claim.py`: payout address, decimal `N`, decimal divisor; queries indexed entries, constructs a claim and broadcasts without wallet funding/signing.

All three invoke bare `./factorn-cli`, import unused NumPy/SymPy and broadcast automatically. They have no dry-run mode or verified version matrix. Amounts are FACT (`10^-8 FACT` per base unit); keep large integers as decimal strings and validate money with exact arithmetic. Index totals are not current UTXO truth.

## Boundaries

- Preserve user work, MIT licensing and attribution. Exclude prompts and local task briefs from commits. Commit or push only when explicitly authorized.
- Never execute or import the transaction scripts for documentation checks, including with `--help`. Do not broadcast transactions or spend/burn real funds for tests.
- Keep credentials, cookies, wallet data, keys and unrevealed divisors out of logs and external tools. Process arguments can expose divisors even without printed commands. Keep RPC private; follow [Core security guidance](https://github.com/ProjectFactor/FACTOR/blob/main/SECURITY.md).
- Transaction-script hardening requires separate owner authorization. Keep it focused: argument vectors with `shell=False`, argument/decimal/divisor/network/address validation, proper JSON, unused-import removal, checked RPC results and signing completion, safe logging, fee/output review and UTXO-aware claims. Make broadcast-behavior changes explicit and prefer a review-only path. Use the standard library where practical.
- Validate authorized code changes with mocked RPCs or isolated regtest. Check the effective default connection, maturity and reorg/competing-spend behavior. Preflight cannot guarantee settlement. Do not change Core or other repositories without authorization.

## Documentation

Keep explanations concise and use worked synthetic examples. Centralize source revisions in the knowledge index; link to Core for full specifications. Distinguish source review, release publication and live activation. Do not add synchronization services, content-quality frameworks or dependencies for prose edits.

Review diffs, run `git diff --check`, check local links and verify protected files remain unchanged. Report actual verification and inaccessible sources; do not claim runtime tests that were not run.

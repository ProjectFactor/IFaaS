# From bounty to payout

[Overview and setup](../README.md) · [RPC examples](rpc.md)

For bounty reads without a node, wallet or token, or for hosted requests, start with the [hosted agent quickstart](https://projectfactor.io/agent-integration). This guide covers native funding and settlement in FACT through your own node.

The requester funds the challenge; a solver announces a divisor and later claims available bounty outputs. This example is synthetic and has **not been executed**. For experiments, use isolated regtest and disposable wallets. The Python scripts automatically broadcast and always use the default connection of bare `./factorn-cli`; verify that connection before running them.

## Fund an integer

Use this deliberately easy target:

```text
N = 2192252455996354377305527249074424529483898814464
  = 3 × 2^159
p = 3
```

`N` is 161 bits and `3` is a proper divisor. It illustrates the protocol, not a useful factoring challenge. A target need not be a semiprime and a submitted divisor need not be prime. A prime target may pass the integer checker but cannot yield a proper-divisor claim.

Alice creates a 10 FACT bounty:

```sh
python3 create_deadpool_entry.py 10 2192252455996354377305527249074424529483898814464
```

Bob adds 20 FACT with the same command and amount `20`. There are now two independent bounty outputs totalling 30 FACT. Both requesters pay their funding transaction fees separately. They have funded an offer, not purchased a guaranteed result; this utility has no refund command.

Each script returns transaction output that must be checked for success. Record the confirmed entry transaction IDs and actual bounty output indices. The [RPC guide](rpc.md#find-and-inspect-a-bounty) explains how to look up the target.

## Announce the divisor

The solver chooses a receiving address they control and retains it for the claim. In the examples below, replace `<payout_address>` with that address on the intended network:

```text
python3 announce.py 0.01 <payout_address> 2192252455996354377305527249074424529483898814464 3
```

This constructs, funds, signs and broadcasts an announcement. Once included, its 0.01 FACT output is unspendable; the ordinary transaction fee is additional. The burn is not refunded if another solver wins. Below-minimum announcements also destroy value but do not establish claim eligibility.

The announcement publishes `N` and a commitment to the divisor and payout script. The waiting period prevents someone who first sees the divisor in a claim from immediately redirecting payment: their own payout would need a matching mature announcement. Independent solvers can still compete. An announcement alone is not a proof of divisor possession.

For integrations, the exact commitment is:

```text
SHA256(SHA256(Serialize(p)) || SHA256(payoutScript))
```

`Serialize` uses Core's little-endian Script integer encoding, including sign padding when needed; `payoutScript` means script bytes, not address text. There is no salt or nonce. Claims disclose the divisor. The current scripts also print divisor-bearing commands, so neither this workflow nor its commitment guarantees privacy.

## When can you claim?

Let `a` be the announcement's included height and `H` the target claim height:

| Network parameters | Earliest claim | Last eligible claim |
| --- | --- | --- |
| Mainnet | `a + 100` | `a + 772` |
| Testnet, signet, regtest | `a + 5` | `a + 105` |

Both ends are inclusive, subject to activation and all other validation rules. For example, a regtest announcement at height 200 can qualify for a claim in blocks 205–305. On mainnet the corresponding range is 300–972. Use block heights, not a timer or simply the current tip.

In general, with maturity `m` and validity `v`, the matching announcement must satisfy:

```text
max(1, H - (m + v)) <= a <= H - m
```

Mainnet uses `m=100`, `v=672`; validity is added to maturity. Expiry ends eligibility through that announcement, not the bounty itself. A fresh announcement needs another burn and maturity wait. Reorgs may remove an announcement or change its height.

## Claim and check receipt

Use the same payout script and divisor as before:

```text
python3 claim.py <payout_address> 2192252455996354377305527249074424529483898814464 3
```

This script reads the discovery index, constructs a claim and broadcasts it. It does not wallet-fund or wallet-sign: the bounty inputs are redeemed using the divisor and commitment. Its current selection of all indexed entries can fail if any were already spent. Prefer reviewing the [manual RPC flow](rpc.md#construct-and-review-transactions) when learning the protocol.

A successful claim spends the selected bounty outputs to one payout output. For an arithmetic illustration, if a 30 FACT claim pays a 0.00002000 FACT fee, its recipient receives **29.99998000 FACT**. This is not a fee estimate; the helper calculates its own fee. The preceding 0.01 FACT announcement burn remains a separate solver expense.

Check claim inclusion and the receiving wallet's `gettransaction` or `listunspent` results. `listunspent` only shows that wallet's currently unspent outputs. A returned transaction ID is not confirmation or finality, and competing eligible claims may spend the bounty first.

| Stage | Entry / announcement | Claim |
| --- | --- | --- |
| Construct | RPC returns an unfunded, unsigned template | Helper returns divisor/commitment transaction hex |
| Fund and sign | Wallet adds inputs/change and signs; check `complete` | Helpers deduct fees from bounty value; no wallet-signing step |
| Broadcast | Python script sends automatically | Python script sends automatically |
| Include | Creates bounty outputs or records announcement height/burn | Spends bounty outputs and creates payout |

## Announcement competition and burns

After deployment, blocks cannot contain two announcements for the same integer. Several independently funded announcements may nevertheless wait in the mempool. The reference miner prioritizes ancestor-package burn, then ancestor fee score; a larger burn does not guarantee inclusion or payout.

Replacing a transaction spending the same inputs also depends on ordinary fee/sequence policy. It cannot undo an announcement already included in the active chain. Conversely, a dropped transaction that never enters the chain has not created a burn output. Each included announcement burns its own value.

## Original articles

This guide and the RPC examples incorporate the project's original series, also listed in the [v5.0.69 release notes](https://github.com/ProjectFactor/FACTOR/releases/tag/v5.0.69):

- [Deadpool design](https://x.com/ProjectFactor/status/1873393861701120300) — December 29, 2024 (UTC): bounty aggregation, commitments and burns.
- [RPC introduction](https://x.com/ProjectFactor/status/1874078627421192700) — December 31, 2024 (UTC): discovery and detailed queries.
- [Placing and claiming bounties](https://x.com/ProjectFactor/status/1874245689406087267) — January 1, 2025 (UTC): transaction construction and claim methods.

Their operational details need these corrections for the reviewed implementation: the integer-checker minimum is **160 bits**, not 180; the maximum announcement age is **772 mainnet blocks**, not 672; the commitment uses serialized divisor and payout-script hashes; higher burn is not a universal replacement rule; and burn accounting depends on inclusion, not broadcast alone. The scripts retain their documented limitations. Historical launch forecasts and grant references are not current activation or endorsement evidence.

The articles, including embedded examples, were recovered through public FxTwitter representations on December 3, 2026 because direct X pages returned no readable text. Their historical transaction bytes are not reproduced. Full protocol rules, source evidence and tests are linked in [llms.txt](../llms.txt).

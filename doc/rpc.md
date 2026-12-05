# Deadpool RPC reference

[Overview](../README.md) · [Worked lifecycle](workflow.md) · [Core RPC specification](https://github.com/ProjectFactor/FACTOR/blob/main/doc/factor-rpc.md)

To inspect bounties without running a node, use the [hosted agent quickstart](https://projectfactor.io/agent-integration). This guide covers your own node; see also the [native node RPC guide](https://projectfactor.io/docs/rpc).

Use `./factorn-cli help <method>` for your node's schema. Large integers are decimal **strings**; amounts are FACT, with `100,000,000` base units per FACT. Use exact decimal or integer arithmetic for money. All methods except `getdeadpoolid` check Deadpool activation; discovery and ID-based claims also need the index.

## Methods and script mapping

| RPC | Purpose | Python utility |
| --- | --- | --- |
| `getdeadpoolid n` | Derive the target ID from its canonical Script integer encoding | `claim.py` |
| `getdeadpoolentry deadpoolid` | Retrieve indexed target, bounty outputs, announcements and claim history | `claim.py` |
| `listdeadpoolentries [num_blocks] [limit] [include_claimed] [include_announced]` | Discover recent targets; defaults: `1000 1000 false true` | None |
| `createdeadpoolentry amount n` | Return an unfunded, unsigned bounty template | `create_deadpool_entry.py` |
| `announcedeadpoolclaim burn_amount address entry_n solution` | Return an unfunded, unsigned announcement template | `announce.py` |
| `claimdeadpooltxs inputs to_address solution` | Construct a claim for explicit unspent outpoints | `claim.py` |
| `claimdeadpoolid deadpoolid to_address solution` | Construct a claim using indexed outputs still in the UTXO set; verify version support | None |

Construction RPCs return hex without broadcasting. Entry/announcement scripts then call `fundrawtransaction`, `signrawtransactionwithwallet` and `sendrawtransaction`. The claim script queries the ID and entry, calls `claimdeadpooltxs`, then sends immediately. Neither claim helper needs a separate wallet-funding/signing step.

## Find and inspect a bounty

These unexecuted examples use the workflow's synthetic 161-bit integer, which is divisible by `3`. Addresses, entry transaction IDs and transaction hex must come from your own isolated regtest setup.

### getdeadpoolid

Find the identifier for the integer:

```sh
./factorn-cli getdeadpoolid "2192252455996354377305527249074424529483898814464"
```

Expected identifier, calculated from Core's serialization/hash rules:

```text
da573cca72ae6ae7a832472079535588d13bc2478ba59782a3308210b5691057
```

### getdeadpoolentry

Look up that integer's bounty and history. The identifier can be calculated even if no bounty exists; this query needs indexed entries:

```sh
./factorn-cli getdeadpoolentry "da573cca72ae6ae7a832472079535588d13bc2478ba59782a3308210b5691057"
```

Suppose Alice funded 10 FACT, Bob added 20, and a solver announced at height 200. A shortened **illustrative** response could be:

```json
{
  "bits": 161,
  "bounty": 30.00000000,
  "entries": [
    {"txid": "...", "vout": 1, "amount": 10.00000000, "height": 190, "claimed": false},
    {"txid": "...", "vout": 0, "amount": 20.00000000, "height": 195, "claimed": false}
  ],
  "announcements": [
    {"txid": "...", "vout": 0, "burn_amount": 0.01000000, "height": 200}
  ]
}
```

The two entries are separate outputs; use each actual `txid`/`vout`, not a fixed output index. Announcement height 200 gives a regtest claim range of 205–305, subject to other rules. After a claim, affected entries include `claimed=true`, `solution`, `claim_height`, `claim_blockhash` and `claim_txid`. The top-level `bounty` still includes historical claimed amounts: it may remain 30 when nothing is left to spend.

### listdeadpoolentries

Find up to 20 targets from the last 1,000 blocks:

```sh
./factorn-cli listdeadpoolentries 1000 20 false true
```

This returns at most 20 targets found through recent entry heights, allowing announced targets and excluding indexed claimed value. Each summary contains `deadpoolid`, `bounty`, and numeric `entries`/`announcements`. Set `include_claimed=true` for historical results. Set `include_announced=false` to exclude targets with indexed announcements; this does not test whether an announcement is mature. Some historical help calls the response key `total_announcements`; the reviewed implementation returns `announcements`.

Discovery is asynchronous and can retain stale reorg records. Confirm current outputs with `gettxout`, chain membership and the [announcement window](workflow.md#when-can-you-claim); index totals or flags alone cannot establish eligibility.

## Construct and review transactions

These are unexecuted examples for isolated regtest with disposable wallets. Replace addresses, transaction IDs and hex placeholders with your own results. Verify the effective network and a loaded wallet before funding. Keep RPC private and use authorized synthetic data.

### createdeadpoolentry

Create Alice's 10 FACT bounty for the example integer:

```text
./factorn-cli createdeadpoolentry 10 "2192252455996354377305527249074424529483898814464"
./factorn-cli fundrawtransaction "<template_hex>"
```

Construction returns a hex string. Funding returns an object such as `{"hex":"...","fee":0.00001000,"changepos":0}`; this is illustrative, not a fee estimate. Pass its `hex` field to signing:

```text
./factorn-cli signrawtransactionwithwallet "<funded_hex>"
```

A successful signing result has `{"hex":"...","complete":true}`. Stop on errors or `complete=false`. Decode the signed bytes, inspect bounty/change outputs and calculate the input/output fee difference before an authorized send:

```text
./factorn-cli decoderawtransaction "<signed_hex>"
./factorn-cli sendrawtransaction "<reviewed_signed_hex>"
```

### announcedeadpoolclaim

Announce divisor `3` for the same integer, burning 0.01 FACT to bind it to your receiving address. Then follow the same fund/sign/review/send steps:

```text
./factorn-cli announcedeadpoolclaim 0.01 "<payout_address>" "2192252455996354377305527249074424529483898814464" "3"
```

### claimdeadpooltxs

After announcement inclusion and maturity, claim Alice's output using divisor `3`. Replace the transaction ID with hers; this example assumes her bounty output index is `1`. Use the same receiving address as in the announcement:

```text
./factorn-cli claimdeadpooltxs '[{"txid":"<Alice_entry_txid>","vout":1}]' "<same_payout_address>" "3"
```

### claimdeadpoolid

Alternatively, claim all indexed outputs for this integer that remain unspent:

```text
./factorn-cli claimdeadpoolid "da573cca72ae6ae7a832472079535588d13bc2478ba59782a3308210b5691057" "<same_payout_address>" "3"
```

These are alternatives. Both return claim hex with one payout output; decode/review it and send only the chosen transaction. They deduct **10 base units per estimated byte**, with no public `fee_rate` argument. Actual fees/output value must be inspected. Construction does not guarantee maturity, input availability, acceptance or confirmation.

After inclusion, use the receiving wallet's `gettransaction` to inspect payment and `listunspent` for outputs it still holds. For example, the workflow's hypothetical 30 FACT claim with a 0.00002000 fee yields 29.99998000 FACT. An output later spent will disappear from `listunspent`; that does not erase the payment history.

The current Python wrappers skip these review checks, print sensitive commands and select claims unsafely. See [limitations](../README.md#current-limitations). Full schemas, implementation and existing tests are linked in the [knowledge index](../llms.txt).

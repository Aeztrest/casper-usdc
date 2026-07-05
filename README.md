# casper-usdc

A CEP-18 stablecoin reference implementation for [Casper Network](https://casper.network)
with **gasless meta-transfers** — an EIP-3009-style `transfer_with_authorization`
entry point, the same mechanism real USDC uses on EVM chains. Casper has no
native stablecoin and no standard meta-transfer convention for CEP-18 tokens;
this fills both gaps.

## Why gasless meta-transfers matter

Normally, spending a CEP-18 token requires the spender to hold CSPR for gas
and submit their own transaction. With `transfer_with_authorization`, the
token holder instead **signs an off-chain EIP-712 message** (free — no
transaction, no gas) authorizing a specific transfer. Anyone — typically a
facilitator or relayer — can then submit that signed authorization on-chain
and pay the gas themselves. This is what makes per-request HTTP micropayments
(see the companion [`x402-casper`](https://github.com/Aeztrest/x402-casper)
library) practical: the payer never needs CSPR at all.

## What's in the box

- Standard CEP-18: `transfer`, `transfer_from`, `approve`, `balance_of`,
  `allowance`, `total_supply` (thin wrapper around the audited
  `odra_modules` CEP-18 implementation).
- `transfer_with_authorization(from, to, amount, valid_after, valid_before,
  nonce, public_key, signature, sig_scheme)` — verifies an EIP-712
  `TransferWithAuthorization` signature and moves tokens directly from payer
  to payee, no prior `approve` needed. The contract independently re-derives
  the digest and the signer's account hash from `public_key` — it never
  trusts a caller-supplied verdict.
- **Two signature schemes**, selected via `sig_scheme`:
  - `"raw"` — the signer signs the 32-byte EIP-712 digest directly.
  - `"casperMessage"` — for wallets that only expose `signMessage(string)`
    (e.g. the official Casper Wallet): confirmed against live signatures
    that it signs `"Casper Message:\n" + hex(digest)` as ASCII bytes, the
    same domain-separation convention as Ethereum's `personal_sign`.
- Replay protection per `(from, nonce)`, plus a `valid_after`/`valid_before`
  time window — both enforced on-chain.

## Deployed (Casper testnet)

Package hash: `d12df5a1cb028c56a7e1169c84fbdd3f98a23860c1029650e72f2873bfd8240d`
— [view on cspr.live](https://testnet.cspr.live/contract-package/d12df5a1cb028c56a7e1169c84fbdd3f98a23860c1029650e72f2873bfd8240d)

## Build

Requires [Odra](https://odra.dev):

```sh
cargo odra build
```

Produces `wasm/Cep18x402.wasm`.

### Wasm deployability note

Recent Rust toolchains emit WebAssembly bulk-memory instructions by default
for `wasm32-unknown-unknown`, which Casper's execution engine rejects
("Bulk memory operations are not supported"). This repo's
`.cargo/config.toml` pins `target-cpu=mvp` plus explicit feature negations
to keep the output at the MVP WASM baseline Casper expects.

## Test

```sh
cargo test --lib
```

Includes a golden-vector test (`eip712::tests::matches_the_casper_core_golden_vector`)
that pins this contract's EIP-712 hashing byte-for-byte against the
companion `x402-casper` TypeScript library's implementation, so the two
independently re-derive the same digest for the same inputs.

## Origin

Extracted from [Baret](https://github.com/Aeztrest/CasperBaret), a Casper
wallet-level transaction firewall, where this token is used for x402
micropayment settlement. Built for a Casper Network hackathon submission
alongside two companion projects: [`casper-wallet-sdk`](https://github.com/Aeztrest/casper-wallet-sdk)
(a spending-limit smart-wallet vault) and [`x402-casper`](https://github.com/Aeztrest/x402-casper)
(the x402 HTTP micropayment protocol on Casper).

## License

MIT

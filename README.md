# PumpSwap `boost_buy_and_burn` phantom-reserves PoC

Proof of concept for a Cantina bug-bounty finding against the pump.fun program
(bounty `253a4e11-c99c-49e9-83f7-d076d8804475`, Smart Contracts asset group).

## Bug

PumpSwap pools track boost backing in `Pool.virtual_quote_reserves`. Per the
program's own docs (`NEGATIVE_VIRTUAL_QUOTE_RESERVES.md`):

```
virtual      = boost_accounted - protocol_fees - creator_fees
quote_vault  = real + protocol_fees + creator_fees
effective    = quote_vault + virtual        (all pricing uses effective)
```

`boost_buy_and_burn` spends quote from the boost vault into the pool quote
vault and burns the purchased base tokens — but it never decrements
`virtual_quote_reserves`. The spent amount is counted twice (real vault
balance + phantom virtual), so after burns totalling `B`, effective reserves
exceed real backing (`quote_vault + boost_vault`) by exactly `B`. Sells and
LP withdrawals priced on effective reserves extract the phantom.

## Run

```
cd harness
npm install
node poc_boost_phantom.js
```

The harness loads the deployed **devnet** program binaries (in `programs/`)
into solana-bankrun and drives the full flow locally: enable boost, create +
complete a coin, `migrate_v2` with boost accounts, attacker buys 10 SOL of
base, boost authority burns 2 SOL four times, attacker sells.

Expected output (key lines):

```
[3] after 4 burns (8 SOL): quoteVault=118904095276 boostVault=9584505288 virtual=17564614685 fees=19890603
    BUG: virtual should be boostVault-fees=9564614685; phantom=8000000000
    effective=136468709961 backing=128488600564 overcount=7980109397
[4] attacker sold all base: received=11108936752 (spent 10,000,000,000)
    gross payout at actual (phantom) reserves=11170373809
    gross payout at fair (backing) reserves=10515549780
    phantom skim extracted=654824029 lamports
```

## Binaries

Devnet program dumps (`solana program dump <id> -u devnet`), sha256:

```
bcee35d3eeb158090dd08764a8c5c03a2852c3cee553a0ce61dd5482469a5ec7  pump.devnet.so        (6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P)
446db24678fa22700d8eda86c48ba361b325a084e319c0c66f780c953520b317  pump_fees.devnet.so   (pfeeUxB6jkeY1Hxd7CsFCAjcbHA9rWtchMGdZ6VojVZ)
494d2257ed4a9a2bc3eb210b22cdb5058d77e17f1ba5095b636e96c86b1fd4ef  pump_amm.devnet.so    (pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA)
```

IDLs in `docs/idl/` are from github.com/pump-fun/pump-public-docs.

## Notes

- Testing was local only (bankrun) against devnet binaries, per the bounty's
  devnet scope. No mainnet interaction beyond read-only RPC state checks.
- Production state at discovery (6 Dec 2026): `boost_enabled = 1` on devnet
  and mainnet, but no pool yet carries boost-sized virtual reserves, so
  exposure begins when boost allocations/burns run. The accounting defect is
  unconditional in the in-scope devnet code.
- Remediation: in `boost_buy_and_burn`, decrement
  `pool.virtual_quote_reserves` by `quote_amount_in`.

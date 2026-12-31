
### On-chain Scope values read

- Scope account `3NJY...` length 28,712; read at slot range 488,077,977–488,078,012 (network slot at read 488,079,749). Entry indices and values:
  - Entry **416** (root): price **339,548,162** exp 8 = **$3.39548162**, slot 488,077,977, timestamp **1798695098**.
  - Entry **501** (TWAP): price **339,833,689** exp 8 = **$3.39833689**, slot 488,077,979, timestamp **1798695098**.
  - Entry **124** (JupiterLpFetch): price **339,323,110,310,181,389** exp 17 = **$3.39323110**, slot 488,077,831, timestamp **1798695067**.
  - Entry **494** (PythLazer JLP/USD): price **339,548,162** exp 8 = **$3.39548162**, timestamp **1798695098**.
  - Entry **496** (PythLazer JLP.RR/USD): price **339,456,203** exp 8 = **$3.39456203**, timestamp **1798695098**.
  - Entry 379 is the Chainlink JLP/USD source; it is non-manipulable and is included in the min/max divergence check. The three decoded values are within 0.066% of each other (min 3.3932311, max 3.39548162 from sources 124/494), well inside the 500 bps (5%) bound.

### MostRecentOf manipulation check

- The only potentially manipulable source is **entry 124** (`JupiterLpFetch`, Staked JLP LP fetch). It is **31 seconds older** than the freshest sources 494/496 (timestamps 1798695067 vs 1798695098). Because `most_recent_of.rs` line 106 uses a strict `>` comparison, an older source cannot win while a fresher source exists. Entry 379 is Chainlink and not manipulable. So **no manipulable source wins MostRecentOf**.
- Even if the attacker could make entry 124 the newest, all four sources must be within **500 bps** of each other (line 111/134). A manipulated source can move the root price by at most 5% above the other reference sources; newer PythLazer entries would be pulled up if the attacker moves them too, but they are separate feeds and not attacker-controlled.
- After Scope accepts entry 416, KLEND still checks its price against the TWAP entry 501 in `check_twap_in_tolerance` (10% bound) and enforces price age <=250 s / TWAP age <=300 s.

### Attack math

- LTV = 84%. Required oracle inflation to break even against true collateral value: `1/0.84 - 1 = 19.047619%`.
- Maximum inflation allowed by `MostRecentOf` max divergence: **5%**. At +5%, max borrow = `0.84 * 1.05 = 0.882` of true value; net loss = **11.8%** of collateral before fees/slippage.
- KLEND's independent 10% TWAP tolerance does not loosen the 5% Scope bound; the binding bound is 5%. Even at the 10% TWAP limit, `0.84 * 1.10 = 0.924 < 1`, still net negative.
- Conclusion: **blocked by `MostRecentOf` 500 bps max divergence + freshest-source rule + KLEND TWAP bound**. No net-positive path to $1.

### Fork limitation

**A Solana fork test was not possible on this VM** for 2d as well: `solana`, `solana-test-validator`, `surfpool`, `anchor`, and `cargo` are not installed. No Solana transaction was sent; all values are mainnet account reads at the slots above.

---

## Round 2 conclusion and top candidate

- **No proven exploit / no net-positive path in 2a–2d.**
- **Closest remaining candidate (dead): Morpho mF-ONE/USDC** — market `0xef2c308b5abecf5c8750a1aa82b47c558005feb7a03f4f8e1ad682d71ac8d0ba`, oracle `0x0cB1928EcA8783F05a07D9Ae2AfB33f38BFBEb78`, underlying feed `0x8D51DBC85cEef637c97D02bdaAbb5E274850e68C`, chain Ethereum. It has the highest LTV (91.5%) and the lowest break-even inflation: **+9.28962%** (`1/0.915 - 1`). Exact attack math: deposit collateral true value `C`; with zero oracle move borrow `0.915*C` (net loss 8.5% of `C`); at +9.28962% borrow reaches `1.000*C` before fees/gas, not $1 profit; available liquidity caps total drain at `$1,890,608.47`. The feed is a manual 8-decimal feed behind a 7.7% discount wrapper; `setRoundData` / `setRoundDataSafe` are role-gated and both reverted on the local fork (`WMAC: hasnt role`), with attacker `hasRole = false`. No AMM/vault read, so flash liquidity cannot move it.
- **Other three:** Jupiter PST is blocked by internal Huma accounting + 0.1388% conservative buffer + 14.94% required inflation; Morpho PST/PYUSD and PRIME/PYUSD are blocked by OCR2/EAC owner and transmitter role checks + 16.28% required inflation; Loopscale USD.INFRA is blocked by DAWN Beam off-chain NAV / updater signature + LTV <=97%; Kamino JLP is blocked by `MostRecentOf` 500 bps max divergence + freshest-source rule + 19.05% required inflation.

## What is needed from Amirmohammad

1. **Solana fork environment** if he wants local fork execution for Loopscale, Jupiter PST, or Kamino JLP: install `solana-test-validator` with `surfpool`/`anchor` (currently missing on this VM), or provide a Solana fork RPC endpoint that supports `setAccount`/`setProgram`/`airdrop` locally. The exact account reads and source/math above stand without it; only the local mutation test could not run.
2. **Loopscale/Beam IDL or verified program source** for the Loan account and Beam `Write Price Entry` instruction, to confirm the observed updater authority check at the instruction level (on-chain account layout already decoded and matched for 50/53 loans).
3. Nothing else is needed for the Ethereum items 2c; the Anvil fork test and source line review are complete at block 26,748,159.

## Round 2 files produced

- `round2-progress.md` — per-item state, fork results, GitHub push status/commit.
- `round2_loopscale_loans.json` — 53 USD.INFRA loan accounts, debt, Beam collateral values, LTV params.
- `js/dawn_beam_account.bin` — raw 76,656-byte DAWN Beam account (60 price nodes).
- `adapters/loopscale_dawn_pr2.diff` — Beam price-node layout references.
- Solana/Ethereum read outputs are in `js/jup_accounts_oracle.json`, `js/jup_accounts_vaults.json`, `js/kamino_reserves.json`, and the verified source bundles `feed_src_eth_PST_agg.json`, `feed_src_eth_PRIME_agg.json`, `feed_src_eth_mFONE_feed.json`.

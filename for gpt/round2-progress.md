# Round 2 progress — fork tests and GitHub push

Started: 2026-12-31; completed: 2026-12-31.
Workspace: `/workspace/chats/4a8b2987d427d7cdd8ccd885` (no `.git` inside `native-token-collateral-screen`; no remote and `gh` missing → GitHub App integration used).

## Item 1 — Push report to GitHub `Amiru013/defi-research-files`, folder `for gpt`

- Status: **DONE — pushed in 6 consecutive parts** (folder did not exist before; now `for gpt/`).
- Reason for parts: the GitHub App content tool takes file content inline, and a single 76,815-byte file exceeded the assistant tool-call output limit. The 6 parts concatenate byte-for-byte to the workspace `native-token-collateral-screen/report.md` (638 lines, 76,815 bytes); part sizes sum to 76,815.
- Files and commits (branch `main`):
  - `for gpt/native-token-collateral-screen-report-part1.md` (13,588 bytes) — commit `05cf4c95c9b77403909aff8946801cdf5f9c1954`
  - `for gpt/native-token-collateral-screen-report-part2.md` (13,245 bytes) — commit `bcd8fd1d2f60291184a66d02c6dd1221c22bf7bd`
  - `for gpt/native-token-collateral-screen-report-part3.md` (16,658 bytes) — commit `92ed05ea55ba3a26b5dfd4290a670704cd203844`
  - `for gpt/native-token-collateral-screen-report-part4.md` (13,335 bytes) — commit `1ee4c3d4b5697496be31bf9b68dca8eb1409055a`
  - `for gpt/native-token-collateral-screen-report-part5.md` (14,155 bytes) — commit `dd80b5b0cea00d499b0d3125904ba7784cb97d2a`
  - `for gpt/native-token-collateral-screen-report-part6.md` (5,834 bytes) — commit `465afb29aaa9b7ca3f5ee7ba5ed10c89f3033aa5`
  - `for gpt/native-token-collateral-screen-report.md` — index/manifest with links to all 6 parts.
  - `for gpt/round2-progress.md` — this progress file.
- Full workspace report remains a single file: `native-token-collateral-screen/report.md` (638 lines).
- Push failures: none; all commits returned success. No token/remote was available in the workspace, so the GitHub app tool was used (account `Amiru013` / `github_divers-heaume`).
- Part commits: https://github.com/Amiru013/defi-research-files/commit/05cf4c95c9b77403909aff8946801cdf5f9c1954 , https://github.com/Amiru013/defi-research-files/commit/bcd8fd1d2f60291184a66d02c6dd1221c22bf7bd , https://github.com/Amiru013/defi-research-files/commit/92ed05ea55ba3a26b5dfd4290a670704cd203844 , https://github.com/Amiru013/defi-research-files/commit/1ee4c3d4b5697496be31bf9b68dca8eb1409055a , https://github.com/Amiru013/defi-research-files/commit/dd80b5b0cea00d499b0d3125904ba7784cb97d2a , https://github.com/Amiru013/defi-research-files/commit/465afb29aaa9b7ca3f5ee7ba5ed10c89f3033aa5

## Item 2a — Loopscale USD.INFRA (Solana)

- Status: **DONE (no local Solana fork possible; exact mainnet account reads + decode).**
- Program `1oopBoJG58DgkUVKkEzKgyG9dvRmpgeEm1AVjoHkF78`; BEAM `beamVVkNmKeXcuZ6zLpC9eM5YgVyAn4Z9xdPrz3gCW2`; mint `dawn7ZUF7h7anFuEsDdAU1Y3HYwikwqNMAENZsQJdNL`; TVL ~$6.48M. `dawn7...` is debt/principal mint, not collateral.
- 4,699 Loan accounts (len 1,658); 53 USD.INFRA loans; total debt $3,852,937.509766; 50 matched to DAWN Beam, debt $3,852,829.999075, collateral $8,772,119.52, weighted LTV 43.92%, max actual 81.11427% (`FnxF9b9...`, debt $8.111427 / coll $10); 3 unmatched $107.510691 against sUSD.infra mint. Per-deal LTV params <=97%, 0 violations. Beam account `H84M3es89eLfGRDhUFxo7xgTQmhzAx4h2oBexU7WNiGN` has 60 price nodes ($10–$1,358,358.88), authority `BBEPbsJAM5ecjXEKzcSK7XNdJ4JfEkiauJRgRcybQeoA`; latest price write tx signed by Beam updater `Beam5Aw...` (sig `5t2XnP58...`), not permissionless.
- Blocking reason: off-chain DAWN private-credit NAV, Beam updater-gated; no DEX/AMM spot price; LTV <100%.
- Fork limitation: `solana`, `solana-test-validator`, `surfpool`, `anchor`, `cargo` missing; no local Solana fork. No Solana tx sent.

## Item 2b — Jupiter PST (Solana)

- Status: **DONE (no local Solana fork possible; exact mainnet account reads).**
- PstPool `iFgP2EbzHUZzMjqbjaagJQ8zmn6as3Hw95aVUKm67od` owned Huma `HumaXepHnjaRCpjYTokxY4UtaJcmx41prQ8cxGmFC5fn`; assets $437,140,687.544891; PST supply 377,513,894.216869; price $1.1579459570665984; PST mint `59obFNBzyTBGowrkif5uK7ojS58vsuWz3ZCvg6tfZAGw`.
- Vaults 45/61/91/96; LTV 87%, LT 90% (max LML 92% vault 96). Vault 96 DexPeg config `8pNZcokcmjdPhm2ZcBzgZ6rJGxgfwECxe1yHsoKBYkHR`; `peg_buffer_percent = 1388` = **0.1388%**, NOT 13.88% (scale 1e6 = 100%). Fluid source scales debt reserves by `(1e6+1388)/1e6 = 1.001388`, conservative.
- Attack math: required collateral inflation `1/0.87 - 1 = 14.9425%`; actual buffer max borrow `0.87/1.001388 = 0.868794 × C`; even impossible favorable direction 0.871209 × C < 1. Direct USDC donation does not update Huma internal `assets`. Dead. No Solana validator installed; no Solana tx sent.

## Item 2c — Morpho PST/PYUSD, PRIME/PYUSD, mF-ONE/USDC (Ethereum)

- Status: **DONE — source line review + Anvil local fork test at block 26,748,159.**
- Fork: `anvil --fork-url https://ethereum-rpc.publicnode.com --fork-block-number 26748159 --port 8545`; local `cast block-number` = 26748159; no live tx.
- PST/PYUSD market `0xb4977179610abfecfc8b76255a002c16b33f46d077beb86e5911e1fe9ee6e512`, oracle `0x39228D120B999E6F6918df162ceF928BEB954448`, LLTV 86%, supply $71,788,141.437850, borrow $63,385,542.001382, available $8,402,599.436468, price 1.1577564516e36; feed answer 1,157,934 (6dp), updatedAt 1798691519; OCR2 aggregator `0x7842fe224A835f5587ac33d321Cb054A7dd65c98`, owner `0x21f73D42Eb58Ba49dDB685dc29D3bF5c0f0373CA`; EAC proxy `0x4BE50bE32dB1510240d542f77c5B36Ca0D0965E6`.
- PRIME/PYUSD market `0x41c41d0c9aadbf4751f5ee215ed5a16954a4b34e1b70fca5393d4b08858fa3fa`, oracle `0x335e5718bC20028d5e357473a3736C187Ca6b07e`, LLTV 86%, supply $64,254,727.548488, borrow $56,273,702.258801, available $7,981,025.289687, price 1.0794452706e36; feed answer 1,079,360,480,180,131,948 (18dp), updatedAt 1798681823; OCR2 aggregator `0x48F9A46BA852B5c22D4153D0534397B59AbfdeF5`.
- mF-ONE/USDC market `0xef2c308b5abecf5c8750a1aa82b47c558005feb7a03f4f8e1ad682d71ac8d0ba`, oracle `0x0cB1928EcA8783F05a07D9Ae2AfB33f38BFBEb78`, LLTV 91.5%, supply $17,355,225.360626, borrow $15,464,616.888105, available $1,890,608.472521, price 1.05896945e24; wrapper `0x4386307a07C4de7Ba11B4F4ec3e1f37BBE95dC99` (7.7% discount), underlying `0x8D51DBC85cEef637c97D02bdaAbb5E274850e68C` (impl `0x7cc057c382dea2d1d590386db13655f6ec8a65b4`), answer 114,731,251, updatedAt 1798647887, maxAnswerDeviation 0.4%.
- Source lines: `MorphoChainlinkOracleV2.sol` `price()` 144–149; `ChainlinkDataFeedLib.getPrice` 20–27 (`latestRoundData` 23); EAC proxy `latestRoundData` 199, `setController` 33/35; `AggregatorProxy.proposeAggregator` 354/356, `confirmAggregator` 368/370; OCR2 `setConfig` 204/214, `requestNewRound` 513/514, `transmit` 633, stale 657, unauthorized transmitter 659, latestRoundData 962; `AccessControlledOCR2Aggregator.latestRoundData` 139/143; mF-ONE `setRoundDataSafe` 109–125, `setRoundData` 131, `onlyAggregatorAdmin` 68–69, `_onlyRole` WithMidasAccessControl 62–64, `feedAdminRole` MFOneCustomAggregatorFeed 26; wrapper `latestRoundData` 44–60, `_calculateDiscountedAnswer` 119–130.
- Fork results from attacker `0x000000000000000000000000000000000000bEEF`: `requestNewRound` reverts `Only owner&requester can call`; `setConfig` reverts `Only callable by owner`; EAC `proposeAggregator`/`setController` revert `Only callable by owner`; mF-ONE `setRoundData` reverts `WMAC: hasnt role`; `setRoundDataSafe(120000000)` reverts `CA: !deviation`; `setRoundDataSafe(115000000)` reverts `WMAC: hasnt role`; `hasRole(role, attacker) = false`. Prices unchanged after attempts.
- Attack math: required inflation 16.2791% PST, 16.2791% PRIME, 9.28962% mF-ONE (`1/LLTV - 1`). No AMM/vault read; all write paths role-gated. Dead.

## Item 2d — Kamino JLP (Solana)

- Status: **DONE (no local Solana fork possible; exact mainnet account reads + source review).**
- Lending market `DxXdAyU3kCjnyggvHmY5nAwg5cRbbmdyX3npfDMjjMek`; reserve `DdTmCCjv7zHRD1hJv3E8bpnSEQBzdKkzB1j9ApXX5QoP`; JLP mint `27G8MtK7VtTcCHkpASjSDdkWWYfoqT6ggEuKidVJidD4`; LTV 84%, LT 85%; Scope feed `3NJYftD5sjVfxSnUdZ1wVML8f3aC6mp1CXCL6L7TnU8C`.
- Root entry 416 `MostRecentOf` sources [124 JupiterLpFetch, 379 Chainlink, 494 PythLazer JLP/USD, 496 PythLazer JLP.RR/USD], `max_divergence_bps=500`, `sources_max_age_s=7200`. Entry 124 JLP fetch $3.39323110 ts 1798695067 (31s older); root 416 339,548,162 exp8 = $3.39548162 ts 1798695098; 494 = $3.39548162 ts 1798695098; 496 = $3.39456203 ts 1798695098; TWAP entry 501 = $3.39833689. Spread among decoded sources 0.066%, inside 5%.
- `most_recent_of.rs`: `get_price` 37, `get_most_recent_price_from_sources` 59, age error 94–103, strict `>` winner 106, divergence 111/121/134. KLEND `checks.rs`: `check_price_age` 113/120, `is_within_tolerance` 128–137, `check_twap_in_tolerance` 139–153 (maxTwapDivergenceBps 1000 = 10%).
- Only manipulable source 124 is older, cannot win strict `>`; 5% maxdiv caps any push; max borrow `0.84*1.05=0.882 C`, required 19.047619%, net loss 11.8%. Dead. No Solana validator installed; no Solana tx sent.

## Final

- All items 2a–2d **DONE**; report **DONE**; GitHub push **DONE in 6 parts + index/progress**.
- Foundry v1.11.0 at `~/.foundry/bin`; Anvil stopped after 2c.
- Still needed from Amirmohammad: (1) Solana fork environment if local fork execution is required for 2a/2b/2d (exact reads/math complete without it); (2) Loopscale/Beam IDL or verified source for Loan account and Beam `Write Price Entry`; (3) nothing else for 2c.

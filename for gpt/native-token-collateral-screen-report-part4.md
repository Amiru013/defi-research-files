
# Round 2 — Fork / account-level verification (2026-12-31)

Rules applied: local fork or chain reads only, no live transactions; attacker is an unprivileged outside account; privileged role or manual oracle override does not count as an exploit. Ethereum fork block: **26,748,159** (Anvil local fork). Solana reads are account reads on mainnet (slot shown per item); no local Solana fork was possible.

## Corrections to Round 1

1. **Jupiter PST `peg_buffer_percent = 1388` is 0.1388%, not 13.88%.** Scale is `1e6 = 100%` (`1e4 = 1%`). Fluid source `reservesFromLiquidityPeg.sol` scales debt reserves by `(1e6 + 1388) / 1e6 = 1.001388`, i.e. **+0.1388%**, which raises debt value conservatively. The Round 1 "+1.02% gross edge" path is removed: at 87% LTV maximum borrow is `0.87 / 1.001388 = 0.86879` of true collateral value, a net loss.
2. **Loopscale `dawn7ZUF7h7anFuEsDdAU1Y3HYwikwqNMAENZsQJdNL` is the USD.INFRA debt/principal mint, not the collateral.** Loan collateral is DAWN private-credit deal NFTs, priced in the DAWN Beam account `H84M3es89eLfGRDhUFxo7xgTQmhzAx4h2oBexU7WNiGN` (owner `beamVVkNmKeXcuZ6zLpC9eM5YgVyAn4Z9xdPrz3gCW2`).
3. **Updated Morpho liquidity at block 26,748,159:** mF-ONE/USDC available `$1,890,608.472521` (not `$1.61M`), PST/PYUSD `$8,402,599.436468`, PRIME/PYUSD `$7,981,025.289687`.

## Round 2 verdict summary

| Item | Chain / test | Verdict | Exact blocking reason |
|---|---|---|---|
| 2a Loopscale USD.INFRA | Solana; account decode only (no local fork) | **Dead** | Collateral is a DAWN deal NFT priced by Beam account `H84M...` at an off-chain private-credit NAV; price updates are signed by the Beam updater (`Beam5Aw...`), not permissionless. 50/53 USD.INFRA loans matched, weighted LTV 43.92%, max actual LTV 81.11427%; per-deal LTV params <=97% and no violation. No DEX/AMM price to push. |
| 2b Jupiter PST | Solana; account decode only (no local fork) | **Dead** | PstPool NAV is Huma internal accounting; direct USDC donation does not update `assets`. Buffer is 0.1388% and conservative. Required collateral inflation is 14.9425% (`1/0.87 - 1`); max borrow with buffer is 0.86879x true value. |
| 2c Morpho PST/PYUSD, PRIME/PYUSD, mF-ONE/USDC | Ethereum Anvil fork at block 26,748,159 | **Dead** | Adapters are `MorphoChainlinkOracleV2` reading Chainlink/OCR2 or a role-gated manual feed. All write/role paths revert on fork. Required inflation: 16.279% / 16.279% / 9.290%; no attacker path to move the feeds. |
| 2d Kamino JLP | Solana; account decode only (no local fork) | **Dead** | Scope `MostRecentOf` requires all 4 sources within 500 bps and 7200 s; the only manipulable source (JupiterLpFetch, entry 124) is older than the freshest sources and still capped by 5%. Max +5% gives `0.84 * 1.05 = 0.882` of true value; required +19.048%. KLEND also applies an independent 10% price-vs-TWAP check. |

**Overall: no live, net-positive path was found for any of 2a–2d.** No outside attacker can obtain at least $1 net with zero initial capital and no privileged role.

---

## 2a. Loopscale USD.INFRA (Solana)

### Contracts and accounts

- Chain: **Solana mainnet**.
- Lending program: `1oopBoJG58DgkUVKkEzKgyG9dvRmpgeEm1AVjoHkF78`.
- BEAM oracle program: `beamVVkNmKeXcuZ6zLpC9eM5YgVyAn4Z9xdPrz3gCW2`.
- USD.INFRA mint (debt/principal asset): `dawn7ZUF7h7anFuEsDdAU1Y3HYwikwqNMAENZsQJdNL`.
- DAWN Beam account: `H84M3es89eLfGRDhUFxo7xgTQmhzAx4h2oBexU7WNiGN`, owner `beamVVkNmKeXcuZ6zLpC9eM5YgVyAn4Z9xdPrz3gCW2`, length 76,656 bytes.
- TVL from discovery: ~$6.48M. USD.INFRA is not in the public Loopscale asset-parameter table in `loopscale_assets.md`; it is a DAWN private-credit deal market.

### Account layout decode

Program source/IDL for the deployed Loan layout is not available in the workspace; the DefiLlama adapter copy in `adapters/loopscale.js` is only a partial IDL (Loan discriminator at line 10; `Loan` struct at lines 17–30; `Ledger` at line 41; `CollateralData` at line 90) and does not cover the deployed 1,658-byte Loan accounts. The deployed layout was decoded directly:

- `getProgramAccounts` with Loan discriminator `14c34675a5e3b601` returned **4,699 Loan accounts**, all length **1,658** (1,334 bytes per the adapter plus 324 trailing bytes not in the adapter IDL).
- Loan status at offset 8; borrower at offset 10..42; ledger slot `k` starts at `59 + 182*k`; collateral slot `k` starts at `969 + 73*k`.
- Ledger `principal_mint` and collateral mints were matched against the USD.INFRA mint and the Beam price map to validate the offsets.
- `MarketInformation` per-deal entries have stride 128 bytes: collateral mint at entry+0, Beam oracle account at entry+64, `ltv` u32 at entry+104, `lqt` u32 at entry+108; scale is `1e6`.
- DAWN Beam account `H84M...`: version 1 at offset 8; header pubkey/authority `BBEPbsJAM5ecjXEKzcSK7XNdJ4JfEkiauJRgRcybQeoA` at offset 9..41; currency `"USD     "` at 41..49; tree root at 88; 60 price nodes at `120 + (index-1)*152`; each node's mint at node+16..48 and 18-decimal u192 spot price at node+48..72. Adapter diff references: `adapters/loopscale_dawn_pr2.diff` lines 10–13 (`BEAM_PROGRAM`, `PRICE_NODES_OFFSET = 120`, `PRICE_NODE_SIZE = 152`) and line 39 (BeamPricingData u192 spot price). Beam account raw bytes saved as `js/dawn_beam_account.bin`.

### On-chain numbers (53 USD.INFRA loans; from `round2_loopscale_loans.json`)

- Loans with USD.INFRA principal mint `dawn7...`: **53**.
- Total USD.INFRA debt: **$3,852,937.509766**.
- Matched to DAWN Beam pricing: **50 loans**, total debt **$3,852,829.999075**, total DAWN collateral value **$8,772,119.52**, weighted actual LTV **43.92%**.
- Max actual LTV: **81.11427%** on loan `FnxF9b9qq9SrFKpUEqkhTzY1agReyHTkHeL6rcVPTv1x` (debt $8.111427; collateral $10.00, mint `3Akwk2ugiUW2mZtfM3h3C5PhELz8tKp2rgSkxn4QcqdR`). Next: 66.67% (`HsdE656r...`, debt $8, coll $12), 66.52% (`4o8rNFb...`, debt $191,164.05, coll $287,363.00), 65.85%.
- 3 unmatched loans total debt **$107.510691** against collateral mint `GvEMgNT6GKiYTvg7TskDio6RKzQdCuhwmH55tVCLaJTe` (sUSD.infra), not a DAWN Beam mint: `565sMt5...` $32.00, `ACEJGqD...` $30.00, `DXrhJjY...` $45.510691.
- All 50 matched loans satisfy `actual_ltv <= ltv_param` (0 violations). Per-deal LTV params range from 39% to 73.25% for normal loans; the largest LTV params (up to 97%) are on dust loans `Fnx...` / `Hsd...`. Example large loan `12GJb5...` has entry LTV 42.5% and LQT 47.5%.
- Strategy `MarketInformation` accounts read for USD.INFRA: `6TBbDMm1uoVbxVrcs8bWnmoyuks4wzHNyQqX3GaEFcgB` (strategy `836SQM...`, active loans 48, token balance 4,954,408.056301, current deployed 3,852,813.887648), `ArrDMTnfLj5mZnKGyjW1Y1xZ9QzZARRn2W8XS91vC6Z4` (strategy `Hca...`), `2n8RnH1MmBxQxPB7NZFaqFzuZkC4A29KUp7Lok5XJT8X` (strategy `2DEY...`).
- Beam deal prices observed: 60 nodes, range **$10 to $1,358,358.88** per deal NFT.

### Who can write the Beam price?

- Latest observed `Write Price Entry` transaction: signature `5t2XnP58gLGp5UnRpFtiXj3jCePj17WMYzUVCzL7HZYGK5GGiUZBoQteXkMnMhDRpW2hLRXLxXH15feRE2Z97eoz` (blockTime 1798694605).
- Signers/accounts include `Beam5AwtxD1y2jEpgxdGgsaaKGMfkf1XbMCtW4oopLy9`, fee payer `4jHcKHTfb7XN6HaFTczERYRi7HRcHFaRT9ncgbJm8dZY`, Beam account `H84M...`, program `BMaWekCw4Zf5hUXgV8edwEuB4ktqtmrLfSyVDi9482t7` (`beamVV...`-family Beam program), and the instructions sysvar. The update is sent by the Beam service signer, not by an arbitrary caller.
- No permissionless price-write instruction was found in the decoded account layout; the Beam account records an authority pubkey and the observed update requires the Beam service signature. Therefore an outside attacker cannot set the DAWN deal price or the LTV parameter.

### Attack math

If an attacker could buy/lock a DAWN deal NFT at its Beam value `C` and borrow against it at parameter `LTV`, the maximum borrow is `LTV * C`. With the maximum parameter seen (97%, dust loans), the attacker still locks $C to borrow at most $0.97C and loses at least 3% of principal; at the normal 73.25% maximum the loss is 26.75%; at 42.5% the loss is 57.5%. Break-even oracle inflation would be `1/LTV - 1` = 3.09% at 97%, 36.52% at 73.25%, 135.29% at 42.5%. No attacker-controlled oracle path exists to produce that inflation, and DAWN deal NFTs have no DEX pool. Even the $1 target is impossible: the cheapest profitable route would require mispricing a deal above its recorded NAV, which requires the Beam updater key.

### Fork limitation

**A Solana fork test was not possible on this VM.** `solana`, `solana-test-validator`, `surfpool`, `anchor`, and `cargo` are not installed (all commands returned "missing"/not found); there is no local Solana validator/fork RPC to mutate accounts or simulate flash liquidity. All numbers above are exact mainnet account reads (`getProgramAccounts` / `getAccountInfo`) at the slots in the read; no Solana transaction was sent.
---

## 2b. Jupiter PST (Solana)

### Contracts and accounts

- Chain: **Solana mainnet**.
- Lending program: `jup3YeL8QhtSx1e253b2FDvsMNC87fDrgQZivbrndc9`.
- Vaults: `FAKzx2ZQrFdZ6Au1ma5nHq6QxnsYoTB4W5ZBj3bAhseK` (vault 45, borrow USDC); `Bn2wHuEvAw7CyT8Xpi4a1VPtGJy6kT6iHHhDCPxUurg8` (vault 61, borrow JupUSD); `5ECnwJCg93EfmejR9TDt7HiABzYMq6wNonrJgj6AM1Ye` (vault 91, debt token `DQfkVMGvZzqdq5jwoCRAyD26rJEioPM6kRGjC7BYts5P`); `2zmj1q9WH4bc2gEtg2K3SkKZhm8rH8BUpjck4AhnEge6` (vault 96, debt token `FfEJYz4hLLFe4KyNyKYCjvfhMfbtpLH3CXpcPe8nhmfy`).
- PST mint: `59obFNBzyTBGowrkif5uK7ojS58vsuWz3ZCvg6tfZAGw`, 6 decimals.
- PstPool account: `iFgP2EbzHUZzMjqbjaagJQ8zmn6as3Hw95aVUKm67od`, owned by Huma program `HumaXepHnjaRCpjYTokxY4UtaJcmx41prQ8cxGmFC5fn`, length 3,243 bytes.
- Oracle accounts: `77CkEgRne9jtzGrWVspETXhK3DumNMpJpbN8aP9okLX4` (vaults 45/61), `CJ9MioCV69RD4kaZ566hmpHBCWm6YSmSDRyhUSwQsaPx` (vault 96), `6cYKjpyZyEAS7BjZ574wjCFaBfoXFZeofdAFmdaqADCi` (vault 91).
- PST vault LTV: **87%**; LT 90% (max LML 92% on vault 96).
- Vault 96 DexPegOracleConfig: `8pNZcokcmjdPhm2ZcBzgZ6rJGxgfwECxe1yHsoKBYkHR`; DEX pool `FfEJYz4hLLFe4KyNyKYCjvfhMfbtpLH3CXpcPe8nhmfy` (token0 USDC, token1 USDT, 6/6 decimals, `is_smart_debt_enabled = 1`, total borrow shares 1,499,970,417,427,708, total supply shares 0, center price 1e15, stored price 1.000971239e15).
- DEX TokenReserves: USDC `94vK...` total borrow with interest 234,620,358,502,568 units6 = **$234,620,358.502568**; USDT `Enao...` 11,691,065,960,112 units6 = **$11,691,065.960112**; total debt reserves **$246,311,424.462680**. UserBorrowPositions: `4NB8...` USDC 2,361,917,339,456 units6; `37PK...` USDT 510,149,274,796 units6.

### PstPool state and PST price

- PstPool status 1; mode 0 (Classic); assets = **437,140,687,544,891 units6 = $437,140,687.544891**; PST supply = **377,513,894.216869**; implied PST price = **$1.1579459570665984**.
- Huma `MODE_STATE_SIZE = 216`; Classic mode config account `3FhoMDyKzQqxtGxnz9DfysfoGQKvgDnSFjoDGgguDCQN` target APY 800 bps, periodic APY ~769.6104 bps.
- Huma accounting is internal: PstPool price is USD value of pool assets divided by PST supply; a direct USDC donation does not update the internal `assets` counter. Therefore flash-donating USDC into the pool does not raise the PstPool oracle price.
- Oracle-side observed debt-peg buffer: `peg_buffer_percent = 1388` = **0.1388%** (scale 1e6 = 100%), in DexPegOracleConfig `8pNZ...`. It is applied on the debt side, raising debt value by 0.1388% (conservative), not lowering it.

### Attack math

- With 87% LTV, an attacker who deposits PST worth `C` can borrow at most `0.87 * C` at the true price. To reach $1 net on collateral they must inflate oracle collateral value by at least `1/0.87 - 1 = 14.9425287%`.
- Even under the impossible assumption that the debt buffer moved capacity in the attacker's favor by its full 0.1388%, max borrow would be `0.87 / (1 - 0.001388) = 0.871209 * C`, still below 1; net loss is at least 12.88% of collateral before fees.
- The actual buffer direction is worse for the attacker: `0.87 / 1.001388 = 0.868794 * C`.
- PstPool assets cannot be inflated by a direct donation because Huma does not count donated tokens as `assets`; the PST mint price is derived from internal assets / supply. No AMM spot price is read by the PstPool source. There is no attacker path to the 14.9425% oracle inflation, and no debt-peg move can overcome the 13%+ shortfall.

### Fork limitation

**A Solana fork test was not possible on this VM** for the same reason as 2a: no `solana-test-validator` / `surfpool` / `anchor` / `cargo` installed. PstPool and Huma program source is not in the workspace; the IDL/account dump is in `js/jup_accounts_oracle.json` and `js/jup_accounts_vaults.json`. All values above are mainnet account reads; no Solana transaction was sent.

---

## 2c. Morpho PST/PYUSD, PRIME/PYUSD, mF-ONE/USDC (Ethereum)

### Fork setup and block

- Chain: **Ethereum mainnet**; Morpho Blue `0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb`.
- Local Anvil fork: `anvil --fork-url https://ethereum-rpc.publicnode.com --fork-block-number 26748159 --port 8545`; local `cast block-number` = **26748159**.
- Attacker account used only for `eth_call` role/revert checks: `0x000000000000000000000000000000000000bEEF` (no role, no balance needed for `eth_call`).
- No live transaction was sent to mainnet; all write attempts were local `eth_call` simulations against the fork.

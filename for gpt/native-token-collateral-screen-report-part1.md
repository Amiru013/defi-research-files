# Native / Obscure-Token Collateral Oracle Screen — Report

Date: 2026-12-30  
Scope: all 111 lending protocols in `lending_ge_1m.md` (TVL >= $1M), cross-checked with `markets_clean.csv`. Aave is excluded per request. DeFiLlama was used only as a discovery list; every address, price, LTV and balance below was read from chain or verified source.

## Bottom line

**No live, outside-attacker oracle manipulation path was proven.** All high-TVL own-token and obscure-token markets that were decoded use a feed that an unprivileged attacker cannot move (Chainlink/Pyth/RedStone/OCR2/off-chain NAV/admin policy), or a Scope feed clamped by `CappedFloored` / `MostRecentOf` with a 5–10% divergence bound and LTV < 100%. This includes Cooler Loans ($157.6M, gOHM collateral): its LTV oracle is an admin-set, AMM-independent custom policy oracle, not a manipulable market price.

There are **4 residual candidates worth a fork test**, ranked below. Each has a real structural question, not a confirmed exploit.

## Ranked shortlist (fork-test order)

| # | Protocol / chain | Market contract (full address) | Collateral token | Oracle and price source | LTV / LT | TVL | Why it is a candidate | Status |
|---|---|---|---|---|---|---|---|---|
| 1 | **Kamino Lend** (Solana) — OnRe srONyc Market | lending market `B8zJcFyc6qH5BeVthzaptq1hZP4BN9XkS16hym4iG7w5`; reserve `CkbiowiL1FtSSWJYzDNE9dyA9mu6oYynR5G9RDzomsYz` | srONyc mint `9J8VvigcjFTkN3jhZH2ieTi2hdGVBVpEXbcA1JDo7QpA` (staked ONyc) | Scope KLEND feed `3t4JZcueEzTbVP6kLxXrL3VpWx45jDer4eqysweBchNH`, entry `137 ExponentTranching[Exponent srONyc/USD]`; TWAP entry `133 ScopeTwap1h` | 89% / 94% | ~$6.03M | On-chain NAV via CPI to Exponent `update_market`; LTV very high at 89% | Needs fork: can donation/accounting in Exponent inflate NAV > 12.36%? |
| 2 | **Jupiter Lend** (Solana) — PST vaults | vaults `2zmj1q9WH4bc2gEtg2K3SkKZhm8rH8BUpjck4AhnEge6` (vault 96, debt token `FfEJYz4hLLFe4KyNyKYCjvfhMfbtpLH3CXpcPe8nhmfy`), `5ECnwJCg93EfmejR9TDt7HiABzYMq6wNonrJgj6AM1Ye` (vault 91, debt token `DQfkVMGvZzqdq5jwoCRAyD26rJEioPM6kRGjC7BYts5P`), `FAKzx2ZQrFdZ6Au1ma5nHq6QxnsYoTB4W5ZBj3bAhseK` (vault 45, PST/USDC), `Bn2wHuEvAw7CyT8Xpi4a1VPtGJy6kT6iHHhDCPxUurg8` (vault 61, PST/JupUSD); lending program `jup3YeL8QhtSx1e253b2FDvsMNC87fDrgQZivbrndc9` | PST mint `59obFNBzyTBGowrkif5uK7ojS58vsuWz3ZCvg6tfZAGw` | Oracle accounts `77CkEgRne9jtzGrWVspETXhK3DumNMpJpbN8aP9okLX4` (vaults 45/61), `CJ9MioCV69RD4kaZ566hmpHBCWm6YSmSDRyhUSwQsaPx` (vault 96), `6cYKjpyZyEAS7BjZ574wjCFaBfoXFZeofdAFmdaqADCi` (vault 91): two `PstPool` sources (`iFgP2EbzHUZzMjqbjaagJQ8zmn6as3Hw95aVUKm67od` and PST mint `59obFNBzyTBGowrkif5uK7ojS58vsuWz3ZCvg6tfZAGw`) plus `DexSmartDebtPegOracle`; vault 96 uses DexPeg config `8pNZcokcmjdPhm2ZcBzgZ6rJGxgfwECxe1yHsoKBYkHR` with `peg_buffer_percent = 1388` = **0.1388%** (scale 1e6 = 100%) | 87% / 90% (max) | ~$9.4M (pools rows 398 + 414) | Two custom oracle types on a $9.4M obscure strategy token; debt-pegged oracle math is close to the LTV threshold | Needs fork / PstPool source: can PstPool NAV or the debt peg be moved > 14.94%? |
| 3 | **Kamino Lend** (Solana) — JLP Market | lending market `DxXdAyU3kCjnyggvHmY5nAwg5cRbbmdyX3npfDMjjMek`; reserve `DdTmCCjv7zHRD1hJv3E8bpnSEQBzdKkzB1j9ApXX5QoP` | JLP mint `27G8MtK7VtTcCHkpASjSDdkWWYfoqT6ggEuKidVJidD4` | Scope HUBBLE feed `3NJYftD5sjVfxSnUdZ1wVML8f3aC6mp1CXCL6L7TnU8C`, root `416 MostRecentOf[JupiterLpFetch, Chainlink JLP/USD, PythLazer JLP/USD, PythLazer JLP.RR/USD]`; maxdiv 500 bps, maxAge 7200 s | 84% / 85% | ~$27.4M | Only high-TVL own-token/obscure market where one source is an on-chain LP fetch; but 4 sources and 5% max-divergence cap | Almost certainly blocked; fork check only |
| 4 | **Loopscale Lending** (Solana) | program `1oopBoJG58DgkUVKkEzKgyG9dvRmpgeEm1AVjoHkF78`; BEAM oracle `beamVVkNmKeXcuZ6zLpC9eM5YgVyAn4Z9xdPrz3gCW2` | USD.INFRA mint `dawn7ZUF7h7anFuEsDdAU1Y3HYwikwqNMAENZsQJdNL` (DAWN private credit) | BEAM aggregator; docs claim Pyth/Switchboard/Chainlink/RedStone + custom LP/Exponent oracles with staleness/confidence checks; USD.INFRA not in public asset-parameter table | unknown (asset not public) | ~$6.48M | Private-credit NAV, no DEX liquidity, public docs do not list its parameters | Blocked on source/IDL: need account decode and asset parameter row |

For rows 1, 2 and 3 the full market accounts were read from `js/kamino_reserves.json` and `js/jup_accounts_oracle.json` / `js/jup_accounts_vaults.json`. Vault address suffixes are kept short only here; the on-disk JSON has every byte.

## Attack math for the top candidates

All numbers below are from chain reads or from the market rows already re-verified on chain. `LTV` is the maximum borrow fraction of collateral value.

General result: if an attacker deposits $C of collateral and can inflate its oracle price by fraction `x`, they can borrow at most `LTV * (1 + x) * C`. To end net positive against the $C they locked, they need `LTV * (1 + x) > 1`, i.e. **`x > 1/LTV - 1`**.

| Candidate | LTV | Required oracle inflation to break even | Bound on inflation found | Net result |
|---|---:|---:|---|---|
| Kamino srONyc | 89% | **12.36%** | ExponentTranching NAV + Scope TWAP 1h; donation of value `D` raises NAV by at most `D / TVL` | Donation `D` yields at most `0.89 * D` extra borrow; net loss `0.11 D` before fees. Only an accounting bug in `update_market` changes this. |
| Jupiter PST (collateral side) | 87% | **14.94%** | PstPool NAV + DexSmartDebtPegOracle; `peg_buffer_percent = 1388` = **0.1388%** debt-side conservative buffer | Collateral inflation alone must exceed 14.94%. The buffer scales debt reserves by `(1e6+1388)/1e6 = 1.001388`, so at 87% LTV max borrow is `0.87/1.001388 = 0.86879` of true collateral value (net loss >13%). No free debt-peg path. |
| Kamino JLP | 84% | **19.05%** | `MostRecentOf` enforces `max_divergence_bps = 500` (5%) against Chainlink/Pyth Lazer; maxAge 7200 s | Oracle cannot exceed the off-chain reference by more than 5%. At +5%, max borrow = `0.84*1.05 = 0.882` of true value; net loss 11.8%. |
| Morpho mF-ONE (context) | 91.5% | **9.29%** | Upgradeable off-chain NAV feed `0x8D51DBC85cEef637c97D02bdaAbb5E274850e68C`; 7.7% discount wrapper | Feed is not attacker-movable. If it were compromised, drain is bounded by available liquidity (~$1.89M at block 26,748,159). |
| Morpho PRIME / PST | 86% | **16.28%** | OCR2 exchange-rate feed | Off-chain signed feed; no attacker path. Stale feed risk only. |

### 1. Kamino srONyc — detail

An attacker deposits `X` srONyc and donates `D` underlying to the Exponent market. If the donation passes through `update_market` and raises the per-LP price by `d`, the attacker's collateral value grows by roughly `0.89 * D` in borrow capacity, while `D` is spent. Break-even needs `D` to raise NAV by more than 12.36% of the position. Because the attacker owns only part of the market, the full donation is shared with all srONyc holders; with $6.03M TVL, a $1M donation raises NAV by ~16%, but then the attacker's own collateral is diluted by existing holders and the donation is unrecoverable unless they hold most of the supply. The path is only real if Exponent's `update_market` lets the attacker capture the donation (e.g., temporary accounting / flash-loan check) or if the NAV can be moved without paying for it. `exponent_tranching.rs:101` calls the Exponent program by CPI and reads `lp_price` at line 274; no local sanity clamp is applied to that number beyond the Scope staleness/TWAP checks. **This is the one to test on a fork.**

### 2. Jupiter PST — detail

PST is priced by two `PstPool` sources plus `DexSmartDebtPegOracle` on the debt side. On-chain config `8pNZcokcmjdPhm2ZcBzgZ6rJGxgfwECxe1yHsoKBYkHR` has `peg_buffer_percent = 1388`; Fluid source `reservesFromLiquidityPeg.sol` scales debt reserves by `(1e6+1388)/1e6` = **+0.1388%**, not 13.88% (scale 1e6 = 100%). This is conservative: it raises debt value and reduces max borrow to `0.87/1.001388 = 0.86879` of true collateral value. Collateral inflation must still exceed `1/0.87 - 1 = 14.94%`. Direct donations do not increase Huma `assets` (internal accounting). No free debt-peg path.

### 3. Kamino JLP — detail

Scope `most_recent_of.rs:37` selects the newest fresh source and enforces `assert_prices_within_max_divergence` at line 111. The reserve's `max_twap_divergence_bps` is 1000 (10%) and the Scope `max_divergence_bps` is 500 (5%). JLP's sources include Chainlink and two Pyth Lazer feeds, plus Jupiter's LP fetch. Even if the Jupiter LP fetch were pushed 5%, max borrow is `0.84 * 1.05 = 0.882` of true collateral. Also JLP is itself a deep Jupiter LP token with $18M+ DEX liquidity, not an obscure token. Fork test is low priority.

## Deep-dive evidence by protocol

### JustLend (TRON) — own/governance tokens (TRX, STRX, JST, SUN, BTT, WIN, JST)

- Comptroller / Unitroller: `TGjYzgCyPobsNS9n6WcbdLVR9dH7mWqFx7` (TRON).
- Active oracle: `TGnYnSn4G9PgWFj7QQemh4YMZKp3fkympJ`.
- V1 oracle holding legacy prices: `TMiNCmvD3zdsv6mk7niBU6NPBzVNjYMQTV`.
- Code: `justlend/contracts/PriceOracle/PriceOracleV1.sol`.
  - `setPrice` line 737; line 739 rejects any caller except `poster`.
  - `_setPendingAnchor` line 561; line 563 rejects any caller except `anchorAdmin`.
  - `maxSwingMantissa = 1e17` (10%) line 406; `numBlocksPerPeriod = 600` line 404.
  - `setPriceInternal` caps movement with `capToMax` at line 780; pending-anchor swing check at lines 765-774.
- Live `poster` and `anchorAdmin` are protocol-controlled addresses, not the attacker.
- TVL rows: TRX $451M, STRX $671.1M, USDD $392.8M, ETH $756.8M, JST $12.3M.
- **Anomaly:** the new jSUN market (`TGBr8uh9jBVHJhhkwSJvQN2ZAKzVkxDmno`, underlying `TKkeiboTkxXKJpbmVFbv4a8ov5rAfRDMf9`) reads an oracle price ~1000x higher than the true JST/SUN price, but its collateral factor is **0**. The old jSUN market has CF 0.5 and a correct price. No borrow path.
- Verdict: ruled out — privileged `poster` + 10% per-600-block clamp + no permissionless setter.

### Kamino Lend (Solana) — decoded via Scope

Program: `KLend2g3cP87fffoy8q1mQqGKjrxjC8boSyAYavgmjD`.  
KLEND Scope config: `6cMwdbrJ95D7v5655Zsoe7oXmjQJMnagWK8EcdG6qmGM` (prices `3t4JZcueEzTbVP6kLxXrL3VpWx45jDer4eqysweBchNH`); HUBBLE Scope config: `AdTiP7QyjUyv6crF4H8z7fxJKU7Z5eCAGvJN1Y55cXxb` (prices `3NJYftD5sjVfxSnUdZ1wVML8f3aC6mp1CXCL6L7TnU8C`).

Fully decoded reserve rows (`js/kamino_reserves.json` + `kamino_oracle_scan.json`):

| Reserve | Market (lendingMarket) | Mint | LTV/LT | Scope path | Result |
|---|---|---|---:|---|---|
| ONyc | `47tfyEG9SsdEnUm9cw5kY9BXngQGqu3LBoop9j5uTAv8` (OnRe Market), reserve `6ZxkBSJEqsXA3Kdm2PDAzHLUdPTPUK93Lf4bAezec1UQ` | `5Y8NV33Vv7WbnLfq3zBcKSdYPrk7g2KoiQoe7M2tcxp5` | 66/75 | `350 CappedFloored`, cap=floor=246 MostRecentOf[108 ChainlinkNAV ONyc, 477 PythLazer ONyc/USD] | Clamped to Chainlink NAV + Pyth Lazer; safe |
| PRIME | `CqAoLuqWtavaVE8deBjMKe8ZfSt9ghR6Vb8nfsyabyHA` (Figure Market), reserve `BUTND9T7Ux4KR8RAEgd4WoZwnP7xA279oA1y3iPVcvSh` | `3b8X44fLF9ooXaUm3hhSgjpmVs6rZZ3pPoGnGahc3Uu7` | 88/91 | `311 CappedFloored`, cap=floor=383 ChainlinkExchangeRate PRIME/wYLDS | Clamped to Chainlink exchange rate; safe |
| PST | `CyyFApdfEzHM5dVowALutPiL3fZepMrThtQUed77A1KN` (Sentora Huma PST Market), reserve `5cuL2uZzVyGVh6yDXFaKFd1vBWMEPqskZsPwDMEgjtmk` | `59obFNBzyTBGowrkif5uK7ojS58vsuWz3ZCvg6tfZAGw` | 84/86 | `353 CappedFloored`, cap=floor=479 PythLazer PST/USDC | Clamped to Pyth Lazer; safe |
| srONyc | `B8zJcFyc6qH5BeVthzaptq1hZP4BN9XkS16hym4iG7w5` (OnRe srONyc Market), reserve `CkbiowiL1FtSSWJYzDNE9dyA9mu6oYynR5G9RDzomsYz` | `9J8VvigcjFTkN3jhZH2ieTi2hdGVBVpEXbcA1JDo7QpA` | 89/94 | `137 ExponentTranching` + TWAP `133 ScopeTwap1h` | **Candidate #1** (on-chain NAV, high LTV) |
| JLP | `DxXdAyU3kCjnyggvHmY5nAwg5cRbbmdyX3npfDMjjMek` (JLP Market), reserve `DdTmCCjv7zHRD1hJv3E8bpnSEQBzdKkzB1j9ApXX5QoP` | `27G8MtK7VtTcCHkpASjSDdkWWYfoqT6ggEuKidVJidD4` | 84/85 | HUBBLE `416 MostRecentOf`, maxdiv 500 bps, maxAge 7200 s | **Candidate #3** (5% divergence cap blocks) |
| AUTO | `Btu8835QDYgdTnMJJBSidbfQhrZzryZbMhCpty6h6Xdk`, reserve `G85AgoBdW8zSQBq5i4E8aBLCDdRYGgK44CzU1d1NdBzX` | `GNE6oDS6jHrfaV3GQVVCCp37fDnT7PiPuewMKBj2bqNm` | 78/80 | `451 CappedFloored` fixed to `423 ChainlinkExchangeRate AUTO/wYLDS` | Safe |
| dSOL | `7u3HeHxYDLhnCoErrtycNokbQYbWGzLs6JSDqGAv5PfF`, reserve `StGKGcLQoTsWzQ1tFY2bWqrdiuBhqdFE4niiAutQxQB` | dSOL | 65/73 | exchange rate × Chainlink/Pyth SOL | Safe |
| dfdvSOL | `eNLm5e5KVDX2vEcCkt75PpZ2GMfXcZES3QrFshgpVzp`, reserve `EsSHMpVMtwHALxDGzaS1jt4VWQzWcYcQu715KvLQS7F` | dfdvSOL | 0/0 | Chainlink/Pyth SOL | LTV 0, not usable |
| ASOL | `ER9fWfY6jk3RfqsdXrEH9VbF8TECZE6XCZMjauF6yiRz` | `ASoL9s4uC9zDps1mPPGAxMSQmnuo3TrRHeBnxiUzgTuC` | 70/75 | Chainlink exchange rate × SOL | Safe |
| sUSD.infra | Dawn Market `B75uBWgHd9iEwWt4wbs3LS7bqP43ef2cBeyfKCf8m3SD` | `GvEMgNT6GKiYTvg7TskDio6RKzQdCuhwmH55tVCLaJTe` | 60/70 | ChainlinkExchangeRate sUSD.tel/USD.tel | Safe |
| SMB | SMB Market `BGMWvDxeo3p4VQMSBmAgP1iDE6jNXEWWS7wDEM1fRH6c` | SMB | 75 | ChainlinkExchangeRate SMB/wYLDS | Safe |
| nOPAL | Plume Vaults Market `HMNm3ZrAvG4zKVv5zpMDA6DKduc612156RUsdAAZf4TC` | nOPAL | 75/85 | PythLazer NOPAL/USD.RR feed 3273 | Safe |
| wYLDS | all markets | wYLDS | 0 | ChainlinkExchangeRate wYLDS | LTV 0, not usable as collateral |
| HYPE | HYPE Market `FteaGMVCLDF4eonrTiQkRQ5kby5ohwCfaMD2mNiPkZL7`, reserve `H8t4gGHEhrWzUXhQevc8A6zJ5Mn5dFwEAU47JbbVJfDs` | `98sMhvDwXj1RQi5c5Mndm3vPe9cBqPrbLaufMXFNMh5g` | 55/65 | MostRecentOf Chainlink/Pyth Lazer, maxdiv 1500 | Safe |

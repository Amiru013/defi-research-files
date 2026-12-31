
Scope source references:
- `scope/programs/scope/src/oracles/capped_floored.rs:33` `get_price`; line 91 `price.min(cap)`; line 94 `price.max(floor)`; line 105 `check_entries_age`.
- `scope/programs/scope/src/oracles/most_recent_of.rs:37` `get_price`; line 94 staleness; line 111 `assert_prices_within_max_divergence`; line 121 the function.
- `scope/programs/scope/src/oracles/exponent_tranching.rs:101` `get_price`; line 274 reads `lp_price`; line 228 CPI `update_market`.
- `klend/programs/klend/src/utils/prices/checks.rs:47` age check; line 59 TWAP required; line 74 TWAP tolerance; line 96 price heuristics; line 120 max age; line 139 tolerance function.

### Jupiter Lend (Solana)

Programs: oracle `jupnw4B6Eqs7ft6rxpzYLJZYSnrpRgPcr589n5Kv4oc`, liquidity `jupeiUmn818Jg1ekPURTpr4mFo29p46vygyykFJ3wZC`, lending `jup3YeL8QhtSx1e253b2FDvsMNC87fDrgQZivbrndc9`, dex `jupZ4m2GqUCJ5iueMfzQf8khFfH31d4XAQt3RzCT9Vd`, vaults `jupr81YtYssSyPt8jbnGuiWon5f6x9TcDEFxYe3Bdzi`.

- JLP, JUP, JupSOL, DFDVSOL: Chainlink/Pyth/StakePool sources. DFDVSOL vault 63 uses an oracle with StakePool + Chainlink; vault 62 uses StakePool only but LTV 92%. No obvious spot path.
- PST vaults 45 / 61 / 91 / 96 use `PstPool + PstPool + DexSmartDebtPegOracle`; vault 96 uses `FfEJYz4hLLFe4KyNyKYCjvfhMfbtpLH3CXpcPe8nhmfy` in `DexPegOracleConfig 8pNZcokcmjdPhm2ZcBzgZ6rJGxgfwECxe1yHsoKBYkHR`; LTV 87%. `PstPool` is custom; `peg_buffer_percent = 1388` = 0.1388% (scale 1e6 = 100%).
- **Candidate #2**.
- Special DexPeg/SinglePool vaults have almost no TVL, not prioritized.

### Morpho Blue (Ethereum / Base / HyperEVM)

| Market | Chain | Collateral / oracle | Feed decoded | LTV | Coll / Borrow / Avail | Status |
|---|---|---|---:|---:|---|
| PRIME/PYUSD | Ethereum | PRIME `0x19ebb35279A16207Ec4ba82799CC64715065F7F6`; oracle `0x335e5718bC20028d5e357473a3736C187Ca6b07e`; market `0x41c41d0c9aadbf4751f5ee215ed5a16954a4b34e1b70fca5393d4b08858fa3fa` | EACAggregatorProxy → `PRIME / WYLDS Exchange Rate`; base `0xf17C0EdcAA28371e9c8012D7699bF40ECF0F58d1` → `AccessControlledOCR2Aggregator` `0x48F9A46BA852B5c22D4153D0534397B59AbfdeF5` | 86% | $77.68M / $59.72M / $7.82M | Blocked: off-chain OCR2 |
| PRIME/USDC | Ethereum | market `0x755f954513d31d5f24aaf3d0cdc5e913a28383f8ea8ff85be9ffffa7371fb64d`; oracle `0x999eFF9cA63D23A60A0Cd19B9F65A0918674119a` | same OCR2 exchange rate; USDC/USD Chainlink `0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6` | 86% | $15.16M / $12.56M / $1.14M | Blocked: off-chain OCR2 |
| PRIME/USDC | Base | PRIME `0x91cea5EE73eEd4fa2bEde28C1f86128D725e523c`; oracle `0xA0Ea97EaA0450200dCc0E69a072fF5eC0Ba43564`; market `0xae1cc0381fb28381ef9a846fc5150f3b7e9a4869bb07946506f7e4407c607030` | base `0x6E6F7EA83Ff6DBF0e2b4527624f1D024d79E5e0d` → `AccessControlledOCR2Aggregator` `0x36CD2c8c255a63f07B26492693c9CA91617DaDc6` | 86% | $19.35M / $15.29M / $1.57M | Blocked: off-chain OCR2 |
| PST/PYUSD | Ethereum | PST `0x22aE3D9a738471f405169Af055d31c687087d4c7`; oracle `0x39228D120B999E6F6918df162ceF928BEB954448`; market `0xb4977179610abfecfc8b76255a002c16b33f46d077beb86e5911e1fe9ee6e512` | base `0x4BE50bE32dB1510240d542f77c5B36Ca0D0965E6` "PST-USDC Exchange Rate (Calculated)" → `AccessControlledOCR2Aggregator` `0x7842fe224A835f5587ac33d321Cb054A7dd65c98` | 86% | $100.42M / $63.35M / $8.10M | Blocked: off-chain OCR2 |
| PST/USDC | Ethereum | market `0x002278ea242ec722813b4fe3c8eeaa07dbc331c731cc0b4248a1bf0771f933ea`; oracle `0xa5657B406Fc4282039861C6fcA64452aeFEC8ac0` | same OCR2 exchange rate; USDC/USD Chainlink `0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6` | 86% | $25.07M / $19.48M / $1.94M | Blocked: off-chain OCR2 |
| mF-ONE/USDC | Ethereum | mF-ONE `0x238a700eD6165261Cf8b2e544ba797BC11e466Ba`; oracle `0x0cB1928EcA8783F05a07D9Ae2AfB33f38BFBEb78`; market `0xef2c308b5abecf5c8750a1aa82b47c558005feb7a03f4f8e1ad682d71ac8d0ba` | base `0x4386307a07C4de7Ba11B4F4ec3e1f37BBE95dC99` `CustomAggregatorV3CompatibleFeedDiscounted` wraps `underlyingFeed=0x8D51DBC85cEef637c97D02bdaAbb5E274850e68C` "mF-ONE/USD" (TransparentUpgradeableProxy, 2227 bytes), discount 7.7% | 91.5% | $20.94M / $15.96M / $1.61M | Blocked: upgradeable off-chain NAV feed. Highest LTV obscure market, but no attacker path. |
| ONyc/USDC | Ethereum | ONyc `0xaD6cbfC79DA040713BFFB939f16927c15BAdc837`; oracle `0x134cA6B8Ae20A0df41b1b296fe088d56D98d9cA5`; market `0x4a19d8c748135a53182db53d8a41e40ff2726ce5e83db65626c50e16f219d866` | base `0x4954b12CE9347cdfFc8bC399C4627F5ba9208B6D` `OnReRateFeed`; calls `IOnRePricer(0xf199FC4f70a020745c41aa452A0dc43DB9a2ca2D).currentPrice(PRICER_ID)`; answer min(current, P0*(1+2%)+P0*15%*(t-T0)/365d), markdowns pass | 62.5% | $20.18M / $11.15M / $1.01M | Blocked: OnRe Diamond pricer, access-controlled NAV, 15%/yr cap |
| VVV/USDC | Base | VVV `0xacfE6019Ed1A7Dc6f7B508C02d1b04ec88cC21bf`; oracle `0xFc48e69A7eEB1BEE57d3A937912b32b0182A1ED9`; market `0x6b18063dad27c7493f47350f7c066f430e004feb78d00e9b1d46d6b5098fee92` | base `0xaABc55Ca55D70B034e4daA2551A224239890282F` → Chainlink OCR2 `0xe18a8d430d611e79d978cf7396fDa01018b1102b`; `EACAggregatorProxy` "VVV / USD" | 77% | $21.65M / $7.04M / $0.56M | Blocked: Chainlink |
| cbXRP/USDC | Base | cbXRP `0xcb585250f852C6c6bf90434AB21A00f02833a4af`; oracle `0x031b2EFC8d70042Ac8d9f5c793c4149eC4b60fdE`; market `0xd4a903dc6d949519060c7707f9604fdc9772c046e05c2e3a8fce0bd7196e4109` | feed `0x9f0C1dD78C4CBdF5b9cf923a549A201EdC676D34` → `DualAggregator` `0xfa9ebD1FC381C5Babb495BB53664ae9B6665E4E4`; Chainlink XRP/USD | 62.5% | $100.22M / $39.24M / $4.29M | Blocked: Chainlink |
| FXRP/RLUSD | Ethereum | FXRP `0xCE6170EA245dC8D1f275A710a062b70f125F0110`; oracle `0x5AC03061500E0C97862a466a38a7e87FAC4Ac39D`; market `0x4fa31e3f8ba345227d44e1cf48559eea53a90dd5311dc006984c060f2f311d96` | base `0x64775db2ac856843E1f900f6249687d6D803B22d` RedStone "RedStone Price Feed for XRP"; quote `0x26C46B7aD0012cA71F2298ada567dC9Af14E7f2A` RLUSD/USD Chainlink | 77% | $22.75M / $13.77M / $1.58M | Blocked: RedStone |
| kHYPE markets | HyperEVM | kHYPE `0xfD739d4e423301CE9385c1fb8850539D657C296D` | oracles `0x3939328B1Ca39683eF2C5EFBbEd14798F58c5283` (77%), `0xe876bfaBaD8D78e5EfDb4AB4bED3a40f1aca8469` (62.5%), `0x5f5272eCaf3C9ef83697c7A0f560a8B8286108C7` (62.5%), `0x3cD172D59A71D0e4AD41C76dab1fa2Bf8dee97Cb` (86% vs WHYPE). Base feeds: `0xF2448DC04B1d3f1767D6f7C03da8a3933bdDD697` "RedStone Price Feed for kHYPE" (67.07), `0xFfe5F5e9e18b88FBdD7e28d4A583a111C874fB47` "RedStone Price Feed for kHYPE_FUNDAMENTAL" (1.0307), `0x82721e2C5Ef2DF1796B09728376361892b155594` "RedStone Price Feed for kHYPE_FUNDAMENTAL/USD" (67.11) | — | $27.15M + $23.44M + $14.87M (+ $2.33M WHYPE) | Blocked: RedStone off-chain signed feeds; no DEX spot path. |

Note: `mF-ONE/USD` (manual custom feed) and PRIME/PST OCR2 feeds are updated roughly daily (latest `updatedAt` ~10–20 h before the read), normal for NAV exchange-rate feeds. Morpho Blue trusts the oracle contract and adds no independent DEX check; the risk is oracle compromise, not flash-loan manipulation.

### Compound V3

- USDC Comet: `0xc3d688B66703497DAA19211EEdff47f25384cdc3`; USDT Comet (USDT market, not inspected further).
- COMP token: `0xc00e94Cb662C3520282E6f5717214004A7f26888`.
- `getAssetInfoByAddress(COMP)` feed: `0x69b50ff403e995d9c4441a303438d9049dac8ccd`, description `COMP / USD`, decimals 8, latest 10.106296.
- Verdict: Chainlink; ruled out.

### Venus Core Pool (BSC)

- Comptroller `0xfD36E2c2a6789Db23113685031d7F16329158384`; oracle `0x6592b5DE802159F3E74B2486b091D11a8256ab8A` (OptimizedTransparentUpgradeableProxy).
- vXVS `0x151B1e2635A717bcDc836ECd6FbB62B674FE3E1D`; XVS token `0xcF6BB5389c92Bdda8a3747Ddb454cB7a646c28fc`; CF 45%, listed; XVS price 2.2836594e18; TVL row ~$2.66M.
- Oracle is upgradeable and Venus-controlled; feed is not a DEX pool. No permissionless path. Ruled out (off-chain/admin oracle).

### Hyperliquid Earn

- HYPE market TVL $1.06B; collateral HYPE on HyperCore.
- Price is the HyperCore validator-median oracle (native perp/spot median), not a DEX spot pool; no flash-loan path to move it; no contract-level oracle to call.
- Ruled out (protocol-consensus oracle, LTV < 100%).

### Cooler Loans (Ethereum) — own governance token gOHM

- Active V2 MonoCooler: `0xdb591ea2e5db886da872654d58f6cc584b68e7cc`; collateral gOHM: `0x0ab87046fBb341D058F17CBC4c1133F25a20a52f`; debt USDS: `0xdC035D45d973E3EC169d2276DDab16f1e407384F`.
- Chain reads: `totalCollateral` = 42,071.7687 gOHM; `totalDebt` = 129,401,092.49 USDS; `loanToValues()` = 3,123.183268921960038400 and 3,154.415101611179638784 (USDS per gOHM; 18 dp). DefiLlama TVL $157.6M matches the gOHM collateral value.
- LTV oracle: `0x9ee9f0c2e91E4f6B195B988a9e6e19efcf91e8dc` (`CoolerLtvOracle`, Sourcify exact match). `MonoCooler.loanToValues()` at `MonoCooler.sol:726-732` returns `ltvOracle.currentLtvs()`; `_maxDebt` at `MonoCooler.sol:951-958` computes `maxOriginationLtv * collateral`; `_initGlobalStateCache` reads `currentLtvs()` at line 905.
- Source `src/policies/cooler/CoolerLtvOracle.sol`: header lines 12-20 state it is a "custom oracle (not dependant on external markets/AMMs/dependencies)", quoted in `[debtToken / collateralToken]` units, with origination LTV "up only or flat" and liquidation LTV a policy-set percentage above it.
- Access control: `setOriginationLtvAt` at line 144 is `onlyAdminRole` (line 147), rejects decreases (line 152), enforces minimum target delta (lines 156-157), max delta (lines 161-166) and max rate (lines 168-172). `setLiquidationLtvPremiumBps` line 193, `setMaxOriginationLtvDelta` line 119, and all other setters are `onlyAdminRole`. No DEX pool or balance is read.
- V1 Clearinghouses (legacy): `0xd6a6e8d9e82534bd65821142fccd91ec9cf31880`, `0xe6343ad0675c9b8d3f32679ae6adba0766a2ab4c`, `0x1e094fe00e13fd06d64eea4fb3cd912893606fe0`; fixed 2,892.92 DAI/gOHM LTV, DAI debt, 121-day terms. Chain `principalReceivables` sum ~4.607M DAI, small versus V2.
- Verdict: ruled out for an outside attacker. Changing the gOHM debt-per-collateral ratio requires Olympus admin role; this is oracle self-reporting/admin pricing and explicitly not an attacker exploit under the rules.

### Jupiter / Kamino small markets

ONyc, PRIME, PST, AUTO, sUSD.infra, SMB, ASOL, dSOL, dfdvSOL, wYLDS, nOPAL in Kamino; JLP/JUP/JupSOL/DFDVSOL in Jupiter. All decoded feeds are clamped, Chainlink/Pyth/StakePool, or off-chain. See Kamino table.

### 40 Acres (Base)

- Portfolio Manager: `0x40ac2e40acb7bdd6ec83e468143262fe216529ec`.
- AERO-USDC-Vault: `0xb99b6df96d4d5448cc0a5b3e0ef7896df9507cf5`.
- Collateral: sAERO / veHYDX / xPHAR / veBLACK / veVELO / 40BASE-USDC-VAULT. Borrow limit = collateral amount × rewards rate × multiplier, set by operator; positions are non-liquidating; no collateral price oracle.
- Ruled out: no oracle to manipulate.

### Loopscale (Solana) — Candidate #4

- Program: `1oopBoJG58DgkUVKkEzKgyG9dvRmpgeEm1AVjoHkF78`.
- BEAM oracle: `beamVVkNmKeXcuZ6zLpC9eM5YgVyAn4Z9xdPrz3gCW2`.
- Collateral row USD.INFRA (DAWN): mint `dawn7ZUF7h7anFuEsDdAU1Y3HYwikwqNMAENZsQJdNL`, TVL ~$6.48M.
- Docs: BEAM uses Pyth/Switchboard/Chainlink/RedStone + custom LP/Exponent oracles with staleness and confidence bounds. USD.INFRA is not in the public asset-parameters list; likely private-credit NAV.
- Blocked on source/IDL: no public source for the USD.INFRA loan account; needs account decode.

### Alpend, Blend V2, Zest V2, Granite (quick classifications)

- **Alpend** (Canton): adapter uses CCTools API; `USDXLR` priced via Excellar reserve gate/coins adapter (off-chain/API). TVL ~$1.74M. Ruled out: off-chain/admin pricing.
- **Blend V2** (Stellar): Reflector oracle (TWAP-flavoured), Stellar has no flash loans; XLM deep. Ruled out.
- **Zest V2** (Stacks/Ethereum): docs `zest_full.txt` are mostly Bitcoin Collateral Vaults; Stacks Market STBTC $17.67M; oracle not yet extracted; possible unresolved low-priority. No source read indicating DEX spot.
- **Granite** (Stacks): USDCX row $1.14M; docs inaccessible (DNS failure on docs.granite.finance); unresolved low-priority.
- **RealT RMM** (Gnosis): tokenized real estate; oracle is protocol/admin valuation with no DEX liquidity. Blocked/off-chain.
- **Flux Finance**, **Fraxlend**, **Curve LlamaLend**, **Resupply**, **Lista Lending**, **Fluid Lending** (PST rows): mostly Chainlink/RedStone or protocol-owned stablecoin pegs; PST on Fluid Lending should be checked in a follow-up (row 189/192, ~$19M/$19M) because Fluid uses its own oracle; not decoded this round.

## Ruled-out list (all protocols not in the shortlist)

The full 111-name list is `lending_ge_1m.md`; `markets_clean.csv` holds the top ~1,000 market rows. Protocols absent from the flagged table below had no own-token or obscure-collateral row in `markets_clean.csv` (top 1,000 markets) or are Aave/already-checked.

### Already checked in earlier rounds (not redone)

- Avalon, Lido Lend, Cap, Fira, Curvance (Monad wsrUSD), Flying Tulip Lend (Sonic stS), Neptune Finance (Injective; Pyth-pushed, bot-only `update_prices`), Zarban, Morpho cbBTC/USDC, 3F wJAAA/USDC.
- All earlier live-oracle-hunt leads (VaultV2 exit max-allowance branch, EVCAuthenticate inconsistency, `forceDeallocate`) are triage items in the other thread, not DoS/oracle exploits here.

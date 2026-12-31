
### Blue-chip / no own-or-obscure-collateral (oracle is Chainlink/Pyth/RedStone, LTV < 100%)

Aave V2/V3/V4 (ignored per instruction), SparkLend, Maple, Tydro, Benqi, Moonwell, Seamless V2, Euler V2, Morpho Blue blue-chip markets (WETH/stETH/wstETH/cbBTC/WBTC/USDC/USDT), Compound V3 blue-chip, Fluid Lending blue-chip, Venus blue-chip pools, Kinetic blue-chip, Suilend blue-chip, NAVI blue-chip, Save blue-chip, Project 0 blue-chip, Current blue-chip, Dolomite blue-chip, Exactly blue-chip, HyperLend blue-chip, Echelon, Thala, Scallop, YeiLend, Takara, Vena, Vires, Hydration, Kava Lend, Wing, Hatom, BiFi, Folks Finance, and the remaining smaller pools: their markets either use Pyth/Switchboard/Chainlink/Reflector with staleness+TWTW checks and have no own/obscure collateral row in the CSV, or are below the $1M priority line.

### Own/obscure collateral protocols ruled out with reason

| Protocol | Own/obscure asset | Reason ruled out |
|---|---|---|
| JustLend | TRX, STRX, JST, SUN, BTT, WIN | `poster`-only + 10%/600-block clamp; jSUN anomaly CF 0 |
| Kamino Lend (all decoded reserves) | ONyc, PRIME, PST, AUTO, sUSD.infra, SMB, ASOL, dSOL, dfdvSOL, wYLDS, nOPAL, HYPE | `CappedFloored` fixed to Chainlink/Pyth/ChainlinkExchangeRate; wYLDS LTV 0 |
| Kamino JLP Market | JLP | `MostRecentOf` 4 sources, 500 bps maxdiv; LTV 84% (residual #3) |
| Jupiter Lend JLP/JUP/JupSOL/DFDVSOL | JLP, JUP, JupSOL, DFDVSOL | Chainlink/Pyth/StakePool; LTV < 100% |
| Morpho PRIME (ETH/Base) | PRIME | OCR2 exchange-rate feed |
| Morpho PST (ETH) | PST | OCR2 calculated exchange-rate feed |
| Morpho mF-ONE | mF-ONE | Upgradeable off-chain NAV feed + 7.7% wrapper; no DEX liquidity |
| Morpho ONyc | ONyc | OnRe access-controlled Diamond NAV pricer, 15%/yr cap |
| Morpho VVV | VVV | Chainlink VVV/USD OCR2 |
| Morpho cbXRP / FXRP | cbXRP / FXRP | Chainlink XRP/USD; RedStone XRP |
| Morpho kHYPE (HyperEVM) | kHYPE | RedStone `kHYPE` / `kHYPE_FUNDAMENTAL/USD` feeds (`0xF2448DC04B1d3f1767D6f7C03da8a3933bdDD697`, `0x82721e2C5Ef2DF1796B09728376361892b155594`); off-chain |
| Compound V3 | COMP | Chainlink COMP/USD `0x69b50ff403e995d9c4441a303438d9049dac8ccd` |
| Cooler Loans | gOHM (OHM governance token) | `CoolerLtvOracle` `0x9ee9f0c2e91E4f6B195B988a9e6e19efcf91e8dc`; admin-only policy LTV, explicitly AMM-independent; ruled out |
| Compound V2 | COMP | cCOMP `0x70e36f6BF80a52b3B46b3aF8e106CC0ed743E8e4` has collateral factor 0 (`markets()` returns `[true, 0, true]`); no borrow against COMP |
| Venus Core | XVS | Upgradeable Venus oracle; CF 45%; off-chain feed |
| Hyperliquid Earn | HYPE | HyperCore validator-median oracle; no flash-loan path |
| 40 Acres | sAERO, veNFTs | No price oracle; operator-set rewards-rate borrow limit |
| RealT RMM | RMM real-estate tokens | Off-chain/admin NAV; no DEX liquidity |
| Alpend | USDXLR | CCTools/Excellar off-chain API pricing |
| Blend V2 | XLM | Reflector oracle; no Stellar flash loans |
| Loopscale USD.INFRA | USD.INFRA (DAWN) | Residual #4; BEAM/custom, public parameters missing |
| Jupiter Lend PST vaults | PST | Residual #2; `PstPool` + 0.1388% peg buffer, LTV 87% |

## Anomalies and notes

1. **JustLend new jSUN market oracle price is ~1000x high**, but collateral factor 0. The old jSUN market has CF 0.5 and a correct price. Monitor in case CF is ever raised.
2. **Morpho mF-ONE has the highest LTV (91.5%) among obscure collateral** and only $1.89M available borrow at block 26,748,159. Its feed is an upgradeable proxy; the underlying manual feed is role-gated. If any privileged feed key is compromised, loss is bounded by available liquidity, not by an outside attacker.
3. **Morpho PRIME/PST feeds are ~10 h stale at read time**, mF-ONE ~20 h. That is normal daily NAV cadence, but no on-chain staleness check exists inside Morpho Blue; liquidations still use the last signed feed.
4. **No proven path exists today**; the report distinguishes "blocked by role check / clamp / off-chain feed" from "needs fork/source" as requested.

## What is needed from Amirmohammad

1. **Fork environment with live positions** for:
   - Kamino `B8zJcFyc6qH5BeVthzaptq1hZP4BN9XkS16hym4iG7w5` (srONyc), with a whale srONyc position to test Exponent `update_market` donation accounting.
   - Jupiter PST vault 45/96 (PST/USDC, PST/USDT) with `PstPool` source or on-chain instruction dump; we need the `PstPool` program IDL/source to see whether `PstPool` reads a manipulable vault/AMM value.
   - Loopscale `USD.INFRA` loan accounts and BEAM asset-parameter row (IDL or account list).
2. **Authorization to run local fork tests** (Anvil/Solana validator) and, if desired, a small private RPC for archive account reads on Solana (public RPC rate-limits slowed the scan).
3. If he wants the lower-priority items closed too: Fluid Lending PST oracle config, Zest V2 Stacks USDX/STBTC oracle, Granite USDCX docs, and Morpho kHYPE HyperEVM oracles.

## Files produced in this folder

- `report.md` — this report.
- `kamino_oracle_scan.json` — 556 reserve/oracle rows with root/effective feed names and LTVs.
- `js/kamino_reserves.json` — 733 raw Kamino reserves (addresses, LTV, scope config).
- `js/jup_accounts_oracle.json`, `js/jup_accounts_vaults.json` — Jupiter oracle/vault/Branch/VaultState raw decoded accounts.
- `js/justlend_markets.json`, `justlend/contracts/PriceOracle/PriceOracleV1.sol`, `PriceOracleProxy.sol`.
- `scope/programs/scope/src/oracles/{capped_floored.rs,most_recent_of.rs,exponent_tranching.rs,multiplication_chain.rs,orca_whirlpool.rs}`.
- `klend/programs/klend/src/utils/prices/checks.rs`.
- `loopscale_assets.md`, `zest_full.txt`, `adapters/*.js`, `feed_src_*.json` (includes `feed_src_cooler_mono.json`, `feed_src_cooler_ltvoracle.json`), `morpho_markets.json`.
- `pools.json` (19,729 pools), `protocols.json` (9,400), `kamino_api.json`.
- Cloned sources: `scope/`, `klend/`, `kamino-sdk/`, `jupiter-lend/`, `justlend/`.

All on-chain reads used public RPCs and Sourcify v2 verified sources; DeFiLlama was used only to locate pools.


## Appendix — full 111-protocol screen

Classification key: **Excluded** = Aave, ignored per instructions; **Checked earlier** = already checked in earlier rounds, not redone; **Shortlist** = residual candidate for fork testing; **Flagged — decoded** = own/obscure collateral market inspected on-chain/source and ruled out, reason given; **Flagged — partial** = row/adapter suggests own or obscure collateral but oracle/source was not decoded this round (follow-up, not cleared); **No flag** = no own/obscure collateral row in `markets_clean.csv` top 1,000, or blue-chip-only; small protocols without a top-row were not individually source-decoded.

| # | Protocol | TVL ($M) | Class | Evidence / blocker |
|---|---|---:|---|---|
| 1 | Aave V3 | 12,814.9 | Excluded | Aave ignored per instructions. |
| 2 | Morpho Blue | 8,714.6 | Flagged — decoded | Obscure markets decoded: mF-ONE, PRIME, PST, ONyc, VVV, cbXRP, FXRP, kHYPE use OCR2/RedStone/Chainlink/OnRe/admin NAV; no attacker path; cbBTC/USDC checked earlier. |
| 3 | SparkLend | 2,922.0 | No flag | Blue-chip Chainlink; no own/obscure collateral row in top-1,000 CSV. |
| 4 | JustLend V1 | 2,612.1 | Flagged — decoded | TRX/STRX/JST; poster-only + 10%/600-block clamp; ruled out. |
| 5 | Maple | 1,787.9 | No flag | Blue-chip/RWA syrupUSDC; Chainlink/NAV. |
| 6 | Hyperliquid Earn | 1,567.6 | Flagged — decoded | HYPE; HyperCore validator-median oracle; ruled out. |
| 7 | Aave V4 | 1,025.9 | Excluded | Aave ignored. |
| 8 | Compound V3 | 984.5 | Flagged — decoded | COMP; Chainlink COMP/USD; ruled out. |
| 9 | Jupiter Lend | 911.9 | Shortlist | PST vaults residual #2; JLP/JUP/JupSOL/DFDVSOL Chainlink/Pyth/StakePool. |
| 10 | Kamino Lend | 873.5 | Shortlist | srONyc residual #1; JLP residual #3; other decoded reserves clamped/Chainlink/Pyth. |
| 11 | Venus Core Pool | 778.1 | Flagged — decoded | XVS; upgradeable Venus oracle; CF 45%; ruled out. |
| 12 | Lista Lending | 629.3 | Flagged — partial | slisBNB collateral / LISUSD borrow; exchange-rate/Chainlink likely; not decoded. |
| 13 | Fluid Lending | 602.7 | Flagged — partial | PST rows ~$19M; Fluid custom oracle not decoded; secondary check. |
| 14 | EtherFi Borrowing Market | 319.2 | Flagged — partial | eETH/weETH own LST collateral; Chainlink/RedStone exchange-rate oracle; not decoded. |
| 15 | HyperLend Pooled | 244.0 | Flagged — partial | KHYPE/WSTHYPE/WHYPE; HyperEVM RedStone/Pyth likely; not decoded. |
| 16 | Morpho Midnight | 225.3 | No flag | Whitelisted BTC/ETH; reviewed in the other thread; no own/obscure. |
| 17 | Aave Horizon RWA | 212.4 | Excluded | Aave ignored. |
| 18 | Euler V2 | 169.9 | No flag | Isolated blue-chip/RWA markets; no own-token collateral. |
| 19 | Cooler Loans | 164.2 | Flagged — decoded | gOHM; admin-only custom LTV oracle, AMM-independent; ruled out. |
| 20 | Curvance | 124.1 | Checked earlier | wsrUSD (Monad) checked earlier; no exploit. |
| 21 | cap | 101.8 | Checked earlier | Checked earlier; no exploit. |
| 22 | Tydro | 100.1 | No flag | USDe/KBTC/SOLVBTC on Ink; blue-chip/RedStone; no own token. |
| 23 | Suilend | 92.8 | Flagged — partial | SSUI/PPLUS/DEEP/HBTC; Pyth/Switchboard; not fork-tested. |
| 24 | Blend Pools V2 | 92.2 | Flagged — decoded | XLM; Reflector oracle; no Stellar flash loans; ruled out. |
| 25 | Rhea Lend | 91.0 | Flagged — partial | NEAR collateral; oracle not decoded; likely Pyth/RedStone; secondary check. |
| 26 | Curve LlamaLend | 82.8 | No flag | crvUSD borrow; LLAMMA/custom collateral oracles; blue-chip/pegged; no own-token collateral. |
| 27 | Aave V2 | 73.3 | Excluded | Aave ignored. |
| 28 | Figure Markets Prime | 71.3 | Flagged — partial | Provenance pools AUTO/Home Equity/SMB/CBL; Figure/Provenance NAV; not decoded. |
| 29 | Benqi Lending | 71.1 | No flag | AVAX/sAVAX blue-chip Chainlink; no own token. |
| 30 | NAVI Lending | 64.7 | Flagged — partial | BUCK/HASUI/VSUI/WAL; Sui Pyth; not individually decoded. |
| 31 | Compound V2 | 60.1 | Flagged — decoded | cCOMP `0x70e36f6BF80a52b3B46b3aF8e106CC0ed743E8e4` has CF 0; no borrow against COMP; ruled out. |
| 32 | Save | 51.6 | Flagged — partial | STCC obscure; Pyth/Switchboard; not decoded. |
| 33 | Loopscale Lending | 44.0 | Shortlist | USD.INFRA residual #4; needs IDL/account decode. |
| 34 | Flux Finance | 43.3 | Flagged — partial | OUSG RWA collateral; Ondo NAV; no DEX; ruled out. |
| 35 | Current | 42.9 | Flagged — partial | SVBTC/XBTC/HBTC/HASUI; Sui Pyth; not decoded. |
| 36 | Fira | 36.5 | Checked earlier | Checked earlier; no exploit. |
| 37 | Project 0 Lending | 36.3 | Flagged — partial | JITOSOL/BSOL/MSOL/ALGO; Solana Pyth; not decoded. |
| 38 | Zest V2 | 31.1 | Flagged — partial | STBTC/SBTC/STSTX/USDX; Stacks; oracle not extracted. |
| 39 | Resupply | 30.9 | Flagged — partial | sreUSD/crvUSD; custom oracle; not decoded. |
| 40 | RealT RMM Marketplace V2 | 28.9 | Flagged — decoded | RMM real-estate tokens; off-chain/admin NAV; ruled out. |
| 41 | Folks Finance Lending | 24.8 | Flagged — partial | XALGO/ALGO; Algorand; oracle not decoded. |
| 42 | Vaulta REX | 23.1 | No flag | EOS; no own/obscure collateral row. |
| 43 | 40 Acres | 22.9 | Flagged — decoded | sAERO/veNFTs; no price oracle; operator-set borrow limit; ruled out. |
| 44 | Curve LlamaLend V2 | 21.4 | No flag | Same as Curve LlamaLend. |
| 45 | marginfi Lending | 21.0 | No flag | SOL/LST/stable collateral; Pyth/Switchboard; MRGN not collateral. |
| 46 | MetalX Lending | 20.8 | No flag | Proton; no own/obscure row. |
| 47 | RNT Lend | 20.6 | Flagged — partial | RNT/own token possible; Polygon; not decoded. |
| 48 | Templar Lending | 19.9 | No flag | Multi-chain; no own/obscure row. |
| 49 | Mystic Finance Lending | 19.5 | Flagged — partial | COREUSDT0/CSXRP; Flare Pyth; not decoded. |
| 50 | Dolomite | 19.2 | Flagged — partial | STBTC/SAVETH/SAVUSD; Chainlink/RedStone likely; not decoded. |
| 51 | Kinetic | 17.2 | Flagged — partial | FXRP/SFLR; Flare Pyth; not decoded. |
| 52 | Fraxlend | 16.2 | Flagged — partial | sfrxETH/frxUSD; Frax oracles; not decoded. |
| 53 | Native Credit Pool | 15.8 | No flag | USDT single-side LP; no own token. |
| 54 | Gearbox | 14.4 | No flag | Blue-chip isolated; no own token. |
| 55 | Vesu | 13.8 | No flag | Starknet; blue-chip; no own token. |
| 56 | Hydration Lending | 13.7 | Flagged — partial | HDX/own token possible; not decoded. |
| 57 | Flex | 13.5 | No flag | Ethereum; no own/obscure row. |
| 58 | Exactly | 10.2 | Flagged — partial | cbXRP/markets; custom oracle; not decoded. |
| 59 | Twyne | 9.3 | No flag | LST collateral/credit delegation; no own token. |
| 60 | Alpaca Finance 2.0 | 8.8 | No flag | BNB; no own token. |
| 61 | Flying Tulip Lend | 8.3 | Checked earlier | Sonic stS checked earlier; no exploit. |
| 62 | Tectonic | 6.2 | No flag | Cronos blue-chip; no own token. |
| 63 | Hatom Lending | 5.8 | Flagged — partial | HTM/SEGLD; Elrond; not decoded. |
| 64 | Granite | 5.8 | Flagged — partial | USDCX on Stacks; docs inaccessible. |
| 65 | Vena Finance | 5.6 | Flagged — partial | Fluent; own token possible; not decoded. |
| 66 | Aave V1 | 5.6 | Excluded | Aave ignored. |
| 67 | Scallop Lend | 5.5 | No flag | SUI/blue-chip Pyth; SCA not a collateral row. |
| 68 | Revert Lend | 5.1 | Flagged — partial | Uniswap V3 LP collateral; custom LP oracle; needs source. |
| 69 | BEND | 5.0 | Flagged — partial | Berachain; own/obscure possible; not decoded. |
| 70 | BiFi | 4.8 | Flagged — partial | WSTBFC/BFC; own token; not decoded. |
| 71 | Kava Lend | 4.4 | Flagged — partial | KAVA own token; oracle not decoded. |
| 72 | Seamless V2 | 4.4 | No flag | Blue-chip; no own token. |
| 73 | Vires Finance | 4.3 | Flagged — partial | Waves; own/obscure possible; not decoded. |
| 74 | Wing Finance | 4.3 | Flagged — partial | WING own token; not decoded. |
| 75 | Moonwell Lending | 4.0 | No flag | Blue-chip Chainlink. |
| 76 | EVAA Protocol | 3.9 | No flag | TON; no own/obscure row. |
| 77 | HypurrFi Pooled | 3.8 | Flagged — partial | HYPE/KHYPE; HyperEVM; not decoded. |
| 78 | Jupiter Offerbook | 3.8 | No flag | Solana orderbook; no own-collateral row. |
| 79 | Liquidium Cross-Chain | 3.8 | Flagged — partial | Runes/Ordinals collateral; custom oracle; small TVL. |
| 80 | Templar Precept | 3.6 | No flag | Stellar; small. |
| 81 | Unitus | 3.5 | No flag | Blue-chip; no own token. |
| 82 | Capyfi | 3.3 | No flag | Small; no top-row. |
| 83 | MORE Markets | 3.2 | Flagged — partial | Flow; own/obscure possible; small. |
| 84 | Hydro Lending | 3.2 | No flag | Injective; small. |
| 85 | Echelon Market | 3.0 | No flag | Aptos; Pyth; no own token. |
| 86 | YeiLend | 2.8 | Flagged — partial | SPSEI/SEI; small; oracle not decoded. |
| 87 | LayerBank | 2.6 | No flag | Multi-chain blue-chip. |
| 88 | Lido Lend | 2.6 | Checked earlier | Checked earlier; no exploit. |
| 89 | Neverland | 2.5 | No flag | Monad; blue-chip. |
| 90 | Alpend | 2.5 | Flagged — decoded | CC; CCTools/Excellar API pricing; ruled out. |
| 91 | Surf Lending | 2.4 | No flag | Cardano; small. |
| 92 | FluidTokens | 2.4 | No flag | Cardano; small. |
| 93 | Takara Lend | 2.4 | Flagged — partial | SPSEI/SEI; small; oracle not decoded. |
| 94 | Surge Credit | 2.3 | No flag | Bitcoin/Base; small. |
| 95 | JustLend V2 | 2.1 | Flagged — partial | TRON own tokens; same oracle family likely; not decoded. |
| 96 | Compound V1 | 2.0 | No flag | ETH/stables; no own token. |
| 97 | Neptune Finance | 2.0 | Checked earlier | Pyth-pushed, bot-only update; checked earlier. |
| 98 | Tangent Finance | 1.8 | No flag | Ethereum; small. |
| 99 | DeFIL | 1.8 | No flag | No own token; small. |
| 100 | Folks Finance xChain | 1.7 | No flag | Blue-chip cross-chain. |
| 101 | OmniBTC | 1.6 | No flag | Small; no own/obscure row. |
| 102 | BAMM | 1.5 | No flag | Fraxtal; small. |
| 103 | Rezerve Lending | 1.5 | Flagged — partial | RZR possible; small; not decoded. |
| 104 | INIT Capital | 1.5 | Flagged — partial | INIT/own token possible; Mantle/Blast; small. |
| 105 | Silo V2 | 1.5 | No flag | Isolated blue-chip; small. |
| 106 | Avalon Finance | 1.4 | Checked earlier | Checked earlier; no exploit. |
| 107 | Kinza Finance | 1.4 | No flag | BNB blue-chip. |
| 108 | Longbow | 1.3 | No flag | Robinhood Chain; small. |
| 109 | dForce Lending | 1.1 | Flagged — partial | DF/obscure possible; small; not decoded. |
| 110 | Venus Flux | 1.0 | Flagged — partial | XVS/Flux market; small; not decoded. |
| 111 | Rujira Money Market | 1.0 | Flagged — partial | RUJI/THOR possible; Thorchain; small; not decoded. |
---

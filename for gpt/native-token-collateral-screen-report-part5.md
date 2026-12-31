
### Market state at block 26,748,159

| Market | Market ID | Oracle | LLTV | Supply assets | Borrow assets | Available (supply - borrow) |
|---|---|---|---|---:|---:|---:|
| PST/PYUSD | `0xb4977179610abfecfc8b76255a002c16b33f46d077beb86e5911e1fe9ee6e512` | `0x39228D120B999E6F6918df162ceF928BEB954448` | 86% | $71,788,141.437850 | $63,385,542.001382 | **$8,402,599.436468** |
| PRIME/PYUSD | `0x41c41d0c9aadbf4751f5ee215ed5a16954a4b34e1b70fca5393d4b08858fa3fa` | `0x335e5718bC20028d5e357473a3736C187Ca6b07e` | 86% | $64,254,727.548488 | $56,273,702.258801 | **$7,981,025.289687** |
| mF-ONE/USDC | `0xef2c308b5abecf5c8750a1aa82b47c558005feb7a03f4f8e1ad682d71ac8d0ba` | `0x0cB1928EcA8783F05a07D9Ae2AfB33f38BFBEb78` | 91.5% | $17,355,225.360626 | $15,464,616.888105 | **$1,890,608.472521** |

- PST collateral token: `0x22aE3D9a738471f405169Af055d31c687087d4c7`; loan token PYUSD `0x6c3ea9036406852006290770BEdFcAbA0e23A0e8`.
- PRIME collateral token: `0x19ebb35279A16207Ec4ba82799CC64715065F7F6`; loan token PYUSD.
- mF-ONE collateral token: `0x238a700eD6165261Cf8b2e544ba797BC11e466Ba`; loan token USDC `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`.

### Oracle adapters, line by line

All three market oracles return a Morpho Chainlink oracle price. PST and PRIME are exact-match verified `MorphoChainlinkOracleV2`; the mF-ONE oracle `0x0cB...` is unverified on Sourcify but exposes the same selectors/immutables and the same `price()` formula (identical to the verified PST/PRIME implementation).

**MorphoChainlinkOracleV2** (verified source `src/src/morpho-chainlink/MorphoChainlinkOracleV2.sol`; PST/PRIME exact match):

- Immutables: `BASE_FEED_1` line 36, `BASE_FEED_2` line 39, `QUOTE_FEED_1` line 42, `QUOTE_FEED_2` line 45, `SCALE_FACTOR` line 48; constructor assignments lines 104–107; `SCALE_FACTOR` formula lines 128–137.
- `price()` lines 144–149: returns `SCALE_FACTOR.mulDiv(BASE_VAULT.getAssets(BASE_VAULT_CONVERSION_SAMPLE) * BASE_FEED_1.getPrice() * BASE_FEED_2.getPrice(), QUOTE_VAULT.getAssets(QUOTE_VAULT_CONVERSION_SAMPLE) * QUOTE_FEED_1.getPrice() * QUOTE_FEED_2.getPrice())`.
- `ChainlinkDataFeedLib.getPrice` lines 20–27: zero feed returns 1; line 23 calls `feed.latestRoundData()`; line 24 `require(answer >= 0)`. No staleness or min/max check in the adapter (comment lines 14–16 says staleness is assumed to be handled by the feed).
- `ChainlinkDataFeedLib.getDecimals` lines 31–35: zero feed returns 0, otherwise `feed.decimals()`.
- `VaultLib.getAssets` lines 13–17: zero vault returns 1, otherwise `vault.convertToAssets(shares)`.

**PST/PYUSD oracle `0x39228D120B999E6F6918df162ceF928BEB954448`:**

- Verified `MorphoChainlinkOracleV2`. Immutables read: `BASE_FEED_1 = 0x4BE50bE32dB1510240d542f77c5B36Ca0D0965E6` (PST-USDC exchange-rate proxy), `BASE_FEED_2 = 0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6` (USDC/USD), `QUOTE_FEED_1 = 0x8f1dF6D7F2db73eECE86a18b4381F4707b918FB1` (PYUSD/USD), `QUOTE_FEED_2 = 0`, `BASE_VAULT = 0`, `QUOTE_VAULT = 0`, `SCALE_FACTOR = 1e30`.
- Fork-block `price()` = **1,157,756,451,612,694,177,127,613,374,030,530,098** (1.1577564516e36).
- Base feed `0x4BE...`: exact-match `EACAggregatorProxy` (Chainlink v0.6); `latestRoundData()` at fork: round `18446744073709555632`, answer **1,157,934** (6dp), startedAt 1798691505, updatedAt **1798691519**. Underlying aggregator `0x7842fe224A835f5587ac33d321Cb054A7dd65c98` is exact-match `AccessControlledOCR2Aggregator`; latest transmission: config digest `0x0001542e716d60b93fd8d1d85e262dc095f1a594bd0f8b168f59fef281c44cf8`, epoch 79776, round 2, answer 1,157,934, timestamp 1798691519; owner `0x21f73D42Eb58Ba49dDB685dc29D3bF5c0f0373CA`; config digest latestConfigDetails matches (config count 2, block 25556634).
- Proxy access lines: `EACAggregatorProxy.sol` `setController` line 33 with `onlyOwner` line 35; `latestAnswer` line 49; `latestRoundData` line 199; `AggregatorProxy.sol` `latestRoundData` line 210 calls `current.aggregator.latestRoundData()`; `aggregator()` line 294; `proposeAggregator` line 354 with `onlyOwner` line 356; `confirmAggregator` line 368 with `onlyOwner` line 370; `setAggregator` internal line 382; `Owned.onlyOwner` lines 56–58 requires `"Only callable by owner"`; `EACAggregatorProxy.checkAccess` lines 278–281 requires controller `hasAccess`.
- OCR2 lines: `setConfig` lines 204–215 with `onlyOwner` line 214; `requestNewRound` lines 513–516, line 514 requires `msg.sender == owner() || s_requesterAccessController.hasAccess(...)`; `transmit` lines 633–690, line 657 stale-report check, line 659 `require(s_transmitters[msg.sender].active, "unauthorized transmitter")`, line 661 config-digest check, signature loop lines 665–686; `latestTransmissionDetails` line 702; `_report` line 756; `latestAnswer` line 826; `latestRoundData` line 962. `AccessControlledOCR2Aggregator` wrappers: `latestAnswer` line 52 and `latestRoundData` line 139, both with `checkAccess()` (lines 56 and 143). `ConfirmedOwnerWithProposal` owner check line 102 and `onlyOwner` modifier line 108.

**PRIME/PYUSD oracle `0x335e5718bC20028d5e357473a3736C187Ca6b07e`:**

- Verified `MorphoChainlinkOracleV2`. Immutables: `BASE_FEED_1 = 0xf17C0EdcAA28371e9c8012D7699bF40ECF0F58d1` (PRIME/USD proxy), `BASE_FEED_2 = 0`, `QUOTE_FEED_1 = 0x8f1d...` (PYUSD/USD), `QUOTE_FEED_2 = 0`, `SCALE_FACTOR = 1e26`.
- Fork-block `price()` = **1,079,445,270,606,138,060,144,624,360,243,497,126** (1.0794452706e36).
- `0xf17...` EACAggregatorProxy `latestRoundData()`: round `18446744073709551868`, answer **1,079,360,480,180,131,948** (18dp), startedAt 1798681801, updatedAt **1798681823**. Underlying aggregator `0x48F9A46BA852B5c22D4153D0534397B59AbfdeF5` exact-match `AccessControlledOCR2Aggregator`; latest transmission epoch 6242, round 1, answer 1,079,360,480,180,131,948, timestamp 1798681823; owner `0x21f73D42Eb58Ba49dDB685dc29D3bF5c0f0373CA` (same owner as PST feed).

**mF-ONE/USDC oracle `0x0cB1928EcA8783F05a07D9Ae2AfB33f38BFBEb78`:**

- Same ABI/immutables as `MorphoChainlinkOracleV2`: `BASE_FEED_1 = 0x4386307a07C4de7Ba11B4F4ec3e1f37BBE95dC99`, `BASE_FEED_2/QUOTE_FEED_1/QUOTE_FEED_2 = 0`, `SCALE_FACTOR = 1e16`.
- Fork-block `price()` = **1,058,969,450,000,000,000,000,000** (1.05896945e24).
- Wrapper `0x438...`: exact-match `CustomAggregatorV3CompatibleFeedDiscounted.sol`. `latestRoundData` lines 44–60 reads `underlyingFeed.latestRoundData()` and discounts the answer; `_calculateDiscountedAnswer` lines 119–130; constructor discount limit lines 29–38. `underlyingFeed = 0x8D51DBC85cEef637c97D02bdaAbb5E274850e68C`, `discountPercentage = 770,000,000` = **7.7%** (`10**decimals = 1%`; `decimals = 8`). Wrapper `latestRoundData` answer = **105,896,945** ($1.05896945), round 361, updatedAt 1798647887.
- Underlying feed `0x8D51DBC85cEef637c97D02bdaAbb5E274850e68C` is `TransparentUpgradeableProxy`; implementation `0x7cc057c382dea2d1d590386db13655f6ec8a65b4` verified exact-match `MFOneCustomAggregatorFeed` / `CustomAggregatorV3CompatibleFeed.sol`.
- Underlying feed state at fork: decimals 8, description `"mF-ONE/USD"`, `latestRoundData` round 361, answer **114,731,251** ($1.14731251), updatedAt **1798647887**; `lastAnswer = 114731251`; `lastTimestamp = 1798647887`; `minAnswer = 10,000,000`; `maxAnswer = 100,000,000,000`; `maxAnswerDeviation = 40,000,000` = **0.4%** (`_getDeviation` lines 233–246 returns deviation in 1e8-per-1% units; 1e10 = 100%).
- Access control: `setRoundDataSafe` lines 109–125 checks deviation `<= maxAnswerDeviation` and `block.timestamp - lastUpdatedAt > 1 hours`, then calls `setRoundData(_data)`. `setRoundData` line 131 is `onlyAggregatorAdmin`; modifier lines 68–69 calls `_onlyRole(feedAdminRole(), msg.sender)`. `MFOneCustomAggregatorFeed.feedAdminRole` line 26 returns `M_FONE_CUSTOM_AGGREGATOR_FEED_ADMIN_ROLE`; role definition `MFOneMidasAccessControlRoles.sol` lines 25–26. `WithMidasAccessControl._onlyRole` lines 62–64 requires `accessControl.hasRole(role, account)` with revert `"WMAC: hasnt role"`. Access control address read: `0x0312A9D1Ff2372DDEdCBB21e4B6389aFc919aC4B`.
- Underlying feed stale age at fork timestamp 1798695203: **1798695203 - 1798647887 = 47,316 s (13.14 h)**. Morpho adapter does not check staleness (`ChainlinkDataFeedLib.getPrice` lines 20–27); this is a feed-cadence/liquidation risk, not an attacker path.

### Local fork test results (attacker `0x...bEEF`, block 26,748,159)

| Call | Target | Result |
|---|---|---|
| `price()` | PST oracle `0x392...` | `1157756451612694177127613374030530098` |
| `price()` | PRIME oracle `0x335...` | `1079445270606138060144624360243497126` |
| `price()` | mF-ONE oracle `0x0cB...` | `1058969450000000000000000` |
| `requestNewRound()` from attacker | OCR2 PST aggregator `0x7842...` | REVERT `Only owner&requester can call` |
| `setConfig(address[],address[],uint8,bytes,uint64,bytes)` from attacker | OCR2 PST aggregator `0x7842...` | REVERT `Only callable by owner` |
| `proposeAggregator(address)` from attacker | EAC proxy `0x4BE...` | REVERT `Only callable by owner` |
| `setController(address)` from attacker | EAC proxy `0x4BE...` | REVERT `Only callable by owner` |
| `setRoundData(int256(120000000))` from attacker | mF-ONE underlying feed `0x8D51...` | REVERT `WMAC: hasnt role` |
| `setRoundDataSafe(int256(120000000))` from attacker | mF-ONE underlying feed `0x8D51...` | REVERT `CA: !deviation` (4.59% > 0.4% bound) |
| `setRoundDataSafe(int256(115000000))` from attacker (within 0.4%, >1h elapsed) | mF-ONE underlying feed `0x8D51...` | REVERT `WMAC: hasnt role` |
| `hasRole(M_FONE_CUSTOM_AGGREGATOR_FEED_ADMIN_ROLE, attacker)` | Midas access control `0x0312...` | `false` |

- After all attempts, mF-ONE oracle price remained `1058969450000000000000000`; local block remained 26748159. No feed was modified.
- The PST/PRIME OCR2 path also passes through the EAC proxy (`latestRoundData` line 199 -> `AggregatorProxy.latestRoundData` line 210 -> OCR2 aggregator `latestRoundData` line 962). An outside caller cannot call `transmit` (role check line 659), cannot set config (onlyOwner line 214), cannot request a round (line 514), and cannot swap the aggregator or controller (onlyOwner lines 356/370 and 35).

### Attack math

- Break-even oracle inflation `x = 1/LLTV - 1`:
  - PST/PYUSD: `1/0.86 - 1` = **16.2791%**; available $8,402,599.44.
  - PRIME/PYUSD: `1/0.86 - 1` = **16.2791%**; available $7,981,025.29.
  - mF-ONE/USDC: `1/0.915 - 1` = **9.28962%**; available $1,890,608.47.
- With no oracle move, depositing collateral `C` borrows at most `0.86*C` (PST/PRIME) or `0.915*C` (mF-ONE); net loss is 14% or 8.5% of principal before fees. At exactly the break-even inflation the attacker still only recovers `C` before fees/gas, not $1 profit.
- None of these oracles reads a DEX pool, LP balance, or ERC-4626 vault (all `BASE_VAULT` / `QUOTE_VAULT` are zero for the three markets; `VaultLib.getAssets` returns 1). A flash swap on any Uniswap/Curve pool cannot change `price()`. The only feed inputs are Chainlink/OCR2 (PST, PRIME) and the role-gated manual feed (mF-ONE); the fork shows all write paths revert for an unprivileged caller.
---

## 2d. Kamino JLP (Solana)

### Contracts and accounts

- Chain: **Solana mainnet**.
- Lending market: `DxXdAyU3kCjnyggvHmY5nAwg5cRbbmdyX3npfDMjjMek`.
- Reserve: `DdTmCCjv7zHRD1hJv3E8bpnSEQBzdKkzB1j9ApXX5QoP`; JLP mint `27G8MtK7VtTcCHkpASjSDdkWWYfoqT6ggEuKidVJidD4`; collateral mint `G6LBmbbApvCrTGjMsPsxW43AGmzvcXa7P8x9yvHbek1f`.
- Scope price feed: `3NJYftD5sjVfxSnUdZ1wVML8f3aC6mp1CXCL6L7TnU8C`, owned by Scope program `HFn8GnPADiny6XqUoWE8uRPPxb29ikn4yTuPa9MF2fWJ`, length 28,712 bytes.
- Reserve config from `js/kamino_reserves.json`: status 0, **LTV 84%**, liquidation threshold **85%**, borrowFactorPct 300, depositLimit 20,000,000,000,000, borrowLimit 0, price heuristic lower 2 / upper 6 / exp 0, `maxTwapDivergenceBps = 1000` (10%), `maxAgePriceSeconds = 250`, `maxAgeTwapSeconds = 300`, `blockPriceUsage = 0`, `priceChain = [416, 65535, 65535, 65535]`, `twapChain = [501, 65535, 65535, 65535]`.
- Scope config `scope/configs/mainnet/3NJYftD5sjVfxSnUdZ1wVML8f3aC6mp1CXCL6L7TnU8C.json`:
  - Entry **416** `"Most recent JLP/USD"`: `MostRecentOf`, sources `[124, 379, 494, 496]`, `sources_max_age_s = 7200`, `max_divergence_bps = 500`.
  - Entry **124** `"Fetched JLP/USD"`: `JupiterLpFetch`, oracle_mapping `5BUwFW4nRbftYTDMbgxykoFWqWHPzahFSNAaaaJtVKsq`, `twap_enabled = ["1h"]`.
  - Entry **379** `"Chainlink JLP/USD"`: `Chainlink`, feed id `0x000320bcdede0286144777b414fc48b98ba07ecf959485a6b89825a5464f8ab6`, confidence factor 50.
  - Entry **494** `"PythLazer JLP/USD"`: PythLazer feed 459, exponent 8, bid/ask spread factor 50, confidence factor 50, EMA enabled.
  - Entry **496** `"PythLazer JLP.RR/USD"`: PythLazer feed 694, exponent 8, confidence factor 100, EMA enabled.
  - Entry **501** `"PythLazerEMA JLP.RR/USD"`: PythLazerEMA from source entry 496, max_age_slot 165 (this is the KLEND TWAP chain entry).

### Scope and KLEND code lines

- `scope/programs/scope/src/oracles/most_recent_of.rs`:
  - `get_price` starts line 37; `get_most_recent_price_from_sources` starts line 59.
  - Age check lines 94–103: if `now - dated_price.unix_timestamp > sources_max_age_s`, returns `ScopeError::CompositeOracleMaxAgeViolated`.
  - Winner selection line 106: strict `dated_price.unix_timestamp > most_recent_price.unix_timestamp` keeps the first source at the maximum timestamp.
  - Divergence check call line 111; `assert_prices_within_max_divergence` starts line 121; check at line 134 calls `check_confidence_interval_decimal_bps(smaller, spread, max_divergence_bps)`.
  - Config validation lines 162–167 require `0 < max_divergence_bps <= FULL_BPS` and non-zero max age.
- `klend/programs/klend/src/utils/prices/checks.rs`:
  - `check_price_age` starts line 113; line 120 rejects if age > max age (`maxAgePriceSeconds = 250` for JLP).
  - `is_within_tolerance` lines 128–137: `abs(price - twap) * FULL_BPS < price * tolerance_bps`.
  - `check_twap_in_tolerance` lines 139–153: uses `token_info.max_twap_divergence_bps` (1000 bps = 10% for JLP) and returns `PriceTooDivergentFromTwap` on failure.

# Native / Obscure-Token Collateral Oracle Screen — Report (round 1 + round 2)

Full report: **638 lines, 76,815 bytes**. It is uploaded as 6 consecutive parts because the GitHub App content tool requires inline content and a single 76,815-byte file exceeded the assistant tool-call output limit. Concatenate parts in order; their byte sizes (13,588 + 13,245 + 16,658 + 13,335 + 14,155 + 5,834 = 76,815) match the single workspace file `native-token-collateral-screen/report.md` exactly.

1. [Part 1 — Round 1 report, pages 1–88](native-token-collateral-screen-report-part1.md) — commit `05cf4c95c9b77403909aff8946801cdf5f9c1954`
2. [Part 2 — Round 1 report, pages 89–187](native-token-collateral-screen-report-part2.md) — commit `bcd8fd1d2f60291184a66d02c6dd1221c22bf7bd`
3. [Part 3 — Round 1 report, pages 188–369](native-token-collateral-screen-report-part3.md) — commit `92ed05ea55ba3a26b5dfd4290a670704cd203844`
4. [Part 4 — Round 2: correction, 2a Loopscale, 2b Jupiter PST, start 2c](native-token-collateral-screen-report-part4.md) — commit `1ee4c3d4b5697496be31bf9b68dca8eb1409055a`
5. [Part 5 — Round 2: 2c Morpho fork results, 2d Kamino JLP start](native-token-collateral-screen-report-part5.md) — commit `dd80b5b0cea00d499b0d3125904ba7784cb97d2a`
6. [Part 6 — Round 2: 2d finish, conclusion, files](native-token-collateral-screen-report-part6.md) — commit `465afb29aaa9b7ca3f5ee7ba5ed10c89f3033aa5`

Round 2 progress: [round2-progress.md](round2-progress.md)

## Round 2 result

**No proven exploit and no net-positive path for 2a–2d.**

- 2a Loopscale USD.INFRA (Solana): dead. `dawn7...` is debt mint; DAWN deal NFTs are priced in Beam account `H84M...` by the Beam updater; 50/53 loans matched, weighted LTV 43.92%, max actual 81.11427%, per-deal LTV <=97%; no permissionless price write.
- 2b Jupiter PST (Solana): dead. PstPool assets $437,140,687.54 / PST supply 377,513,894.22 = $1.15794596; buffer is 0.1388% (not 13.88%) and conservative; required inflation 14.9425%; Huma donations do not update internal assets.
- 2c Morpho (Ethereum, Anvil fork block 26,748,159): dead. PST/PYUSD `0xb497...e512` (oracle `0x392...448`), PRIME/PYUSD `0x41c4...3fa` (oracle `0x335...07e`), mF-ONE/USDC `0xef2c...d0ba` (oracle `0x0cB...b78`). All write paths revert; required inflation 16.279% / 16.279% / 9.290%; available $8.40M / $7.98M / $1.89M.
- 2d Kamino JLP (Solana): dead. Scope `MostRecentOf` 4 sources, maxdiv 500 bps; only manipulable source (entry 124) is older, cannot win strict `>`; max +5% gives 0.882× collateral; required +19.048%; KLEND also enforces 10% TWAP tolerance.
- Closest dead candidate: Morpho mF-ONE/USDC, LTV 91.5%, break-even inflation +9.28962%, role-gated feed (`WMAC: hasnt role` on fork), no AMM/vault read.

Fork limitation: no local Solana validator was available (`solana`, `solana-test-validator`, `surfpool`, `anchor`, `cargo` missing); Solana items use exact mainnet account reads. Ethereum item 2c was fork-tested with Anvil at block 26,748,159.

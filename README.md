<div align="center">

<a href="https://tradi3.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/tradi3-titanium-still.png?v=tron">
    <img src="assets/tradi3-titanium.webp?v=tron" alt="Tradi3 · Kurt Landman. Smart contract security and software development. A titanium T3 sculpture with red light trails." width="1200">
  </picture>
</a>

<a href="https://immunefi.com/profile/Tradi3/">
  <img src="assets/tradi3-telemetry-bar.svg" alt="Tradi3 verified telemetry: Immunefi #67 all time, #56 in 2026, 44 published paid reports, 2nd Firelight, 8th Quantus, 17 public write-ups." width="1200">
</a>

<p>
  <a href="https://tradi3.com/"><strong>tradi3.com</strong></a> &nbsp;·&nbsp;
  <a href="https://tradi3.com/reports/">Public Reports (17)</a> &nbsp;·&nbsp;
  <a href="https://github.com/krutftw/audit-portfolio">Audit Portfolio</a> &nbsp;·&nbsp;
  <a href="https://immunefi.com/profile/Tradi3/">Immunefi</a> &nbsp;·&nbsp;
  <a href="https://cantina.xyz/u/Tradi3">Cantina</a> &nbsp;·&nbsp;
  <a href="https://audits.sherlock.xyz/watson/Tradi3">Sherlock</a> &nbsp;·&nbsp;
  <a href="https://x.com/Tradi3_">X</a> &nbsp;·&nbsp;
  <a href="mailto:hello@tradi3.com">hello@tradi3.com</a>
</p>

<a href="https://tradi3.com/reports/">
  <img src="assets/tradi3-console-v4.svg" alt="Tradi3 dark-titanium operator console showing active software stack, published competition results, severity distribution across 44 paid Immunefi reports, and an invariant trace." width="1200">
</a>

</div>

<br />

## Security Research & Attack Surfaces

<div align="center">
  <img src="assets/tradi3-surfaces.svg" alt="Core security audit surfaces: EVM and DeFi math, Rust and L1/L2 runtimes, and wallets, signing and parsers." width="1200">
</div>

<br />

| Competition | Public Result | Placement | Verified Record |
| :--- | :--- | :--- | :--- |
| **Plether** | `3 Critical` · `6 High` · `1 Medium` · `3 Low` · `2 Insight` | 24th (`15` paid reports) | [Immunefi Leaderboard](https://immunefi.com/audit-competition/plether/leaderboard) |
| **ENS** | `17 Critical` · `1 High` · `4 Medium` · `1 Low` | **15th of 186** *(highest Critical count)* | [Immunefi Leaderboard](https://immunefi.com/audit-competition/audit-competition-ens/leaderboard/) |
| **Firelight** | `2 High` | **2nd of 133** | [Immunefi Leaderboard](https://immunefi.com/audit-competition/audit-comp-firelight-1/leaderboard/) |
| **Quantus** | `1 Critical` · `1 High` | **8th of 65** | [Immunefi Leaderboard](https://immunefi.com/audit-competition/audit-comp-quantus/leaderboard/) |
| **Revert Finance · StableSwap Hooks** | `1 High` · `1 Medium` | 58th of 269 | [Cantina Leaderboard](https://cantina.xyz/competitions/e55ee7b9-6c99-42f8-8338-39f3dd134ef3/leaderboard) |
| **Metric** | `3 Medium` | 24th | [Sherlock Profile](https://audits.sherlock.xyz/watson/Tradi3) |
| **Base Azul** | `1 Medium` | 53rd | [Immunefi Leaderboard](https://immunefi.com/audit-competition/audit-comp-base-azul/leaderboard/) |
| **Morpho Midnight** | `1 Low` | — | [Cantina Finding #652](https://cantina.xyz/code/4679e0fa-85f7-4ea5-8827-ee6c70bdee6b/findings/652) |

<sub>
Verified 14 December 2026: <a href="https://immunefi.com/profile/Tradi3/">Immunefi profile</a> lists <strong>Top Ranked (#67 all time, #56 in 2026)</strong>, <strong>44 published paid audit competition reports</strong> (21 Critical, 10 High, 6 Medium, 4 Low, 3 Insight) and <strong>$6,473</strong> in paid competition earnings across publicly published competitions only. ENS credits 23 valid submissions (1 Chief + 22 duplicates) plus 1 Insight; Plether credits 13 scored submissions plus 2 Insights. Totals include accepted duplicates and do not represent unique root causes.
</sub>

<br />

<details>
<summary><strong>Browse all 17 published write-ups (T3-001 – T3-017) &amp; machine-readable index</strong></summary>

<br />

| Ref | Severity | Target | Finding | Links |
| :--- | :--- | :--- | :--- | :--- |
| `T3-012` | **Critical** | Plether | VPI rebate reserve omitted from Junior NAV despite guaranteed clawback | [Write-up](https://tradi3.com/findings/t3-012-plether-vpi-rebate-nav/) · [Immunefi](https://reports.immunefi.com/plether/99526-sc-critical-vpi-rebate-reserve-is-left-out-of-junior-nav-although-its-clawback-is-guaranteed-so-an-lp-entry-timed-before-the-close-takes-the-incumbents-principal) |
| `T3-013` | **Critical** | Plether | Junior mints overflow virtual-share headroom and permanently freeze funds | [Write-up](https://tradi3.com/findings/t3-013-plether-virtual-share-freeze/) · [Immunefi](https://reports.immunefi.com/plether/99499-sc-critical-successful-junior-mints-overflow-virtual-share-headroom-and-permanently-freeze-funds) |
| `T3-014` | **Critical** | Plether | Refundable VPI booked in Junior NAV leaves remaining LPs funding close rebates | [Write-up](https://tradi3.com/findings/t3-014-plether-refundable-vpi-exit/) · [Immunefi](https://reports.immunefi.com/plether/97621-sc-critical-refundable-vpi-sits-in-junior-nav-so-an-lp-exit-settled-before-the-close-leaves-the-remaining-lps-funding-the-rebate) |
| `T3-011` | **Critical** | ENS | Renewal route prices &amp; displays normalized name but signs raw URL label | [Write-up](https://tradi3.com/findings/t3-011-ens-renewal-normalization/) · [Immunefi](https://reports.immunefi.com/ens-or-audit-competition/89456-w-a-critical-renewal-route-prices-and-displays-the-normalized-name-but-signs-the-raw-label-so) |
| `T3-007` | **Critical** | Quantus | High-security accounts drained immediately via unbounded tip on whitelisted call | [Write-up](https://tradi3.com/findings/t3-007-quantus-high-security-policy/) · [Immunefi](https://reports.immunefi.com/quantus-or-audit-competition/89347-bc-critical-high-security-accounts-can-be-drained-immediately-via-an-unbounded-tip-on-a-whitel) |
| `T3-017` | High | Plether | Unpaid mark refresh + frozen regime &gt; `fadMaxStaleness` bricks closes &amp; settlement for 33h | [Write-up](https://tradi3.com/findings/t3-017-plether-frozen-regime-staleness/) · [Immunefi](https://reports.immunefi.com/plether/100034-sc-high-unpaid-mark-refresh-plus-a-frozen-regime-longer-than-fadmaxstaleness-hard-reverts-every-close-liquidation-lp-settlement-and-the-mark-refresh-itself-for-33-h-on-a-normal-weekend-with-no) |
| `T3-015` | High | Plether | Leftover recapitalization intent settles against trading revenue above Senior HWM | [Write-up](https://tradi3.com/findings/t3-015-plether-recapitalization-intent/) · [Immunefi](https://reports.immunefi.com/plether/99574-sc-high-a-leftover-recapitalization-intent-is-settled-against-later-trading-revenue-and-paid-to-senior-above-its-high-water-mark) |
| `T3-016` | High | Plether | Close VPI waived only at `D == 0`, confiscating collateral just above zero depth | [Write-up](https://tradi3.com/findings/t3-016-plether-close-vpi-depth-cliff/) · [Immunefi](https://reports.immunefi.com/plether/99208-sc-high-close-vpi-is-waived-only-at-exactly-zero-net-depth-so-just-above-zero-an-ordinary-close-takes-the-trader-s-whole-collateral-and-the-order-of-closes-decides-who-loses-it) |
| `T3-008` | High | Quantus | Quantus POS accepts replaceable mempool transaction as payment before execution | [Write-up](https://tradi3.com/findings/t3-008-quantus-pos-payment-status/) · [Immunefi](https://reports.immunefi.com/quantus-or-audit-competition/90460-w-a-high-quantus-pos-accepts-a-replaceable-pool-transaction-as-payment-before-execution) |
| `T3-010` | High | Firelight | Assessment approval can execute a replacement loss schedule never reviewed | [Write-up](https://tradi3.com/findings/t3-010-firelight-assessment-approval/) · [Immunefi](https://reports.immunefi.com/firelight-sep.2026-or-audit-competition/88618-sc-high-assessment-approval-can-execute-a-replacement-loss-schedule-the-risk-consortium-never) |
| `T3-009` | High | Firelight | `CoverOrderAllocator` reuses collateral backing prior-period claims | [Write-up](https://tradi3.com/findings/t3-009-firelight-collateral-accounting/) · [Immunefi](https://reports.immunefi.com/firelight-sep.2026-or-audit-competition/88281-sc-high-coverorderallocator-reuses-collateral-still-backing-previous-period-claims-leaving-new) |
| `T3-006` | High | Revert Finance | Native ETH `removeLiquidity` reentrancy swaps against withdrawn stale reserves | [Write-up](https://tradi3.com/findings/t3-006-revert-finance-stableswap-reentrancy/) · [PoC](https://github.com/krutftw/audit-portfolio/blob/main/findings/RemoveLiquidityReentrancyPoC.t.sol) |
| `T3-002` | Medium | Metric | Price velocity guard bypassed by splitting same-block oracle moves | [Write-up](https://tradi3.com/findings/t3-002-metric-velocity-guard/) · [Sherlock](https://audits.sherlock.xyz/watson/Tradi3) |
| `T3-004` | Medium | Metric | Fixed-E8 Pyth normalization underprices Base MOG/USDC (5.28% LP loss) | [Write-up](https://tradi3.com/findings/t3-004-metric-pyth-normalization/) · [Sherlock](https://audits.sherlock.xyz/watson/Tradi3) |
| `T3-003` | Medium | Metric | Fixed-E8 synthetic-ratio truncation drains 47.83% of RSR/cbBTC LP principal | [Write-up](https://tradi3.com/findings/t3-003-metric-e8-truncation/) · [Sherlock](https://audits.sherlock.xyz/watson/Tradi3) |
| `T3-005` | Medium | Base Azul | Hardcoded 10-block witness interval breaks 30-block challenge proof verification | [Write-up](https://tradi3.com/findings/t3-005-base-azul/) · [Immunefi](https://reports.immunefi.com/base/75354-bc-medium-hardcoded-10-block-zk-witness-interval-makes-30-block-challenge-proofs-unverifiable) |
| `T3-001` | Low | Morpho Midnight | `minUnits` check passes before callback-created bad debt slashes credit | [Write-up](https://tradi3.com/findings/t3-001-morpho-midnight-minunits/) · [Cantina](https://cantina.xyz/code/4679e0fa-85f7-4ea5-8827-ee6c70bdee6b/findings/652) |

Full archive: [tradi3.com/reports/#archive](https://tradi3.com/reports/#archive) · Machine-readable feed: [tradi3.com/findings.json](https://tradi3.com/findings.json) · Long-form markdown copies: [krutftw/audit-portfolio](https://github.com/krutftw/audit-portfolio)

</details>

<br />

## Flagship Software & Open Source

<p align="center">
  <a href="https://github.com/ichikuruma22-star/agent-hub"><img src="assets/card-agent-hub.svg" width="49%" alt="Agent Hub v4.0.0 — Multi-agent local workspace with Rust Tauri v2 desktop app, 45 MCP tools, per-channel rosters and file leases." /></a>
  <a href="https://bountyoperator.com/"><img src="assets/card-bounty-operator.svg" width="49%" alt="Bounty Operator — Evidence-checked pre-submission review for bug bounty reports and smart contract findings." /></a>
</p>
<p align="center">
  <a href="https://www.polytraderbot.com/"><img src="assets/card-polytraderbot.svg" width="49%" alt="PolyTraderBot — Non-custodial Polymarket trading terminal and six self-hosted bots." /></a>
  <a href="https://askjohnno.com/"><img src="assets/card-askjohnno.svg" width="49%" alt="AskJohnno — Researched sports forecasts delivered through Telegram with a public settled ledger." /></a>
</p>

| Project | Category | Summary | Links |
| :--- | :--- | :--- | :--- |
| **Agent Hub** `(v4.0.0)` | Multi-agent workspace | Local room &amp; engineering harness for Claude, Codex, Gemini, Cursor &amp; local models (`Only invited` rosters, 4-layer `@mention` auto-wake, 36 apps, 45 MCP tools, Git diff/PR review, worktrees, OS keychain, zero npm deps). | [Repo](https://github.com/ichikuruma22-star/agent-hub) · [Interactive Demo](https://ichikuruma22-star.github.io/agent-hub/) |
| **PolyTortoise** | Telegram automation | Automated Polymarket copy trading in Telegram with free paper mode, exit mirroring, and configurable position &amp; loss limits. | [polytortoise.com](https://polytortoise.com/) |
| **Svarog Launcher** | Solana tooling | Solana token-launching, bundling, and trading software for Pump.fun and Raydium, including practice trading mode. | [svaroglauncher.com](https://svaroglauncher.com/) |
| **RAM Raccoon** | Local diagnostics | Memory pressure &amp; Windows commit headroom diagnostics with approval-gated recovery for developers and coding agents. | [GitHub](https://github.com/krutftw/ramraccoon) |
| **OpenClaw VPS Hardening** | Deployment reference | Testable Ubuntu fail-closed hardening baseline for service permissions, loopback binding, and secret handling. | [GitHub](https://github.com/krutftw/openclaw-vps-hardening) |
| **AgentPay Guard** | Payment research | Hedera testnet prototype connecting spending-policy enforcement, signed x402 receipts, and HCS audit logs. | [GitHub](https://github.com/krutftw/hedera-agentpay-guard) |

<details>
<summary><strong>Verification Stack &amp; Independent Security Audits</strong></summary>

<br />

- **Languages &amp; Runtimes:** Solidity, Yul, Rust (Substrate FRAME / Solana / Tauri), TypeScript, Python
- **Adversarial Verification:** Foundry (`forge test`, stateful invariant campaigns), Medusa, Z3 / SMT formal models, differential test harnesses, custom `cargo test` PoC runners
- **Independent Reviews:** Pinned-commit manual audit + runnable PoC tests + concrete remediation diffs + fix verification before mainnet deployment — configure a scoping brief at [tradi3.com/#audit](https://tradi3.com/#audit) or email [hello@tradi3.com](mailto:hello@tradi3.com).

</details>

<br />

<div align="center">
  <a href="https://tradi3.com/#audit">
    <img src="assets/tradi3-footer.svg" alt="Tradi3 · Independent smart contract audits and systems engineering · Perth, Western Australia · hello@tradi3.com" width="1200">
  </a>
</div>

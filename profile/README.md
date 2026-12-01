<p align="center">
  <a href="https://deepliquidity.fun"><img src="./assets/deep-og.png" alt="DEEP. Launch deeper." width="100%" /></a>
</p>

<h3 align="center">A Solana launchpad and DEX in one.</h3>

<p align="center">
  Every token follows the same path: <b>launch → trade on the curve → fill → graduate → DeepSwap</b>.
</p>

<p align="center">
  <a href="https://deepliquidity.fun"><img alt="App" src="https://img.shields.io/badge/App-mainnet-00F0FF?style=for-the-badge&labelColor=0E141A" /></a>
  <a href="https://docs.deepliquidity.fun/docs"><img alt="Docs" src="https://img.shields.io/badge/Docs-read-AEC6FF?style=for-the-badge&labelColor=0E141A" /></a>
  <a href="https://x.com/LaunchOnDL"><img alt="X @LaunchOnDL" src="https://img.shields.io/badge/X-%40LaunchOnDL-DDE3EC?style=for-the-badge&logo=x&logoColor=white&labelColor=0E141A" /></a>
  <a href="https://t.me/LaunchOnDL"><img alt="Telegram @LaunchOnDL" src="https://img.shields.io/badge/Telegram-%40LaunchOnDL-34F6A8?style=for-the-badge&logo=telegram&logoColor=white&labelColor=0E141A" /></a>
</p>

---

### What DEEP is

| | |
| --- | --- |
| 🚀 **Deep Curve launchpad** | Fair launches on a bonding curve. Fixed supply, mint authority revoked at creation. Each buy moves the token deeper until the curve sells out. |
| 🌊 **Graduation** | When the curve fills, what it raised and the reserved tokens seed a **DeepSwap** pool in the same transaction, and the pool's LP tokens are burned. |
| 🔁 **DeepSwap DEX** | DEEP's own constant-product AMM (a fork of Raydium cp-swap, Apache-2.0). Anyone can create a pool for any two tokens, including Token-2022, and add or remove liquidity. |
| 💸 **Rewards** | At launch the creator picks Standard (no reward fee), Creator Rewards or Holder Rewards and a reward rate. The choice is permanent and carries over to the token's DeepSwap pool. |
| 🪙 **Launch pairs** | Tokens launch against SOL or DEEP, with the same fees and the same path to graduation. |
| 🔍 **Open by design** | Fees, curve parameters and pool state are read from chain; config changes go through an on-chain timelock. |

### Build on DEEP

- **[deep-sdk](https://github.com/Deep-Liquidity/deep-sdk)**: TypeScript SDK with program IDLs, PDAs, instruction builders, account and event decoders, and the exact integer curve and fee maths.
- **[contracts](https://github.com/Deep-Liquidity/contracts)**: mainnet program IDs, IDLs and build verification.
- **[jupiter-adapter](https://github.com/Deep-Liquidity/jupiter-adapter)**: Jupiter AMM interface adapter for DeepSwap.
- **Public API**: tokens, trades, candles, pools and pairs at `https://api.deepliquidity.fun/v1`.
- **Integration guide** for terminals and aggregators in the [docs](https://docs.deepliquidity.fun/docs#integrate).

### Status

DEEP is live on **Solana mainnet** since 8 October 2026. Program IDs, IDLs and the steps to verify the deployed binaries are in [contracts](https://github.com/Deep-Liquidity/contracts). The programs have **not been audited** yet.

### Links

[Website](https://deepliquidity.fun) · [Docs](https://docs.deepliquidity.fun/docs) · [Blog](https://blog.deepliquidity.fun) · [Status](https://status.deepliquidity.fun) · [X](https://x.com/LaunchOnDL) · [Telegram](https://t.me/LaunchOnDL)

<sub>Nothing here is financial advice. Memecoins are highly speculative.</sub>

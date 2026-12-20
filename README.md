<div align="center">
  <img src="./avatar-sorobit-nft.jpg" width="140" alt="KawsayRuraq Sorobit NFT" />

  # RuraqDev (`KawsayRuraq`)

  **Web3 Protocol Security Researcher & Modular DeFi Systems Engineer**

  Stellar Soroban (Protocol 30) · Bitcoin ZK & L2 · Celestia Rollups · Canton (Daml) · AI Agent Security

  [![Organization](https://img.shields.io/badge/Core-@NunaLabsDev-0f4c81?style=flat-square)](https://github.com/NunaLabsDev)
  [![Website](https://img.shields.io/badge/Web-astronuna.com-111827?style=flat-square)](https://astronuna.com)
  [![Security](https://img.shields.io/badge/Disclosure-security%40astronuna.com-6b7280?style=flat-square)](mailto:security@astronuna.com)
</div>

---

## About

I design, ship, and audit decentralized systems focused on **deterministic behavior, fail-safe invariants, and reproducible infrastructure** — spanning smart-contract security, custom Reth/EVM rollups, Bitcoin ZK protocols, cross-chain liquidity, and autonomous AI agent guardrails.

---

## 🏆 Hackathon Wins

| Event | Date | Award / Status | Project | Highlights & Verified Links |
| :--- | :---: | :--- | :--- | :--- |
| **Mezo Hackathon: Accelerating Bitcoin for Everyday Finance** | Nov 2025 | **1st Place — Track 1 ($7,500 MUSD)** | **[KhipuVault](https://github.com/Ande-Labs/KhipuVault)** | 6 UUPS Solidity contracts on Mezo Testnet, 150+ Foundry tests, Slither review, Next.js 15 + indexer + 86-page docs (**323 commits**) · [Mezo](https://mezo.org) |
| **The BOS Hackathon** *(BitcoinOS / Encode Club)* | Jan 2026 | **Joint Winner** | **[zkUSD Protocol](https://github.com/Ande-Labs/zkUSD)** | Bridge-free UTXO CDP stablecoin on Bitcoin Testnet4 with recursive ZK proofs via Charms (**122 commits**) · [First 10 zkUSD Mint TX](https://mempool.space/testnet4/tx/f5a19de4e1297fd681711b912c61dc5514aea2676aafce4737b377267ef6167d) · [Encode Club](https://www.encodeclub.com) |
| **Bitcoin / Charms Hackathon** | 2026 | **Winner** | **[BitcoinSparks](https://github.com/ruwaq/bitcoinbaby)** | Proof-of-Useful-Work mining ecosystem on Bitcoin Testnet4 (Charms, Next.js 16, CF Workers, WebGPU, Transformers.js, **374 commits**) · [API Health](https://bitcoinbaby-api.andeanlabs-58f.workers.dev/health) |
| **Bolivia Blockchain Hackathon** | 2025 | **Winner** | **[ANDE Network](https://github.com/Ande-Labs)** *(part of `@NunaLabsDev`)* | Sovereign EVM rollup on Celestia DA (`Chain ID 6174`), BFT consensus, Token Duality precompile & 80/20 MEV redistribution *(migrating from `@Ande-Labs` → `@NunaLabsDev`; links & explorer refresh in progress)* |

---

## ⚙️ Protocol-Level Rust Contribution

- **[`evstack/ev-reth` PR #76 — `feat(precompiles): add Token Duality precompile`](https://github.com/evstack/ev-reth/pull/76)** (`+1,674 / -4` LOC across 7 Rust files) — Celo-style native-to-ERC-20 Token Duality precompile at `0x00..00FD` with admin/allowlist auth, per-call/per-block rate limits & chainspec activation height. *(Closed upstream without merge; shipped inside our custom ANDE Network rollup fork.)*

---

## ⚡ Core Infrastructure — [`@NunaLabsDev`](https://github.com/NunaLabsDev) *(Stellar Soroban Protocol 30 & ANDE)*

| Project | Role | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[PulseGuard](https://github.com/NunaLabsDev/pulseguard)** | Universal SEP-40 Multi-Oracle Aggregator & fail-closed circuit breaker (Chainlink + RedStone + Reflector + Blend v2 SAC) | Rust, Soroban | Live Testnet `CCBD6OXC...FLOX5` |
| **[ClearRail](https://github.com/NunaLabsDev/clearrail)** | Circle CCTP V2 (`Domain 27`) USDC landing router & Zero-XLM relayer (`CAP-84` `MuxedAddress`, `CRV1` hooks) | Rust, Soroban, TS | [Live Two-Way Lab](https://clearrail.pages.dev) |
| **[AstroGate](https://github.com/NunaLabsDev/astrogate)** | Fair-Flywheel launchpad, Soroswap AMM & Sorobits SEP-50 NFTs | Rust, TS, Cloudflare | [Live Demo](https://astrogate.pages.dev) |
| **[Astro Developer Hub](https://github.com/NunaLabsDev/astro-developers)** | Public SDKs (`@astrowallet/connect`, `@astrowallet/security-shield`), MCP configs & ClaimEscrow V3.1 | Rust, Stellar, MCP | [Docs](https://astro-wallet-docs.pages.dev) |

> *Production-beta companion Telegram Mini Apps **AstroWallet** and **AstroDex** are maintained privately under `@NunaLabsDev`. Legacy `@Ande-Labs` repos (including **ANDE Network**) are scheduled for consolidation into `@NunaLabsDev`.*

---

## 🚧 Active Builds & Hackathon Iterations

Projects shipped for hackathons and continuously iterated or hardened:

| Project | Context | Stack | Status / Links |
| :--- | :--- | :--- | :--- |
| **[Pouch](https://github.com/ruwaq/pouch)** | UXmaxx Hackathon *(Aug 2026)* | Next.js 15, Hono, Particle EIP-7702, Openfort, Arbitrum | AI cashout wallet agent (**224c**) · [Live](https://pouch-orpin.vercel.app) · [Video](https://youtu.be/RJGABnBTd9g) |
| **[CantonVault](https://github.com/ruwaq/CantonVault)** | Build on Canton *(Aug 2026)* | Daml 3.x, Canton 3.5.9, TypeScript | Privacy-first trade finance, **22/22 tests** (**139c**) · [Live](https://canton-vault.pages.dev) · [Video](https://youtu.be/VjrZj5h4ItM) |
| **[AgentShield](https://github.com/ruwaq/AgentShield)** | Somnia Agentathon *(Jul 2026)* | Solidity, Foundry, TS, Somnia LLM | Pre-execution `ALLOW/WARN/BLOCK` risk guard for AI agents |
| **[QURI Protocol](https://github.com/Ande-Labs/QURI-PROTOCOL)** | ICP Bitcoin DeFi *(Dec 2025)* | Rust, ICP Canisters, TS | Bitcoin Runes on ICP: SIWB, Dead Man's Switch & vetKeys (**102c**) |
| **[Yanapa](https://github.com/ruwaq/yanapa)** | Social Good AI *(2026)* | PWA, Offline-First AI | Indigenous languages assistant: ES/QU/AY/GN (**62c**) · [Live](https://yanapa.vercel.app) |
| **[BOBT](https://github.com/Ande-Labs/BOBT)** | Stablecoin *(2025)* | Rust, Soroban, SEP-41 | Bolivian Peso stablecoin contracts (RBAC, pause, freeze/clawback) |
| **[Night Runner](https://github.com/ruwaq/night-runner)** | Autonomous DevTools *(2026)* | Shell, Node, LLM | Overnight autonomous bug-fix & test loop CLI (**28c**) |
| **[NovaTerm](https://github.com/ruwaq/NovaTerm)** | Mobile DevTools *(2026)* | Rust, Kotlin, Android | GPU-accelerated Android terminal tooling (**263c**) |

---

## 🎓 Education & Programmes (Encode Club)

- **Mezo Hack: Building Bitcoin's Future** *(6 weeks, Ended Jun 7, 2026)* — Participant
- **Identity on Chain Educate** *(7 weeks, Ended May 1, 2026)* — Completed
- **Camp Mamo** *(4 weeks, Ended Nov 3, 2025)* — Completed
- **Mezo Pitch Practice Sessions 1 & 2** *(Nov 2025)* — Participant

---

## 🏛️ Prior Track Record — Nuna Project Art *(2021–2024)*

Co-founded an international art & Web3 initiative (July 2021) across Greece, Romania, Spain, Italy, and Peru, launching **`$NUNA`** on **Stellar Mainnet** (1B fixed immutable supply).

**Live On-Chain Metrics** *(Stellar Horizon API, Dec 2026)*:
- **5,515** authorized accounts / trustlines
- **10,316** claimable balances (`53.2M NUNA`)
- **66** liquidity pools (`278.3M NUNA`)
- Active **Soroban SAC** (`CAPIOPSODD5QP4SJNIS4ASUWML4LH7ZEKTAPBJYZSMKXCATEKDZFKLHK`)

Archives: [Nuna-Web](https://github.com/nunalabs/Nuna-Web) *(100+ commits, 2021–2024)* · [Whitepaper (GitBook)](https://github.com/nunalabs/gitbook) · [NunaBlockchain (Cosmos SDK / Go)](https://github.com/nunalabs/NunaBlockchain) · [Stellar Expert ($NUNA)](https://stellar.expert/explorer/public/asset/NUNA-GCX2ENOVSSOOH6G4HIOBMPCBFXHDVDGA546NK3ZFX3NP3QS25BKZBWOW)

---

## Ecosystem & Archives

- Active profile & org: **`@KawsayRuraq`** · [`@NunaLabsDev`](https://github.com/NunaLabsDev)
- Legacy archives (consolidating into `@NunaLabsDev`): [`@Ande-Labs`](https://github.com/Ande-Labs) · [`@ruwaq`](https://github.com/ruwaq) · [`@nunalabs`](https://github.com/nunalabs)
- Responsible disclosure: `security@astronuna.com`

![Meteora](https://github.com/MeteoraAg/.github/blob/main/meteora/meteora-banner.gif?raw=true)

### Building world-class dynamic liquidity pools for Liquidity Providers, Launchpads and Token Launches.

[App](https://app.meteora.ag) · [Docs](https://docs.meteora.ag) · [Discord](https://discord.gg/meteora) · [X](https://x.com/MeteoraAG)

---

## About

Meteora is the dynamic liquidity infrastructure powering Solana’s most successful token launches and biggest LP community. Whether you’re an LP maximizing returns, a launchpad delivering deep day-one liquidity, a team launching a token, or a builder integrating liquidity primitives, Meteora gives you the tools to ship fast with unmatched capital efficiency.

The same battle-tested infrastructure powering Meteora’s DLMM, DAMM, and Dynamic Bonding Curve pools is available to you through robust TypeScript and Rust SDKs, as well as free public REST APIs. We handle the complex math, so you can focus on building your product, with world-class support from the Meteora team that wants you to win.

---

## Products

| Product                 | What it covers                                                                                                                                                                     | Program ID                                    | Code                                                                                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DLMM Pro**            | Meteora’s latest tick-based concentrated liquidity AMM, with multi-range NFT positions, on-chain limit orders, anti-sniper mechanisms, dynamic fees, and granular launch controls. | `dPro1D5wiqnGMH8vMDG23jh35btTHoWdyqXjqkqxe8n` | [Docs](https://docs.meteora.ag/developer-guides/dlmm-pro) [SDK](https://github.com/MeteoraAg/dlmm-pro-sdk)                                                                                   |
| **DLMM**                | Concentrated liquidity in discrete price bins with dynamic, volatility-aware fees, zero-slippage swaps within a bin and native on-chain limit orders.                              | `LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo` | [Docs](https://docs.meteora.ag/developer-guides/dlmm) [SDK](https://github.com/MeteoraAg/dlmm-sdk)                                                                                           |
| **DAMM v2**             | Constant-product AMM with position NFTs, optional concentrated price ranges or full-range compounding liquidity, and built-in anti-sniper suite.                                   | `cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG` | [Docs](https://docs.meteora.ag/developer-guides/damm-v2) [SDK](https://github.com/MeteoraAg/damm-v2-sdk) [Program](https://github.com/MeteoraAg/damm-v2)                                     |
| **DBC**                 | Fully customizable bonding curves for token launches that auto-graduate to a DAMM v2 pool once the quote threshold is hit, with built-in anti-sniper mechanisms.                   | `dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN` | [Docs](https://docs.meteora.ag/developer-guides/dbc) [SDK](https://github.com/MeteoraAg/dynamic-bonding-curve-sdk) [Program](https://github.com/MeteoraAg/dynamic-bonding-curve)             |
| **Presale Vault**       | Run token presales in Fixed Price, FCFS, or Pro Rata mode, with public or allowlisted escrows and lock or linear vesting.                                                          | `presSVxnf9UU8jMxhgSMqaRwNiT36qeBdNeTRKjTdbj` | [Docs](https://docs.meteora.ag/developer-guides/presale-vault) [SDK](https://github.com/MeteoraAg/presale-sdk)                                                                               |
| **Alpha Vault**         | Quote deposits before a Launch Pool opens. The vault buys during the protected window and distributes the bought token. Works with DLMM and DAMM v2.                               | `vaU6kP7iNEGkbmPkLmZfGwiGxd4Mob24QQCie5R9kd2` | [Docs](https://docs.meteora.ag/developer-guides/alpha-vault) [SDK](https://github.com/MeteoraAg/alpha-vault-sdk)                                                                             |
| **Met Lock**            | Lock team, investor and community tokens, and release them on a cliff and periodic schedule. Supports batch locks from a Merkle root and Token 2022.                               | `LocpQgucEQHbqNABEYvBvwoxCPsSbG91A1QaQhQQqjn` | [Docs](https://docs.meteora.ag/developer-guides/met-lock) [SDK](https://github.com/MeteoraAg/met-lock-sdk)                                                                                   |
| **Dynamic Fee Sharing** | One token vault, split across 2 to 5 recipients, claimed on-chain. Works with DAMM v2 and DBC.                                                                                     | `dfsdo2UqvwfN8DuUVrMRNfQe11VaiNoKcMqLHVvDPzh` | [Docs](https://docs.meteora.ag/developer-guides/dynamic-fee-sharing) [SDK](https://github.com/MeteoraAg/dynamic-fee-sharing-sdk) [Program](https://github.com/MeteoraAg/dynamic-fee-sharing) |
| **Zap**                 | Zap in or Zap out of a DLMM Pro, DLMM or DAMM v2 position.                                                                                                                         | `zapvX9M3uf5pvy4wRPAbQgdQsM1xmuiFnkfHKPvwMiz` | [Docs](https://docs.meteora.ag/developer-guides/zap) [SDK](https://github.com/MeteoraAg/zap-sdk)                                                                                             |

---

## Resources

| Resource                        | What it is                                                                                                                                                                                                                                                                                                                                                                        |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Meteora Invent**              | [meteora-invent](https://github.com/MeteoraAg/meteora-invent). Includes an Actions CLI, Agent Skills, and a Launchpad Scaffold.                                                                                                                                                                                                                                                   |
| **CPI Examples**                | Anchor programs that call Meteora from your own program: [DLMM Pro](https://github.com/MeteoraAg/dlmm-pro-sdk/tree/main/examples/cpi), [DLMM](https://github.com/MeteoraAg/dlmm-sdk/tree/main/examples/cpi), [DAMM v2](https://github.com/MeteoraAg/damm-v2-sdk/tree/main/examples/cpi) and [DBC](https://github.com/MeteoraAg/dynamic-bonding-curve-sdk/tree/main/examples/cpi). |
| **Meteora Launch Stack**        | [launch.meteora.ag](https://launch.meteora.ag). Create a DBC config key or browse the Meteora Launch Stack.                                                                                                                                                                                                                                                                       |
| **Meteora DBC Manual Migrator** | [migrator.meteora.ag](https://migrator.meteora.ag). Migrate devnet and mainnet tokens.                                                                                                                                                                                                                                                                                            |
| **Meteora Brand Kit**           | [brand-kit](https://github.com/MeteoraAg/brand-kit).                                                                                                                                                                                                                                                                                                                              |

`mcp.json`:

```json
{
  "mcpServers": {
    "meteora": {
      "url": "https://docs.meteora.ag/mcp"
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http meteora https://docs.meteora.ag/mcp
```

---

## Quick start

Install the SDK you need, then create a client from a mainnet RPC. These SDKs are built on `@solana/kit`, which is a peer dependency. DLMM creates one client per pool. DLMM Pro, DAMM v2, and DBC each create one client for every pool on that RPC. Program IDs are the same on mainnet and devnet. Replace `POOL_ADDRESS` with a pool on that cluster.

```bash
npm install @meteora-ag/dlmm-pro-sdk @meteora-ag/dlmm @meteora-ag/cp-amm-sdk @meteora-ag/dynamic-bonding-curve-sdk @solana/kit
```

```typescript
import { address, createSolanaRpc } from "@solana/kit";
import { DlmmProClient } from "@meteora-ag/dlmm-pro-sdk";
import DLMM from "@meteora-ag/dlmm";
import { CpAmm } from "@meteora-ag/cp-amm-sdk";
import { DynamicBondingCurveClient } from "@meteora-ag/dynamic-bonding-curve-sdk";

const rpc = createSolanaRpc("https://api.mainnet-beta.solana.com");
const poolAddress = address("POOL_ADDRESS");

// DLMM Pro. One client covers every pool.
const dlmmPro = new DlmmProClient(rpc);
const dlmmProPool = await dlmmPro.state.fetchPool(poolAddress);

// DLMM. One client per pool. This address is the getting-started example.
const dlmmPool = await DLMM.create(rpc, poolAddress, {
  cluster: "mainnet-beta",
});

// DAMM v2
const cpAmm = new CpAmm(rpc);
const dammPool = await cpAmm.fetchPoolState(poolAddress);

// DBC
const dbc = new DynamicBondingCurveClient(rpc);
const dbcPool = await dbc.state.getPool(poolAddress);
```

Getting started: [DLMM Pro](https://docs.meteora.ag/developer-guides/dlmm-pro/typescript-sdk/getting-started) · [DLMM](https://docs.meteora.ag/developer-guides/dlmm/typescript-sdk/getting-started) · [DAMM v2](https://docs.meteora.ag/developer-guides/damm-v2/typescript-sdk/getting-started) · [DBC](https://docs.meteora.ag/developer-guides/dbc/typescript-sdk/getting-started).

---

## Security

To report a vulnerability in DLMM Pro, DLMM, DAMM v2, or DBC, email [security_met@meteora.ag](mailto:security_met@meteora.ag). Do not post the details publicly before it is fixed.

Include the following in the email:

- The affected program and version or commit.
- A description of the vulnerability, any required conditions, and its impact.
- Steps to reproduce the issue.

Attach supporting files only when they are necessary. Markdown files and source code needed to reproduce the issue are accepted. Reports that contain archives (ZIP, RAR, or TAR), PDFs, compiled binaries, or executable files will not be reviewed.

Published reviews are in the [audit index](https://docs.meteora.ag/resources/audits/overview).

---

## Links

[Discord](https://discord.gg/meteora) · [X](https://x.com/MeteoraAG) · [Blog](https://blog.meteora.ag) · [YouTube](https://www.youtube.com/@meteora-ag) · [LinkedIn](https://www.linkedin.com/company/meteora-ag/)

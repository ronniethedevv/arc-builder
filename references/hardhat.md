# Hardhat config for Arc Testnet

Hardhat is documented as compatible with Arc but the docs do not provide an official `hardhat.config.ts`. The Arc-recommended path is Foundry (see SKILL.md). Use this only if the user explicitly needs Hardhat.

## hardhat.config.ts

```typescript
import { HardhatUserConfig } from "hardhat/config";
import "@nomicfoundation/hardhat-toolbox";

const config: HardhatUserConfig = {
  solidity: {
    version: "0.8.30",  // matches the pragma in Arc's official tutorial
    settings: {
      // evmVersion: "prague" likely correct since Arc targets Prague,
      // but not explicitly documented — verify before relying on it
    },
  },
  networks: {
    arcTestnet: {
      url: "https://rpc.testnet.arc.network",
      chainId: 5042002,
      accounts: [process.env.PRIVATE_KEY!],
    },
  },
};

export default config;
```

Alternative RPC endpoints if the default rate-limits or fails:

- `https://rpc.blockdaemon.testnet.arc.network`
- `https://rpc.drpc.testnet.arc.network`
- `https://rpc.quicknode.testnet.arc.network`

## Deploy

```bash
npx hardhat run scripts/deploy.ts --network arcTestnet
```

## What is NOT documented

- Optimizer settings — pick sensible defaults but warn the user
- `evmVersion: "prague"` — likely correct given Arc's Prague target, but unconfirmed
- Verification plugin support for arcscan.app — not documented; the explorer is Blockscout-based, so the standard Blockscout verification plugin may work

# arc-builder

A Claude Code skill for building applications on [Arc](https://arc.network), Circle's EVM-compatible Layer-1 blockchain where USDC is the native gas token.

Arc looks EVM-compatible on the surface but has critical differences — USDC as gas with dual 18/6 decimal representation, deterministic sub-second finality, disabled `prevrandao`, disabled blobs, USDC blocklist enforcement — that will cause broken code if you rely on generic Ethereum knowledge. This skill teaches Claude how to get it right.

## What's included

- **SKILL.md** — Full Arc development reference: network params, USDC decimal trap, EVM differences, footgun list, golden paths for Foundry, viem, ethers, and browser wallet integration
- **references/circle-sdk.md** — Circle managed wallets, Gas Station, pre-audited contract templates
- **references/ethers-v6.md** — Ethers v6 client setup for Arc Testnet
- **references/hardhat.md** — Hardhat config (Foundry is the recommended path)

## Install

### Option 1: Clone directly

```bash
git clone https://github.com/ronniethedevv/arc-builder.git ~/.claude/skills/arc-builder
```

### Option 2: Manual copy

```bash
git clone https://github.com/ronniethedevv/arc-builder.git
cp -r arc-builder ~/.claude/skills/arc-builder
```

Restart Claude Code after installing. Skills are loaded at session startup.

### Option 3: Upload to claude.ai

For users on Free, Pro, or Max plans:

1. Go to [claude.ai/customize/skills](https://claude.ai/customize/skills) or click **Customize → Skills** in the left sidebar
2. Click the **"+"** button, then **"+ Create skill"**
3. Drag and drop `SKILL.md` (or download this repo as a `.zip` and upload that)
4. The skill appears in your Personal skills list, enabled by default
5. Toggle it on/off anytime — Claude will automatically use it when relevant

**Requirements:**
- "Code execution and file creation" must be enabled in settings
- Custom skills are private to your account unless explicitly shared
- The skill description in YAML frontmatter determines when Claude activates it

## Verify

Start a new Claude Code session and ask:

> "What chain ID does Arc Testnet use?"

Claude should answer `5042002` without hesitation and mention USDC as the native gas token.

## When does it activate?

The skill triggers when you mention Arc, Arc Network, Arc Testnet, Circle's L1, deploying to Arc, USDC-native chain, Arc smart contracts, Arc dApps, or Arc wallet integration — even without saying "skill".

## Topics covered

- Network parameters (RPC, chain ID, explorer, faucet)
- The USDC decimal trap (18 vs 6 decimals)
- EVM differences from Ethereum mainnet
- Fee model (EIP-1559 with EWMA smoothing)
- Deterministic finality (1 confirmation = final)
- Contract deployment with Foundry
- viem and ethers v6 client setup
- Browser wallet integration (MetaMask)
- Circle SDK path (managed wallets, Gas Station, templates)
- CCTP v2 bridging
- Account abstraction providers
- 15 documented footguns and how to avoid them

## License

MIT

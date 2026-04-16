---
name: arc-builder
description: Build applications on Arc, Circle's EVM-compatible Layer-1 blockchain where USDC is the native gas token. Use this skill whenever the user mentions Arc, Arc Network, Arc Testnet, Circle's L1, building on Arc, deploying to Arc, USDC-native chain, or asks for help with Arc smart contracts, Arc dApps, Arc wallet integration, or any Arc-specific tooling — even if they don't explicitly say "skill". Arc looks EVM-compatible on the surface but has critical differences (USDC as gas with dual 18/6 decimal representation, deterministic sub-second finality, disabled prevrandao, disabled blobs, USDC blocklist enforcement) that will cause Claude to ship broken code if it relies on generic Ethereum knowledge.
---

# Arc Builder

Arc is **not** Ethereum and **not** a rollup. Do not suggest ETH-based gas patterns, MetaMask defaults, ethers/viem chain configs from memory, Hardhat assumptions, or any Solidity that uses `block.prevrandao`, `selfdestruct` in constructors, EIP-4844 blobs, or strictly increasing `block.timestamp`. Read this entire file before writing any Arc code.

## Mental model

Arc is a public, EVM-compatible Layer-1 built by Circle, purpose-built for stablecoin-native finance (payments, FX, lending, capital markets). Consensus is **Malachite** (a Tendermint BFT implementation) running Proof-of-Authority with permissioned regulated-institution validators. Execution is **Reth** (Rust Ethereum client) targeting the **Prague** EVM hard fork. The single most important architectural fact: **USDC is the native gas token** — there is no separate L1 token, no ETH, no volatile gas asset. All fees, balances, and `msg.value` are denominated in USDC.

Closest cousin: Tendermint-BFT-plus-EVM chains like Sei v1 or Injective. Key difference from those: Arc uses Reth (not Cosmos SDK modules) and uses USDC as gas (not a custom token).

What Arc is NOT:
- Not a rollup or L2 — sovereign L1, no settlement to Ethereum
- Not general-purpose — explicitly focused on real-world economic activity
- Not permissionless at the validator level (network is public for users/devs, but validators are permissioned)
- Not ETH-denominated — there is no native volatile token
- No beacon chain, no EIP-4844 blob support, no `PREV_RANDAO` randomness

## Network parameters (Arc Testnet — the only public network)

Arc has no mainnet yet. All work happens on Arc Testnet.

| Property | Value |
|---|---|
| Network name | `Arc Testnet` |
| Chain ID (decimal) | `5042002` |
| Chain ID (hex) | `0x4CF1A2` |
| RPC (HTTP) | `https://rpc.testnet.arc.network` |
| RPC (WebSocket) | `wss://rpc.testnet.arc.network` |
| Alternative RPCs | `https://rpc.blockdaemon.testnet.arc.network`, `https://rpc.drpc.testnet.arc.network`, `https://rpc.quicknode.testnet.arc.network` |
| Explorer | `https://testnet.arcscan.app` (Blockscout) |
| Faucet | `https://faucet.circle.com` (select "Arc Testnet") |
| Native currency | USDC (18 decimals natively) |
| Min base fee | ~160 Gwei → set `maxFeePerGas ≥ 160 Gwei` |
| Target tx cost | ~$0.01 |
| Finality | Deterministic, <1 second. **1 confirmation = final.** |
| EVM target | Prague hard fork |
| Node.js minimum | v22+ for any Node-based tooling |

## The USDC decimal trap (read this twice)

This is the single biggest source of bugs on Arc. USDC exists in two representations on the same chain:

- **Native balance** (what `address(...).balance` and `eth_getBalance` return, what `msg.value` carries): **18 decimals**
- **ERC-20 interface** at `0x3600000000000000000000000000000000000000`: **6 decimals**

These are the same underlying USDC. ERC-20 transfers are reflected in the native balance and vice versa — no `payable`/`receive` is needed in Solidity to receive value via the ERC-20 interface. But the numeric values are off by a factor of 10¹². Mixing them silently produces amounts wrong by a trillion.

```solidity
// WRONG — these are not directly comparable
uint256 nativeBalance = address(this).balance;                              // 18 decimals
uint256 erc20Balance  = IERC20(0x3600000000000000000000000000000000000000)
                          .balanceOf(address(this));                        // 6 decimals

// CORRECT — normalize before comparing
// nativeBalance / 1e12 == erc20Balance
```

The Arc docs recommend that **application code should rely on the ERC-20 interface for reading balances and sending transfers**. Use the native representation only when you actually need the 18-decimal precision (sub-micro-USDC amounts) or are working with `msg.value` semantics.

Two related rules:
- **Tiny amounts**: amounts smaller than 1 × 10⁻⁶ USDC cannot be transferred via the ERC-20 interface (they round to zero). Use native transfers if you need sub-micro precision.
- **Display labels**: `viem`/`ethers` will format native values with helpers named after Ethereum (`formatEther`, `parseEther`). The math is correct (both are 18 decimals), but the *label* must say USDC, not ETH.

## EVM differences from Ethereum mainnet

Every one of these will cause broken code if Claude reaches for the standard Ethereum pattern. Memorize the list.

- **Gas token is USDC**, not ETH. Display, accounting, and UX all denominate in USD.
- **`block.prevrandao` is always `0`.** Do not use for randomness — use an external VRF.
- **Block timestamps may repeat.** Sub-second blocks can share the same `block.timestamp`. Never write `require(block.timestamp > lastTimestamp)`. Use `>=` and explicit cooldown periods.
- **`SELFDESTRUCT` reverts during deployment** if it would send value to self. Do not use `selfdestruct` in constructors. Use a withdrawal pattern instead.
- **EIP-4844 blob transactions (Type 3) are disabled.** Use Type 0 or Type 2 (EIP-1559) only.
- **No beacon chain.** `PARENT_BEACON_BLOCK_ROOT` returns `keccak256(RLP(header))` of the parent execution payload header, not an SSZ beacon root. Any contract expecting beacon-chain semantics will get wrong data.
- **USDC blocklist is enforced at multiple stages.** Pre-mempool: blocklisted senders are rejected with no gas charged. Runtime: transfers to/from blocklisted addresses revert (gas consumed). Do not assume a transaction that entered the mempool will succeed.
- **`maxFeePerGas` must be ≥ 160 Gwei** on testnet, or the transaction may stall indefinitely.
- **Finality is instant and deterministic.** Do not wait for multiple confirmations. Do not write reorg-handling logic. `tx.wait(1)` is sufficient and final.

## Fee model

Fees are EIP-1559–style with an exponentially weighted moving average (EWMA) smoothing the base fee instead of per-block recalculation. The base fee adjusts gradually rather than spiking.

- Formula: `fee = gasUsed × baseFee` (denominated in USDC)
- Minimum base fee on testnet: ~160 Gwei
- Target cost: ~$0.01 per transaction
- Sender pays in USDC. Programmatic sponsorship via account abstraction providers (Biconomy, Pimlico, ZeroDev, Circle Wallets) — see references/account-abstraction.md.
- Multi-stablecoin fee payment (EURC, USDT, MXNB) is on the roadmap, not yet live.

Always fetch fee data dynamically rather than hardcoding:

```typescript
// viem
const { maxFeePerGas, maxPriorityFeePerGas } = await publicClient.estimateFeesPerGas();

// ethers v6
const feeData = await provider.getFeeData();
```

## Finality and transaction UX

Arc has no "probably final" state. A transaction is either unconfirmed or final. Once a block is committed it is irreversible — no reorgs are possible.

The canonical UX:
- **Pending**: tx submitted, not yet in a block
- **Final**: tx included in a block (1 confirmation)

Do not show a confirmation counter. Do not write rollback logic. Do not wait for N additional blocks. Offchain systems can safely act on events after a single confirmation.

```typescript
// viem
const receipt = await publicClient.waitForTransactionReceipt({ hash });
// receipt.status === "success" → final, irreversible

// ethers v6
const receipt = await tx.wait(1);  // 1 is enough on Arc
```

When using Circle's SDK rather than raw RPC, transaction status moves `INITIATED` → `PENDING` → `COMPLETE`. Poll `GET /transactions/{id}` until `state === "COMPLETE"`. A successful API response is *not* confirmation that the transaction has been mined.

## Key contract addresses (Arc Testnet)

| Contract | Address | Notes |
|---|---|---|
| USDC (ERC-20 interface) | `0x3600000000000000000000000000000000000000` | 6 decimals — see decimal trap above |
| EURC | `0x89B50855Aa3bE2F677cD6303Cec089B5F319D72a` | 6 decimals |
| USYC | `0xe9185F0c5F296Ed1797AaE4238D26CCaBEadb86C` | 6 decimals, permissioned (institutional) |
| TokenMessengerV2 (CCTP) | `0x8FE6B999Dc680CcFDD5Bf7EB0974218be2542DAA` | CCTP domain 26 |
| MessageTransmitterV2 (CCTP) | `0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275` | CCTP domain 26 |
| GatewayWallet | `0x0077777d7EBA4688BDeF3E311b846F25870A19B9` | Chain-abstracted USDC |
| GatewayMinter | `0x0022222ABE238Cc2C7Bb1f21003F0a260052475B` | |
| FxEscrow (StableFX) | `0x867650F5eAe8df91445971f14d89fd84F0C9a9f8` | Stablecoin FX settlement |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` | Required for StableFX |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` | Standard address, batched calls |
| CREATE2 Factory | `0x4e59b44847b379578588920cA78FbF26c0B4956C` | Standard address |

CCTP is at v2 on Arc — the contracts are `TokenMessengerV2` / `MessageTransmitterV2`, not v1. Do not use v1 addresses from other chains.

## Golden path: deploy a contract with Foundry

This is the documented quickstart. There is no Arc-specific scaffolding tool — Foundry works as-is.

### Install Foundry

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup   # installs forge, cast, anvil, chisel
```

### Scaffold

```bash
forge init hello-arc && cd hello-arc
```

### Configure environment

```bash
cat > .env <<'EOF'
ARC_TESTNET_RPC_URL="https://rpc.testnet.arc.network"
PRIVATE_KEY="0x..."
EOF
source .env
```

### The contract

Replace `src/Counter.sol` with `src/HelloArchitect.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

contract HelloArchitect {
    string private greeting;
    event GreetingChanged(string newGreeting);

    constructor() {
        greeting = "Hello Architect!";
    }

    function setGreeting(string memory newGreeting) public {
        greeting = newGreeting;
        emit GreetingChanged(newGreeting);
    }

    function getGreeting() public view returns (string memory) {
        return greeting;
    }
}
```

### The test

`test/HelloArchitect.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import "forge-std/Test.sol";
import "../src/HelloArchitect.sol";

contract HelloArchitectTest is Test {
    HelloArchitect helloArchitect;

    function setUp() public {
        helloArchitect = new HelloArchitect();
    }

    function testInitialGreeting() public view {
        assertEq(helloArchitect.getGreeting(), "Hello Architect!");
    }

    function testSetGreeting() public {
        helloArchitect.setGreeting("Welcome to Arc Chain!");
        assertEq(helloArchitect.getGreeting(), "Welcome to Arc Chain!");
    }

    function testGreetingChangedEvent() public {
        vm.expectEmit(true, true, true, true);
        emit HelloArchitect.GreetingChanged("Building on Arc!");
        helloArchitect.setGreeting("Building on Arc!");
    }
}
```

### Build, test, fund, deploy

```bash
forge test
forge build

cast wallet new                       # generate keypair
# fund the address at https://faucet.circle.com → "Arc Testnet"

forge create src/HelloArchitect.sol:HelloArchitect \
  --rpc-url $ARC_TESTNET_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast
```

### Read and write from the CLI

```bash
cast call $CONTRACT_ADDRESS "getGreeting()(string)" \
  --rpc-url $ARC_TESTNET_RPC_URL

cast send $CONTRACT_ADDRESS "setGreeting(string)" "New greeting!" \
  --rpc-url $ARC_TESTNET_RPC_URL \
  --private-key $PRIVATE_KEY
```

Verify on `https://testnet.arcscan.app`.

## Golden path: viem client (read, write, subscribe)

`viem` is the recommended TypeScript client. For ethers v6 see `references/ethers-v6.md`.

### Chain definition

```typescript
import { defineChain } from "viem";

export const arcTestnet = defineChain({
  id: 5_042_002,
  name: "Arc Testnet",
  nativeCurrency: { name: "USDC", symbol: "USDC", decimals: 18 },
  rpcUrls: {
    default: {
      http: ["https://rpc.testnet.arc.network"],
      webSocket: ["wss://rpc.testnet.arc.network"],
    },
  },
  blockExplorers: {
    default: { name: "Arcscan", url: "https://testnet.arcscan.app" },
  },
  testnet: true,
});
```

### Read, write, and subscribe

```typescript
import {
  createPublicClient,
  createWalletClient,
  http,
  webSocket,
  getContract,
} from "viem";
import { privateKeyToAccount } from "viem/accounts";

const HELLO_ARCHITECT_ABI = [
  { type: "function", name: "getGreeting", inputs: [], outputs: [{ type: "string" }], stateMutability: "view" },
  { type: "function", name: "setGreeting", inputs: [{ name: "newGreeting", type: "string" }], outputs: [], stateMutability: "nonpayable" },
  { type: "event", name: "GreetingChanged", inputs: [{ name: "newGreeting", type: "string", indexed: false }], anonymous: false },
] as const;

const CONTRACT_ADDRESS = "0x..." as `0x${string}`;
const account = privateKeyToAccount("0x..." as `0x${string}`);

const publicClient = createPublicClient({
  chain: arcTestnet,
  transport: http("https://rpc.testnet.arc.network"),
});

const walletClient = createWalletClient({
  account,
  chain: arcTestnet,
  transport: http("https://rpc.testnet.arc.network"),
});

// Read
const greeting = await publicClient.readContract({
  address: CONTRACT_ADDRESS,
  abi: HELLO_ARCHITECT_ABI,
  functionName: "getGreeting",
});

// Write
const txHash = await walletClient.writeContract({
  address: CONTRACT_ADDRESS,
  abi: HELLO_ARCHITECT_ABI,
  functionName: "setGreeting",
  args: ["Building on Arc!"],
});
const receipt = await publicClient.waitForTransactionReceipt({ hash: txHash });
// receipt.status === "success" → final on Arc

// Subscribe to events over WebSocket
const wsClient = createPublicClient({
  chain: arcTestnet,
  transport: webSocket("wss://rpc.testnet.arc.network"),
});

const unwatch = wsClient.watchContractEvent({
  address: CONTRACT_ADDRESS,
  abi: HELLO_ARCHITECT_ABI,
  eventName: "GreetingChanged",
  onLogs: (logs) => {
    for (const log of logs) {
      console.log("GreetingChanged →", log.args.newGreeting);
    }
  },
});
// call unwatch() to stop
```

## Golden path: browser wallet integration (MetaMask + viem)

### Add/switch network

`wallet_addEthereumChain` parameters:

```typescript
const ARC_TESTNET_CHAIN_PARAMS = {
  chainId: "0x4CF1A2",  // 5042002
  chainName: "Arc Testnet",
  nativeCurrency: { name: "USDC", symbol: "USDC", decimals: 18 },
  rpcUrls: ["https://rpc.testnet.arc.network"],
  blockExplorerUrls: ["https://testnet.arcscan.app"],
};

async function ensureArcNetwork(provider) {
  try {
    await provider.request({
      method: "wallet_switchEthereumChain",
      params: [{ chainId: "0x4CF1A2" }],
    });
  } catch (err: any) {
    if (err.code === 4902) {
      // chain not yet added
      await provider.request({
        method: "wallet_addEthereumChain",
        params: [ARC_TESTNET_CHAIN_PARAMS],
      });
    } else {
      throw err;
    }
  }
}
```

### Connect, sign, verify, transfer

```typescript
import { createWalletClient, createPublicClient, custom, http, parseUnits, verifyMessage, erc20Abi } from "viem";

const provider = window.ethereum!;
await ensureArcNetwork(provider);
const [address] = await provider.request({ method: "eth_requestAccounts" });

const walletClient = createWalletClient({
  account: address as `0x${string}`,
  chain: arcTestnet,
  transport: custom(provider),
});

const publicClient = createPublicClient({
  chain: arcTestnet,
  transport: http("https://rpc.testnet.arc.network"),
});

// Sign
const message = "Hello from Arc Testnet!";
const signature = await walletClient.signMessage({
  account: address as `0x${string}`,
  message,
});

// Verify off-chain
const isValid = await verifyMessage({
  address: address as `0x${string}`,
  message,
  signature,
});

// Send USDC as native value (18 decimals)
const nativeTxHash = await walletClient.sendTransaction({
  to: "0xRECIPIENT" as `0x${string}`,
  value: parseUnits("1.0", 18),  // 1 USDC, native representation
});

// OR send USDC via the ERC-20 interface (6 decimals) — recommended for app code
const erc20TxHash = await walletClient.writeContract({
  address: "0x3600000000000000000000000000000000000000",
  abi: erc20Abi,
  functionName: "transfer",
  args: [
    "0xRECIPIENT" as `0x${string}`,
    parseUnits("1.0", 6),  // 1 USDC, ERC-20 representation
  ],
});
```

For on-chain signature verification, prefer OpenZeppelin's `ECDSA` library over hand-rolled `ecrecover` — it handles signature malleability and length checks. Arc targets Prague so standard `ecrecover` works, but the docs do not provide a canonical Arc example.

## Footgun list (every one of these is a real shipped bug pattern)

### 1. Mixing 18-decimal native USDC with 6-decimal ERC-20 USDC
Off by 10¹². See "USDC decimal trap" above. Always call `decimals()` on the ERC-20 interface; use the ERC-20 path in app code unless you specifically need 18-decimal precision.

### 2. Transferring sub-micro USDC via the ERC-20 interface
Amounts smaller than 1 × 10⁻⁶ USDC round to zero through the ERC-20. Use native transfers for sub-micro precision.

### 3. Waiting for multiple confirmations
Arc has deterministic finality. `tx.wait(12)` is wasted time. Use `tx.wait(1)` and act on the result immediately.

### 4. Using `block.prevrandao` for randomness
Always `0` on Arc. Use an external VRF.

### 5. Labeling fees as ETH in the UI
Math is correct (18 decimals like ETH), but the unit is USDC. Format with `formatEther` and label as USDC.

### 6. Assuming strictly increasing `block.timestamp`
Sub-second blocks can share a timestamp. Use `>=` and explicit cooldowns:

```solidity
// WRONG
require(block.timestamp > lastActionTimestamp, "Too soon");
// CORRECT
require(block.timestamp >= lastActionTimestamp + cooldownPeriod, "Too soon");
```

### 7. Calling `selfdestruct` during deployment
Reverts on Arc. Use a withdrawal pattern instead — `payable(owner).transfer(address(this).balance)`.

### 8. Setting `maxFeePerGas` below 160 Gwei
Transaction stalls. Always fetch fee data dynamically via `estimateFeesPerGas` (viem) or `getFeeData` (ethers).

### 9. Ignoring USDC blocklist behavior
Blocklisted sender → pre-mempool rejection, no gas. Blocklisted recipient → runtime revert, gas consumed. A tx entering the mempool is not a guarantee of success. Handle reverts gracefully and check blocklist status before constructing high-value transfers.

### 10. Treating Circle SDK `INITIATED` as `COMPLETE`
The Circle Wallets/Contracts SDK returns `INITIATED` immediately. Poll `GET /transactions/{id}` until `state === "COMPLETE"` (or `FAILED`). See `references/circle-sdk.md`.

### 11. Wrong chain ID
Arc Testnet is `5042002` (`0x4CF1A2`). Defaulting to `1` (Ethereum) or any other chain ID will silently sign for the wrong network.

### 12. Using EIP-4844 blob transactions (Type 3)
Disabled on Arc despite the Prague target. Use Type 0 or Type 2.

### 13. Reading `PARENT_BEACON_BLOCK_ROOT` as a beacon root
Returns `keccak256(RLP(header))` of the parent execution header. No beacon chain exists.

### 14. Creating EOA wallets when you need Gas Station
Circle Gas Station auto-sponsorship requires SCA wallets (`accountType: "SCA"`). EOAs do not get sponsorship.

### 15. Forgetting Permit2 allowance for StableFX
StableFX uses Permit2 (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) to pull USDC. Approve Permit2 before any FX trade.

## Stale-knowledge pitfalls (things older training data will get wrong)

- **No mainnet exists yet.** Any code targeting an Arc mainnet RPC or chain ID is wrong. Only `5042002` testnet.
- **USDC, not ETH, for gas.** Generic EVM knowledge will assume ETH; correct it.
- **Prague hard fork**, not Shanghai or Cancun. Blobs disabled, `selfdestruct` restricted, `prevrandao` zero.
- **CCTP v2** on Arc — use `TokenMessengerV2` / `MessageTransmitterV2` addresses, not v1.
- **Circle npm scope is `@circle-fin/`**, not `@circle/` or `@arc/`. Examples: `@circle-fin/developer-controlled-wallets`, `@circle-fin/smart-contract-platform`, `@circle-fin/bridge-kit`.
- **Node binaries** are `arc-node-execution`, `arc-node-consensus`, `arc-snapshots` (not generic Reth/Geth).

## Alternative paths and ecosystem (summaries with pointers)

### Ethers v6 instead of viem
Ethers v6 works equivalently. See `references/ethers-v6.md` for the full client (providers, contract reads/writes, WebSocket subscriptions).

### Hardhat instead of Foundry
Hardhat is documented as compatible but no official Hardhat config is provided. See `references/hardhat.md` for a constructed-from-docs config. The Arc-documented path is Foundry.

### Circle managed wallets (SCA + Gas Station + pre-audited templates)
If the user mentions Circle Wallets, Gas Station, sponsored gas, Dev-Controlled Wallets, SCA wallets, or wants pre-audited ERC-20/721/1155/Airdrop templates without writing Solidity, switch to the Circle SDK path. See `references/circle-sdk.md` for the full TypeScript flow (wallet creation, template deploy, contract execution, polling for completion).

### Bridging USDC into Arc (CCTP)
Use `@circle-fin/bridge-kit` with `@circle-fin/adapter-circle-wallets`. Permissionless burn-and-mint via CCTP v2. Supported source testnets: ETH-SEPOLIA, AVAX-FUJI, MATIC-AMOY, SOL-DEVNET, ARB-SEPOLIA, UNI-SEPOLIA, BASE-SEPOLIA, OP-SEPOLIA, MONAD-TESTNET. Arc CCTP domain is `26`.

### Account abstraction
ERC-4337 is supported. Documented providers: Biconomy, Blockradar, Circle Wallets, Crossmint, Dynamic, Para, Pimlico, Privy, Thirdweb, Turnkey, ZeroDev. The docs do not specify default bundler endpoints — use the provider's standard endpoint.

### Indexers
Documented options: Envio (HyperIndex), Goldsky (Subgraphs + Mirror), The Graph, Thirdweb Insight.

### Node providers (when public RPC is not enough)
Public RPC rate limits are not documented. If you see 429s or timeouts, switch to Alchemy, Blockdaemon, dRPC, or QuickNode, or run your own node.

### Sample apps documented by Circle
- **Arc Commerce** — USDC payments with Dev-Controlled Wallets, Next.js, Supabase
- **Arc Multi-chain Wallet** — unified USDC balance + cross-chain transfers via Gateway
- **Arc Escrow** — AI-validated work + USDC settlement, Refund Protocol
- **Arc Fintech** — multichain treasury, Gateway + Bridge Kit

## Things the Arc docs do NOT pin (treat as Ethereum defaults, but verify before relying on them)

The following are not documented as Arc-specific values. Default to Ethereum mainnet defaults but warn the user before shipping anything that pushes these limits:

- Block gas limit (Ethereum default: 30,000,000)
- Max contract size, EIP-170 (Ethereum default: 24,576 bytes)
- Max initcode size, EIP-3860 (Ethereum default: 49,152 bytes)
- Stack depth (Ethereum default: 1,024)
- Public RPC rate limits

Also not documented: slashing conditions (validators are PoA, accountability is institutional), exact signed-transaction JSON shape (standard EIP-1559 Type 2 applies), data availability layer (appears monolithic — full nodes re-execute everything).

## Authoritative sources

| Topic | URL |
|---|---|
| Welcome | https://docs.arc.network/arc/concepts/welcome-to-arc |
| System overview | https://docs.arc.network/arc/concepts/system-overview |
| Consensus layer | https://docs.arc.network/arc/concepts/consensus-layer |
| Execution layer | https://docs.arc.network/arc/concepts/execution-layer |
| Deterministic finality | https://docs.arc.network/arc/concepts/deterministic-finality |
| Stable fee design | https://docs.arc.network/arc/concepts/stable-fee-design |
| Connect to Arc | https://docs.arc.network/arc/references/connect-to-arc |
| EVM compatibility | https://docs.arc.network/arc/references/evm-compatibility |
| Gas and fees | https://docs.arc.network/arc/references/gas-and-fees |
| Contract addresses | https://docs.arc.network/arc/references/contract-addresses |
| Sample applications | https://docs.arc.network/arc/references/sample-applications |
| Deploy on Arc (Foundry) | https://docs.arc.network/arc/tutorials/deploy-on-arc |
| Deploy contracts (Circle SDK) | https://docs.arc.network/arc/tutorials/deploy-contracts |
| Interact with contracts | https://docs.arc.network/arc/tutorials/interact-with-contracts |
| Bridge USDC to Arc | https://docs.arc.network/arc/tutorials/bridge-usdc-to-arc |
| Monitor contract events | https://docs.arc.network/arc/tutorials/monitor-contract-events |
| Account abstraction | https://docs.arc.network/arc/tools/account-abstraction |
| Block explorers | https://docs.arc.network/arc/tools/block-explorers |
| Node providers | https://docs.arc.network/arc/tools/node-providers |
| Data indexers | https://docs.arc.network/arc/tools/data-indexers |

When in doubt about a value not covered in this skill, link the user to the relevant page above rather than guessing.

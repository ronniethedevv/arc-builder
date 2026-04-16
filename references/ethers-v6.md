# Ethers v6 client for Arc Testnet

Use this when the user prefers ethers v6 over viem. Install: `npm install ethers@6`. Requires Node.js v22+.

## Providers and signer

```typescript
import { JsonRpcProvider, WebSocketProvider, Wallet, Contract } from "ethers";

const ARC_NETWORK = { name: "Arc Testnet", chainId: 5042002 };

const httpProvider = new JsonRpcProvider(
  "https://rpc.testnet.arc.network",
  ARC_NETWORK,
);

const wsProvider = new WebSocketProvider(
  "wss://rpc.testnet.arc.network",
  ARC_NETWORK,
);

const wallet = new Wallet(process.env.PRIVATE_KEY!, httpProvider);
```

## Read, write, subscribe

```typescript
const ABI = [
  "function getGreeting() view returns (string)",
  "function setGreeting(string newGreeting)",
  "event GreetingChanged(string newGreeting)",
];

const CONTRACT_ADDRESS = "0x...";

// Read
const readContract = new Contract(CONTRACT_ADDRESS, ABI, httpProvider);
const greeting = await readContract.getGreeting();

// Write — fetch fee data dynamically (Arc requires maxFeePerGas >= 160 Gwei)
const writeContract = new Contract(CONTRACT_ADDRESS, ABI, wallet);
const tx = await writeContract.setGreeting("Building on Arc!");
const receipt = await tx.wait(1);  // 1 confirmation = final on Arc

// Subscribe via WebSocket
const wsContract = new Contract(CONTRACT_ADDRESS, ABI, wsProvider);
wsContract.on("GreetingChanged", (newGreeting: string) => {
  console.log("GreetingChanged →", newGreeting);
});
// wsContract.off("GreetingChanged", handler) to stop
```

## USDC transfers

Native (18 decimals):

```typescript
import { parseUnits } from "ethers";

const tx = await wallet.sendTransaction({
  to: "0xRECIPIENT",
  value: parseUnits("1.0", 18),  // 1 USDC native
});
await tx.wait(1);
```

ERC-20 interface (6 decimals — recommended for app code):

```typescript
const USDC_ERC20 = "0x3600000000000000000000000000000000000000";
const ERC20_ABI = ["function transfer(address to, uint256 amount) returns (bool)"];

const usdc = new Contract(USDC_ERC20, ERC20_ABI, wallet);
const tx = await usdc.transfer("0xRECIPIENT", parseUnits("1.0", 6));
await tx.wait(1);
```

## Display labels

`formatEther` / `parseEther` are mathematically correct on Arc (native is 18 decimals like ETH) but always label the unit as USDC, not ETH.

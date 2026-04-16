# Circle SDK path: managed wallets, Gas Station, pre-audited templates

Use this path when the user wants:
- Managed wallets (no private key handling in their app)
- Auto-sponsored gas via Circle Gas Station (testnet)
- Pre-audited contract templates (ERC-20, ERC-721, ERC-1155, Airdrop) without writing Solidity

This is parallel to the Foundry path. They produce the same kind of contract on Arc; the difference is who custodies the keys and who pays gas.

Requires Node.js v22+. API key + Entity Secret from https://console.circle.com.

## Install

```bash
npm init -y
npm pkg set type=module
npm install @circle-fin/developer-controlled-wallets @circle-fin/smart-contract-platform
npm install --save-dev tsx typescript @types/node
```

`.env`:

```env
CIRCLE_API_KEY=YOUR_API_KEY
CIRCLE_ENTITY_SECRET=YOUR_ENTITY_SECRET
CIRCLE_WEB3_API_KEY=YOUR_API_KEY
```

## Create an SCA wallet (required for Gas Station)

EOA wallets do NOT get Gas Station sponsorship. Always use `accountType: "SCA"`.

```typescript
import { initiateDeveloperControlledWalletsClient } from "@circle-fin/developer-controlled-wallets";

const client = initiateDeveloperControlledWalletsClient({
  apiKey: process.env.CIRCLE_API_KEY!,
  entitySecret: process.env.CIRCLE_ENTITY_SECRET!,
});

const walletSet = await client.createWalletSet({ name: "Wallet Set 1" });

const wallets = await client.createWallets({
  blockchains: ["ARC-TESTNET"],
  count: 1,
  walletSetId: walletSet.data!.walletSet!.id,
  accountType: "SCA",  // required for Gas Station auto-sponsorship
});
```

The blockchain identifier is `ARC-TESTNET` (uppercase, hyphenated). Mainnet does not exist yet.

## Deploy a pre-audited template

```typescript
import { initiateSmartContractPlatformClient } from "@circle-fin/smart-contract-platform";

const sdk = initiateSmartContractPlatformClient({
  apiKey: process.env.CIRCLE_API_KEY!,
  entitySecret: process.env.CIRCLE_ENTITY_SECRET!,
});

const response = await sdk.deployContractTemplate({
  id: "a1b74add-23e0-4712-88d1-6b3009e85a86",  // ERC-20 template
  blockchain: "ARC-TESTNET",
  name: "MyTokenContract",
  walletId: process.env.WALLET_ID!,
  templateParameters: {
    name: "MyToken",
    symbol: "MTK",
    defaultAdmin: process.env.WALLET_ADDRESS!,
    primarySaleRecipient: process.env.WALLET_ADDRESS!,
  },
  fee: { type: "level", config: { feeLevel: "MEDIUM" } },
});
```

Template IDs documented:
- ERC-20: `a1b74add-23e0-4712-88d1-6b3009e85a86`
- ERC-721, ERC-1155, Airdrop — IDs not shown in the docs reviewed; check the Circle Contracts catalog

## Critical: poll for completion

The SDK returns `INITIATED` immediately. The transaction has not been mined. Poll until `COMPLETE` (or `FAILED`).

```typescript
const txId = response.data!.transactionId;

let status = "INITIATED";
while (status !== "COMPLETE") {
  await new Promise(r => setTimeout(r, 5000));  // 5s
  const check = await client.getTransaction({ id: txId });
  status = check.data!.transaction!.state;
  if (status === "FAILED") throw new Error("Transaction failed");
}
// Now safe to read contractAddress from the transaction or the contractIds[]
```

Typical completion time on Arc Testnet: 10–30 seconds.

## Execute a contract function

```typescript
// Mint 1 token (18 decimals — note this is the template's choice, NOT the USDC native/ERC-20 issue)
await client.createContractExecutionTransaction({
  walletId: process.env.WALLET_ID!,
  abiFunctionSignature: "mintTo(address,uint256)",
  abiParameters: [process.env.WALLET_ADDRESS!, "1000000000000000000"],
  contractAddress: process.env.CONTRACT_ADDRESS!,
  fee: { type: "level", config: { feeLevel: "MEDIUM" } },
});

// Transfer
await client.createContractExecutionTransaction({
  walletId: process.env.WALLET_ID!,
  abiFunctionSignature: "transfer(address,uint256)",
  abiParameters: [process.env.RECIPIENT!, "1000000000000000000"],
  contractAddress: process.env.CONTRACT_ADDRESS!,
  fee: { type: "level", config: { feeLevel: "MEDIUM" } },
});
```

Each of these returns `INITIATED` and must be polled the same way as the deploy.

## When to use this path vs Foundry

Foundry path:
- Custom Solidity beyond what the templates cover
- Self-custodied keys
- Standard EVM developer experience
- No Circle account required

Circle SDK path:
- Standard token deployments without writing Solidity
- Managed key custody
- Auto-sponsored gas via Gas Station (testnet, SCA wallets only)
- Webhook-based event monitoring via Circle Contracts API

The two are not mutually exclusive — a contract deployed via Foundry can be interacted with by clients using the Circle SDK and vice versa. They both produce standard EVM contracts on the same Arc Testnet.

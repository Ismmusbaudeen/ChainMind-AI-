# ChainMind AI

### An Agent ID-powered research desk on BNB Chain

ChainMind AI is a crypto research platform built for Binance Agent ID holders. It combines market research tools with on-chain identity verification, allowing eligible holders to publish research briefs as timestamped and verifiable records on BNB Smart Chain.

The goal is simple: make crypto research more attributable, transparent and independently verifiable.

**Website:** https://chainmind-ai.ai.studio/

**Network:** BNB Smart Chain Mainnet

**Hackathon:** Binance Wallet Hackathon

---

## Overview

Crypto research is often shared through social media posts, screenshots and documents. However, it can be difficult to establish who published a particular research brief or whether its original content has been changed.

ChainMind AI explores a different approach by using Binance Agent ID as an identity and access-control layer.

A verified Agent ID holder can prepare a research brief and register its cryptographic content hash on BNB Chain. The smart contract records the submitting wallet, research identifier, timestamp and content hash.

Anyone can inspect the public blockchain record and compare the original research content against its stored hash.

This provides a transparent way to preserve the integrity and attribution of crypto research.

## Key Features

- **Agent ID Verification:** Checks whether a wallet holds an official Binance Agent ID.
- **On-chain Research Registry:** Registers research briefs through a Solidity smart contract.
- **Content Integrity:** Uses cryptographic hashes to detect changes to submitted research.
- **Public Verification:** Allows anyone to inspect research records on BNB Chain.
- **Market Research:** Provides market information and context to support research activities.
- **Saved Research:** Organises research briefs for later access and verification.
- **Wallet Integration:** Supports standard EVM wallet connectivity, alongside a separate read-only Binance Agentic Wallet verification panel.

## How It Works

1. A user prepares a research brief using ChainMind AI.
2. The wallet address is checked against the official Binance Agent ID contract.
3. The research content is hashed using Keccak-256.
4. The eligible holder submits the research record through the `saveResearch` smart contract function.
5. The contract records the wallet address, timestamp and content hash.
6. Anyone can retrieve the public record and verify whether the research content still matches its original hash.

The full research text is not stored directly in the smart contract. Only its verification data is anchored on-chain.

If the research content changes, its calculated hash will no longer match the hash originally registered.

## Binance Agent ID Integration

Binance Agent ID is central to ChainMind AI's identity and access-control design.

The platform uses the official Binance Agent ID ERC-721 contract to verify wallet ownership.

The registry checks the holder's NFT balance using:

`balanceOf(address)`

If the wallet does not hold a valid Agent ID, the `saveResearch` transaction reverts.

This means research registration is restricted to eligible Agent ID holders rather than being an unrestricted public submission function.

**Value to users:**
- Connects research submissions to a verifiable wallet identity.
- Provides an eligibility check before research registration.
- Creates publicly inspectable research records.
- Helps preserve the integrity of published research.

## Smart Contract

**ChainMind Research Registry**

Network: BNB Smart Chain Mainnet

Contract address:

`0x7F70834868DE4d673e07cd68f9205287b7d0a79A`

[View contract on BscScan](https://bscscan.com/address/0x7F70834868DE4d673e07cd68f9205287b7d0a79A#code)

**Official Binance Agent ID Contract**

`0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F`

[View Agent ID contract on BscScan](https://bscscan.com/address/0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F#code)

### Main Contract Function

`saveResearch(bytes32 researchId, bytes32 contentHash)`

The function:
- Requires a non-zero research ID.
- Requires a non-zero content hash.
- Rejects duplicate research IDs.
- Checks the caller's official Agent ID balance.
- Records the research information on BNB Chain.

The contract does not mint tokens, transfer user assets or collect payments. Users only pay the applicable blockchain gas fee.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend interface |
| TypeScript | Application logic |
| Vite | Development and production builds |
| Solidity | Smart contract development |
| BNB Smart Chain | On-chain research registry |
| Viem | Blockchain interaction |
| Wagmi | EVM wallet connectivity |
| Reown AppKit | Wallet connection interface |
| Hardhat | Contract compilation and testing |

## Getting Started

### Requirements

- Node.js
- npm
- Git
- Cursor or another compatible code editor
- An EVM wallet for standard browser-wallet transactions

### Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project:

```bash
cd Chainmind-AI
```

Install dependencies:

```bash
npm install
```

### Environment Configuration

Create a local `.env` file using the project's `.env.example` as a reference.

Configure the required environment variables for:

- Reown Project ID, if using WalletConnect.
- BNB Mainnet RPC.
- BNB Testnet RPC.
- Mainnet research registry address.
- Testnet research registry address.
- Gemini API key, if using AI research features.
- BscScan API key for contract verification workflows.

Never commit your `.env` file, private keys, seed phrases or API secrets to GitHub.

### Run Locally

Start the development server:

```bash
npm run dev
```

Build the application:

```bash
npm run build
```

Run TypeScript checks:

```bash
npm run lint
```

Compile contracts:

```bash
npm run contracts:compile
```

Run contract tests:

```bash
npm run contracts:test
```

## Security and Design Principles

ChainMind AI follows a few important principles:

- Agent ID ownership is checked on-chain.
- Research integrity is verified through cryptographic hashes.
- The registry does not require an administrative key to approve individual submissions.
- The smart contract does not take custody of user funds.
- Wallet signing is kept separate from public read-only blockchain queries.
- API credentials and private keys must remain outside the frontend and public repository.

ChainMind AI is a research and verification platform, not a financial advisory service or a trading-profit guarantee.

Market prices are volatile, and digital assets can lose substantial value. Users should conduct their own research before making financial decisions.

## Contributing

Contributions, suggestions and feedback are welcome.

If you find an issue or have an idea to improve ChainMind AI, please open an issue or submit a pull request.

## Links

- **Website:** https://chainmind-ai.ai.studio/
- **BNB Mainnet Registry:** https://bscscan.com/address/0x7F70834868DE4d673e07cd68f9205287b7d0a79A#code
- **Binance Agent ID:** https://bscscan.com/address/0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F#code

---

Built for the Binance Wallet Hackathon.

**ChainMind AI — Research with identity. Records with integrity.** 

#BinanceWalletHackathon #AgenticWallet #BNBChain

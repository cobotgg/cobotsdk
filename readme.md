# Cobot

An AI-powered automated trading platform for prediction markets built on **BNB Smart Chain (BSC)** and compatible with other EVM networks. Cobot integrates with Polymarket, Kalshi, Opinion, Myriad and Limitless Exchange to provide intelligent trading automation with on-chain attestation proofs.

## Technology Stack

- **Blockchain**: BNB Smart Chain + EVM-compatible chains (Polygon, Base, Ethereum)
- **Smart Contracts**: Solidity ^0.8.20+
- **Frontend**: Angular 20 + TypeScript + Capacitor 7 (iOS/Android/Web)
- **Backend**: Node.js + TypeScript + Express
- **Development**: Hardhat, OpenZeppelin libraries
- **Attestation**: BNB Attestation Service (BAS) + Greenfield Storage

## Supported Networks

- **BNB Smart Chain Mainnet** (Chain ID: 56)
- **BNB Smart Chain Testnet** (Chain ID: 97)
- **Polygon Mainnet** (Chain ID: 137) - For Polymarket trading
- **Base Mainnet** (Chain ID: 8453) - For Limitless Exchange
- **Ethereum Mainnet** (Chain ID: 1)

## Contract Addresses

### BNB Attestation Service (BAS)

| Network | BAS Contract | Schema Registry | Delegate Contract |
|---------|-------------|-----------------|-------------------|
| BNB Mainnet | `0x247Fe62d887bc9410c3848DF2f322e52DA9a51bC` | `0x5e905F77f59491F03eBB78c204986aaDEB0C6bDa` | `0x01dAc45529a070Cb67Fc5B328a7eBE394644355B` |
| BNB Testnet | `0x6c2270298b1e6046898a322acB3Cbad6F99f7CBD` | `0x08C8b8417313fF130526862f90cd822B55002D72` | `0x3b32B97092f09Ad34E5766e239e4C2F76b0DEe43` |

### Greenfield Buckets (Off-Chain Attestations)

| Network | Bucket Factory | Bucket Registry |
|---------|----------------|-----------------|
| BNB Mainnet | `0xf0FbEd246C5ECe50CaAcFfA491f01F999D1f1DFE` | `0xC6D8cb54C06F0D595b2D23c6A19f76276bB866dc` |
| BNB Testnet | `0xf0FbEd246C5ECe50CaAcFfA491f01F999D1f1DFE` | `0xC6D8cb54C06F0D595b2D23c6A19f76276bB866dc` |

## Features

### Trading Platforms Integration
- **Polymarket**: Automated trading on Polygon-based prediction markets
- **Kalshi**: Integration with Kalshi prediction markets
- **Limitless Exchange**: Trading on Base network markets
- **ETH 15-Minute Markets**: Specialized trading agent for ETH up/down 15-minute markets

### AI-Powered Trading
- **Autonomous Trading Agents**: AI-driven market analysis and trade execution
- **Allora Integration**: Real-time price predictions for trading signals
- **Chainlink Price Feeds**: Reliable baseline price data for ETH markets
- **Risk Management**: Automated stop-loss, position sizing, and portfolio management

### On-Chain Attestations (BAS)
- **Trade Execution Proofs**: Immutable on-chain records of all trades
- **AI Research Attestations**: Verifiable proof of AI analysis (stored off-chain in Greenfield)
- **Trading Signal Attestations**: On-chain proof of trading signals and decisions
- **Performance Tracking**: Aggregated performance attestations for reputation building
- **Privacy-Preserving**: User identity not exposed on-chain, only trade data

### Greenfield Buckets
- **Off-Chain Storage**: Private storage for detailed research and analysis data
- **Schema-Based Buckets**: Organized storage by attestation schema type
- **Access Control**: User-controlled permissions for bucket access
- **Cost-Efficient**: ~88% cost reduction vs. storing all data on-chain

### Attestation Schemas

#### 1. Trade Execution Schema
```solidity
bytes32 signalUID,      // Reference to signal attestation
bytes32 marketId,       // Market identifier (hash)
uint8 side,             // 0=YES, 1=NO
uint256 size,           // Position size in USD (scaled by 1e18)
uint256 entryPrice,     // Entry price (scaled by 1e18)
uint64 timestamp,       // Execution timestamp
bytes32 orderId         // Order ID hash
```

#### 2. Daily Batch Schema (Cost-Optimized)
```solidity
uint64 date,            // Unix timestamp of day
uint16 tradeCount,      // Number of trades in batch
bytes32[] marketIds,     // Array of market IDs
uint8[] sides,          // Array of sides (0=YES, 1=NO)
uint256[] sizes,        // Array of position sizes
uint256[] entryPrices,  // Array of entry prices
uint64[] timestamps,    // Array of execution timestamps
bytes32 batchHash       // Hash of all trade data for verification
```

#### 3. AI Research Schema (Off-Chain)
```solidity
bytes32 marketId,        // Polymarket market ID (hash of slug)
uint256 timestamp,      // Unix timestamp
uint8 recommendation,  // 0=HOLD, 1=BUY_YES, 2=BUY_NO
uint8 signalConfidence, // 0-100 (percentage)
uint8 sideConfidence,   // 0-100 (percentage)
uint8 riskScore,        // 0-100 (percentage)
bytes32 researchHash    // Greenfield hash of full research
```

### Security Features
- **Encrypted Wallet Storage**: User wallets encrypted and stored securely
- **Per-User Wallets**: Each user has their own EVM wallet for trading
- **API Key Management**: Secure API key derivation from wallet private keys
- **Gasless Transactions**: Support for gasless trading via relayer services
- **Timelock Controls**: Security controls for critical operations

### Gas-Efficient Design
- **Batched Attestations**: Daily batch processing reduces costs by ~88%
- **Off-Chain Storage**: Detailed data stored in Greenfield, only hashes on-chain
- **Optimized Schemas**: Efficient data encoding for minimal gas usage
- **BNB Chain Benefits**: Lower gas costs compared to Ethereum mainnet
 

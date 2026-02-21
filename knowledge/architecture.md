# 0G Architecture Overview

0G Labs provides a modular blockchain and AI infrastructure stack composed of:

## 1. 0G Chain (Execution Layer)
- EVM-compatible Layer 1
- Uses CometBFT-style consensus
- Optimized for high throughput and low latency
- Supports modern EVM versions (Cancun and later)

Smart contracts are written in Solidity and deployed using standard Ethereum tooling with 0G-specific RPC endpoints.

## 2. 0G Storage
- Decentralized storage optimized for large-scale AI data
- Supports blob storage and key–value abstractions
- Data is chunked, merkleized, and distributed across nodes
- Proofs are required for verification and availability

## 3. 0G Data Availability (DA)
- Built on top of 0G Storage
- Provides verifiable data availability guarantees
- Used by rollups, bridges, and external chains

## 4. 0G Compute
- Decentralized GPU marketplace
- Supports inference and fine-tuning
- OpenAI-compatible APIs
- Uses onchain coordination and offchain execution

Agents should treat these components as distinct but composable systems.

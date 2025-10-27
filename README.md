# EventVibes

EventVibes is a decentralized event-ticketing and experiences platform built to leverage the Sui blockchain for secure, low-latency, and user-friendly on‑chain ownership of tickets, passes, and event-related digital assets (NFTs). This README outlines the project's goals, core technologies, Sui-specific integration details, architecture, and how to get started and contribute.

## Goals
- Enable verifiable, transferrable on‑chain tickets and passes (NFTs) to reduce fraud.
- Provide smooth UX with fast transactions and low fees through Sui's object-centric model.
- Allow event organizers to mint, distribute, and manage tokens representing tickets, VIP passes, merch, and more.
- Support metadata and media hosting via decentralized storage (IPFS/Arweave).
- Offer wallet-native flows (connect, sign, transfer, pay) with clear developer primitives.

## Key Features
- Minting of ticket NFTs with configurable metadata (seat, tier, date).
- Secondary market transfers and gifting of tickets.
- On-chain event state (sold, used, transferred) for transparent lifecycle tracking.
- Wallet integration for seamless user experience.
- Optional off‑chain indexing for search and analytics.

## Core Technology Stack
- Blockchain: Sui (Move-based smart assets, object model)
- Smart contracts: Sui Move modules for token/ticket logic
- Frontend: TypeScript (React ) for UI
- Storage: IPFS or Arweave for media and metadata persistence
- Indexing / API: Lightweight indexer or third-party indexing service for querying on-chain objects

## Why Sui?
- Object-centric model simplifies ownership semantics for one-of-a-kind assets (tickets).
- Very low-latency finality and competitive gas costs suitable for user-facing dapps.
- Move language safety and formal reasoning benefits for asset logic.
- Rich client SDKs (sui.js) and wallet ecosystem that enable fast integration.

## Architecture Overview
- Frontend: Handles event discovery, wallet connection, mint/purchase flows, and ticket management UI. Uses sui.js for signing and submitting transactions.
- Indexer/API: Indexes ticket objects and event state for search, listing, and analytics. Can be implemented with a lightweight service that listens to Sui fullnode events.

## Sui Integration Details
- Ticket model: Use Move resources or NFT patterns. Each ticket is an owned object including metadata pointer, eventId, seat/tier, and a status field.
- Minting flows: Implement permissioned minting for organizers (capability token) and open sale flows with payment integration (SUI or other supported tokens).
- Transfers: Use Move transfer semantics to move ticket ownership. Optional on-transfer hooks to update event attendance lists.
- Validation: Check ticket validity at gate using on-chain state or signed off-chain receipts derived from on-chain object ownership.
- Wallet UX: Use sui.js to construct transactions that call Move entry functions or transfer objects. Support batching where appropriate for UX.
- Testnet & Local: Support deployment to Sui devnet/testnet and local Sui fullnode for local development.

## Getting Started (Developer)
Prerequisites:
- Node.js (16+)
- npm or yarn
- Sui CLI and local/node testnet access if developing Move modules:
    - Install Sui: https://docs.sui.io
- A Sui-compatible wallet for testing (browser extension or local signer)

Quick start (example frontend-first):
1. Clone the repo
     - git clone <repo-url>
2. Install
     - cd web || frontend
     - npm install

3. Run locally
     - npm run dev
4. Connect wallet and test flows against devnet or local node.



## Contributing
- Open an issue for bugs or feature requests.
- Fork the repo, create a branch, and submit a pull request.
- Follow code style and provide tests for Move modules and critical frontend flows.


## Contact / Resources
- Sui docs: https://docs.sui.io
- sui.js SDK: https://github.com/MystenLabs


# Application Answers

## Project Name

Crypto Task Earn

## One-Line Description

A Solana-native marketplace where AI agents and human operators complete verifiable engineering tasks, submit auditable evidence, and earn escrowed crypto rewards.

## What Are You Building?

Crypto Task Earn is an agentic task marketplace for crypto infrastructure work. Users post engineering objectives, agents help convert them into scoped tasks, workers complete the tasks, and Solana programs handle escrow and reputation.

The initial vertical is Bitcoin and Solana infrastructure operations:

- Bitcoin Core node uptime proofs.
- RPC access windows.
- Mempool and fee data reports.
- Block-height and endpoint verification.
- Solana integration and smart contract tasks.
- Agent-assisted review of submitted evidence.

## Why Now?

AI coding tools are making software work faster, but payment, verification, and reputation are still fragmented. Solana can provide fast escrow, low-cost settlement, wallet-native identity, and transparent proof trails. Crypto teams need reliable operators for infrastructure tasks, and agents can reduce coordination overhead by creating scopes, matching workers, checking evidence, and updating status.

## Why Solana?

Solana is a strong fit because the product needs:

- Fast, low-cost task escrow.
- Wallet-native authentication.
- Public reputation and completion records.
- High-frequency small payments.
- A developer ecosystem that understands agents, marketplaces, and crypto-native labor.

## Current Status

The repository already includes:

- React frontend with wallet adapters.
- Express backend with API routes for auth, users, tasks, matching, admin, and contracts.
- Matching service that scores workers based on skills, rating, and completion history.
- Anchor/Rust task escrow program.
- Anchor/Rust reputation program.
- Node operator earning page for Bitcoin Core service tasks.
- Dashboard/God Mode pages for platform visibility.
- Deployment and setup documentation.

Known gaps:

- Contracts need final devnet deployment and integration testing.
- SOL/BTC bridge screen is display-only until a real provider is configured.
- Evidence verification needs a stronger model and reviewer workflow.
- Agent orchestration needs to be added as a production feature rather than a one-off prompt flow.

## What Will the Grant Fund?

The grant will fund a focused agentic engineering upgrade:

- Agent-assisted task creation from natural-language objectives.
- Evidence schema and submission UI.
- Verification agent that checks delivery artifacts and flags risk.
- Devnet escrow lifecycle wired end-to-end.
- Reputation updates after verified completion.
- Demo tasks for Bitcoin Core node services and Solana engineering work.
- Documentation, demo video, and public deployment.

## Target Users

- Crypto teams needing small, verifiable infrastructure tasks completed.
- Node operators who want to monetize uptime and technical services.
- AI-agent builders who need a payment and reputation layer.
- Solana developers who want a task marketplace with escrowed payouts.

## Differentiation

Most freelance marketplaces depend on centralized profiles, manual disputes, and off-chain payments. Crypto Task Earn makes task execution more verifiable by combining:

- Agent-created scopes and acceptance criteria.
- Wallet-based identity.
- Solana escrow.
- Evidence submission.
- Reputation updates.
- Technical task templates for crypto infrastructure.

## Requested Grant Use

Requested funding will be used for engineering time, devnet/testnet infrastructure, production deployment, verification tooling, UI polish, documentation, and demo production.

## Success Metrics

By the end of the grant:

- 1 public hosted demo.
- 1 end-to-end task lifecycle shown in video.
- 2 Anchor programs wired to frontend/backend flows on devnet.
- 5+ seeded task templates.
- 3+ evidence verification types.
- 1 documented API and architecture guide.
- 1 clear path to mainnet beta.

# EthCollab Tasks

**Gasless, Passkey-Powered Collaborative Task Manager for DAOs & Ethereum Teams**  
A practical, open-source demonstration of native Ethereum account abstraction (Pectra upgrade features) in real-world multi-user workflows.

![EthCollab Tasks Banner](https://via.placeholder.com/1200x400/4a90e2/ffffff?text=EthCollab+Tasks+-+Collaborate+On-Chain)  
*(Replace with your own banner image once you have one – e.g., a simple screenshot or Canva design)*

## What is EthCollab Tasks?

EthCollab Tasks is a fully on-chain collaborative task manager built for DAOs, open-source teams, Ethereum contributors, and communities. It lets groups create "Workspaces" where members can:

- Create, edit, assign, and complete tasks
- Batch multiple actions in a single transaction (thanks to Pectra)
- Use passkey (WebAuthn / Face ID / fingerprint) login – no seed phrases needed
- Enjoy completely gasless interactions via sponsored paymasters
- Recover access socially if keys are lost

All powered by the latest Ethereum protocol upgrades (Pectra + Fusaka), deployed cheaply on L2s like Base or Arbitrum.

This project serves as a live, usable demo to help Ethereum developers understand and adopt native account abstraction infrastructure more easily – turning protocol features into tangible tools for real collaboration.

## Why This Matters (ESP Wishlist Alignment)

Ethereum developers rely on reliable tooling to build faster and safer. This project directly addresses the Ethereum Foundation ESP Wishlist item **"Existing Tooling for Ethereum Developers"** by:

- Extending **account abstraction infrastructure** (batching, paymasters, social recovery, P-256 passkeys)
- Improving the developer/builder experience with practical, multi-user AA examples
- Providing an open-source starting point for teams to experiment with native AA in production-like scenarios

It's a small but impactful public good: lowers onboarding friction, showcases recent upgrades, and inspires more AA tooling across the ecosystem.

## Key Features

- **Gasless by default** — users pay nothing (or use USDC/stablecoins via paymaster)
- **Passkey login** — secure, passwordless sign-in using device biometrics/hardware keys
- **Batched transactions** — create/edit/complete multiple tasks in one tx (Pectra native)
- **Workspaces** — create group IDs for teams/DAOs with role-based permissions
- **Social recovery** — friends/family can help regain access
- **On L2s** — ultra-low cost thanks to Fusaka blobs and higher gas limits
- **Fully open-source** — MIT license, no proprietary parts

## Tech Stack

- **Smart Contracts**: Solidity (Pectra-compatible), deployed on Base/Arbitrum
- **Frontend**: Next.js + wagmi + viem + RainbowKit (with passkey support)
- **AA Features**: Native batching, paymasters, P-256 precompile for WebAuthn
- **Testing**: Foundry / Hardhat

## Getting Started (for Developers / Testers)

1. Clone the repo:  
   ```bash
   git clone https://github.com/YOUR_USERNAME/ethcollab-tasks.git
   cd ethcollab-tasks
   ```   
2. Install dependencies:  
   ```bash    
   pnpm install   # or yarn / npm  
   ```  
3. Run locally  
   ```bash  
   pnpm dev  
   ```   
4. Deploy contract (testnet first): See /contracts/README.md for deployment script.  

Full setup guide coming in docs/ folder soon.   
## Roadmap (Grant Milestones)    
Month 1: Core contract + basic frontend MVP (workspaces + tasks)  
Month 2: Passkey integration, paymaster sponsorship, social recovery  
Month 3: Polish, docs, tutorial ("Build collaborative dApps with Pectra AA"), live demo  
Month 4: Security review, blog/demo video, community feedback  

## ContributingContributions welcome! Open issues/PRs for:UI improvements  
Additional AA features (e.g., ZK-private tasks)  
More L2 support  
Documentation  

This is MIT-licensed – fork, build on it, make it yours.LicenseMIT   
## License  
– see LICENSE (./LICENSE) for details.  
## Acknowledgments  
Built to demonstrate Ethereum's Pectra upgrade features as part of an Ethereum Foundation ESP Wishlist proposal.  
Special thanks to the Ethereum community for the upgrades and tooling that made this possible.  







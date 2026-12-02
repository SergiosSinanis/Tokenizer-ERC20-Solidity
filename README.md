# Tokenizer-ERC20-Solidity

An ERC-20-compliant utility token built with Solidity and deployed on the Ethereum Sepolia Testnet, implementing a capped, burnable token with an owner-gated, audit-trailed reward system. This project demonstrates core blockchain development concepts including smart contract design on the EVM, adherence to the ERC-20 token standard, secure access control, and a reproducible development-to-deployment workflow using Hardhat.

## Author

Diva42 was developed individually by me as part of the 42 curriculum, showcasing practical understanding of blockchain fundamentals, smart contract development, token standard implementation, and Ethereum deployment infrastructure.

## Development Choices

- **Platform**: Ethereum (Sepolia Testnet), chosen as Ethereum is the original ecosystem behind the ERC-20 standard, which provides the foundation for this token. Sepolia offers a dedicated testing environment with free test ETH for deployment and transaction fees.
- **Language**: Solidity, the primary smart contract language for the Ethereum Virtual Machine (EVM), and the language used by OpenZeppelin's audited contract library.
- **Development Framework**: Hardhat, a Node.js-based Ethereum development environment used to compile, deploy, verify and interact with the smart contract through reproducible scripts.
- **Libraries**: OpenZeppelin Contracts, providing standardized and security-focused implementations of ERC-20, ERC20Burnable and Ownable.
- **Toolchain**: Hardhat, Ethers.js, TypeScript and npm, with dedicated deployment scripts and custom Hardhat tasks for interacting with the deployed contract directly from the terminal.

## Key Features

### Token Standard Compliance
- Full ERC-20 Interface: `transfer`, `approve`, `transferFrom`, `balanceOf`, `allowance`, `totalSupply`
- OpenZeppelin Implementation: built on OpenZeppelin's `ERC20` base rather than a from-scratch implementation
- Standard Event Emission: `Transfer` and `Approval` events on every relevant state change
- 18 Decimal Precision: follows the standard ERC-20 token denomination

### Supply Management
- Mintable-but-Capped Model: an `immutable maxSupply` permanently bounds total supply, enforced on every mint
- Initial Supply: tokens are minted to the deployer's wallet during contract deployment
- Burnable Tokens: `burn` and `burnFrom` via OpenZeppelin's `ERC20Burnable` extension
- Supply-Aware Minting: minting past the declared cap reverts automatically
- Reusable Supply: burning tokens reduces total supply and frees up capacity for future minting

### Access Control & Security
- Ownership Model: `Ownable`-based single-owner privilege system, with the deploying wallet automatically becoming the owner
- Restricted Minting: `onlyOwner` modifier on all supply-increasing functions
- Ownership Management: inherited `transferOwnership` and `renounceOwnership` functions
- Dedicated Deployment Wallet: isolated testnet wallet, separate from any wallet holding real funds
- Environment Variables: private keys and API credentials stored in a local `.env` file, excluded from version control

### Custom Reward System
- On-Chain Reason Logging: a custom `reward` function mints tokens while recording a human-readable justification
- `Rewarded` Event: a project-specific, permanently auditable log distinct from standard `Transfer` events
- Loyalty-Program Design: models a blockchain-based equivalent of a punch-card rewards system, allowing token issuance to be associated with specific qualifying activities

### Development & Testing
- Local Compilation: Solidity compilation through Hardhat using Solidity 0.8.28
- Dedicated Hardhat Tasks: custom terminal commands for checking connectivity, retrieving token information, checking balances, minting, rewarding, transferring and burning tokens
- Supply Cap Verification: tested that minting beyond `maxSupply` correctly reverts
- Access Control Verification: tested that minting attempts from non-owner accounts correctly revert
- Transaction Verification: tested token transfers and burning through a second wallet
- On-Chain Inspection: transactions and emitted events can be inspected through the Sepolia block explorer

### Deployment & Verification
- Network: Ethereum Sepolia Testnet (chain ID 11155111)
- Deployment Framework: Hardhat deployment script using Ethers.js
- Gas: paid entirely in free Sepolia ETH obtained through a testnet faucet
- Source Verification: deployed contract verified on Etherscan using a dedicated Hardhat verification script
- RPC Connectivity: interaction with the Ethereum blockchain through a public Sepolia RPC endpoint

## Usage Examples

### Compile and deploy (Hardhat)

```bash
# Navigate to the deployment directory
cd deployment

# Install dependencies
npm ci

# Compile the Solidity contract
npx hardhat compile

# Check connectivity to the Sepolia network
npx hardhat ping --network sepolia

# Deploy the smart contract
npx hardhat run scripts/deploy.ts --network sepolia

# Verify the deployed contract on Etherscan
npx hardhat run scripts/verify.ts --network sepolia
```

Deployment requires a configured `.env` file containing the Sepolia RPC endpoint, deployment wallet private key and Etherscan API key.

### Interact with the deployed token

The project includes custom Hardhat tasks for interacting with the contract directly from the terminal. All token amounts are entered in whole DIVA42 units, with the scripts handling the conversion to 18 decimals.

```bash
# Retrieve token information (name, symbol, supply, cap and owner)
npx hardhat info --network sepolia

# Check an address balance
npx hardhat balance-of --address 0x... --network sepolia

# Mint new tokens (owner only)
npx hardhat mint --to 0x... --amount 10 --network sepolia

# Reward an address with an on-chain justification (owner only)
npx hardhat reward --to 0x... --amount 5 --reason "attended Q3 event" --network sepolia

# Transfer tokens
npx hardhat transfer --to 0x... --amount 2 --network sepolia

# Burn tokens
npx hardhat burn --amount 15 --network sepolia
```

The `--as-user` flag allows transactions to be executed using the second wallet configured for testing, making it possible to validate permissions and token transfers between different accounts.

### Deployed Contract

- **Token Name**: diva42
- **Token Symbol**: DIVA42
- **Network**: Ethereum Sepolia Testnet
- **Chain ID**: 11155111
- **Deployment Date**: 24 November 2026
- **Contract Address**: `0x5334713b970c8fE455FFef44bc5A5292CDB41180`
- **Block Explorer**: https://sepolia.etherscan.io/address/0x5334713b970c8fE455FFef44bc5A5292CDB41180

## Repository Structure

- `code/`: Solidity smart contract source code.
- `documentation/`: technical function reference and whitepaper describing the token's intended use and economic model.
- `deployment/`: Hardhat project containing deployment scripts, custom tasks, network configuration and dependencies.

## Implementation Notes

This implementation focuses on educational purposes and demonstrates practical understanding of the ERC-20 token standard, OpenZeppelin-based smart contract development, EVM-compatible blockchain deployment, access control and token supply management.

Unlike a browser-only development workflow, this project uses Hardhat to provide a reproducible, script-driven development and deployment environment. From Solidity compilation and local configuration to testnet deployment, contract verification and direct terminal-based interaction, the entire workflow is organized around a dedicated Ethereum development toolchain.

The deployed contract operates exclusively on the Sepolia Testnet. Its tokens and transactions have no real-world monetary value and are intended solely for educational and demonstration purposes.

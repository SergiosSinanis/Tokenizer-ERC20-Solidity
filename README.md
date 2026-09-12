# Tokenizer-ERC20-Solidity

A ERC-20/BEP-20-compliant utility token built with Solidity and deployed on BNB Smart Chain Testnet, implementing a capped, burnable token with an owner-gated, audit-trailed reward system. This project demonstrates core blockchain development concepts including smart contract design on the EVM, adherence to the ERC-20/BEP-20 token standard, secure access control, and a complete browser-based development-to-deployment workflow.

## Author

Tokenizer was developed individually by me as part of the 42 curriculum, produced in partnership with BNB Chain, showcasing practical understanding of blockchain fundamentals, smart contract development, and token standard implementation.

## Development Choices

- **Platform**: BNB Chain (BNB Smart Chain Testnet), chosen since this subject is produced in direct partnership with BNB Chain, which provides the intended testnet faucet and points toward the BEP-20 standard.
- **Language**: Solidity, the primary language for the Ethereum Virtual Machine that BNB Chain implements, and the language OpenZeppelin's audited contract library is written in.
- **Toolchain**: Remix IDE, a fully browser-based Solidity environment requiring no local installation, with its built-in Remix VM used for complete offline testing before any real deployment.

## Key Features

### Token Standard Compliance
- Full BEP-20/ERC-20 Interface: `transfer`, `approve`, `transferFrom`, `balanceOf`, `allowance`, `totalSupply`
- Audited Implementation: built on OpenZeppelin's `ERC20` base rather than a from-scratch implementation
- Standard Event Emission: `Transfer` and `Approval` events on every relevant state change

### Supply Management
- Mintable-but-Capped Model: an `immutable maxSupply` permanently bounds total supply, enforced on every mint
- Burnable Tokens: `burn` and `burnFrom` via OpenZeppelin's `ERC20Burnable` extension
- Supply-Aware Minting: minting past the declared cap reverts automatically

### Access Control & Security
- Ownership Model: `Ownable`-based single-owner privilege system
- Restricted Minting: `onlyOwner` modifier on all supply-increasing functions
- Dedicated Deployment Wallet: isolated from any wallet holding real funds

### Custom Reward System
- On-Chain Reason Logging: a custom `reward` function mints tokens while recording a human-readable justification
- `Rewarded` Event: a project-specific, permanently auditable log distinct from standard `Transfer` events
- Loyalty-Program Design: models a blockchain-based equivalent of a punch-card rewards system

### Development & Testing
- Fully Offline Test Coverage: Remix VM used to validate every code path before real deployment
- Cap Enforcement Verified: confirmed minting reverts correctly once `maxSupply` is reached
- Access Control Verified: confirmed `onlyOwner` functions revert when called by non-owner accounts

### Deployment & Verification
- Network: BNB Smart Chain Testnet (chain ID 97)
- Gas: paid entirely in free tBNB from BNB Chain's official testnet faucet
- Source Verification: verified on `testnet.bscscan.com` via Remix's built-in Contract Verification plugin

## Usage Examples

### Compile and deploy (Remix IDE)
```
1. Open contracts/Diva42Token.sol in https://remix.ethereum.org
2. Solidity Compiler tab -> select a version matching pragma ^0.8.28 -> Compile
3. Deploy & Run tab -> Environment: Remix VM (for testing) or Injected Provider - MetaMask (for real deployment)
4. Constructor arguments: initialSupply, maxSupply
```

### Interact with the deployed token
```
# View contract and verified source
https://testnet.bscscan.com/address/<contract_address>

# Core actions available via Remix or BscScan's Write Contract tab
mint(address to, uint256 amount)              // owner only
reward(address to, uint256 amount, string reason)  // owner only, logs a reason
burn(uint256 amount)                          // any holder
transfer(address to, uint256 amount)          // any holder
```

## Implementation Notes

This implementation focuses on educational purposes and demonstrates practical understanding of the ERC-20/BEP-20 token standard, OpenZeppelin-based smart contract development, EVM-compatible blockchain deployment, and a complete browser-only development workflow, from local testing in an offline virtual machine to a verified, publicly auditable deployment on a live testnet.

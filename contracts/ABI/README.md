# Contract ABIs
**Application Binary Interfaces for 1800-Lottery Smart Contracts**

## Overview

This directory contains the Application Binary Interfaces (ABIs) for all 1800-Lottery smart contracts. ABIs are essential for interacting with deployed contracts from frontend applications, scripts, and other smart contracts.

## Available ABIs

### Core Contracts
- `Tier2EntryGate.json` - Entry submission and gasless transactions
- `Tier2BatchProcessor.json` - Batch formation and processing
- `Tier2DrawManager.json` - Draw orchestration and coordination
- `Tier2VRFSelector.json` - Randomness generation and VRF handling
- `Tier2PrizeManager.json` - Prize management and claims
- `Tier2FundDistributor.json` - Three-way fund distribution
- `Tier2AffiliateManager.json` - Affiliate commission management

### Infrastructure Contracts
- `LockableRegistry.json` - Contract address management
- `MockGovernance.json` - Governance and parameter management
- `Tier2EmergencyManager.json` - Emergency controls and pause functionality
- `KeeperManager.json` - Keeper authorization and management

### Billboard Contracts
- `Tier2DiscoveryBillboard.json` - Protocol discovery and core marketing
- `Tier2ExtendedBillboard.json` - Extended marketing and multilingual support

### Orchestrator Contract
- `KeeperOrchestrator.json` - Centralized automation management

## Usage Examples

### JavaScript/TypeScript
```javascript
const { ethers } = require("ethers");
const EntryGateABI = require("./Tier2EntryGate.json");

// Connect to contract
const entryGate = new ethers.Contract(
    ENTRY_GATE_ADDRESS,
    EntryGateABI,
    provider
);

// Call view function
const queueSize = await entryGate.getQueueSize();

// Call state-changing function
const tx = await entryGate.enter(entryData);
await tx.wait();
```

### Python (web3.py)
```python
import json
from web3 import Web3

# Load ABI
with open('Tier2EntryGate.json', 'r') as f:
    entry_gate_abi = json.load(f)

# Connect to contract
entry_gate = w3.eth.contract(
    address=ENTRY_GATE_ADDRESS,
    abi=entry_gate_abi
)

# Call function
queue_size = entry_gate.functions.getQueueSize().call()
```

## ABI Generation

ABIs are automatically generated during contract compilation:

```bash
# Compile contracts
npx hardhat compile

# Extract ABIs
npx hardhat run scripts/extract-abis.js
```

## Verification

All ABIs correspond to verified contracts on Polygonscan. You can verify ABI accuracy by:

1. Visiting the contract on Polygonscan
2. Comparing the ABI in the "Contract" tab
3. Ensuring function signatures match

## Integration Support

For integration assistance:
- **Documentation**: [Link to full documentation]
- **Examples**: [Link to integration examples]
- **Support**: [Contact information]

---

**Last Updated**: December 17, 2025  
**Contract Version**: QueenBee V4  
**Network**: Polygon Mainnet

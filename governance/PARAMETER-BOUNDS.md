# Parameter Bounds
**Hardcoded Limits & Adjustable Parameters**

## Overview

The 1800-Lottery system has **carefully bounded parameters** to prevent governance abuse while allowing necessary operational adjustments. All bounds are **hardcoded and immutable** - they cannot be changed by any party.

## 🎯 **Parameter Categories**

### **Immutable Parameters (Cannot Change)**
```solidity
// These values are PERMANENTLY FIXED
contract Tier2Constants {
    uint256 public constant ENTRY_FEE = 10 * 10**6;           // 10 USDT
    uint256 public constant PRIZE_AMOUNT = 800 * 10**6;       // 800 USDT  
    uint256 public constant BATCH_SIZE = 100;                 // 100 entries
    uint256 public constant INDIVIDUAL_AFFILIATE_RATE = 750;  // 7.5%
    uint256 public constant GROUP_AFFILIATE_RATE = 400;       // 4.0%
    uint256 public constant OVERHEAD_RATE = 850;              // 8.5%
    
    // NO GOVERNANCE FUNCTION can change these values
    // NO ADMIN can modify these constants
    // These are HARDCODED FOREVER
}
```

### **Bounded Parameters (Limited Adjustment)**
```solidity
// These parameters can be adjusted within HARDCODED bounds
contract KeeperManager {
    uint256 public constant MAX_KEEPERS = 10;    // Upper bound
    uint256 public constant MIN_KEEPERS = 1;     // Lower bound
    
    // Governance can add/remove keepers within these bounds
    // Governance CANNOT change the bounds themselves
}
```

## 🔒 **Immutable Economic Parameters**

### **Core Economic Constants**
```javascript
const IMMUTABLE_ECONOMICS = {
    entryFee: {
        value: "10 USDT",
        changeable: false,
        location: "Tier2Constants.ENTRY_FEE",
        rationale: "Prevents fee manipulation to extract value"
    },
    
    prizeAmount: {
        value: "800 USDT per winner",
        changeable: false,
        location: "Tier2Constants.PRIZE_AMOUNT", 
        rationale: "Guarantees fixed prize for all winners"
    },
    
    batchSize: {
        value: "100 entries per batch",
        changeable: false,
        location: "Tier2Constants.BATCH_SIZE",
        rationale: "Ensures consistent odds and batch economics"
    }
};
```

### **Commission Rate Structure**
```javascript
const IMMUTABLE_COMMISSIONS = {
    individualAffiliate: {
        rate: "7.5% (750 basis points)",
        changeable: false,
        location: "Tier2Constants.INDIVIDUAL_AFFILIATE_RATE",
        maximum: "7.5% of entry fee (0.75 USDT)"
    },
    
    groupAffiliate: {
        rate: "4.0% (400 basis points)", 
        changeable: false,
        location: "Tier2Constants.GROUP_AFFILIATE_RATE",
        maximum: "4.0% of entry fee (0.40 USDT)"
    },
    
    totalMaximum: {
        rate: "11.5% combined maximum",
        calculation: "7.5% individual + 4.0% group",
        guarantee: "Never exceeds 11.5% total"
    },
    
    overhead: {
        rate: "8.5% (850 basis points)",
        changeable: false,
        location: "Tier2Constants.OVERHEAD_RATE",
        purpose: "Gas costs and operational expenses"
    }
};
```

### **Fund Distribution Ratios**
```javascript
const IMMUTABLE_DISTRIBUTION = {
    prizePool: {
        percentage: "80.0%",
        calculation: "100% - 8.5% - 11.5% = 80.0%",
        guarantee: "Exactly 8 USDT per entry goes to prizes"
    },
    
    overhead: {
        percentage: "8.5%", 
        calculation: "Fixed at 850 basis points",
        guarantee: "Exactly 0.85 USDT per entry for operations"
    },
    
    affiliates: {
        percentage: "11.5% maximum",
        calculation: "Up to 750 + 400 basis points",
        guarantee: "Maximum 1.15 USDT per entry for commissions"
    }
};
```

## ⚙️ **Bounded Operational Parameters**

### **Keeper Management Bounds**
```javascript
const KEEPER_BOUNDS = {
    maxKeepers: {
        value: 10,
        changeable: false,
        location: "KeeperManager.MAX_KEEPERS",
        rationale: "Prevents excessive keeper authorization",
        governance: "Can add keepers up to this limit"
    },
    
    minKeepers: {
        value: 1,
        changeable: false,
        location: "KeeperManager.MIN_KEEPERS", 
        rationale: "Ensures system can always operate",
        governance: "Cannot remove keepers below this limit"
    },
    
    currentCount: {
        adjustable: true,
        bounds: "Between 1 and 10 keepers",
        mechanism: "addKeeper() and removeKeeper() functions",
        authority: "Governance multisig only"
    }
};
```

### **Keeper Operations**
```solidity
contract KeeperManager {
    uint256 public constant MAX_KEEPERS = 10;  // Immutable upper bound
    uint256 public constant MIN_KEEPERS = 1;   // Immutable lower bound
    
    uint256 public keeperCount = 0;            // Current count (adjustable)
    
    function addKeeper(address keeper) external onlyGovernance {
        require(keeperCount < MAX_KEEPERS, "Cannot exceed maximum");
        // Governance can add keepers within bounds
        keeperCount++;
    }
    
    function removeKeeper(address keeper) external onlyGovernance {
        require(keeperCount > MIN_KEEPERS, "Cannot go below minimum");
        // Governance can remove keepers within bounds
        keeperCount--;
    }
    
    // ❌ NO FUNCTION EXISTS to change MAX_KEEPERS or MIN_KEEPERS
    // These bounds are IMMUTABLE and UNCHANGEABLE
}
```

### **Timeout Parameters (Immutable)**
```javascript
const TIMEOUT_PARAMETERS = {
    vrfTimeout: {
        value: "15 minutes",
        changeable: false,
        location: "Hardcoded in VRFSelector",
        rationale: "Prevents indefinite waiting for randomness"
    },
    
    circuitBreakerDelay: {
        value: "24 hours",
        changeable: false,
        location: "Hardcoded in circuit breaker contracts",
        rationale: "Prevents hasty emergency decisions"
    },
    
    batchTimeout: {
        value: "No timeout (fills naturally)",
        changeable: false,
        rationale: "Batches fill based on demand, not time"
    }
};
```

## 🔧 **Registry Parameters**

### **Registry Lock State**
```javascript
const REGISTRY_PARAMETERS = {
    lockState: {
        initial: false,
        changeable: "One-way only (false → true)",
        mechanism: "lockRegistry() function",
        irreversible: true,
        effect: "Prevents all further address updates"
    },
    
    adminAddress: {
        changeable: "Only before lock",
        mechanism: "transferAdmin() function", 
        afterLock: "Frozen forever",
        purpose: "Initial deployment configuration"
    },
    
    contractAddresses: {
        changeable: "Only before lock",
        mechanism: "updateContract() functions",
        afterLock: "Immutable forever",
        purpose: "System component configuration"
    }
};
```

### **Registry Bounds**
```solidity
contract LockableRegistry {
    bool public isLocked = false;  // Can change: false → true (one-way)
    
    function lockRegistry() external onlyAdmin {
        isLocked = true;  // IRREVERSIBLE - no unlock function exists
        // After this call, NO addresses can be changed
        // NO admin can be transferred
        // Registry is PERMANENTLY LOCKED
    }
    
    modifier whenNotLocked() {
        require(!isLocked, "Registry is permanently locked");
        _;
    }
    
    // All update functions use whenNotLocked modifier
    function updateContract(string calldata name, address addr) 
        external onlyAdmin whenNotLocked {
        // Can only be called before locking
        // After lock, this function becomes unusable
    }
}
```

## 📊 **Parameter Bounds Matrix**

### **Economic Parameters**
| Parameter | Current Value | Min Bound | Max Bound | Changeable | Authority |
|-----------|---------------|-----------|-----------|------------|-----------|
| **Entry Fee** | 10 USDT | 10 USDT | 10 USDT | ❌ Never | None |
| **Prize Amount** | 800 USDT | 800 USDT | 800 USDT | ❌ Never | None |
| **Individual Rate** | 7.5% | 7.5% | 7.5% | ❌ Never | None |
| **Group Rate** | 4.0% | 4.0% | 4.0% | ❌ Never | None |
| **Overhead Rate** | 8.5% | 8.5% | 8.5% | ❌ Never | None |
| **Batch Size** | 100 | 100 | 100 | ❌ Never | None |

### **Operational Parameters**
| Parameter | Current Range | Min Bound | Max Bound | Changeable | Authority |
|-----------|---------------|-----------|-----------|------------|-----------|
| **Keeper Count** | 1-10 | 1 | 10 | ✅ Yes | Governance |
| **VRF Timeout** | 15 min | 15 min | 15 min | ❌ Never | None |
| **CB Delay** | 24 hours | 24 hours | 24 hours | ❌ Never | None |
| **Registry Lock** | false→true | false | true | ✅ One-way | Admin |

### **Access Control Parameters**
| Parameter | Current State | Changeable | Bounds | Authority |
|-----------|---------------|------------|--------|-----------|
| **Governance Address** | Multisig | ❌ After lock | N/A | Registry Admin |
| **Emergency Manager** | Set address | ❌ After lock | N/A | Registry Admin |
| **Keeper Manager** | Set address | ❌ After lock | N/A | Registry Admin |
| **Trusted Forwarder** | Gelato | ❌ After lock | N/A | Registry Admin |

## 🔍 **Bound Verification**

### **Economic Constant Verification**
```javascript
// Verify economic parameters are immutable
async function verifyEconomicBounds() {
    const constants = await ethers.getContractAt("Tier2Constants", constantsAddress);
    
    // Check immutable values
    const entryFee = await constants.ENTRY_FEE();
    const prizeAmount = await constants.PRIZE_AMOUNT();
    const batchSize = await constants.BATCH_SIZE();
    const individualRate = await constants.INDIVIDUAL_AFFILIATE_RATE();
    const groupRate = await constants.GROUP_AFFILIATE_RATE();
    const overheadRate = await constants.OVERHEAD_RATE();
    
    // Verify expected values
    assert(entryFee.eq(ethers.utils.parseUnits("10", 6)), "Entry fee incorrect");
    assert(prizeAmount.eq(ethers.utils.parseUnits("800", 6)), "Prize amount incorrect");
    assert(batchSize.eq(100), "Batch size incorrect");
    assert(individualRate.eq(750), "Individual rate incorrect");
    assert(groupRate.eq(400), "Group rate incorrect");
    assert(overheadRate.eq(850), "Overhead rate incorrect");
    
    console.log("✅ All economic parameters verified");
}
```

### **Keeper Bounds Verification**
```javascript
// Verify keeper bounds are enforced
async function verifyKeeperBounds() {
    const keeperManager = await ethers.getContractAt("KeeperManager", keeperManagerAddress);
    
    // Check hardcoded bounds
    const maxKeepers = await keeperManager.MAX_KEEPERS();
    const minKeepers = await keeperManager.MIN_KEEPERS();
    
    assert(maxKeepers.eq(10), "Max keepers bound incorrect");
    assert(minKeepers.eq(1), "Min keepers bound incorrect");
    
    // Test bounds enforcement
    const currentCount = await keeperManager.getKeeperCount();
    
    if (currentCount.eq(maxKeepers)) {
        // Should fail to add more keepers
        await expect(
            keeperManager.addKeeper(ethers.constants.AddressZero)
        ).to.be.revertedWith("Cannot exceed maximum");
    }
    
    console.log("✅ Keeper bounds verified and enforced");
}
```

### **Registry Lock Verification**
```javascript
// Verify registry lock behavior
async function verifyRegistryLock() {
    const registry = await ethers.getContractAt("LockableRegistry", registryAddress);
    
    const isLocked = await registry.isLocked();
    
    if (isLocked) {
        // Should fail to update any addresses
        await expect(
            registry.updateContract("test", ethers.constants.AddressZero)
        ).to.be.revertedWith("Registry is permanently locked");
        
        console.log("✅ Registry lock enforced - no updates possible");
    } else {
        console.log("⚠️  Registry not yet locked - updates still possible");
    }
}
```

## 🎯 **Governance Parameter Guidelines**

### **When to Adjust Keeper Count**
```javascript
const KEEPER_ADJUSTMENT_GUIDELINES = {
    addKeeper: {
        triggers: [
            "Current keepers unreliable",
            "Need redundancy for high volume",
            "Geographic distribution desired",
            "Backup keeper for emergencies"
        ],
        considerations: [
            "Verify keeper reliability",
            "Check keeper authorization security",
            "Monitor keeper performance",
            "Coordinate with existing keepers"
        ]
    },
    
    removeKeeper: {
        triggers: [
            "Keeper compromised or unreliable",
            "Keeper no longer needed",
            "Reducing operational complexity",
            "Keeper requested removal"
        ],
        considerations: [
            "Ensure minimum count maintained",
            "Verify remaining keepers sufficient",
            "Coordinate removal timing",
            "Monitor system after removal"
        ]
    }
};
```

### **Parameter Change Process**
```
1. ASSESSMENT
   ├─ Identify need for parameter change
   ├─ Verify change is within bounds
   └─ Assess impact on system operation

2. PREPARATION
   ├─ Prepare governance transaction
   ├─ Verify transaction parameters
   └─ Coordinate with other signers

3. EXECUTION
   ├─ Submit transaction via Safe UI
   ├─ Collect required signatures (2-of-3)
   └─ Execute transaction on-chain

4. VERIFICATION
   ├─ Verify parameter changed correctly
   ├─ Monitor system behavior
   └─ Document change for audit trail
```

## 📋 **Parameter Bounds Checklist**

### **Before Parameter Changes**
- [ ] Verify change is within hardcoded bounds
- [ ] Confirm governance authority for parameter
- [ ] Assess impact on system operation
- [ ] Prepare transaction with correct values
- [ ] Coordinate with other multisig signers

### **During Parameter Changes**
- [ ] Double-check transaction parameters
- [ ] Verify recipient contract address
- [ ] Confirm function signature correct
- [ ] Collect required multisig signatures
- [ ] Execute transaction carefully

### **After Parameter Changes**
- [ ] Verify parameter updated correctly
- [ ] Monitor system behavior for issues
- [ ] Confirm intended effects achieved
- [ ] Document change in governance log
- [ ] Update operational procedures if needed

## 🛡️ **Bound Security Benefits**

### **For Users**
- ✅ **Predictable Economics**: Core parameters cannot change
- ✅ **Fair Play**: Game rules are immutable
- ✅ **Fund Safety**: Economic parameters protect user funds
- ✅ **Transparency**: All bounds are publicly verifiable

### **For System**
- ✅ **Operational Flexibility**: Can adjust keepers within bounds
- ✅ **Emergency Response**: Can pause system when needed
- ✅ **Maintenance Capability**: Can manage operational parameters
- ✅ **Abuse Prevention**: Bounds prevent governance overreach

### **For Governance**
- ✅ **Clear Authority**: Know exactly what can be changed
- ✅ **Bounded Power**: Cannot exceed hardcoded limits
- ✅ **Operational Control**: Can manage system within bounds
- ✅ **Emergency Tools**: Can respond to critical issues

---

**Parameter Status**: ✅ **COMPREHENSIVELY BOUNDED**  
**Economic Immutability**: ✅ **CORE PARAMETERS FIXED FOREVER**  
**Operational Flexibility**: ✅ **BOUNDED ADJUSTMENT CAPABILITY**  
**Governance Limits**: ✅ **HARDCODED AND UNCHANGEABLE**




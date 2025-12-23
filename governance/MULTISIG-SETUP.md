# Multisig Setup
**Safe{Wallet} Governance Configuration**

## Overview

The 1800-Lottery system uses **Safe{Wallet}** (formerly Gnosis Safe) as the governance multisig. This provides industry-standard security with battle-tested infrastructure used by major DeFi protocols.

## 🔐 **Multisig Architecture**

### **Safe{Wallet} Integration**
```
┌─────────────────────────────────────────────────────────────────┐
│                    GOVERNANCE MULTISIG                         │
├─────────────────────────────────────────────────────────────────┤
│  Safe{Wallet} Configuration:                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │    Owner 1      │  │    Owner 2      │  │    Owner 3      │ │
│  │ (Emergency)     │  │ (Technical)     │  │ (Operations)    │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│                                                                 │
│  Threshold: 2-of-3 (Any 2 owners can execute)                  │
│  Network: Polygon Mainnet                                      │
│  Interface: app.safe.global                                    │
└─────────────────────────────────────────────────────────────────┘
```

### **Production Configuration**
```javascript
const MULTISIG_CONFIG = {
    network: "Polygon Mainnet",
    owners: 3,
    threshold: 2,
    safeVersion: "1.4.1",
    interface: "app.safe.global",
    
    ownerRoles: {
        owner1: "Emergency Response Lead",
        owner2: "Technical Architecture Lead", 
        owner3: "Operations & Security Lead"
    }
};
```

## 🏗️ **Safe Deployment Process**

### **Step 1: Deploy Safe{Wallet}**
```bash
# Navigate to app.safe.global
# 1. Connect to Polygon network
# 2. Click "Create Safe"
# 3. Add 3 owner addresses
# 4. Set threshold to 2-of-3
# 5. Deploy Safe
```

### **Step 2: Verify Safe Configuration**
```javascript
// Verify Safe deployment
const safeAddress = "0x..."; // Your deployed Safe address
const safe = await ethers.getContractAt("GnosisSafe", safeAddress);

// Check configuration
const owners = await safe.getOwners();
const threshold = await safe.getThreshold();

console.log(`Safe Address: ${safeAddress}`);
console.log(`Owners: ${owners.length}`);
console.log(`Threshold: ${threshold}`);
console.log(`Owner Addresses:`, owners);

// Verify expected configuration
assert(owners.length === 3, "Should have 3 owners");
assert(threshold === 2, "Should require 2-of-3 signatures");
```

### **Step 3: Configure Registry**
```javascript
// Use Safe address as governance in registry
const registryConfig = {
    governance: safeAddress, // Safe{Wallet} address
    // ... other addresses
};

// Deploy contracts with Safe as governance
await deployContracts(registryConfig);
```

## 🔧 **Safe{Wallet} Compatibility**

### **Native Integration**
The contracts have been **patched for native Safe compatibility**:

```solidity
// Before: Custom interface
function _isGovernanceSigner(address account) internal view returns (bool) {
    return governance.isSigner(account); // Custom function
}

// After: Safe{Wallet} standard
function _isGovernanceSigner(address account) internal view returns (bool) {
    return governance.isOwner(account); // Safe standard
}
```

### **Affected Contracts**
- ✅ **Tier2BatchProcessor**: Circuit breaker reset functions
- ✅ **Tier2DrawManager**: Circuit breaker reset functions  
- ✅ **Tier2PrizeManager**: Circuit breaker reset functions

### **Unaffected Functions**
Normal governance operations use `onlyGovernance` modifier (unchanged):
- ✅ **KeeperManager**: Add/remove keepers
- ✅ **EntryGate**: Sponsor management
- ✅ **VRFSelector**: Manual VRF fulfillment
- ✅ **AffiliateManager**: Parameter adjustments

## 👥 **Owner Management**

### **Recommended Owner Structure**
```javascript
const OWNER_STRUCTURE = {
    owner1: {
        role: "Emergency Response Lead",
        responsibilities: [
            "24/7 emergency response",
            "Circuit breaker operations",
            "Incident coordination"
        ],
        keyManagement: "Hardware wallet (Ledger/Trezor)",
        backupKey: "Secure offline storage"
    },
    
    owner2: {
        role: "Technical Architecture Lead", 
        responsibilities: [
            "System architecture decisions",
            "Contract parameter adjustments",
            "Technical incident analysis"
        ],
        keyManagement: "Hardware wallet (Ledger/Trezor)",
        backupKey: "Secure offline storage"
    },
    
    owner3: {
        role: "Operations & Security Lead",
        responsibilities: [
            "Operational oversight",
            "Security monitoring",
            "Keeper management"
        ],
        keyManagement: "Hardware wallet (Ledger/Trezor)",
        backupKey: "Secure offline storage"
    }
};
```

### **Owner Addition Process**
```javascript
// Add new owner via Safe UI
// 1. Navigate to Safe settings
// 2. Click "Manage owners"
// 3. Click "Add owner"
// 4. Enter new owner address
// 5. Confirm with 2-of-3 signatures
// 6. Execute transaction

// Verify new owner added
const newOwners = await safe.getOwners();
console.log("Updated owners:", newOwners);
```

### **Owner Removal Process**
```javascript
// Remove owner via Safe UI
// 1. Navigate to Safe settings
// 2. Click "Manage owners"
// 3. Click remove next to owner
// 4. Confirm with 2-of-3 signatures
// 5. Execute transaction

// Note: Cannot remove if it would break threshold
// Must have at least 'threshold' owners
```

## 🎯 **Threshold Management**

### **Threshold Considerations**
```javascript
const THRESHOLD_OPTIONS = {
    "1-of-3": {
        security: "Low",
        speed: "Fast",
        singlePointOfFailure: true,
        recommended: false,
        useCase: "Testing only"
    },
    
    "2-of-3": {
        security: "High", 
        speed: "Moderate",
        singlePointOfFailure: false,
        recommended: true,
        useCase: "Production"
    },
    
    "3-of-3": {
        security: "Maximum",
        speed: "Slow",
        singlePointOfFailure: true, // Any lost key breaks system
        recommended: false,
        useCase: "High-security, low-activity systems"
    }
};
```

### **Threshold Change Process**
```javascript
// Change threshold via Safe UI
// 1. Navigate to Safe settings
// 2. Click "Policies"
// 3. Change required confirmations
// 4. Confirm with current threshold
// 5. Execute transaction

// Verify threshold changed
const newThreshold = await safe.getThreshold();
console.log("New threshold:", newThreshold);
```

## 🔐 **Security Best Practices**

### **Key Management**
```javascript
const KEY_SECURITY = {
    hardware: {
        recommended: ["Ledger Nano S/X", "Trezor Model T"],
        benefits: ["Offline key storage", "Transaction signing", "PIN protection"],
        setup: "Connect hardware wallet to Safe UI"
    },
    
    backup: {
        seedPhrase: "Store in secure offline location",
        multipleLocations: "Geographic distribution recommended",
        testRecovery: "Verify backup works before use"
    },
    
    operational: {
        separateDevices: "Each owner uses different hardware",
        regularRotation: "Consider key rotation annually",
        accessControl: "Limit physical access to devices"
    }
};
```

### **Transaction Security**
```javascript
const TRANSACTION_SECURITY = {
    verification: {
        doubleCheck: "Verify all transaction details",
        addressValidation: "Confirm recipient addresses",
        amountValidation: "Verify transaction amounts",
        dataValidation: "Review contract call data"
    },
    
    coordination: {
        communication: "Coordinate with other owners",
        documentation: "Document transaction purpose",
        timing: "Avoid rushed decisions"
    },
    
    monitoring: {
        pending: "Monitor pending transactions",
        execution: "Verify successful execution", 
        effects: "Monitor system state changes"
    }
};
```

## 🚨 **Emergency Procedures**

### **Emergency Response**
```javascript
// Emergency circuit breaker (single owner can propose)
async function emergencyCircuitBreaker(reason) {
    // 1. Any owner can propose circuit breaker reset
    const proposal = await drawManager.proposeCircuitBreakerReset(reason);
    
    // 2. Other owners review and approve via Safe UI
    // 3. Execute with 2-of-3 signatures
    // 4. System recovery procedures begin
}
```

### **Lost Key Recovery**
```javascript
const LOST_KEY_RECOVERY = {
    immediate: [
        "Assess remaining key count",
        "Verify threshold still achievable",
        "Secure remaining keys"
    ],
    
    shortTerm: [
        "Generate new key pair",
        "Add new owner via Safe UI",
        "Remove compromised owner",
        "Update documentation"
    ],
    
    longTerm: [
        "Review key management practices",
        "Update security procedures",
        "Consider threshold adjustment"
    ]
};
```

### **Compromised Key Response**
```javascript
const COMPROMISED_KEY_RESPONSE = {
    immediate: [
        "Remove compromised owner immediately",
        "Monitor for unauthorized transactions",
        "Secure remaining keys"
    ],
    
    investigation: [
        "Determine compromise vector",
        "Assess potential damage",
        "Review transaction history"
    ],
    
    recovery: [
        "Add replacement owner",
        "Update security procedures",
        "Incident documentation"
    ]
};
```

## 📊 **Governance Operations**

### **Common Operations**
```javascript
const GOVERNANCE_OPERATIONS = {
    keeperManagement: {
        addKeeper: "Add authorized keeper address",
        removeKeeper: "Remove keeper authorization",
        frequency: "As needed",
        urgency: "Medium"
    },
    
    emergencyResponse: {
        pauseSystem: "Emergency system pause",
        circuitBreaker: "Trip circuit breaker",
        frequency: "Rare",
        urgency: "Critical"
    },
    
    parameterAdjustment: {
        keeperLimits: "Adjust keeper count limits",
        timeouts: "Adjust timeout parameters",
        frequency: "Rare",
        urgency: "Low"
    }
};
```

### **Transaction Workflow**
```
1. PROPOSAL
   ├─ Owner identifies need for governance action
   ├─ Reviews governance capabilities/restrictions
   └─ Prepares transaction via Safe UI

2. REVIEW
   ├─ Other owners review transaction details
   ├─ Verify transaction necessity and safety
   └─ Coordinate timing if needed

3. APPROVAL
   ├─ Owners sign transaction (2-of-3 required)
   ├─ Safe validates signatures
   └─ Transaction queued for execution

4. EXECUTION
   ├─ Transaction executed on-chain
   ├─ System state updated
   └─ Effects monitored and verified
```

## 🔍 **Monitoring & Verification**

### **Safe Monitoring**
```javascript
// Monitor Safe state
async function monitorSafe() {
    const safe = await ethers.getContractAt("GnosisSafe", safeAddress);
    
    const status = {
        address: safeAddress,
        owners: await safe.getOwners(),
        threshold: await safe.getThreshold(),
        nonce: await safe.nonce(),
        balance: await ethers.provider.getBalance(safeAddress)
    };
    
    console.log("Safe Status:", status);
    return status;
}
```

### **Pending Transactions**
```javascript
// Check pending transactions via Safe API
const SAFE_API_URL = "https://safe-transaction-polygon.safe.global";

async function getPendingTransactions() {
    const response = await fetch(
        `${SAFE_API_URL}/api/v1/safes/${safeAddress}/multisig-transactions/`
    );
    const data = await response.json();
    
    const pending = data.results.filter(tx => !tx.isExecuted);
    console.log(`${pending.length} pending transactions`);
    
    return pending;
}
```

## 📋 **Deployment Checklist**

### **Pre-Deployment**
- [ ] Deploy Safe{Wallet} at app.safe.global
- [ ] Add 3 owner addresses
- [ ] Set threshold to 2-of-3
- [ ] Verify Safe configuration
- [ ] Test transaction signing
- [ ] Document Safe address

### **Integration**
- [ ] Use Safe address as governance in registry
- [ ] Deploy all contracts with Safe governance
- [ ] Verify governance functions work
- [ ] Test emergency procedures
- [ ] Document governance operations

### **Post-Deployment**
- [ ] Monitor Safe operations
- [ ] Set up transaction monitoring
- [ ] Train all owners on Safe UI
- [ ] Establish communication procedures
- [ ] Create emergency response plan

## 🎯 **Production Configuration**

### **Recommended Setup**
```javascript
const PRODUCTION_SAFE = {
    network: "Polygon Mainnet",
    version: "Safe 1.4.1",
    owners: [
        "0x...", // Emergency Response Lead
        "0x...", // Technical Architecture Lead  
        "0x..."  // Operations & Security Lead
    ],
    threshold: 2,
    
    modules: [], // No modules for security
    fallbackHandler: "0x...", // Default Safe fallback
    
    security: {
        hardwareWallets: true,
        offlineBackups: true,
        regularAudits: true
    }
};
```

### **Operational Procedures**
```javascript
const OPERATIONAL_PROCEDURES = {
    daily: [
        "Monitor pending transactions",
        "Check Safe balance and status",
        "Verify owner key security"
    ],
    
    weekly: [
        "Review governance operations",
        "Check for system updates",
        "Coordinate with other owners"
    ],
    
    monthly: [
        "Security review and audit",
        "Key management assessment",
        "Emergency procedure testing"
    ]
};
```

---

**Multisig Status**: ✅ **SAFE{WALLET} READY**  
**Security Level**: ✅ **INDUSTRY STANDARD**  
**Configuration**: ✅ **2-OF-3 PRODUCTION READY**  
**Emergency Response**: ✅ **COMPREHENSIVE PROCEDURES**




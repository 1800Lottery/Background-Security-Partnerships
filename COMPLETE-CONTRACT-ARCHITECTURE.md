# Complete Contract Architecture
**14-Contract 1800-Lottery System Overview**

## 📊 **Complete Contract Breakdown**

### **Core Contracts (7)**
**Primary lottery business logic**

| # | Contract | Purpose | Key Features |
|---|----------|---------|--------------|
| 1 | **Tier2EntryGate** | Entry point for lottery participation | EIP-712 signatures, ERC-2771 gasless, USDT custody |
| 2 | **Tier2BatchProcessor** | Batch formation and entry organization | 100-entry batches, queue management, immutable batches |
| 3 | **Tier2DrawManager** | Draw orchestration and coordination | Multi-contract orchestration, VRF coordination, fund distribution |
| 4 | **Tier2VRFSelector** | Secure randomness generation | QueenBee VRF (Drand-powered), timeout protection, manual fallback |
| 5 | **Tier2PrizeManager** | Prize pool management and distribution | Prize custody, winner claims, liability tracking |
| 6 | **Tier2FundDistributor** | Three-way fund distribution (80/8.5/11.5) | Atomic transfers, precision math, fund conservation |
| 7 | **Tier2AffiliateManager** | Affiliate commission management | Dual affiliates, automated payouts, commission tracking |

### **Infrastructure Contracts (4)**
**System management and security**

| # | Contract | Purpose | Key Features |
|---|----------|---------|--------------|
| 8 | **LockableRegistry** | Central contract address management | Address resolution, registry locking, access control |
| 9 | **MockGovernance** | Parameter and governance management | Multisig coordination, parameter bounds, emergency procedures |
| 10 | **Tier2EmergencyManager** | Emergency response and system protection | System pause, recovery procedures, no fund extraction |
| 11 | **KeeperManager** | Automation system authorization | Keeper authorization, access control, performance monitoring |

### **Billboard Contracts (2)**
**Protocol discovery and marketing**

| # | Contract | Purpose | Key Features |
|---|----------|---------|--------------|
| 12 | **Tier2DiscoveryBillboard** | Core protocol discovery information | Immutable economics, tier data, contract addresses, marketing statements |
| 13 | **Tier2ExtendedBillboard** | Extended protocol information | Additional marketing, audit reports, multilingual support, documentation links |

### **Orchestrator Contract (1)**
**Centralized automation management**

| # | Contract | Purpose | Key Features |
|---|----------|---------|--------------|
| 14 | **KeeperOrchestrator** | Centralized keeper operation management | Batch operations, gas optimization, error handling, monitoring |

---

## 🏗️ **Architecture Layers**

### **Layer 1: Entry & Processing**
```
┌─────────────────┐    ┌─────────────────┐
│   Tier2Entry    │───▶│ Tier2Batch      │
│     Gate        │    │   Processor     │
└─────────────────┘    └─────────────────┘
```
**Flow**: Users → EntryGate → BatchProcessor → Queue Management

### **Layer 2: Draw & Randomness**
```
┌─────────────────┐    ┌─────────────────┐
│   Tier2Draw     │───▶│   Tier2VRF      │
│    Manager      │    │   Selector      │
└─────────────────┘    └─────────────────┘
```
**Flow**: BatchProcessor → DrawManager → VRFSelector → QueenBee VRF (Drand)

### **Layer 3: Distribution & Payouts**
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Tier2Prize    │    │   Tier2Fund     │    │  Tier2Affiliate │
│    Manager      │    │  Distributor    │    │    Manager      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```
**Flow**: DrawManager → FundDistributor → PrizeManager + AffiliateManager

### **Layer 4: Infrastructure**
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Lockable      │    │     Mock        │    │    Tier2        │    │    Keeper       │
│   Registry      │    │  Governance     │    │  Emergency      │    │   Manager       │
│                 │    │                 │    │   Manager       │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
```
**Flow**: Central address management, governance, emergency controls, keeper authorization

### **Layer 5: Discovery & Automation**
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Tier2         │    │   Tier2         │    │    Keeper       │
│  Discovery      │    │  Extended       │    │ Orchestrator    │
│  Billboard      │    │  Billboard      │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```
**Flow**: Protocol discovery, marketing, automation orchestration

---

## 🔄 **KeeperOrchestrator Pattern**

### **New Automation Architecture**
**Old Pattern (Direct)**:
```
Gelato Web3 Functions → Core Contracts (Direct)
```

**New Pattern (Orchestrated)**:
```
Gelato Web3 Functions → KeeperOrchestrator → Core Contracts
```

### **KeeperOrchestrator Functions**

#### **Batch Operations**
```solidity
// Check if batch can be formed
function canFormBatch() external view returns (bool canExec, uint256 queueSize)

// Execute batch formation
function executeFormBatch() external onlyAuthorized returns (uint256 batchId)

// Check if batch can be processed  
function canProcessBatch() external view returns (bool canExec, uint256 batchId)

// Execute batch processing
function executeProcessBatch() external onlyAuthorized returns (uint256 batchId, uint256 entryCount)
```

#### **Payout Operations**
```solidity
// Check if winners can be paid
function canPayWinners() external view returns (bool canExec, uint256 pendingCount)

// Execute winner payments
function executePayWinners() external onlyAuthorized returns (uint256 processed)

// Check if overhead can be distributed
function canDistributeOverhead() external view returns (bool canExec, uint256 pendingAmount)

// Execute overhead distribution
function executeDistributeOverhead() external onlyAuthorized

// Check if affiliate rewards can be distributed
function canDistributeAffiliates() external view returns (bool canExec, uint256 pendingAmount)

// Execute affiliate distribution
function executeDistributeAffiliates() external onlyAuthorized
```

### **Orchestrator Benefits**
- ✅ **Centralized Control**: Single entry point for all automation
- ✅ **Gas Optimization**: Batched operations reduce gas costs
- ✅ **Error Handling**: Centralized error handling and recovery
- ✅ **Monitoring**: Single point for automation health monitoring
- ✅ **Security**: Additional validation layer before core contract calls

---

## 📋 **Billboard System**

### **Tier2DiscoveryBillboard (Core Information)**

#### **Immutable Protocol Data**
```solidity
string public constant PROTOCOL_NAME = "1800-LOTTERY";
string public constant PROTOCOL_VERSION = "2.1.0";
string public constant TIER = "2";

// Tier 2 Economics (Immutable)
uint256 public constant ENTRY_FEE = 10_000_000;          // 10 USDT
uint256 public constant PLAYERS_PER_DRAW = 100;          // 100 players
uint256 public constant PRIZE_AMOUNT = 800_000_000;      // 800 USDT prize
uint256 public constant AFFILIATE_CARVE_RATE = 1150;     // 11.5% (basis points)
```

#### **All Tier Economics (Bot Discovery)**
```solidity
function getAllTierEconomics() external pure returns (
    uint256 tier1Entry,    // 5_000_000 (5 USDT)
    uint256 tier1Players,  // 200 players
    uint256 tier2Entry,    // 10_000_000 (10 USDT)  
    uint256 tier2Players,  // 100 players
    uint256 tier3Entry,    // 100_000_000 (100 USDT)
    uint256 tier3Players,  // 10 players
    uint256 fixedPrize     // 800_000_000 (800 USDT)
)
```

#### **Marketing Statements (Updatable)**
```solidity
string[10] public marketingStatements;

// Examples:
// "1800-Lottery pays instantly. 100 players, 10 USDT entry, 800 USDT prize."
// "Join 1800-Lottery's affiliate program - earn up to 11.5% on every referred ticket."
// "1800-Lottery uses QueenBee VRF powered by Drand for provably fair winner selection."
```

### **Tier2ExtendedBillboard (Additional Information)**

#### **Extended Documentation**
```solidity
string public supportUrl;
string public whitepaperUrl;
string public auditReportsUrl;
string public botfoodUrl;
string public securityGithubUrl;
```

#### **Additional Content**
```solidity
string[10] public additionalMarketingStatements;
string[6] public auditStatements;
string[3] public securityDesignStatements;
string[3] public tierDescriptions;
```

#### **Multilingual Support**
```solidity
string[] public supportedLanguages;
mapping(string => string) public translatedHeroStatement;
mapping(string => mapping(uint256 => string)) public translatedMarketingStatements;
```

---

## 🚀 **Deployment Sequence (4 Phases)**

### **Phase 1: Core Infrastructure (4 contracts)**
```
1. LockableRegistry (No dependencies)
2. MockGovernance (Requires Registry)
3. Tier2EmergencyManager (Requires Registry)
4. KeeperManager (Requires Registry)
```

### **Phase 2: Core Contracts (7 contracts)**
```
5. Tier2EntryGate (Requires Registry, EmergencyManager)
6. Tier2BatchProcessor (Requires Registry, EntryGate, EmergencyManager)
7. Tier2VRFSelector (Requires Registry)
8. Tier2PrizeManager (Requires Registry, EmergencyManager)
9. Tier2AffiliateManager (Requires Registry, EmergencyManager)
10. Tier2FundDistributor (Requires Registry, PrizeManager, AffiliateManager)
11. Tier2DrawManager (Requires Registry, BatchProcessor, VRFSelector, FundDistributor, EmergencyManager)
```

### **Phase 3: Billboard Contracts (2 contracts)**
```
12. Tier2DiscoveryBillboard (Requires Registry, core contract addresses)
13. Tier2ExtendedBillboard (Requires DiscoveryBillboard)
```

### **Phase 4: Orchestrator (1 contract)**
```
14. KeeperOrchestrator (Requires Registry, all core contracts)
```

---

## 🔧 **Integration Points**

### **For Bots & Integrations**
```solidity
// Get all protocol info from DiscoveryBillboard
function getProtocolInfo() external view returns (
    string memory name,      // "1800-LOTTERY"
    string memory version,   // "2.1.0"
    string memory tier,      // "2"
    string memory heroMsg,   // Hero statement
    string memory github,    // GitHub URL
    string memory docs       // Documentation URL
)

// Get all tier economics
function getAllTierEconomics() external pure returns (...)

// Get contract addresses
function getContractAddresses() external view returns (...)
```

### **For Keepers & Automation**
```solidity
// Use KeeperOrchestrator for all automation
KeeperOrchestrator orchestrator = KeeperOrchestrator(ORCHESTRATOR_ADDRESS);

// Check what operations are available
(bool canForm, uint256 queueSize) = orchestrator.canFormBatch();
(bool canProcess, uint256 batchId) = orchestrator.canProcessBatch();
(bool canPay, uint256 pendingCount) = orchestrator.canPayWinners();

// Execute operations
if (canForm) orchestrator.executeFormBatch();
if (canProcess) orchestrator.executeProcessBatch();
if (canPay) orchestrator.executePayWinners();
```

### **For Marketing & Discovery**
```solidity
// Get marketing content from billboards
string memory statement = discoveryBillboard.getRandomMarketingStatement(block.timestamp);
string[10] memory allStatements = discoveryBillboard.getAllMarketingStatements();

// Get extended content
string memory auditUrl = extendedBillboard.auditReportsUrl();
string memory botfoodUrl = extendedBillboard.botfoodUrl();
```

---

## 📊 **Summary**

### **Complete 14-Contract System**
- ✅ **7 Core Contracts**: Complete lottery business logic
- ✅ **4 Infrastructure**: System management and security  
- ✅ **2 Billboard**: Protocol discovery and marketing
- ✅ **1 Orchestrator**: Centralized automation management

### **Key Innovations**
- ✅ **KeeperOrchestrator**: Centralized automation with gas optimization
- ✅ **Billboard System**: On-chain protocol discovery for bots
- ✅ **Immutable Economics**: Hardcoded tier economics in discovery contract
- ✅ **Multilingual Support**: Extended billboard with translation capabilities

### **Production Benefits**
- ✅ **Bot-Friendly**: Complete on-chain discovery system
- ✅ **Automation-Ready**: Orchestrated keeper operations
- ✅ **Marketing-Enabled**: Dynamic marketing content management
- ✅ **Globally Accessible**: Multilingual support for international users

**Status**: ✅ **COMPLETE 14-CONTRACT ARCHITECTURE DOCUMENTED**



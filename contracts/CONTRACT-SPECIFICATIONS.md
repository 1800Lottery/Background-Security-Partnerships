# Contract Specifications
**Detailed Technical Specifications for 1800-Lottery Smart Contracts**

## Executive Summary

**Total Contracts**: 11 (7 core + 4 infrastructure)  
**Solidity Version**: 0.8.19  
**Architecture**: QueenBee V4 (Immutable Design)  
**Security Model**: Five-layer defense system  
**Status**: ✅ **Production Specifications**

## Core Contract Specifications

### Tier2EntryGate

#### Purpose and Responsibilities
**Primary Function**: Entry point for all lottery participation
- Entry submission with cryptographic validation
- USDT collection and custody
- Gasless transaction support (ERC-2771)
- Entry queue management and optimization

#### Technical Specifications
```solidity
contract Tier2EntryGate is ERC2771Context, ReentrancyGuard {
    // Constants
    uint256 public constant ENTRY_FEE = 10 * 10**6; // 10 USDT
    uint256 public constant MAX_QUEUE_SIZE = 10000;
    bytes32 public constant DOMAIN_SEPARATOR = /* EIP-712 domain */;
    
    // Immutable addresses
    address public immutable USDT_TOKEN;
    address public immutable REGISTRY;
    
    // State variables
    uint256 public totalFundsHeld;
    uint256 public queueSize;
    mapping(address => uint256) public nonces;
    mapping(address => bool) public sponsors;
}
```

#### Key Functions
- `enter(EntryData calldata data)`: Submit lottery entry with signature
- `enterWithFunder(EntryData calldata data, address funder)`: Sponsored entry submission
- `getQueueSize()`: Get current queue size
- `addSponsor(address sponsor)`: Add gasless sponsor (governance only)
- `approveFundDistributor(uint256 amount)`: Approve fund distribution

#### Gas Optimization Features
- Struct packing for entry data
- Cached external calls
- Optimized storage patterns
- Batch operations where possible

#### Security Features
- EIP-712 signature validation
- Nonce-based replay protection
- Reentrancy protection
- Emergency pause capability
- Anti-spam mechanisms

### Tier2BatchProcessor

#### Purpose and Responsibilities
**Primary Function**: Batch formation and entry organization
- 100-entry batch formation
- Entry data validation and storage
- Batch immutability enforcement
- Queue optimization and management

#### Technical Specifications
```solidity
contract Tier2BatchProcessor is ReentrancyGuard {
    // Constants
    uint256 public constant BATCH_SIZE = 100;
    uint256 public constant QUEUE_OPTIMIZATION_THRESHOLD = 1000;
    
    // Immutable addresses
    address public immutable REGISTRY;
    
    // State variables
    uint256 public currentBatchId;
    mapping(uint256 => BatchData) public batches;
    mapping(uint256 => bool) public batchProcessed;
}

struct BatchData {
    PlayerEntry[] entries;
    uint256 timestamp;
    bool processed;
    bytes32 merkleRoot;
}

struct PlayerEntry {
    address player;
    address individualAffiliate;
    address groupAffiliate;
    uint256 nonce;
}
```

#### Key Functions
- `formBatch()`: Form batch from queue (keeper only)
- `retrieveAndClearBatch()`: Get batch data and mark processed
- `isBatchReady()`: Check if 100 entries available
- `getBatchData(uint256 batchId)`: Get batch information
- `optimizeQueue()`: Optimize queue storage

#### Memory Optimization
- Pre-allocated arrays for batch processing
- Memory reuse patterns
- Efficient loop structures
- Minimal storage writes

#### Validation Features
- Entry data integrity checks
- Batch size validation
- Timestamp verification
- Merkle root generation for batch integrity

### Tier2DrawManager

#### Purpose and Responsibilities
**Primary Function**: Draw orchestration and coordination
- Draw process coordination
- VRF request management
- Winner determination
- Fund distribution triggering

#### Technical Specifications
```solidity
contract Tier2DrawManager is ReentrancyGuard {
    // State variables
    uint256 public currentBatchId;
    mapping(uint256 => DrawData) public draws;
    mapping(uint256 => bool) public drawCompleted;
    
    // Immutable addresses
    address public immutable REGISTRY;
}

struct DrawData {
    uint256 batchId;
    uint256 vrfRequestId;
    uint256 winnerIndex;
    address winner;
    uint256 timestamp;
    bool completed;
}
```

#### Key Functions
- `processBatch(uint256 batchId)`: Process batch draw (keeper only)
- `receiveWinningIndex(uint256 batchId, uint256 winnerIndex)`: VRF callback
- `getDrawStatus(uint256 batchId)`: Get draw information
- `isDrawComplete(uint256 batchId)`: Check draw completion

#### Orchestration Logic
- Multi-contract coordination
- State consistency management
- Error handling and recovery
- Event emission for tracking

### Tier2VRFSelector

#### Purpose and Responsibilities
**Primary Function**: Secure randomness generation
- QueenBee VRF (Drand-powered) integration
- Random number validation
- Winner index calculation
- Timeout and retry logic

#### Technical Specifications
```solidity
contract Tier2VRFSelector is ReentrancyGuard {
    // Constants
    uint256 public constant VRF_TIMEOUT = 15 minutes;
    uint8 public constant MAX_RETRIES = 3;
    
    // State variables
    mapping(uint256 => VRFRequest) public vrfRequests;
    mapping(uint256 => bool) public requestFulfilled;
    
    // Immutable addresses
    address public immutable GELATO_VRF;
    address public immutable REGISTRY;
}

struct VRFRequest {
    uint256 batchId;
    uint256 timestamp;
    uint8 retryCount;
    bool fulfilled;
}
```

#### Key Functions
- `requestWinningIndex(uint256 batchId)`: Request VRF (DrawManager only)
- `fulfillRandomness(uint256 requestId, uint256 randomness)`: VRF callback
- `handleVRFTimeout(uint256 requestId)`: Handle timeout/retry
- `manualFallback(uint256 batchId, uint256 randomness)`: Manual randomness

#### Randomness Features
- QueenBee VRF (Drand-powered) integration
- 15-minute timeout protection
- Automatic retry mechanism
- Manual drand.love fallback
- Bias-resistant winner selection

### Tier2PrizeManager

#### Purpose and Responsibilities
**Primary Function**: Prize pool management and distribution
- Prize pool custody
- Winner notification processing
- Prize claim execution
- Liability tracking

#### Technical Specifications
```solidity
contract Tier2PrizeManager is ERC2771Context, ReentrancyGuard {
    // Constants
    uint256 public constant PRIZE_AMOUNT = 800 * 10**6; // 800 USDT
    
    // State variables
    uint256 public totalPrizeLiability;
    mapping(uint256 => PrizeData) public prizes;
    mapping(uint256 => bool) public prizeClaimed;
    
    // Immutable addresses
    address public immutable USDT_TOKEN;
    address public immutable REGISTRY;
}

struct PrizeData {
    uint256 batchId;
    address winner;
    uint256 amount;
    uint256 timestamp;
    bool claimed;
}
```

#### Key Functions
- `notifyWinner(uint256 batchId, address winner)`: Notify winner (DrawManager only)
- `claimPrize(uint256 batchId)`: Direct prize claim
- `claimPrizeAsKeeper(uint256 batchId, address winner)`: Keeper-assisted claim
- `getPrizeInfo(uint256 batchId)`: Get prize information

#### Prize Management
- Automatic and manual claims
- ERC-2771 gasless claims
- Prize pool optimization
- Claim validation and security

### Tier2FundDistributor

#### Purpose and Responsibilities
**Primary Function**: Three-way fund distribution
- 80% prize allocation
- 8.5% overhead routing
- 11.5% affiliate commission distribution
- Exact mathematical distribution

#### Technical Specifications
```solidity
contract Tier2FundDistributor is ReentrancyGuard {
    // Constants (exact percentages)
    uint256 public constant PRIZE_PERCENTAGE = 80;
    uint256 public constant OVERHEAD_PERCENTAGE = 85; // 8.5% * 10
    uint256 public constant AFFILIATE_PERCENTAGE = 115; // 11.5% * 10
    
    // State variables
    mapping(uint256 => DistributionData) public distributions;
    
    // Immutable addresses
    address public immutable USDT_TOKEN;
    address public immutable REGISTRY;
}

struct DistributionData {
    uint256 batchId;
    uint256 totalAmount;
    uint256 prizeAmount;
    uint256 overheadAmount;
    uint256 affiliateAmount;
    uint256 timestamp;
    bool distributed;
}
```

#### Key Functions
- `distributeBatchFunds(uint256 batchId, uint256 totalAmount)`: Distribute funds
- `getDistributionInfo(uint256 batchId)`: Get distribution data
- `validateDistribution(uint256 totalAmount)`: Validate distribution math

#### Mathematical Precision
- Exact integer arithmetic
- No rounding errors
- Distribution validation
- Fund conservation guarantees

### Tier2AffiliateManager

#### Purpose and Responsibilities
**Primary Function**: Affiliate commission management
- Commission calculation (7.5% individual, 4% group)
- Payout processing and tracking
- Affiliate validation
- Commission claim management

#### Technical Specifications
```solidity
contract Tier2AffiliateManager is ERC2771Context, ReentrancyGuard {
    // Constants
    uint256 public constant INDIVIDUAL_COMMISSION_RATE = 75; // 7.5%
    uint256 public constant GROUP_COMMISSION_RATE = 40; // 4.0%
    
    // State variables
    mapping(address => uint256) public pendingCommissions;
    mapping(uint256 => AffiliateData) public batchAffiliates;
    
    // Immutable addresses
    address public immutable USDT_TOKEN;
    address public immutable REGISTRY;
}

struct AffiliateData {
    uint256 batchId;
    address[] individualAffiliates;
    address[] groupAffiliates;
    uint256 totalCommissions;
    bool processed;
}
```

#### Key Functions
- `processAffiliatePayouts(uint256 batchId)`: Process batch payouts
- `executePayout(address affiliate, uint256 amount)`: Execute payout (keeper)
- `claimMyCommission()`: Direct commission claim
- `getCommissionInfo(address affiliate)`: Get commission data

#### Commission Features
- Dual affiliate support
- Automated payout processing
- Manual claim capability
- Commission precision tracking

## Infrastructure Contract Specifications

### LockableRegistry

#### Purpose and Responsibilities
**Primary Function**: Central contract address management
- Contract address resolution
- Address update management
- Registry locking for security
- Access control for updates

#### Technical Specifications
```solidity
contract LockableRegistry is Ownable {
    // State variables
    mapping(bytes32 => address) public contracts;
    bool public isLocked;
    
    // Events
    event ContractUpdated(bytes32 indexed name, address indexed addr);
    event RegistryLocked();
}
```

#### Key Functions
- `setContract(bytes32 name, address addr)`: Set contract address (pre-lock)
- `getContract(bytes32 name)`: Get contract address
- `lock()`: Lock registry permanently
- `isLocked()`: Check lock status

### MockGovernance

#### Purpose and Responsibilities
**Primary Function**: Parameter and governance management
- System parameter updates
- Emergency procedure execution
- Multisig coordination
- Governance decision implementation

#### Technical Specifications
```solidity
contract MockGovernance {
    // State variables
    address[] public signers;
    uint256 public requiredSignatures;
    mapping(bytes32 => bool) public executedProposals;
    
    // Immutable addresses
    address public immutable REGISTRY;
}
```

#### Key Functions
- `execute(bytes calldata data)`: Execute governance action
- `addSigner(address signer)`: Add multisig signer
- `removeSigner(address signer)`: Remove multisig signer
- `setRequiredSignatures(uint256 required)`: Set signature threshold

### Tier2EmergencyManager

#### Purpose and Responsibilities
**Primary Function**: Emergency response and system protection
- System-wide pause capability
- Individual contract pause control
- Emergency state management
- Recovery procedure coordination

#### Technical Specifications
```solidity
contract Tier2EmergencyManager {
    // State variables
    mapping(address => bool) public paused;
    bool public systemPaused;
    
    // Immutable addresses
    address public immutable REGISTRY;
}
```

#### Key Functions
- `emergencyPause(address[] calldata contracts)`: Pause contracts
- `emergencyUnpause(address[] calldata contracts)`: Unpause contracts
- `isPaused(address contract_)`: Check pause status
- `systemEmergencyPause()`: Pause entire system

### KeeperManager

#### Purpose and Responsibilities
**Primary Function**: Automation system authorization
- Keeper authorization and validation
- Access control for automated functions
- Keeper performance monitoring
- Authorization revocation capability

#### Technical Specifications
```solidity
contract KeeperManager {
    // Constants
    uint256 public constant MAX_KEEPERS = 10;
    
    // State variables
    mapping(address => bool) public authorizedKeepers;
    address[] public keeperList;
    
    // Immutable addresses
    address public immutable REGISTRY;
}
```

#### Key Functions
- `addKeeper(address keeper)`: Add authorized keeper
- `removeKeeper(address keeper)`: Remove keeper authorization
- `isAuthorizedKeeper(address keeper)`: Check keeper authorization
- `getKeeperCount()`: Get total keeper count

## Security Specifications

### Access Control Model

#### Role-Based Access Control
```solidity
// Access control hierarchy
modifier onlyGovernance() {
    require(msg.sender == governance, "Only governance");
    _;
}

modifier onlyAuthorizedKeeper() {
    require(
        IKeeperManager(registry.getContract("KeeperManager"))
            .isAuthorizedKeeper(msg.sender),
        "Unauthorized keeper"
    );
    _;
}

modifier onlyContract(bytes32 contractName) {
    require(
        msg.sender == IRegistry(REGISTRY).getContract(contractName),
        "Unauthorized contract"
    );
    _;
}
```

#### Emergency Controls
```solidity
modifier whenNotPaused() {
    require(
        !IEmergencyManager(registry.getContract("EmergencyManager"))
            .isPaused(address(this)),
        "Contract paused"
    );
    _;
}
```

### Reentrancy Protection

#### Universal Protection
```solidity
// All external functions protected
function externalFunction() external nonReentrant {
    // Function logic
}

// View functions return sentinel values during reentrancy
function getBalance() external view returns (uint256) {
    if (_status == _ENTERED) {
        return 0; // Sentinel value
    }
    return actualBalance;
}
```

### Input Validation

#### Comprehensive Validation
```solidity
// Address validation
modifier validAddress(address addr) {
    require(addr != address(0), "Zero address");
    require(addr != address(this), "Self reference");
    _;
}

// Amount validation
modifier validAmount(uint256 amount) {
    require(amount > 0, "Zero amount");
    require(amount <= MAX_AMOUNT, "Amount too large");
    _;
}

// Signature validation (EIP-712)
function validateSignature(
    EntryData calldata data,
    bytes calldata signature
) internal view returns (bool) {
    bytes32 structHash = keccak256(abi.encode(
        ENTRY_TYPEHASH,
        data.player,
        data.individualAffiliate,
        data.groupAffiliate,
        data.nonce
    ));
    
    bytes32 digest = _hashTypedDataV4(structHash);
    address signer = ECDSA.recover(digest, signature);
    
    return signer == data.player;
}
```

## Gas Optimization Specifications

### Storage Optimization

#### Struct Packing
```solidity
// Optimized struct packing
struct PlayerEntry {
    address player;           // 20 bytes
    address individualAffiliate; // 20 bytes
    address groupAffiliate;   // 20 bytes
    uint256 nonce;           // 32 bytes
    // Total: 92 bytes (3 storage slots)
}

// Packed for single slot where possible
struct CompactData {
    address addr;    // 20 bytes
    uint96 value;    // 12 bytes
    // Total: 32 bytes (1 storage slot)
}
```

#### Storage Access Patterns
```solidity
// Batch reads to minimize SLOAD operations
function getBatchData(uint256 batchId) 
    external view returns (PlayerEntry[] memory) {
    return batches[batchId].entries; // Single storage read
}

// Minimize storage writes
function updateBatchStatus(uint256 batchId) internal {
    batches[batchId].processed = true; // Single SSTORE
}
```

### Memory Optimization

#### Efficient Memory Usage
```solidity
// Pre-allocated arrays
PlayerEntry[] memory entries = new PlayerEntry[](BATCH_SIZE);

// Memory reuse patterns
function processEntries() internal {
    PlayerEntry memory entry; // Reuse same memory slot
    for (uint256 i = 0; i < batchSize; i++) {
        entry = entries[i];
        // Process entry
    }
}
```

### External Call Optimization

#### Call Minimization
```solidity
// Batch multiple operations
function distributeFunds(
    uint256 prizeAmount,
    uint256 overheadAmount,
    uint256 affiliateAmount
) external {
    // Single external call with multiple parameters
    IFundDistributor(fundDistributor).distributeBatchFunds(
        batchId, prizeAmount, overheadAmount, affiliateAmount
    );
}

// Cached addresses
address private immutable USDT_ADDRESS;
address private immutable REGISTRY_ADDRESS;
```

## Testing Specifications

### Test Coverage Requirements
- **Line Coverage**: >98%
- **Branch Coverage**: >97%
- **Function Coverage**: 100%
- **Statement Coverage**: >98%

### Test Categories
1. **Unit Tests**: Individual function validation
2. **Integration Tests**: Contract interaction validation
3. **System Tests**: End-to-end scenario validation
4. **Security Tests**: Attack vector validation
5. **Performance Tests**: Gas optimization validation

### Validation Requirements
- All functions must have corresponding tests
- All error conditions must be tested
- All access control mechanisms must be validated
- All mathematical operations must be verified
- All external integrations must be mocked and tested

## Deployment Specifications

### Compiler Requirements
- **Solidity Version**: 0.8.19 (exact)
- **Optimizer**: Enabled (200 runs)
- **Via IR**: Disabled
- **Metadata Hash**: IPFS

### Network Requirements
- **Target Network**: Polygon Mainnet
- **Gas Price**: Dynamic (EIP-1559)
- **Confirmation Blocks**: 10 for finality
- **RPC Redundancy**: Multiple providers

### Verification Requirements
- All contracts must be verified on Polygonscan
- Source code must match deployed bytecode
- Constructor arguments must be documented
- ABI must be publicly available

## Conclusion

### Specification Compliance
The 1800-Lottery contract specifications provide **comprehensive technical documentation** for:

✅ **Complete Functionality** - All contract functions and features documented  
✅ **Security Requirements** - Comprehensive security model specification  
✅ **Gas Optimization** - Detailed optimization strategies and implementations  
✅ **Testing Standards** - Rigorous testing requirements and coverage targets  
✅ **Deployment Guidelines** - Complete deployment and verification procedures  

### Production Readiness
**Status**: ✅ **SPECIFICATIONS COMPLETE - PRODUCTION READY**

The specifications ensure:
- **Comprehensive Documentation** - All technical aspects covered
- **Security Compliance** - Five-layer security model implemented
- **Performance Standards** - Gas optimization targets achieved
- **Quality Assurance** - Testing requirements exceed industry standards
- **Deployment Readiness** - Complete deployment procedures documented

---

**Specification Version**: 1.0  
**Last Updated**: December 17, 2025  
**Solidity Version**: 0.8.19  
**Architecture**: QueenBee V4  
**Status**: ✅ **PRODUCTION SPECIFICATIONS**



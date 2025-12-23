# How to Enter the 1800-Lottery
**Complete Entry Guide for All User Types**

## Executive Summary

**Entry Fee**: 10 USDT per entry  
**Network**: Polygon Mainnet  
**Gas Fees**: ZERO (completely gasless for all users)  
**Prize**: 800 USDT (80% of batch pool)  
**Odds**: 1 in 100 (fixed odds per batch)  
**Entry Methods**: Gasless API, Smart Contract, Web Interface  
**Supported Users**: Individuals, Bots, Groups, DAOs, Communities  

## Entry Methods Overview

### 🎮 **Individual Players**

#### Gasless Entry (Complete Process)
**Requirements**:
- Wallet with 10 USDT on Polygon
- No POL needed - completely gasless
- MetaMask or compatible wallet

**Steps**:
1. **Connect Wallet**: Connect to Polygon Mainnet
2. **Sign Entry**: Sign EIP-712 entry message (no gas)
3. **Automatic Processing**: Gelato Relay handles all gas costs
4. **Wait for Batch**: Entry queued until 100 entries collected
5. **Automatic Draw**: VRF selects winner, prizes distributed
6. **Zero Gas Cost**: Complete process is gasless for users

**Example Entry**:
```javascript
// Complete gasless entry process
const entryData = {
    player: "0xYourAddress",
    individualAffiliate: "0xYourAffiliateAddress", // Optional
    groupAffiliate: "0xGroupAddress",              // Optional
    nonce: await entryGate.nonces("0xYourAddress")
};

// User only signs - no gas required
const signature = await wallet._signTypedData(domain, types, entryData);

// System automatically handles gasless execution via Gelato Relay
const response = await submitGaslessEntry(entryData, signature);
```

### 🤖 **Bots & Automated Systems**

#### Method 1: Smart Contract Integration
**Perfect for**: Trading bots, automated strategies, MEV bots

**Requirements**:
- Bot wallet with USDT only (no POL needed)
- Smart contract integration capability  
- Entry strategy logic
- All transactions are gasless

**Basic Bot Implementation**:
```javascript
class LotteryBot {
    async enterLottery(strategy = 'auto') {
        // Check queue size
        const queueSize = await this.entryGate.getQueueSize();
        const entriesUntilBatch = 100 - (queueSize % 100);
        
        // Strategy: Enter when close to batch completion
        if (strategy === 'auto' && entriesUntilBatch <= 5) {
            return await this.submitEntry();
        }
        
        // Strategy: Always enter
        if (strategy === 'always') {
            return await this.submitEntry();
        }
        
        return null;
    }
    
    async submitEntry() {
        const entryData = {
            player: this.wallet.address,
            individualAffiliate: this.wallet.address, // Self-referral
            groupAffiliate: this.wallet.address,      // Maximum commission
            nonce: await this.entryGate.nonces(this.wallet.address)
        };
        
        const signature = await this.signEntryData(entryData);
        
        // Submit gasless entry via API
        const response = await this.submitGaslessEntry(entryData, signature);
        
        console.log('Gasless entry submitted:', response.transactionHash);
        return response.transactionHash;
    }
}
```

#### Method 2: REST API Integration
**Perfect for**: Web applications, mobile apps, external systems

**API Endpoint**: `POST https://api.1800lottery.com/v1/entry`

**Request Format**:
```json
{
    "player": "0xPlayerAddress",
    "individualAffiliate": "0xAffiliateAddress",
    "groupAffiliate": "0xGroupAddress",
    "signature": "0x...",
    "gasless": true
}
```

**Response Format**:
```json
{
    "success": true,
    "transactionHash": "0x...",
    "batchId": 123,
    "entryIndex": 45,
    "estimatedDrawTime": "2024-12-17T15:30:00Z"
}
```

**Python Example**:
```python
import requests

def submit_entry(player_address, affiliate_address=None):
    entry_data = {
        "player": player_address,
        "individualAffiliate": affiliate_address or player_address,
        "groupAffiliate": affiliate_address or player_address,
        "gasless": True
    }
    
    response = requests.post(
        "https://api.1800lottery.com/v1/entry",
        json=entry_data,
        headers={"Authorization": f"Bearer {API_KEY}"}
    )
    
    return response.json()
```

### 👥 **Groups & Communities**

#### Method 1: Community Pool Entry
**Perfect for**: Discord servers, Telegram groups, DAOs

**Setup**:
1. **Create Group Wallet**: Multi-sig or community treasury
2. **Set Group Affiliate**: Community address for 4% commission
3. **Member Contributions**: Members contribute USDT to pool
4. **Batch Entries**: Submit multiple entries with group affiliate

**Example Community Implementation**:
```javascript
class CommunityLotteryPool {
    constructor(communityWallet, groupAffiliateAddress) {
        this.wallet = communityWallet;
        this.groupAffiliate = groupAffiliateAddress;
        this.memberContributions = new Map();
    }
    
    async addMemberContribution(memberAddress, amount) {
        this.memberContributions.set(memberAddress, amount);
        console.log(`${memberAddress} contributed ${amount} USDT`);
    }
    
    async submitCommunityEntries() {
        const totalContributions = Array.from(this.memberContributions.values())
            .reduce((sum, amount) => sum + amount, 0);
        
        const numberOfEntries = Math.floor(totalContributions / 10);
        const entries = [];
        
        for (let i = 0; i < numberOfEntries; i++) {
            const entryData = {
                player: this.wallet.address,
                individualAffiliate: ethers.constants.AddressZero,
                groupAffiliate: this.groupAffiliate, // 4% to community
                nonce: await entryGate.nonces(this.wallet.address) + i
            };
            
            entries.push(this.submitEntry(entryData));
        }
        
        const results = await Promise.all(entries);
        console.log(`Submitted ${numberOfEntries} community entries`);
        return results;
    }
}
```

#### Method 2: Individual Member Entries
**Perfect for**: Community members entering individually

**Setup**:
1. **Community Affiliate Address**: Shared group affiliate
2. **Individual Entries**: Members enter with their own wallets
3. **Commission Sharing**: 4% goes to community, 7.5% to individual

**Member Entry Example**:
```javascript
// Community member enters individually
const entryData = {
    player: memberWallet.address,
    individualAffiliate: memberWallet.address,    // 7.5% to member
    groupAffiliate: communityAffiliateAddress,    // 4% to community
    nonce: await entryGate.nonces(memberWallet.address)
};

// Member gets 7.5% commission, community gets 4%
// Total: 11.5% commission split
```

### 🏢 **DAOs & Organizations**

#### Method 1: Treasury Entries
**Perfect for**: DAOs with treasury funds

**Governance Process**:
1. **Proposal Creation**: Create governance proposal for lottery entry
2. **Community Vote**: DAO members vote on entry amount
3. **Execution**: Multi-sig executes approved entries
4. **Prize Distribution**: Governance decides prize distribution

**DAO Entry Implementation**:
```solidity
// DAO governance contract
contract DAOLotteryManager {
    struct LotteryProposal {
        uint256 entryAmount;
        uint256 numberOfEntries;
        address groupAffiliate;
        bool executed;
        uint256 votes;
    }
    
    mapping(uint256 => LotteryProposal) public proposals;
    
    function createLotteryProposal(
        uint256 numberOfEntries,
        address groupAffiliate
    ) external onlyMember {
        uint256 proposalId = nextProposalId++;
        proposals[proposalId] = LotteryProposal({
            entryAmount: numberOfEntries * 10 * 10**6, // 10 USDT per entry
            numberOfEntries: numberOfEntries,
            groupAffiliate: groupAffiliate,
            executed: false,
            votes: 0
        });
        
        emit ProposalCreated(proposalId, numberOfEntries, groupAffiliate);
    }
    
    function executeProposal(uint256 proposalId) external {
        LotteryProposal storage proposal = proposals[proposalId];
        require(proposal.votes >= quorum, "Insufficient votes");
        require(!proposal.executed, "Already executed");
        
        // Submit entries to lottery
        for (uint256 i = 0; i < proposal.numberOfEntries; i++) {
            submitDAOEntry(proposal.groupAffiliate);
        }
        
        proposal.executed = true;
    }
}
```

## Entry Data Structure

### Required Fields
```solidity
struct EntryData {
    address player;              // Entry submitter (required)
    address individualAffiliate; // 7.5% commission recipient (optional)
    address groupAffiliate;      // 4% commission recipient (optional)
    uint256 nonce;              // Replay protection (required)
}
```

### Field Explanations
- **player**: Address that submitted the entry (wins prize if selected)
- **individualAffiliate**: Receives 7.5% commission (can be same as player)
- **groupAffiliate**: Receives 4% commission (can be same as player)
- **nonce**: Prevents replay attacks (get from contract)

### Commission Scenarios
```javascript
// Scenario 1: No affiliates
{
    player: "0xPlayer",
    individualAffiliate: "0x0000000000000000000000000000000000000000",
    groupAffiliate: "0x0000000000000000000000000000000000000000",
    nonce: 123
}
// Commission: 0% (no referral rewards)

// Scenario 2: Self-referral (maximum discount)
{
    player: "0xPlayer",
    individualAffiliate: "0xPlayer", // 7.5% back to player
    groupAffiliate: "0xPlayer",      // 4% back to player
    nonce: 123
}
// Commission: 11.5% back to player (1.15 USDT discount)

// Scenario 3: Community entry
{
    player: "0xPlayer",
    individualAffiliate: "0xPlayer",     // 7.5% to player
    groupAffiliate: "0xCommunity",       // 4% to community
    nonce: 123
}
// Commission: 7.5% to player, 4% to community
```

## Entry Validation

### Pre-Entry Checks
```javascript
async function validateEntry(entryData) {
    // Check USDT balance
    const balance = await usdt.balanceOf(entryData.player);
    if (balance.lt(ethers.utils.parseUnits("10", 6))) {
        throw new Error("Insufficient USDT balance");
    }
    
    // Check USDT allowance
    const allowance = await usdt.allowance(entryData.player, entryGateAddress);
    if (allowance.lt(ethers.utils.parseUnits("10", 6))) {
        throw new Error("Insufficient USDT allowance");
    }
    
    // Check nonce
    const currentNonce = await entryGate.nonces(entryData.player);
    if (entryData.nonce !== currentNonce) {
        throw new Error("Invalid nonce");
    }
    
    // Check addresses
    if (!ethers.utils.isAddress(entryData.player)) {
        throw new Error("Invalid player address");
    }
    
    return true;
}
```

### Signature Creation
```javascript
async function signEntryData(wallet, entryData) {
    const domain = {
        name: "1800-Lottery",
        version: "1",
        chainId: 137,
        verifyingContract: entryGateAddress
    };
    
    const types = {
        Entry: [
            { name: "player", type: "address" },
            { name: "individualAffiliate", type: "address" },
            { name: "groupAffiliate", type: "address" },
            { name: "nonce", type: "uint256" }
        ]
    };
    
    return await wallet._signTypedData(domain, types, entryData);
}
```

## Entry Monitoring

### Real-Time Entry Tracking
```javascript
// Monitor entry events
entryGate.on("EntrySubmitted", (player, batchId, entryIndex, event) => {
    console.log(`New entry: ${player} in batch ${batchId} at index ${entryIndex}`);
    
    // Check if batch is complete
    if (entryIndex === 99) { // 0-indexed, so 99 = 100th entry
        console.log(`Batch ${batchId} complete! Draw will begin soon.`);
    }
});

// Monitor batch formations
batchProcessor.on("BatchFormed", (batchId, entryCount, event) => {
    console.log(`Batch ${batchId} formed with ${entryCount} entries`);
});

// Monitor winners
drawManager.on("WinnerSelected", (batchId, winner, prizeAmount, event) => {
    console.log(`Winner: ${winner} won ${ethers.utils.formatUnits(prizeAmount, 6)} USDT`);
});
```

### Entry Queue Status
```javascript
async function getQueueStatus() {
    const queueSize = await entryGate.getQueueSize();
    const entriesUntilBatch = 100 - (queueSize % 100);
    const currentBatchId = await batchProcessor.currentBatchId();
    
    return {
        queueSize,
        entriesUntilBatch,
        currentBatchId,
        estimatedBatchTime: entriesUntilBatch * 30 // Rough estimate in seconds
    };
}
```

## Entry Strategies

### For Individual Players
1. **Conservative**: Enter when queue is nearly full (95+ entries)
2. **Aggressive**: Enter immediately when new batch starts
3. **Self-Referral**: Always set yourself as both affiliates for 11.5% discount

### For Bots
1. **MEV Strategy**: Monitor pending transactions, front-run batch completion
2. **Volume Strategy**: Enter multiple times per batch for higher win probability
3. **Arbitrage Strategy**: Calculate expected value vs gas costs

### For Communities
1. **Pool Strategy**: Collect member contributions, submit bulk entries
2. **Individual Strategy**: Members enter separately with community group affiliate
3. **Hybrid Strategy**: Combination of pool and individual entries

## Troubleshooting

### Common Issues
1. **"Insufficient USDT balance"**: Ensure wallet has at least 10 USDT
2. **"Insufficient USDT allowance"**: Approve EntryGate contract for USDT
3. **"Invalid nonce"**: Get current nonce from contract
4. **"Invalid signature"**: Ensure EIP-712 signature is correct
5. **"Contract paused"**: System may be in emergency pause

### Error Resolution
```javascript
// Handle common errors
try {
    await entryGate.enter(entryData, signature);
} catch (error) {
    if (error.message.includes("Insufficient USDT balance")) {
        console.log("Please add USDT to your wallet");
    } else if (error.message.includes("Insufficient USDT allowance")) {
        await usdt.approve(entryGateAddress, ethers.utils.parseUnits("10", 6));
        console.log("USDT approved, retry entry");
    } else if (error.message.includes("Invalid nonce")) {
        const newNonce = await entryGate.nonces(wallet.address);
        entryData.nonce = newNonce;
        console.log("Nonce updated, retry with new signature");
    }
}
```

## Conclusion

### Entry Method Summary
The 1800-Lottery supports **comprehensive entry methods** for all user types:

✅ **Individual Players** - Direct and gasless entry options  
✅ **Bots & Automation** - Smart contract and API integration  
✅ **Groups & Communities** - Pool entries and individual member entries  
✅ **DAOs & Organizations** - Governance-approved treasury entries  
✅ **Self-Referral** - Up to 11.5% discount through affiliate system  

### Key Benefits
- **Fixed Odds**: 1 in 100 chance (much better than traditional lotteries)
- **High Prize Pool**: 80% of entry fees (800 USDT per batch)
- **Instant Settlement**: Automated prize distribution
- **Gasless Options**: Zero gas fees for users
- **Commission Rewards**: Up to 11.5% for referrals
- **Complete Transparency**: All operations verifiable on-chain

### Getting Started
1. **Choose Your Method**: Web interface, API, or smart contract integration
2. **Prepare Wallet**: Only 10 USDT needed (no POL required - completely gasless)
3. **Submit Entry**: Sign transaction (no gas fees)
4. **Monitor Progress**: Track batch formation and draw results
5. **Claim Prizes**: Automatic gasless prize claiming

---

**Entry Fee**: 10 USDT  
**Prize**: 800 USDT  
**Odds**: 1 in 100  
**Network**: Polygon Mainnet  
**Status**: ✅ **OPEN FOR ALL ENTRY TYPES**

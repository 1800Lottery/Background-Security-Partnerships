# Manual Fallback Procedures
**Manual Operation When Automation Fails**

## Overview

The 1800-Lottery system is designed for full automation, but includes comprehensive manual fallback procedures to ensure **the system never gets stuck**. Every automated function has a manual alternative that can be executed by authorized operators.

## 🎯 **Fallback Philosophy**

### **Never-Stuck Guarantee**
- ✅ **Every automated function has manual backup**
- ✅ **No single point of failure can stop the system**
- ✅ **Manual procedures maintain same security guarantees**
- ✅ **Funds remain secure during manual operation**
- ✅ **Users experience minimal disruption**

### **Fallback Triggers**
1. **Gelato Service Outage**: VRF, Keepers, or Relay down
2. **Network Congestion**: High gas prices or slow confirmations
3. **Smart Contract Issues**: Unexpected behavior or errors
4. **Emergency Situations**: Security concerns requiring manual control

## 🔧 **Manual VRF Fallback**

### **When VRF Fails**
```
Trigger Conditions:
• VRF request timeout >15 minutes
• QueenBee VRF service unavailable
• VRF callback failures
• Emergency manual override needed
```

### **Manual Randomness Procedure**
```bash
# Step 1: Get randomness from drand.love
curl https://drand.love/public/latest

# Example response:
{
  "round": 3456789,
  "randomness": "a1b2c3d4e5f67890abcdef...",
  "signature": "904f7c8b2c5e3a1d9f8e7c6b...",
  "previous_signature": "7c8b2c5e3a1d9f8e7c6b5a4..."
}

# Step 2: Verify signature (optional but recommended)
# Use drand.love public key to verify signature authenticity

# Step 3: Convert to uint256
# Take keccak256 hash of the randomness hex string
```

### **Submit Manual Randomness**
```solidity
// Contract function for manual randomness submission
function submitManualRandomness(
    uint256 batchId,
    uint256 randomness,
    string calldata source
) external onlyEmergencyAdmin {
    require(bytes(source).length > 0, "Source required");
    
    // Calculate winner index (0-99 for 100-entry batch)
    uint256 winnerIndex = randomness % BATCH_SIZE;
    
    // Notify DrawManager
    IDrawManager(registry.getContract("DrawManager"))
        .receiveWinningIndex(batchId, winnerIndex);
    
    emit ManualRandomnessSubmitted(batchId, winnerIndex, source);
}
```

### **Manual VRF Script**
```javascript
// Manual VRF execution script
async function executeManualVRF(batchId) {
    console.log(`Executing manual VRF for batch ${batchId}`);
    
    // 1. Get drand.love randomness
    const drandResponse = await fetch('https://drand.love/public/latest');
    const drandData = await drandResponse.json();
    
    // 2. Convert to uint256
    const randomnessHex = drandData.randomness;
    const randomness = ethers.BigNumber.from(
        ethers.utils.keccak256(`0x${randomnessHex}`)
    );
    
    // 3. Submit to contract
    const tx = await vrfSelector.submitManualRandomness(
        batchId,
        randomness,
        `drand.love round ${drandData.round}`
    );
    
    console.log(`Manual VRF submitted: ${tx.hash}`);
    console.log(`Source: drand.love round ${drandData.round}`);
    
    return tx;
}
```

## ⚙️ **Manual Keeper Execution**

### **GameEngine Keeper (Batch Formation)**
```javascript
// Manual batch formation when keeper fails
async function manualBatchFormation() {
    console.log("Executing manual batch formation...");
    
    // Check if batches need processing
    const pendingBatches = await batchProcessor.getPendingBatches();
    
    for (const batchId of pendingBatches) {
        const batch = await batchProcessor.getBatch(batchId);
        
        if (batch.entryCount >= 100) {
            console.log(`Processing batch ${batchId} with ${batch.entryCount} entries`);
            
            // Execute batch formation
            const tx = await batchProcessor.formBatch(batchId, {
                gasLimit: 500000,
                gasPrice: ethers.utils.parseUnits('50', 'gwei')
            });
            
            console.log(`Batch ${batchId} formed: ${tx.hash}`);
        }
    }
}
```

### **Cashier Keeper (Affiliate Payouts)**
```javascript
// Manual affiliate payout execution
async function manualAffiliatePayouts() {
    console.log("Executing manual affiliate payouts...");
    
    // Get completed batches with pending payouts
    const completedBatches = await drawManager.getCompletedBatches();
    
    for (const batchId of completedBatches) {
        const payoutStatus = await affiliateManager.getPayoutStatus(batchId);
        
        if (!payoutStatus.processed) {
            console.log(`Processing affiliate payouts for batch ${batchId}`);
            
            // Execute affiliate payouts
            const tx = await affiliateManager.processAffiliatePayouts(batchId, {
                gasLimit: 300000,
                gasPrice: ethers.utils.parseUnits('50', 'gwei')
            });
            
            console.log(`Affiliate payouts processed: ${tx.hash}`);
        }
    }
}
```

### **Prize Keeper (Winner Payouts)**
```javascript
// Manual prize distribution
async function manualPrizeDistribution() {
    console.log("Executing manual prize distribution...");
    
    // Get batches with selected winners but unpaid prizes
    const unpaidWinners = await prizeManager.getUnpaidWinners();
    
    for (const winner of unpaidWinners) {
        console.log(`Paying prize to ${winner.address} for batch ${winner.batchId}`);
        
        // Execute prize payout
        const tx = await prizeManager.distributePrize(
            winner.batchId,
            winner.address,
            {
                gasLimit: 200000,
                gasPrice: ethers.utils.parseUnits('50', 'gwei')
            }
        );
        
        console.log(`Prize paid: ${tx.hash}`);
    }
}
```

## 🚀 **Manual Relay Fallback**

### **When Gasless Relay Fails**
```javascript
// Fallback to direct transactions when relay unavailable
async function fallbackToDirect(entryData, userWallet) {
    console.log("Relay unavailable, falling back to direct transaction");
    
    try {
        // User pays gas directly
        const tx = await entryGate.connect(userWallet).enterDirect(entryData, {
            gasLimit: 300000,
            gasPrice: ethers.utils.parseUnits('50', 'gwei')
        });
        
        console.log(`Direct entry submitted: ${tx.hash}`);
        return { success: true, gasless: false, txHash: tx.hash };
        
    } catch (error) {
        console.error("Direct transaction failed:", error);
        return { success: false, error: error.message };
    }
}
```

### **Batch Relay Processing**
```javascript
// Process multiple entries when relay is down
async function batchDirectEntries(entries) {
    const results = [];
    
    for (const entry of entries) {
        try {
            const result = await fallbackToDirect(entry.data, entry.wallet);
            results.push({ ...entry, result });
            
            // Add delay to prevent nonce issues
            await new Promise(resolve => setTimeout(resolve, 2000));
            
        } catch (error) {
            results.push({ ...entry, result: { success: false, error: error.message } });
        }
    }
    
    return results;
}
```

## 🔍 **Manual Monitoring & Diagnostics**

### **System Health Check**
```javascript
// Comprehensive system health check
async function systemHealthCheck() {
    const health = {
        timestamp: new Date().toISOString(),
        contracts: {},
        automation: {},
        funds: {}
    };
    
    // Check contract states
    health.contracts.entryGate = await entryGate.isPaused();
    health.contracts.batchProcessor = await batchProcessor.isPaused();
    health.contracts.drawManager = await drawManager.isPaused();
    health.contracts.prizeManager = await prizeManager.isPaused();
    
    // Check automation status
    health.automation.vrfPending = await vrfSelector.getPendingRequests();
    health.automation.keeperStatus = await checkKeeperStatus();
    health.automation.relayStatus = await checkRelayStatus();
    
    // Check fund balances
    health.funds.totalUSDT = await usdt.balanceOf(fundDistributor.address);
    health.funds.expectedBalance = await calculateExpectedBalance();
    health.funds.variance = health.funds.totalUSDT.sub(health.funds.expectedBalance);
    
    console.log("System Health Check:", JSON.stringify(health, null, 2));
    return health;
}
```

### **Manual Fund Verification**
```javascript
// Verify fund conservation manually
async function verifyFundConservation() {
    console.log("Verifying fund conservation...");
    
    // Get all entry events
    const entryEvents = await entryGate.queryFilter(
        entryGate.filters.EntrySubmitted(),
        startBlock,
        'latest'
    );
    
    // Calculate expected balances
    let totalEntries = 0;
    let totalPrizes = 0;
    let totalCommissions = 0;
    let totalOverhead = 0;
    
    for (const event of entryEvents) {
        totalEntries += 10; // 10 USDT per entry
        
        // Check if this entry won
        const batch = await getBatchForEntry(event.args.entryId);
        if (batch.winner === event.args.player) {
            totalPrizes += 800; // 800 USDT prize
        }
        
        // Calculate commissions (11.5% max)
        const commissions = await calculateCommissions(event.args);
        totalCommissions += commissions.total;
    }
    
    totalOverhead = totalEntries * 0.085; // 8.5% overhead
    
    const expectedBalance = totalEntries - totalPrizes - totalCommissions - totalOverhead;
    const actualBalance = await usdt.balanceOf(fundDistributor.address);
    const variance = actualBalance.sub(expectedBalance);
    
    console.log(`Total Entries: ${totalEntries} USDT`);
    console.log(`Total Prizes: ${totalPrizes} USDT`);
    console.log(`Total Commissions: ${totalCommissions} USDT`);
    console.log(`Total Overhead: ${totalOverhead} USDT`);
    console.log(`Expected Balance: ${expectedBalance} USDT`);
    console.log(`Actual Balance: ${actualBalance} USDT`);
    console.log(`Variance: ${variance} USDT`);
    
    if (!variance.isZero()) {
        console.error("⚠️  FUND VARIANCE DETECTED!");
        // Trigger emergency procedures
    } else {
        console.log("✅ Fund conservation verified");
    }
    
    return { variance, expectedBalance, actualBalance };
}
```

## 📋 **Manual Operation Playbooks**

### **Playbook 1: Complete Gelato Outage**
```
SITUATION: All Gelato services down (VRF, Keepers, Relay)

IMMEDIATE ACTIONS (0-15 minutes):
1. Switch to manual VRF using drand.love
2. Execute manual keeper functions
3. Enable direct transaction fallback
4. Notify users of temporary direct-pay mode

ONGOING OPERATIONS (15+ minutes):
1. Monitor batch formation manually
2. Execute draws with manual VRF
3. Process affiliate payouts manually
4. Distribute prizes manually
5. Monitor fund conservation

RECOVERY (When Gelato restored):
1. Verify all pending operations completed
2. Re-enable automation gradually
3. Return to gasless mode
4. Notify users of restoration
```

### **Playbook 2: VRF-Only Failure**
```
SITUATION: QueenBee VRF unavailable, other services working

IMMEDIATE ACTIONS (0-5 minutes):
1. Switch to manual drand.love VRF
2. Continue automated batch formation
3. Maintain gasless relay operation

ONGOING OPERATIONS (5+ minutes):
1. Monitor VRF requests manually
2. Submit drand.love randomness for timeouts
3. Maintain normal user experience
4. Document manual VRF usage

RECOVERY (When VRF restored):
1. Resume automatic VRF
2. Verify no pending manual requests
3. Return to full automation
```

### **Playbook 3: Network Congestion**
```
SITUATION: High gas prices affecting automation

IMMEDIATE ACTIONS (0-10 minutes):
1. Increase gas prices for critical operations
2. Prioritize essential functions only
3. Delay non-critical operations

ONGOING OPERATIONS (10+ minutes):
1. Monitor gas prices continuously
2. Adjust gas strategies dynamically
3. Batch operations when possible
4. Communicate delays to users

RECOVERY (When congestion clears):
1. Return to normal gas prices
2. Process delayed operations
3. Resume full automation
4. Verify all backlogs cleared
```

## 🛠️ **Manual Operation Tools**

### **Emergency Admin Scripts**
```bash
# Emergency admin toolkit
./scripts/manual-vrf.js <batchId>           # Submit manual VRF
./scripts/manual-keepers.js                # Execute all keeper functions
./scripts/health-check.js                  # System health verification
./scripts/fund-check.js                    # Fund conservation check
./scripts/emergency-pause.js <contract>    # Emergency pause contract
./scripts/batch-status.js                 # Check all batch statuses
```

### **Monitoring Commands**
```bash
# Real-time monitoring
./scripts/monitor-batches.js              # Monitor batch formation
./scripts/monitor-vrf.js                  # Monitor VRF requests
./scripts/monitor-funds.js                # Monitor fund balances
./scripts/monitor-keepers.js              # Monitor keeper status
```

### **Recovery Commands**
```bash
# System recovery
./scripts/resume-automation.js            # Resume automated operations
./scripts/clear-backlog.js                # Process pending operations
./scripts/verify-state.js                 # Verify system state
./scripts/user-notification.js            # Notify users of status
```

## 🎯 **Manual Operation Benefits**

### **System Resilience**
- ✅ **Never Gets Stuck**: Manual fallbacks prevent system lockup
- ✅ **Maintains Security**: Same security guarantees as automation
- ✅ **Fund Safety**: Manual operations cannot extract funds
- ✅ **User Experience**: Minimal disruption during fallback

### **Operational Flexibility**
- ✅ **Emergency Response**: Rapid response to critical issues
- ✅ **Maintenance Mode**: Controlled manual operation during updates
- ✅ **Testing**: Manual execution for testing and verification
- ✅ **Recovery**: Systematic recovery from automation failures

### **Business Continuity**
- ✅ **Revenue Protection**: System continues generating revenue
- ✅ **User Retention**: Users can continue playing during issues
- ✅ **Reputation**: Demonstrates system reliability and robustness
- ✅ **Competitive Advantage**: Superior uptime vs competitors

## 📞 **Manual Operation Support**

### **24/7 Operations Team**
- **Primary Operator**: Manual execution specialist
- **Secondary Operator**: Backup coverage
- **Technical Lead**: System architecture expert
- **Emergency Admin**: Multi-sig authority

### **Response Times**
- **Critical Issues**: <5 minutes to manual fallback
- **High Priority**: <15 minutes to manual execution
- **Medium Priority**: <1 hour to manual intervention
- **Planned Maintenance**: Scheduled manual operation

### **Training & Certification**
- **Monthly Drills**: Practice manual operation procedures
- **Scenario Testing**: Test various failure scenarios
- **Documentation Updates**: Keep procedures current
- **Team Certification**: Ensure all operators qualified

---

**Fallback Status**: ✅ **COMPREHENSIVE COVERAGE**  
**Never-Stuck Guarantee**: ✅ **100% MANUAL BACKUP**  
**Response Time**: ✅ **<5 MINUTES TO FALLBACK**  
**Fund Security**: ✅ **MAINTAINED DURING MANUAL OPERATION**



# Commission Structure Clarification
**Corrected Affiliate Commission Model**

## ✅ **CORRECTED COMMISSION STRUCTURE**

### **Maximum Commission: 11.5%**
The **absolute maximum** anyone can earn per entry is **11.5%**, achieved when someone serves as **BOTH** the individual affiliate AND the group affiliate for the same entry.

### **Commission Breakdown:**
- **Individual Affiliate Only**: 7.5% (0.75 USDT per 10 USDT entry)
- **Group Affiliate Only**: 4.0% (0.40 USDT per 10 USDT entry)  
- **Both Affiliates**: 7.5% + 4.0% = **11.5% maximum** (1.15 USDT per 10 USDT entry)

### **Smart Contract Constants (Source of Truth):**
```solidity
uint256 public constant AFFILIATE_CARVE_RATE = 1150;      // 11.5% total pool
uint256 public constant AFFILIATE_INDIVIDUAL_RATE = 750;  // 7.5% individual
uint256 public constant AFFILIATE_GROUP_RATE = 400;       // 4.0% group
```

## ❌ **PREVIOUS INCORRECT DESCRIPTION**

**What was wrong**: Documentation incorrectly described "11.5% direct + 4% network" suggesting someone could earn 15.5% total.

**Why it was wrong**: This would exceed the total affiliate pool of 11.5% allocated in the economic model.

## ✅ **CORRECTED SCENARIOS**

### **Scenario 1: Individual Affiliate Only**
```
Player entry: 10 USDT
Your commission: 0.75 USDT (7.5%)
```

### **Scenario 2: Group Affiliate Only**  
```
Player entry: 10 USDT
Your commission: 0.40 USDT (4.0%)
```

### **Scenario 3: Both Individual AND Group Affiliate**
```
Player entry: 10 USDT
Individual commission: 0.75 USDT (7.5%)
Group commission: 0.40 USDT (4.0%)
Total commission: 1.15 USDT (11.5% maximum)
```

### **Self-Referral Example**
```
Your entry: 10 USDT
Set yourself as both affiliates
Commission back to you: 1.15 USDT
Net cost: 8.85 USDT (11.5% discount)
```

## ✅ **ECONOMIC MODEL VALIDATION**

### **Per Batch (100 entries = 1,000 USDT)**
- **Total Affiliate Pool**: 115 USDT (11.5%)
- **If all entries have both affiliates**: 100 × 1.15 = 115 USDT ✅ **Matches exactly**
- **Fund Conservation**: Perfect (0 variance)

### **Distribution Breakdown**
```
Entry Fees: 1,000 USDT (100 × 10 USDT)
├── Prizes: 800 USDT (80%)
├── Platform Overhead: 85 USDT (8.5%)  
└── Affiliate Commissions: 115 USDT (11.5% maximum pool)
Total: 1,000 USDT ✅ Perfect conservation
```

## ✅ **FILES CORRECTED**

The following files have been updated to reflect the correct commission structure:

### **Documentation Files:**
- ✅ `economics/AFFILIATE-COMMISSION.md`
- ✅ `economics/ECONOMIC-MODEL.md`  
- ✅ `partnerships/FRANCHISE-PROGRAM.md`
- ✅ `README.md`
- ✅ `FINAL-COMPLETION-STATUS.md`

### **Botfood Files:**
- ✅ `Botfood/index.json`
- ✅ `Botfood/franchise.json`
- ✅ `Botfood/affiliate.json` (was already correct)

## ✅ **KEY TAKEAWAYS**

1. **Maximum Commission**: 11.5% (not 15.5%)
2. **Achieved When**: Someone is BOTH individual AND group affiliate
3. **Self-Referral Benefit**: 11.5% discount on own entries
4. **Economic Sustainability**: Fits perfectly within 11.5% affiliate pool
5. **Smart Contract Enforced**: Rates are hardcoded and immutable

## ✅ **VALIDATION COMPLETE**

The commission structure now accurately reflects:
- ✅ **Smart Contract Constants**: Matches deployed contract code
- ✅ **Economic Model**: Fits within allocated 11.5% affiliate pool  
- ✅ **Mathematical Precision**: Perfect fund conservation maintained
- ✅ **Business Viability**: Sustainable and attractive commission rates
- ✅ **Documentation Accuracy**: All files now consistent and correct

---

**Correction Date**: December 17, 2025  
**Status**: ✅ **COMMISSION STRUCTURE CORRECTED**  
**Maximum Commission**: 11.5% (verified against smart contracts)  
**Documentation**: All files updated and consistent




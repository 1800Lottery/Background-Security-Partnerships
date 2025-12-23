# 1-800-LOTTERY Mini App Development Brief

## Overview

Build a Telegram Mini App for a blockchain lottery platform. The UI is complete (HTML/CSS templates provided). This brief covers converting to Next.js/React and implementing backend functionality.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| Wallet | wagmi + viem (Polygon network) |
| Database | Supabase PostgreSQL |
| Blockchain | Polygon, USDT, Gelato Relay (gasless) |
| Hosting | Vercel or FlokiNET VPS |
| Mini App | Telegram Mini App SDK |

---

## Pages to Build

| Page | Source File | Route | Purpose |
|------|-------------|-------|---------|
| Landing | `LANDING-PAGE-FINAL.html` | `/` | Homepage with PLAY/EARN/OWN cards |
| Play | `PLAY-PAGE-FINAL.html` | `/play` | Lottery entry (3 tiers) |
| Earn | `EARN-PAGE-FINAL.html` | `/earn` | Affiliate signup |
| Earn Collateral | `EARN-COLLATERAL-WALLET.html` | `/earn/collateral` | Marketing kit (wallet-gated) |
| Own Step 1 | `OWN-1-MOBILE.html` | `/own` | Franchise sales page |
| Own Step 2 | `OWN-2-FINAL.html` | `/own/setup` | Franchise setup |
| Strategy | `STRATEGY-PAGE-FINAL.html` | `/strategy` | Odds explainer |
| Proof | `PROOF-PAGE-FINAL.html` | `/proof` | Payment proof page |

---

## Two Site Modes

The app runs in two modes based on URL/context:

### 1. Main Site (1-800-lottery.com)
- Shows: PLAY, EARN, OWN
- Branding: "1-800-LOTTERY"
- Users can become franchise owners

### 2. Franchise Site (e.g., Mike's Lottery)
- Shows: PLAY, EARN only (NO OWN)
- Branding: Franchise owner's brand name
- Users can only play or become affiliates

**Detection:**
```typescript
// Check if franchise code in URL or Telegram startapp param
const franchiseCode = searchParams.get('ref') || telegramStartParam;
const franchiseData = await getFranchise(franchiseCode);

const CONFIG = {
  isFranchise: !!franchiseData,
  brandName: franchiseData?.brandName || '1-800-LOTTERY',
  franchiseCode: franchiseCode || null,
  hideOwnPage: !!franchiseData
};
```

---

## Database Schema

### `affiliates` table

```sql
CREATE TABLE affiliates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code VARCHAR(6) UNIQUE NOT NULL,        -- e.g., "K7X9M2"
  wallet_address VARCHAR(42) NOT NULL,     -- e.g., "0x7f...8a"
  
  -- Social handle (for updates/communication)
  social_platform VARCHAR(20),             -- telegram, twitter, whatsapp, discord
  social_handle VARCHAR(100),              -- @username or phone
  
  -- Franchise info (NULL for regular affiliates)
  is_franchise BOOLEAN DEFAULT FALSE,
  brand_name VARCHAR(100),                 -- "Mike's Lottery" (franchise only)
  
  -- Referral tracking
  recruited_by VARCHAR(6),                 -- Code of franchise who recruited them
  
  -- Commission rates (stored for clarity, could be computed)
  commission_rate DECIMAL(4,2) DEFAULT 7.5,  -- 7.5% affiliate, 11.5% franchise
  
  -- Stats
  total_sales DECIMAL(12,2) DEFAULT 0,
  total_earned DECIMAL(12,2) DEFAULT 0,
  
  -- Timestamps
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_affiliates_wallet ON affiliates(wallet_address);
CREATE INDEX idx_affiliates_code ON affiliates(code);
CREATE INDEX idx_affiliates_recruited_by ON affiliates(recruited_by);
```

### `sales` table (for commission tracking)

```sql
CREATE TABLE sales (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tx_hash VARCHAR(66) NOT NULL,
  
  player_wallet VARCHAR(42) NOT NULL,
  affiliate_code VARCHAR(6),              -- Who gets 7.5%
  franchise_code VARCHAR(6),              -- Who gets 4% (if affiliate was recruited)
  
  tier VARCHAR(10) NOT NULL,              -- emerald, sapphire, royal
  amount DECIMAL(10,2) NOT NULL,          -- $1, $10, or $100
  
  affiliate_commission DECIMAL(10,2),     -- 7.5% of amount
  franchise_royalty DECIMAL(10,2),        -- 4% of amount (if applicable)
  
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## API Endpoints

### Affiliate Management

```
POST /api/affiliate/register
Body: { wallet, socialPlatform, socialHandle, recruitedBy? }
Response: { code, commission }

GET /api/affiliate?wallet={address}
Response: { code, brandName, commission, isFranchise, stats }

GET /api/affiliate/by-code/{code}
Response: { exists, isFranchise, brandName }
```

### Franchise Management

```
POST /api/franchise/register
Body: { wallet, brandName, socialPlatform, socialHandle }
Response: { code, brandName, commission }

GET /api/franchise/{code}
Response: { brandName, commission, networkSize, stats }
```

### Sales/Commission

```
POST /api/sale/record
Body: { txHash, playerWallet, affiliateCode, tier, amount }
Response: { success, commissions: { affiliate, franchise } }

GET /api/stats/{code}
Response: { totalSales, totalEarned, networkEarnings }
```

---

## Key User Flows

### Flow 1: Player via Affiliate Link

```
1. Player clicks: 1-800-lottery.com/B3H8P1
2. Frontend extracts code from URL
3. Shows PLAY page (with affiliate code stored)
4. Player connects wallet, buys ticket
5. Smart contract processes sale
6. Backend records sale with affiliate code
7. Commission paid: 7.5% to B3H8P1
8. If B3H8P1.recruited_by = K7X9M2, also pay 4% to K7X9M2
```

### Flow 2: New Affiliate Signup

```
1. User visits /earn
2. Clicks "Connect Wallet"
3. Wallet connected → Platform buttons appear
4. Clicks "Telegram" → Opens t.me/bot with pre-filled message
5. Clicks "Open Marketing Kit" → Goes to /earn/collateral
6. On collateral page, connects wallet
7. Backend lookup: 
   - If wallet exists → Show their kit
   - If new → Create affiliate record, generate code
8. User sees personalized marketing kit
```

### Flow 3: Franchise Owner Setup

```
1. User visits /own (sales page)
2. Clicks through to /own/setup
3. Enters lottery name: "Lucky Dragon"
4. Clicks "Message us to activate"
5. Selects platform → Opens messenger
6. Backend receives message, creates franchise:
   - code: "LCKDRG" (or random)
   - brand_name: "Lucky Dragon Lottery"
   - is_franchise: true
   - commission_rate: 11.5
7. User gets white-label site at 1-800-lottery.com/LCKDRG
```

---

## Wallet Connection

Use wagmi for wallet connection. Wallet = identity (no separate auth).

```typescript
// hooks/useWallet.ts
import { useAccount, useConnect, useDisconnect } from 'wagmi';
import { polygon } from 'wagmi/chains';

export function useWallet() {
  const { address, isConnected } = useAccount();
  const { connect, connectors } = useConnect();
  const { disconnect } = useDisconnect();
  
  return {
    address,
    isConnected,
    connect: () => connect({ connector: connectors[0] }),
    disconnect,
    shortAddress: address ? `${address.slice(0,6)}...${address.slice(-4)}` : null
  };
}
```

---

## Telegram Mini App Integration

```typescript
// lib/telegram.ts
declare global {
  interface Window {
    Telegram?: {
      WebApp: {
        initData: string;
        initDataUnsafe: {
          user?: {
            id: number;
            username?: string;
            first_name?: string;
          };
          start_param?: string;  // Affiliate code from t.me/bot?startapp=CODE
        };
        ready: () => void;
        expand: () => void;
        close: () => void;
      };
    };
  }
}

export function getTelegramUser() {
  return window.Telegram?.WebApp?.initDataUnsafe?.user;
}

export function getStartParam() {
  return window.Telegram?.WebApp?.initDataUnsafe?.start_param;
}

export function initTelegramApp() {
  window.Telegram?.WebApp?.ready();
  window.Telegram?.WebApp?.expand();
}
```

---

## Commission Logic

```typescript
// lib/commission.ts

const COMMISSION_RATES = {
  AFFILIATE: 7.5,    // Direct affiliate
  FRANCHISE: 11.5,   // Franchise owner direct sale
  NETWORK: 4.0       // Franchise royalty on affiliate sales
};

interface CommissionResult {
  affiliateCode: string | null;
  affiliateAmount: number;
  franchiseCode: string | null;
  franchiseAmount: number;
}

async function calculateCommission(
  saleAmount: number,
  affiliateCode: string | null
): Promise<CommissionResult> {
  
  if (!affiliateCode) {
    return { affiliateCode: null, affiliateAmount: 0, franchiseCode: null, franchiseAmount: 0 };
  }
  
  const affiliate = await getAffiliateByCode(affiliateCode);
  
  if (!affiliate) {
    return { affiliateCode: null, affiliateAmount: 0, franchiseCode: null, franchiseAmount: 0 };
  }
  
  // Franchise owner making direct sale
  if (affiliate.is_franchise) {
    return {
      affiliateCode: affiliateCode,
      affiliateAmount: saleAmount * (COMMISSION_RATES.FRANCHISE / 100),
      franchiseCode: null,
      franchiseAmount: 0
    };
  }
  
  // Regular affiliate
  const affiliateAmount = saleAmount * (COMMISSION_RATES.AFFILIATE / 100);
  
  // Check if affiliate was recruited by a franchise
  let franchiseAmount = 0;
  let franchiseCode = null;
  
  if (affiliate.recruited_by) {
    const franchise = await getAffiliateByCode(affiliate.recruited_by);
    if (franchise?.is_franchise) {
      franchiseCode = affiliate.recruited_by;
      franchiseAmount = saleAmount * (COMMISSION_RATES.NETWORK / 100);
    }
  }
  
  return {
    affiliateCode,
    affiliateAmount,
    franchiseCode,
    franchiseAmount
  };
}
```

---

## White-Label Branding

### Config Object (passed to all pages)

```typescript
interface BrandConfig {
  brandName: string;           // "1-800-LOTTERY" or "Mike's Lottery"
  userCode: string | null;     // Affiliate/franchise code
  commission: number;          // 7.5 or 11.5
  isFranchise: boolean;        // true = hide OWN page
  baseDomain: string;          // "1-800-lottery.com"
}

// Example usage in components
function Header({ config }: { config: BrandConfig }) {
  return (
    <header>
      <div className="brand-logo">1800</div>
      <span className="brand-name">
        {config.brandName.replace(/\s*lottery$/i, '').toUpperCase()}
      </span>
    </header>
  );
}
```

### Landing Page Conditional Rendering

```tsx
// app/page.tsx
export default function LandingPage() {
  const config = useConfig();
  
  return (
    <div className="modules-grid">
      <ModuleCard href="/play" title="PLAY" />
      <ModuleCard href="/earn" title="EARN" />
      {!config.isFranchise && (
        <ModuleCard href="/own" title="OWN" />
      )}
    </div>
  );
}
```

---

## Marketing Kit (Collateral Page)

Dynamic message templates with placeholder replacement:

```typescript
const MESSAGES = {
  quick: [
    { 
      emoji: '💰', 
      label: '$800 Prize', 
      text: '🎰 Win $800 USDT instantly on {brand}. Fixed odds. Fully automated. 👉 {link}' 
    },
    // ... more
  ],
  full: [
    {
      icon: '🎄',
      title: 'Holiday Cash Boost',
      text: `🎄 Need extra cash for the holidays?

Don't wait for a bonus. Win it with {brand}.

✅ Prize: $800 USDT — paid instantly
✅ Odds: Fixed & fair — you choose your tier
✅ Security: 100% blockchain verified

👉 {link}`
    },
    // ... more
  ]
};

function formatMessage(template: string, config: BrandConfig): string {
  return template
    .replace(/{brand}/g, config.brandName)
    .replace(/{link}/g, `${config.baseDomain}/${config.userCode}`);
}
```

---

## Platform Message Links

```typescript
function getPlatformLinks(wallet: string, recruitedBy?: string) {
  const message = encodeURIComponent(
    `AFFILIATE SIGNUP\n\nWallet: ${wallet}` +
    (recruitedBy ? `\nReferred by: ${recruitedBy}` : '')
  );
  
  return {
    telegram: `https://t.me/Lottery1800Bot?text=${message}`,
    twitter: `https://twitter.com/messages/compose?recipient_id=1800Lottery&text=${message}`,
    whatsapp: `https://wa.me/+1234567890?text=${message}`,
    discord: 'https://discord.gg/1800lottery'
  };
}
```

---

## Lottery Tiers

```typescript
const TIERS = {
  emerald: {
    name: 'Emerald',
    price: 1,
    odds: '1 in 1,000',
    poolSize: 10,
    color: '#00C805'
  },
  sapphire: {
    name: 'Sapphire', 
    price: 10,
    odds: '1 in 100',
    poolSize: 10,
    color: '#007AFF'
  },
  royal: {
    name: 'Royal',
    price: 100,
    odds: '1 in 10',
    poolSize: 10,
    color: '#AF52DE'
  }
};

const PRIZE = 800; // $800 USDT for all tiers
const HOUSE_EDGE = 20; // 20%
```

---

## File Structure

```
/app
  /page.tsx                    # Landing
  /play/page.tsx               # Play
  /earn/page.tsx               # Earn signup
  /earn/collateral/page.tsx    # Marketing kit
  /own/page.tsx                # Franchise sales
  /own/setup/page.tsx          # Franchise setup
  /strategy/page.tsx           # Odds explainer
  /proof/page.tsx              # Payment proof
  /api
    /affiliate/route.ts
    /franchise/route.ts
    /sale/route.ts
    /stats/route.ts

/components
  /Header.tsx
  /Footer.tsx
  /Ticker.tsx
  /WalletButton.tsx
  /TierCard.tsx
  /PlatformButtons.tsx
  /CopyBlock.tsx

/hooks
  /useWallet.ts
  /useConfig.ts
  /useAffiliate.ts
  /useTelegram.ts

/lib
  /supabase.ts
  /telegram.ts
  /commission.ts
  /constants.ts
```

---

## Environment Variables

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Blockchain
NEXT_PUBLIC_POLYGON_RPC=
NEXT_PUBLIC_CONTRACT_ADDRESS=
NEXT_PUBLIC_USDT_ADDRESS=

# Telegram
NEXT_PUBLIC_TELEGRAM_BOT_USERNAME=Lottery1800Bot

# Config
NEXT_PUBLIC_BASE_DOMAIN=1-800-lottery.com
```

---

## Development Priorities

### Phase 1: Core Pages (Week 1)
1. Convert HTML templates to React components
2. Implement responsive layouts (already in CSS)
3. Set up routing
4. Add wallet connection

### Phase 2: Affiliate System (Week 2)
1. Database setup (Supabase)
2. Affiliate registration API
3. Earn page flow (wallet → platform → collateral)
4. Marketing kit with dynamic content

### Phase 3: Franchise System (Week 3)
1. Franchise registration
2. White-label branding logic
3. Two-tier commission tracking
4. OWN page flow

### Phase 4: Telegram Integration (Week 4)
1. Mini App SDK integration
2. Start param handling
3. User context detection
4. Deep linking

### Phase 5: Smart Contract Integration (Week 5+)
1. Ticket purchase flow
2. Gelato relay (gasless)
3. Commission payouts
4. Transaction tracking

---

## Testing Checklist

- [ ] Landing page renders correctly
- [ ] Wallet connects on Polygon
- [ ] Affiliate signup flow complete
- [ ] Franchise signup flow complete
- [ ] Marketing kit shows personalized content
- [ ] Copy/share buttons work
- [ ] Platform links open correctly (new tab)
- [ ] Commission calculation correct
- [ ] White-label branding switches correctly
- [ ] Mobile responsive on all pages
- [ ] Telegram Mini App context detected
- [ ] Start param (affiliate code) captured

---

## Source Files

All HTML templates are in `/mnt/user-data/outputs/`:

- `LANDING-PAGE-FINAL.html`
- `PLAY-PAGE-FINAL.html`
- `EARN-PAGE-FINAL.html`
- `EARN-COLLATERAL-WALLET.html`
- `OWN-1-MOBILE.html` (from uploads)
- `OWN-2-FINAL.html` (from uploads)
- `STRATEGY-PAGE-FINAL.html`
- `PROOF-PAGE-FINAL.html` (from uploads)

---

## Notes

1. **Wallet = Identity**: No separate login. Wallet address is the user identifier.

2. **Universal Links**: All links use `1-800-lottery.com/{CODE}` format. Backend handles platform detection and redirects.

3. **Gasless Transactions**: Users don't pay gas. Gelato Relay handles meta-transactions.

4. **Instant Payouts**: Commissions paid in same transaction as ticket purchase (via smart contract).

5. **No KYC**: Anonymous play. Only wallet address required.

6. **Mobile First**: All templates are mobile-responsive. Test on 480px viewport.

---

## Questions for Cursor

If you need clarification on any of the following, ask:

1. Smart contract ABI/addresses
2. Supabase project credentials
3. Telegram bot token
4. Gelato relay configuration
5. USDT contract address on Polygon

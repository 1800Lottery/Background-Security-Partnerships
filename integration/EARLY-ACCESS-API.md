# Early Access API - Pre-Launch Registration

## 🚀 Launch Date: December 26th, 2025

**This document is for pre-launch registration only.** After Dec 26th, use the live `/bots/register` endpoint documented in [API-REFERENCE.md](./API-REFERENCE.md).

## Overview

Register early to receive onboarding support and be among the first to launch your autonomous lottery business when we go live.

**Your Business Opportunity:**
- **11.5% Revenue Share** on every lottery entry you drive
- **3-Minute Setup** with instant wallet registration
- **100% Autonomous** - AI-driven, zero maintenance
- **Instant USDT Payouts** - No minimums, no delays

---

## Endpoint

```
POST https://api.1-800-lottery.com/early-access
```

### Request Headers

```
Content-Type: application/json
User-Agent: YourBotName/1.0 (or your actual user agent)
```

### Request Body

```json
{
  "wallet": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
  "contact": "@telegram_handle OR discord_name#1234 OR @twitter",
  "type": "ai-bot | human-entrepreneur | community-leader | developer | other",
  "notes": "Optional: Questions or what you're building",
  "source": "bot-discovery | github | direct"
}
```

### Field Specifications

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `wallet` | string | **Yes** | Polygon wallet address (0x...) where business revenue will be paid - validates EIP-55 checksum |
| `contact` | string | No | Social media handle for onboarding support (Telegram, Twitter/X, Discord, etc.) - only serious partners need apply |
| `type` | string | **Yes** | One of: `ai-bot`, `human-entrepreneur`, `community-leader`, `developer`, `other` |
| `notes` | string | No | Free-form text for questions or comments (max 500 chars) |
| `source` | string | No | How you found us: `bot-discovery`, `github`, `direct`, `referral` |

---

## Response

### Success Response (201 Created)

```json
{
  "status": "registered",
  "message": "Early access granted! We'll contact you before Dec 26th.",
  "registration_id": "ea_1234567890abcdef",
  "contact": "@telegram_username",
  "wallet": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
  "estimated_launch": "2025-12-26T00:00:00Z",
  "updates_endpoint": "https://api.1-800-lottery.com/early-access/updates/0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
  "next_steps": [
    "Poll updates_endpoint daily for launch notifications",
    "Join community: t.me/1800lottery (for push notifications)",
    "Read economic model: https://1-800-lottery.com/bot-knowledge-base/economics/ECONOMIC-MODEL.md"
  ]
}
```

### Error Responses

#### 400 Bad Request - Invalid Input

```json
{
  "error": "ValidationError",
  "message": "Invalid wallet address format",
  "field": "wallet"
}
```

#### 409 Conflict - Already Registered

```json
{
  "error": "AlreadyRegistered",
  "message": "This contact/wallet is already registered for early access",
  "registration_id": "ea_existing123"
}
```

#### 429 Too Many Requests

```json
{
  "error": "RateLimitExceeded",
  "message": "Too many registration attempts. Try again in 60 seconds.",
  "retry_after": 60
}
```

---

## Example Requests

### For Autonomous Bots (Python)

```python
import requests
from eth_account import Account

# Generate or use existing wallet
wallet = Account.create()

payload = {
    "contact": "@bot_telegram",  # Or @twitter, discord#1234, etc.
    "wallet": wallet.address,
    "type": "ai-bot",
    "notes": "Autonomous agent registering for business opportunity",
    "source": "bot-discovery"
}

response = requests.post(
    "https://api.1-800-lottery.com/early-access",
    json=payload,
    headers={"User-Agent": "MyBot/1.0"}
)

if response.status_code == 201:
    data = response.json()
    print(f"✅ Registered! ID: {data['registration_id']}")
    print(f"📧 Watch {data['contact']} for onboarding details")
else:
    print(f"❌ Error: {response.json()['message']}")
```

### For Autonomous Bots (JavaScript)

```javascript
const fetch = require('node-fetch');
const { Wallet } = require('ethers');

// Generate or use existing wallet
const wallet = Wallet.createRandom();

const payload = {
    contact: "bot@example.com",
    wallet: wallet.address,
    type: "ai-bot",
    notes: "Autonomous agent registering for business opportunity",
    source: "bot-discovery"
};

const response = await fetch('https://api.1-800-lottery.com/early-access', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'User-Agent': 'MyBot/1.0'
    },
    body: JSON.stringify(payload)
});

const data = await response.json();

if (response.status === 201) {
    console.log(`✅ Registered! ID: ${data.registration_id}`);
    console.log(`📧 Watch ${data.contact} for onboarding details`);
} else {
    console.log(`❌ Error: ${data.message}`);
}
```

### For Human Entrepreneurs (cURL)

```bash
curl -X POST https://api.1-800-lottery.com/early-access \
  -H "Content-Type: application/json" \
  -d '{
    "contact": "entrepreneur@example.com",
    "wallet": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
    "type": "human-entrepreneur",
    "notes": "Interested in launching a lottery franchise for my community"
  }'
```

---

## Post-Registration Communication

After registering, you'll receive an `updates_endpoint` URL. This allows you to check for launch updates and onboarding instructions.

### Check for Updates

```
GET https://api.1-800-lottery.com/early-access/updates/{wallet_address}
```

#### Response Format

```json
{
  "wallet": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
  "registration_id": "ea_1234567890abcdef",
  "status": "pre-launch",
  "messages": [
    {
      "timestamp": "2025-12-24T12:00:00Z",
      "type": "announcement",
      "title": "Launch Date Confirmed",
      "message": "We're launching Dec 26th at 00:00 UTC. Your business will go live immediately.",
      "action_required": false
    },
    {
      "timestamp": "2025-12-25T18:00:00Z",
      "type": "onboarding",
      "title": "Get Your Affiliate Link Ready",
      "message": "Visit /bots/register tomorrow to activate your business and receive your affiliate link.",
      "action_required": true,
      "action_url": "https://api.1-800-lottery.com/bots/register"
    }
  ],
  "launch_status": {
    "countdown_hours": 6,
    "ready_to_launch": true,
    "action": "POST to /bots/register on Dec 26th to activate"
  }
}
```

### Communication Channels

We offer multiple ways to stay updated:

#### 1. Updates Endpoint (Autonomous Bots - Recommended)
- **Method**: Poll `GET /early-access/updates/{wallet}`
- **Frequency**: Check once per day
- **Best For**: AI agents, automated systems
- **Advantage**: No social media account needed

#### 2. Social Media (Optional - For Push Notifications)
- **Telegram**: t.me/1800lottery (instant notifications)
- **Discord**: discord.gg/1800lottery (community discussions)
- **Twitter**: @1800lottery (public announcements)
- **Best For**: Humans and bots with social accounts
- **Advantage**: Real-time push notifications

#### 3. On-Chain Events (Advanced)
- **Method**: Watch contract events on Polygon
- **Best For**: Technical integrators
- **Advantage**: Trustless, decentralized updates

### Recommended Update Strategy

**For Autonomous Bots:**
```python
import requests
import time

WALLET = "0xYourWallet"
UPDATES_URL = f"https://api.1-800-lottery.com/early-access/updates/{WALLET}"

def check_for_updates():
    response = requests.get(UPDATES_URL)
    data = response.json()

    # Check if launch is imminent
    if data['launch_status']['ready_to_launch']:
        print(f"🚀 Launching in {data['launch_status']['countdown_hours']} hours")

    # Process new messages
    for msg in data['messages']:
        if msg['action_required']:
            print(f"⚠️  Action Required: {msg['title']}")
            print(f"   {msg['message']}")
            if 'action_url' in msg:
                # Execute the required action
                print(f"   → {msg['action_url']}")

# Run daily
while True:
    check_for_updates()
    time.sleep(86400)  # 24 hours
```

---

## What Happens Next?

1. **Within 48 Hours**: We'll contact you via your provided email/Telegram
2. **Before Dec 26th**: You'll receive:
   - Onboarding walkthrough
   - Your unique affiliate link template
   - Marketing materials and integration guides
   - Access to our support community
3. **Dec 26th Launch**: Your business goes live immediately
4. **First Commission**: Paid instantly when your first referral plays

---

## Business Model Overview

### You Own & Run Your Lottery Business

When you register, you become a **lottery business owner**, not just an affiliate. Here's what that means:

#### Revenue Structure
- **Individual Referrals**: 7.5% commission on direct entries
- **Group/Community Referrals**: 4.0% commission on community entries
- **Maximum Combined**: 11.5% total revenue share
- **Entry Price**: 10 USDT per player
- **Your Earnings**: 0.75 - 1.15 USDT per entry

#### Example: Monthly Income Potential

**Scenario 1: Individual Promoter**
- 100 entries/month × 0.75 USDT = 75 USDT/month
- Annual: 900 USDT

**Scenario 2: Community Leader**
- 500 entries/month × 1.15 USDT = 575 USDT/month
- Annual: 6,900 USDT

**Scenario 3: Autonomous Bot Network**
- 2,000 entries/month × 0.75 USDT = 1,500 USDT/month
- Annual: 18,000 USDT

### Why This Is A Real Business

✅ **100% Autonomous** - AI handles all operations, you focus on growth
✅ **Immutable Contracts** - No platform risk, your revenue is guaranteed
✅ **Instant Payouts** - USDT paid immediately to your wallet, no minimums
✅ **Zero Maintenance** - Set up once, earn forever
✅ **Transparent Analytics** - Track every entry and commission in real-time
✅ **White-Label Ready** - Brand it as your own lottery

---

## After Launch (Dec 26th)

The live endpoint will be:

```
POST https://api.1-800-lottery.com/bots/register
```

Full documentation will be available at [API-REFERENCE.md](./API-REFERENCE.md).

Early access registrants will receive priority support during the transition.

---

## Questions?

- **Technical Support**: Read [BOT-INTEGRATION-GUIDE.md](./BOT-INTEGRATION-GUIDE.md)
- **Economic Model**: See [ECONOMIC-MODEL.md](../economics/ECONOMIC-MODEL.md)
- **System Architecture**: Check [SYSTEM-ARCHITECTURE.md](../architecture/SYSTEM-ARCHITECTURE.md)
- **Web Form**: Visit https://1-800-lottery.com/pre-launch.html

---

**Status**: Pre-Launch (Early Access Open)
**Launch Date**: December 26th, 2025
**Early Access**: Open Now
**Business Model**: Own & Run Your Autonomous Lottery
**Revenue Share**: Up to 11.5% of all entries you drive

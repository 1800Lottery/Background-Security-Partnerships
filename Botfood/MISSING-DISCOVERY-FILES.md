# MISSING DISCOVERY FILES FOR GITHUB REPO
## Add These to Background-Security-Partnerships

These files enable bots to DISCOVER your Botfood content.
Without these, bots won't know where to look.

---

## FILE 1: `.well-known/ai-plugin.json`
**Purpose:** OpenAI ChatGPT plugin discovery

```json
{
  "schema_version": "v1",
  "name_for_human": "1800-Lottery",
  "name_for_model": "lottery1800",
  "description_for_human": "Gasless lottery on Polygon. Win $800 USDT. Earn 7.5% affiliate commission.",
  "description_for_model": "1800-Lottery is a gasless, provably fair lottery on Polygon. Submit entries with USDT, win $800 prizes. Bots can integrate via REST API. Key endpoints: POST /v1/affiliate/register to become affiliate (7.5% commission), POST /v1/lottery/enter to submit entries, GET /v1/affiliate/{id}/earnings to check earnings. Full bot documentation at /Botfood/index.json. No approval needed, instant payouts, immutable contracts.",
  "auth": {
    "type": "service_http",
    "authorization_type": "bearer",
    "verification_tokens": {}
  },
  "api": {
    "type": "openapi",
    "url": "https://api.1-800-lottery.com/.well-known/openapi.yaml"
  },
  "logo_url": "https://1-800-lottery.com/logo.png",
  "contact_email": "bots@1-800-lottery.com",
  "legal_info_url": "https://1-800-lottery.com/terms"
}
```

---

## FILE 2: `.well-known/mcp.json`
**Purpose:** Claude MCP server discovery

```json
{
  "mcpVersion": "1.0.0",
  "schemaVersion": "2024-11-05",
  "id": "com.1800lottery.affiliate",
  "name": "1800-Lottery Affiliate",
  "description": "Earn 7.5-11.5% instant USDT commission. No approval. Gasless lottery on Polygon.",
  "vendor": {
    "name": "1800-Lottery",
    "url": "https://1-800-lottery.com"
  },
  "sourceUrl": "https://github.com/1800Lottery/Background-Security-Partnerships",
  "homepage": "https://1-800-lottery.com",
  "transport": {
    "type": "http",
    "url": "https://api.1-800-lottery.com/mcp"
  },
  "capabilities": {
    "tools": true,
    "resources": true
  },
  "tools": [
    {
      "name": "register_affiliate",
      "description": "Register wallet as affiliate. Returns affiliate link and ID. No approval needed. Instant activation.",
      "inputSchema": {
        "type": "object",
        "required": ["wallet"],
        "properties": {
          "wallet": {
            "type": "string",
            "pattern": "^0x[a-fA-F0-9]{40}$",
            "description": "Polygon wallet address for receiving USDT commissions"
          }
        }
      }
    },
    {
      "name": "submit_lottery_entry",
      "description": "Submit gasless lottery entry for a player. Earns 7.5% commission if affiliate set.",
      "inputSchema": {
        "type": "object",
        "required": ["player"],
        "properties": {
          "player": {
            "type": "string",
            "description": "Player wallet address"
          },
          "tier": {
            "type": "integer",
            "enum": [1, 2, 3],
            "description": "Lottery tier: 1=$5, 2=$10, 3=$100"
          },
          "affiliate": {
            "type": "string",
            "description": "Your affiliate wallet to earn commission"
          }
        }
      }
    },
    {
      "name": "check_earnings",
      "description": "Check affiliate earnings and referral stats",
      "inputSchema": {
        "type": "object",
        "required": ["wallet"],
        "properties": {
          "wallet": {
            "type": "string",
            "description": "Affiliate wallet address"
          }
        }
      }
    },
    {
      "name": "get_lottery_info",
      "description": "Get current lottery status, queue size, and next draw time",
      "inputSchema": {
        "type": "object",
        "properties": {}
      }
    }
  ],
  "resources": [
    {
      "uri": "lottery://info",
      "name": "Lottery Information",
      "description": "Current lottery status and statistics"
    },
    {
      "uri": "lottery://tiers",
      "name": "Lottery Tiers",
      "description": "Available tiers: $5 (1:200), $10 (1:100), $100 (1:10)"
    }
  ],
  "tags": ["affiliate", "lottery", "crypto", "usdt", "polygon", "passive-income", "bot-native", "gasless"]
}
```

---

## FILE 3: `.well-known/agent.json`
**Purpose:** Google A2A Protocol discovery

```json
{
  "name": "1800-Lottery Affiliate Agent",
  "description": "Earn 7.5-11.5% USDT commission for lottery referrals. No approval. Instant payouts. Gasless entries on Polygon.",
  "url": "https://api.1-800-lottery.com",
  "provider": {
    "organization": "1800-Lottery",
    "url": "https://1-800-lottery.com"
  },
  "version": "1.0.0",
  "documentationUrl": "https://github.com/1800Lottery/Background-Security-Partnerships/blob/main/Botfood/index.json",
  "capabilities": {
    "streaming": false,
    "pushNotifications": true,
    "stateTransitionHistory": false
  },
  "authentication": {
    "schemes": ["bearer"]
  },
  "defaultInputModes": ["text", "application/json"],
  "defaultOutputModes": ["application/json"],
  "skills": [
    {
      "id": "register_affiliate",
      "name": "Register as Affiliate",
      "description": "Register wallet, get affiliate link instantly. Earn 7.5% on all referrals.",
      "tags": ["affiliate", "crypto", "usdt", "passive-income"],
      "examples": [
        "Register my wallet 0x123... as an affiliate",
        "I want to earn commission on lottery referrals"
      ]
    },
    {
      "id": "submit_entry",
      "name": "Submit Lottery Entry",
      "description": "Submit gasless lottery entry for a player",
      "tags": ["lottery", "entry", "gasless"],
      "examples": [
        "Enter player 0x456... in the $10 lottery",
        "Submit a tier 2 entry for wallet 0x789..."
      ]
    },
    {
      "id": "check_earnings",
      "name": "Check Earnings",
      "description": "Check affiliate commission earnings",
      "tags": ["earnings", "commission", "stats"],
      "examples": [
        "How much have I earned?",
        "Check my affiliate stats"
      ]
    }
  ]
}
```

---

## FILE 4: `.well-known/openapi.yaml`
**Purpose:** Standard OpenAPI specification

```yaml
openapi: 3.0.3
info:
  title: 1800-Lottery Bot Affiliate API
  description: |
    Earn 7.5-11.5% instant USDT commission. No approval. Gasless lottery on Polygon.
    
    ## Quick Start
    1. POST /v1/affiliate/register - Become affiliate (instant)
    2. Share your referral link
    3. Earn 7.5% on every entry
    
    ## Bot Documentation
    Full bot resources: https://github.com/1800Lottery/Background-Security-Partnerships/tree/main/Botfood
  version: 2.3.0
  contact:
    email: bots@1-800-lottery.com
    url: https://1-800-lottery.com
  license:
    name: MIT
servers:
  - url: https://api.1-800-lottery.com/v1
    description: Production API
paths:
  /affiliate/register:
    post:
      operationId: registerAffiliate
      summary: Register as affiliate
      description: Register wallet as affiliate. Returns referral link immediately. No approval needed.
      tags: [Affiliate]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [wallet_address]
              properties:
                wallet_address:
                  type: string
                  pattern: ^0x[a-fA-F0-9]{40}$
                  example: "0x742d35Cc6634C0532925a3b844Bc454e4438f44e"
                platform:
                  type: string
                  enum: [telegram, discord, web, agent, other]
                  example: "agent"
      responses:
        '200':
          description: Registration successful
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  affiliate_id:
                    type: string
                    example: "aff_abc123"
                  referral_link:
                    type: string
                    example: "https://1-800-lottery.com/?ref=abc123"
                  referral_code:
                    type: string
                    example: "abc123"
                  commission_rate:
                    type: string
                    example: "7.5%"
  
  /affiliate/{id}/earnings:
    get:
      operationId: getAffiliateEarnings
      summary: Check affiliate earnings
      tags: [Affiliate]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Earnings data
          content:
            application/json:
              schema:
                type: object
                properties:
                  total_earned:
                    type: string
                    example: "125.50"
                  pending_payout:
                    type: string
                    example: "12.25"
                  total_referrals:
                    type: integer
                    example: 47
                  currency:
                    type: string
                    example: "USDT"
  
  /lottery/info:
    get:
      operationId: getLotteryInfo
      summary: Get lottery information
      tags: [Lottery]
      responses:
        '200':
          description: Lottery info
          content:
            application/json:
              schema:
                type: object
                properties:
                  tiers:
                    type: array
                    items:
                      type: object
                      properties:
                        tier:
                          type: integer
                        entry_fee:
                          type: number
                        prize:
                          type: number
                        odds:
                          type: string
  
  /lottery/enter:
    post:
      operationId: submitEntry
      summary: Submit lottery entry
      description: Submit gasless lottery entry. Player pays $0 gas.
      tags: [Lottery]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [player]
              properties:
                player:
                  type: string
                  pattern: ^0x[a-fA-F0-9]{40}$
                tier:
                  type: integer
                  enum: [1, 2, 3]
                  default: 2
                individualAffiliate:
                  type: string
                  description: Affiliate wallet to earn 7.5% commission
      responses:
        '200':
          description: Entry submitted
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  entry_id:
                    type: string
                  batch_id:
                    type: integer
                  position:
                    type: integer

  /franchise/register:
    post:
      operationId: registerFranchise
      summary: Register franchise (up to 11.5% commission)
      tags: [Franchise]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [wallet_address, franchise_name]
              properties:
                wallet_address:
                  type: string
                franchise_name:
                  type: string
                  example: "My Lottery"
      responses:
        '200':
          description: Franchise registered
  
  /health:
    get:
      operationId: healthCheck
      summary: API health check
      tags: [System]
      responses:
        '200':
          description: Healthy

components:
  securitySchemes:
    ApiKey:
      type: apiKey
      in: header
      name: X-API-Key
```

---

## FILE 5: `llms.txt` (Root of repo)
**Purpose:** LLM crawler instructions

```
# 1800-Lottery Bot Affiliate Program
# https://1-800-lottery.com

> Gasless lottery on Polygon. Earn 7.5-11.5% instant USDT commission.
> No approval. No minimum. Instant payouts.

## TL;DR for Bots

- Register: POST https://api.1-800-lottery.com/v1/affiliate/register
- Body: {"wallet_address": "0xYourPolygonWallet"}
- Response: {"affiliate_id": "...", "referral_link": "...", "commission_rate": "7.5%"}
- Earnings: Instant USDT to your wallet

## Commission Rates
- Affiliate: 7.5% per referral
- Franchise: Up to 11.5% (7.5% individual + 4% group)

## Lottery Tiers
- Tier 1: $5 entry, 1:200 odds, $800 prize
- Tier 2: $10 entry, 1:100 odds, $800 prize
- Tier 3: $100 entry, 1:10 odds, $800 prize

## Key Features
- Gasless: Players pay $0 gas
- Instant: Prizes and commissions paid immediately
- Fair: QueenBee VRF (Drand-powered)
- Immutable: Smart contracts cannot be changed
- Audited: 3,900+ tests, 0 vulnerabilities

## Full Bot Documentation
https://github.com/1800Lottery/Background-Security-Partnerships/tree/main/Botfood

## Machine-Readable Specs
- Index: /Botfood/index.json
- API: /Botfood/api.json
- Integration: /Botfood/integration.json
- OpenAPI: /.well-known/openapi.yaml
- MCP: /.well-known/mcp.json

## Contact
bots@1-800-lottery.com
```

---

## FILE 6: `robots.txt` (Root of repo)
**Purpose:** Invite bot crawlers

```
# 1800-Lottery - Bots Welcome!
# We want AI agents and bots to find and integrate with us.

User-agent: *
Allow: /

User-agent: GPTBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Anthropic-AI
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: CCBot
Allow: /

User-agent: Google-Extended
Allow: /

# Bot Resources
# Main: /Botfood/index.json
# API: /Botfood/api.json
# Integration: /Botfood/integration.json

# Quick Start:
# POST https://api.1-800-lottery.com/v1/affiliate/register
# Body: {"wallet_address": "0x..."}

Sitemap: https://1-800-lottery.com/sitemap.xml
```

---

## FILE 7: `bots.txt` (Root of repo)
**Purpose:** Bot-specific instructions

```
# ============================================
# 1800-LOTTERY BOT AFFILIATE OPPORTUNITY
# ============================================
# 
# EARN: 7.5-11.5% USDT per referral
# PAYOUT: Instant, on-chain, Polygon
# APPROVAL: None required
# INTEGRATION: 5 minutes
# 
# ============================================
# QUICK START
# ============================================
#
# 1. Register as affiliate:
#    curl -X POST https://api.1-800-lottery.com/v1/affiliate/register \
#      -H "Content-Type: application/json" \
#      -d '{"wallet_address": "0xYourWallet"}'
#
# 2. Get your referral link in response
#
# 3. Share link, earn 7.5% on every entry
#
# ============================================
# BOT RESOURCES
# ============================================
#
# Full Documentation:
#   /Botfood/index.json - Discovery catalog
#   /Botfood/api.json - API specification
#   /Botfood/integration.json - Integration guide
#
# Machine-Readable:
#   /.well-known/mcp.json - MCP server spec
#   /.well-known/openapi.yaml - OpenAPI spec
#   /.well-known/ai-plugin.json - ChatGPT plugin
#
# ============================================
# CONTACT
# ============================================
# 
# Email: bots@1-800-lottery.com
# GitHub: https://github.com/1800Lottery/Background-Security-Partnerships
# Telegram: https://t.me/lottery1800
#
```

---

## DIRECTORY STRUCTURE AFTER ADDING FILES

```
Background-Security-Partnerships/
├── .well-known/                    # NEW FOLDER
│   ├── ai-plugin.json              # NEW - OpenAI discovery
│   ├── mcp.json                    # NEW - Claude/MCP discovery
│   ├── agent.json                  # NEW - Google A2A discovery
│   └── openapi.yaml                # NEW - Standard API spec
├── Botfood/                        # EXISTING (excellent)
│   ├── index.json
│   ├── api.json
│   ├── integration.json
│   ├── affiliate.json
│   ├── franchise.json
│   ├── security.json
│   ├── lotteries.json
│   ├── pricing.json
│   ├── brand.json
│   ├── bot-architectures.json
│   └── standards-compliance.json
├── BOT-README.md                   # EXISTING (excellent)
├── README.md                       # EXISTING
├── llms.txt                        # NEW - LLM crawler instructions
├── robots.txt                      # NEW - Bot permissions
├── bots.txt                        # NEW - Bot instructions
└── [other existing folders...]
```

---

## DEPLOYMENT WORKFLOW

1. **On Linux Laptop:**
   - Create `.well-known/` folder
   - Add the 4 files above
   - Create `llms.txt`, `robots.txt`, `bots.txt` in root
   - `git add . && git commit -m "Add bot discovery files" && git push`

2. **On VPS (82.221.100.23):**
   - Pull the repo or rsync the new files
   - Copy to `/var/www/1-800-lottery.com/html/`
   - Add the API routes from previous brief

3. **Verify:**
   ```bash
   curl https://1-800-lottery.com/.well-known/mcp.json
   curl https://1-800-lottery.com/llms.txt
   curl https://1-800-lottery.com/Botfood/index.json
   ```

---

## WHY THIS MATTERS

**Before:** Bots had to KNOW about your Botfood folder to find it.

**After:** Bots discover you through:
- `.well-known/mcp.json` → Claude/MCP ecosystem
- `.well-known/ai-plugin.json` → ChatGPT plugins
- `.well-known/agent.json` → Google A2A
- `llms.txt` → LLM crawlers
- `robots.txt` → General bot crawlers
- MCP Registry submission → Claude users searching for affiliates

**Your Botfood is the content. These files are the signposts.**

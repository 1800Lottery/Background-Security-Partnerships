# 1-800 LOTTERY - FINAL DESIGN SPECIFICATION
## "Pristine Machine" Template - December 2024

---

## DESIGN PHILOSOPHY
Tesla/Trezor Aesthetic meets Probability Protocol. Clean, technical, trustworthy.

---

## COLOR PALETTE

| Token | Value | Usage |
|-------|-------|-------|
| `--bg-body` | `#F2F4F6` | Page background (with grid) |
| `--bg-card` | `#FFFFFF` | Card backgrounds |
| `--color-dark` | `#1D1D1F` | Primary text |
| `--color-grey` | `#86868b` | Secondary text |
| `--color-border` | `#E5E5EA` | Borders, dividers |
| `--success` | `#00C805` | Green accents, status |
| `--brand` | `#007AFF` | Blue highlights (Play) |
| `--accent-purple` | `#AF52DE` | Purple highlights (Earn) |

---

## TYPOGRAPHY

| Font | Variable | Usage |
|------|----------|-------|
| Inter | `--font-ui` | Body text, UI elements |
| Space Grotesk | `--font-display` | Headlines, titles, badges |
| JetBrains Mono | `--font-mono` | Labels, ticker, technical text |

---

## KEY COMPONENTS

### 1. LAB GRID BACKGROUND
- 40x40px grid pattern
- Fades from 100% at top → 0% at cards section
- Creates "math/code energy" in hero, clean reading below

### 2. TICKER TAPE
- White background with green top border (3px)
- Arrow-shaped badge: "Live Payouts"
- Color-coded amounts: Gold for prizes, Green for earnings
- Pauses on hover, clickable → /proof

### 3. HERO SECTION
**Headlines:**
- Line 1: `Math. Code. Probability. Proof.` (Proof in blue)
- Line 2: `Fixed-Odds. Blockchain. Gasless. Lottery.` (Lottery in green)

**Subtitles:**
- "The world's first fully autonomous, blockchain-secured probability protocol Lottery."
- "Transparent, immutable, and verifiable on Polygon. Gasless."

**Guarantee Bar:**
- `UNRIGGABLE | UNSTEALABLE | UNCHANGEABLE`

### 4. MODULE CARDS (3-column grid)

| Card | Label | CTA Highlight |
|------|-------|---------------|
| Play | PROBABILITY WIN ENGINE | Win **$800 USDT** Instantly |
| Own | YOUR LOTTERY BUSINESS | Earn **11.5% of Revenue** Instantly |
| Earn | REFERRAL INCOME | Earn **7.5% of Revenue** Instantly |

**Card Features:**
- [Icon] + Title side-by-side header
- Dark, bold subheading labels
- 3-line descriptions
- Color-coded CTA buttons
- Hover: lift + border color change

### 5. INTELLIGENCE STRIP (Probability Engine)
- Full-width white card positioned after module cards
- Matches module card styling (white bg, border, 20px radius)
- Content: Chart icon + "PROBABILITY ENGINE" title + description
- CTA: "VIEW SCHEMATICS →" button
- Hover: Card lifts, border darkens, icon/button invert to dark
- Links to /strategy (Fixed Odds Algorithm visualization)

### 6. FOOTER
- Links: About | Player Protection | Proof of Payments
- QueenBee™ link (purple branded)

### 7. HEADER TRUST RIBBON
`✓ Automated | ✓ Code-Driven | ✓ Gasless | ✓ Polygon | ✓ Verified | ✓ Gelato VRF | ✓ Audited`

---

## FILES

| File | Purpose |
|------|---------|
| `src/app/page.tsx` | React component |
| `src/styles/pristine.scss` | All styles |
| `DESIGN-CHECK/FINAL-LANDING-PAGE-TEMPLATE.html` | Standalone HTML reference |

---

## RESPONSIVE BEHAVIOR

**Desktop (>900px):** 3-column card grid
**Mobile (<900px):** Horizontal scroll cards, hidden trust ribbon

---

## VERSION
**Final Template - December 2024**



# MedBill Defender — Product Specification

## The Problem
- **80% of medical bills contain errors** (Gitnux 2026, Orbdoc research)
- **92% error rate** in emergency department billing (2019 audit of 1,000 claims)
- **$98.7 billion** in improper Medicare payments alone (2020)
- **41% of claim denials** caused by billing errors
- **78% of consumers who dispute WIN** — but most never try
- **4.8 million Americans** may drop health coverage in 2026
- Nearly **half of insured Americans** say basic care feels out of reach

## The Solution: MedBill Defender
An AI-powered medical bill analyzer that scans bills for common errors, calculates potential savings, and generates professional dispute letters — putting the power back in patients' hands.

## How It Works (MVP - Interactive Web App)

### Step 1: Bill Analysis
User inputs their medical bill details:
- Total amount charged
- Type of visit (ER, surgery, office visit, lab work, imaging, etc.)
- Procedures/CPT codes (if known)
- Insurance status (insured/uninsured/Medicare/Medicaid)
- State (for state-specific protections)

### Step 2: AI Error Detection
The tool scans for 12 common billing errors:
1. **Upcoding** — Charged for higher-level service than received
2. **Unbundling** — Procedures that should be billed together, billed separately
3. **Duplicate charges** — Same service billed twice
4. **Phantom charges** — Services never received
5. **Incorrect patient info** — Wrong insurance/ID leading to denials
6. **Balance billing** (illegal in many states) — Charged above insurance allowance
7. **Wrong code** — CPT/ICD code doesn't match diagnosis
8. **Operating room time padding** — Inflated surgical time
9. **Routine supply upcharges** — $50 for a bandage
10. **Medication overcharges** — Hospital markup vs pharmacy price
11. **Out-of-network surprise billing** (No Surprises Act violations)
12. **Missing insurance adjustments** — Insurer discount not applied

### Step 3: Savings Estimate
Shows potential savings based on:
- Average billing error amounts by procedure type
- Fair market price comparisons (Medicare rates as baseline)
- State-specific protections and caps

### Step 4: Dispute Letter Generator
Generates a professional, ready-to-send dispute letter including:
- Specific errors identified
- Relevant regulations cited (No Surprises Act, state laws)
- Fair price references
- Request for itemized bill
- Deadline for response

### Step 5: Resources & Next Steps
- How to request an itemized bill
- State attorney general complaint links
- Patient advocate organizations
- Financial assistance program finder
- Payment plan negotiation scripts

## Revenue Model
- **Free tier:** 1 bill analysis/month, basic error check
- **Pro ($9.99/mo):** Unlimited analyses, dispute letter generator, payment plan negotiator
- **Family ($19.99/mo):** Cover up to 5 family members, priority support
- **B2B (Enterprise):** White-label for patient advocacy orgs, employer benefits

## Market Size
- 137M Americans with medical debt or billing issues
- $4.7T US healthcare spending
- GoodRx (prescription savings) valued at $3.6B — MedBill is the hospital equivalent
- Patient advocacy is a $2B+ market growing 15% annually

## Competitive Advantage
- **Free to start** (GoodRx model — free tool, premium upsells)
- **AI-powered** — not just a template, analyzes actual bill details
- **Regulation-aware** — cites specific laws (No Surprises Act, state protections)
- **Privacy-first** — client-side analysis, no bill data stored on servers
- **Beautiful UX** — makes a stressful process feel empowering

## Tech Stack (MVP)
- Single-page HTML/CSS/JS application
- Client-side bill analysis (no backend needed for MVP)
- Dark theme, mobile-responsive
- Zero dependencies, instant load
- Ready to deploy on any static host

## Brand
- Name: **MedBill Defender**
- Tagline: "Your bills might be wrong. Let's find out."
- Positioning: "GoodRx for hospital bills"
- Color scheme: Trust blue (#2563eb) + safety green (#22c55e) on dark

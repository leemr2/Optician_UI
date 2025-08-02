# Optician Order Management UI Design Document

## 1. Executive Summary

### 1.1 Project Overview
This document outlines the design specifications for a demonstration tool that revolutionizes the optician job order and patient invoicing experience. The system will replace complex, confusing interfaces with a consumer-friendly, visually appealing UI that facilitates transparent pricing and seamless order creation.

### 1.2 Key Objectives
- Create an intuitive, consumer-grade experience for optical order management
- Enable real-time collaboration between opticians and patients
- Provide transparent pricing with automatic insurance calculations
- Streamline the selection process with progressive disclosure
- Generate clear, itemized orders with comprehensive pricing details

## 2. User Experience Design

### 2.1 Layout Structure

#### Header Section
**Patient Information Panel** (Top left of header section)
- Patient name
- Date of birth
- Insurance provider and member ID
- Ability to select from multiple insurance plans for order
- Contact information

**Prescription Selection Values Panel** (Right side of header section)
- OD (Right eye): SPH, CYL, Axis, Add
- OS (Left eye): SPH, CYL, Axis, Add
- Prescription date and prescribing doctor
- Space for multiple prescriptions available for selection (distance, computer, reading, etc.)

#### Main Content Area (Two-column layout)

**Left Column (40% width)**
- Large product image of selected frame
- Frame details:
  - Brand name
  - Model name
  - Size information
  - Color
  - Frame price display

**Right Column (60% width)**
- Progressive selection panels
- Two-column pricing for each option:
  - Retail Price column
  - Insurance Copay column
- Running total at bottom: Retail, patient responsibility, insurance responsibility

### 2.2 User Flow
```
Frame Selection → Lens Type → Lens Design → Lens Material → Coatings → Lens Options → Measurements → Review & Confirm
```

Each step reveals the next selection panel, maintaining context of previous selections.

## 3. Progressive Selection System

### 3.1 Step 1: Frame Selection (Pre-selected state shown)
- Display selected frame with professional photography
- Show frame details and base price
- Frame price appears in both retail and copay columns

### 3.2 Step 2: Lens Type Selection

**Options:**
- Single Vision
- Progressive Lenses
- Bifocal

**Features:**
- Radio button selection
- Expandable descriptions for each lens type
- Visual icons for each option
- "Recommended" badge based on prescription

### 3.3 Step 3: Lens Design Selection

#### Overview
After the user selects their lens type (Single Vision, Progressive, or Bifocal) in Step 2, Step 3 presents specific design options within that category. This step allows for granular selection of lens designs that match the patient's lifestyle needs and prescription requirements.

#### Layout Structure

**Progressive Design Panel** (Appears when Progressive Lenses selected in Step 2)

**Header:**
- Title: "Choose Your Progressive Design"
- Subtitle: "Select the progressive lens that best matches your lifestyle"

**Design Options (Radio Button Selection):**

Each option displays as a card with:
- Design name and brand
- Key benefit callout
- Retail price | Insurance copay columns
- "Recommended" badge (when applicable based on prescription/patient profile)
- Expandable "Learn More" section with detailed benefits

**Available Options:**

- **Varilux XR Track** (Premium)
  - Callout: "Instant sharpness, even in motion"
  - Retail: $349 | Copay: $185
  - Badge: "Best Overall Progressive Lens"

- **Varilux X** (Premium)
  - Callout: "Extended vision at arm's length"
  - Retail: $310 | Copay: $145

- **Varilux Comfort Max** (Premium)
  - Callout: "Flexibility in posture for all-day comfort"
  - Retail: $289 | Copay: $110

- **Standard Progressive Varilux DrX** (Basic)
  - Callout: "Essential progressive vision correction"
  - Retail: $200 | Copay: $80

**Single Vision Design Panel** (Appears when Single Vision selected in Step 2)

**Header:**
- Title: "Choose Your Single Vision Design"
- Subtitle: "Standard or enhanced digital lenses"

**Design Options:**

- **Eyezen Digital Lenses** (Enhanced)
  - Callout: "Blue light filtering + enhanced clarity"
  - Retail: $XXX | Copay: $XX
  - Badge: "Recommended for Digital Device Users"

- **Standard Single Vision** (Basic)
  - Callout: "Essential vision correction"
  - Retail: $XXX | Copay: $XX

**Bifocal Design Panel** (Appears when Bifocal selected in Step 2)

**Header:**
- Title: "Choose Your Bifocal Design"
- Subtitle: "Select the bifocal style that works best for you"

**Design Options:**

- **FT-28 Bifocal** (Most Popular)
  - Callout: "Small, discreet reading segment"
  - Visual: Small circle indicator showing segment size
  - Retail: $XXX | Copay: $XX
  - Badge: "Most Popular"

- **FT-35 Bifocal** (Standard)
  - Callout: "Larger reading area for extended near work"
  - Visual: Larger circle indicator showing segment size
  - Retail: $XXX | Copay: $XX

- **Round Bifocal** (Traditional)
  - Callout: "Classic round segment design"
  - Visual: Round segment indicator
  - Retail: $XXX | Copay: $XX

- **Lined Bifocal (BF)** (Standard)
  - Callout: "Traditional lined segment for clear distance/near separation"
  - Visual: Horizontal line indicator showing segment division
  - Retail: $XXX | Copay: $XX

#### Interactive Elements

**Expandable Information Cards:**
Each design option includes a "Learn More" link that expands to show:
- Technology features (bullet points)
- Best for lifestyle indicators
- Benefits in patient-friendly language
- Comparison to other options in same category

**Visual Aids:**
- Progressive designs: Show lens corridor width visualization
- Bifocal designs: Display actual segment size and position
- Single vision: Icons indicating standard vs. digital enhancement

**Smart Recommendations:**
Based on patient data, the system highlights recommended options:
- Age-based: Recommend premium progressives for first-time presbyopes
- Prescription-based: Suggest high-index for strong prescriptions
- Usage-based: Recommend Eyezen for computer workers
- Previous history: Suggest similar designs to current glasses

### 3.4 Step 4: Lens Material Selection

**Options:**
- **Standard Plastic (CR-39)**
  - Retail: Included | Copay: $0
- **Polycarbonate**
  - Retail: $75 | Copay: $35
- **High Index 1.67**
  - Retail: $150 | Copay: $75
- **High Index 1.74**
  - Retail: $175 | Copay: $95

**Features:**
- Thickness comparison visual
- Impact resistance indicators
- Weight comparison

### 3.5 Step 5: Lens Coatings - Anti-Reflective Selection

#### Overview

Step 5 presents anti-reflective (AR) coating options with their integrated features. While UV protection and scratch resistance are built into these coatings, insurance providers often charge separate copays for these components, requiring clear pricing breakdown for patient transparency.

#### Key Objectives

- Focus selection on AR coating tiers and benefits
- Clearly communicate that UV and scratch resistance are included features
- Display separate insurance charges for coating components when applicable
- Provide educational content about coating technologies and benefits

#### Layout Structure

**Header:**

- Title: "Choose Your Anti-Reflective Coating"
- Subtitle: "Reduce glare and protect your lenses with advanced coating technology"

**Coating Options (Radio Button Selection):**

Each option displays as an expandable card with:

- Coating name and technology callout
- Key benefit summary
- Dual pricing columns: Retail Price | Insurance Copay
- Component breakdown showing separate charges
- "Learn More" expandable section

#### Available Coating Options

#### **Crizal® Sapphire™ HR** (Premium)

- **Technology Callout:** "The Best Anti-Reflective Coating Overall"
- **Key Benefits:** "Multi-Angular Technology™ + High-Resistance Technology™"

**Pricing Display:**

```
┌─────────────────────────────────────────────────────────────────┐
│ Crizal® Sapphire™ HR                    Retail    │ Insurance    │
├─────────────────────────────────────────────────────────────────┤
│ • Anti-Reflective Coating               $165.00   │    $25.00    │
│ • UV Protection (included feature)      Included  │    $15.00    │
│ • Scratch Resistance (included feature) Included  │   Included   │
│ ─────────────────────────────────────────────────────────────────│
│ Total Coating Package:                  $165.00   │    $50.00    │
└─────────────────────────────────────────────────────────────────┘
```

**Features:**

- Up to 70% more scratch-resistant than previous generation
- 3x easier to clean than premium competitors
- Multi-Angular Technology™ for superior clarity
- High-Resistance Technology™ for durability
- Backside UV protection

#### **Crizal® Prevencia** (Blue Light Protection)

- **Technology Callout:** "Best-in-class protection against Harmful Blue Light"
- **Key Benefits:** "AR coating + Blue light filtering + UV protection"

**Pricing Display:**

```
┌─────────────────────────────────────────────────────────────────┐
│ Crizal® Prevencia                       Retail    │ Insurance    │
├─────────────────────────────────────────────────────────────────┤
│ • Anti-Reflective Coating               $145.00   │    $25.00    │
│ • Blue Light Protection                 Included  │    $20.00    │
│ • UV Protection (included feature)      Included  │    $15.00    │
│ • Scratch Resistance (included feature) Included  │    included  │
│ ─────────────────────────────────────────────────────────────────│
│ Total Coating Package:                  $145.00   │    $70.00    │
└─────────────────────────────────────────────────────────────────┘
```

#### **Crizal® Rock** (Standard Premium)

- **Technology Callout:** "Best combination of scratch and smudge resistance"
- **Key Benefits:** "Durable AR coating for active lifestyles"

**Pricing Display:**

```
┌─────────────────────────────────────────────────────────────────┐
│ Crizal® Rock                            Retail    │ Insurance    │
├─────────────────────────────────────────────────────────────────┤
│ • Anti-Reflective Coating               $125.00   │    $20.00    │
│ • UV Protection (included feature)      Included  │    $15.00    │
│ • Scratch Resistance (included feature) Included  │   Included   │
│ ─────────────────────────────────────────────────────────────────│
│ Total Coating Package:                  $125.00   │    $45.00    │
└─────────────────────────────────────────────────────────────────┘
```

#### **Crizal Easy®** (Value Option)

- **Technology Callout:** "Provides clarity and smudge resistance"
- **Key Benefits:** "Great value AR with improved cleaning"

**Pricing Display:**

```
┌─────────────────────────────────────────────────────────────────┐
│ Crizal Easy®                            Retail    │ Insurance    │
├─────────────────────────────────────────────────────────────────┤
│ • Anti-Reflective Coating               $75.00    │    $10.00    │
│
│ • Scratch Resistance (included feature) Included  │    included  │
│ ─────────────────────────────────────────────────────────────────│
│ Total Coating Package:                  $75.00    │    $30.00    │
└─────────────────────────────────────────────────────────────────┘
```

#### **No Anti-Reflective Coating**

- **Option:** "Skip AR coating"
- **Note:** "UV protection and basic scratch resistance still available as add-ons"

### Interactive Elements

#### **Expandable Information Cards**

Each coating option includes a "Learn More" section that reveals:

**Technology Details:**

- Specific coating technologies explained in simple terms
- Layer composition and how it works
- Durability and performance specifications

**Lifestyle Benefits:**

- Who benefits most from this coating level
- Usage scenarios (computer work, outdoor activities, etc.)
- Maintenance and care instructions

**Visual Comparisons:**

- Before/after demonstrations of glare reduction
- Scratch resistance comparisons
- Cleaning ease demonstrations

#### **Smart Recommendations**

Based on patient data and previous selections:

- **Computer Users:** Recommend Crizal Prevencia for blue light protection
- **Active Lifestyles:** Suggest Crizal Rock for durability
- **Premium Lens Selection:** Auto-recommend Crizal Sapphire HR
- **Budget Conscious:** Highlight Crizal Easy value proposition

### Features

#### **Multiple Selection Support**

- Single coating selection (standard)
- Option to add additional protective features if not included in AR choice

#### **Real-time Cost Updates**

- Running total updates as selection is made
- Clear breakdown of what's included vs. additional charges
- Insurance benefit calculation in real-time

#### **Educational Content**

- "What is Anti-Reflective Coating?" explanation
- Benefits comparison chart
- Care and maintenance tips
- Warranty information for each coating level

### User Experience Notes

#### **Progressive Disclosure**

- Basic information shown initially
- Technical details available on demand
- Comparison tools for side-by-side evaluation

#### **Decision Support**

- Clear "Most Popular" indicators
- Lifestyle-based recommendations
- Price-to-benefit ratio guidance

Step 5 design focuses specifically on AR coatings while properly handling the insurance reality that UV protection and scratch resistance, though included features, are often charged separately by insurance providers. The design maintains transparency while educating patients about the value they receive.3.5 Step 5: Lens Coatings

### 3.6 Step 6: Lens Options

**Options:**
- **Transitions® (Photochromic)**
  - Retail: $120 | Copay: $85
- **Oversized Lens**
  - Retail: $25 | Copay: $15
- **Gradient Tint**
  - Retail: $30 | Copay: $10

### 3.7 Step 7: Measurements - Dynamic Measurement Collection Tool

#### Overview
Step 7 presents a dynamic measurement collection tool that adapts to the selected lens type and provides guided assistance for accurate measurements. The tool ensures only required measurements are collected while providing educational context and validation.

#### Key Objectives
- Dynamically display only measurements required for selected lens type
- Provide visual guides and tooltips for accurate measurement collection
- Integrate with Eye-Ruler 2 device for automated measurements
- Validate measurements in real-time with acceptable ranges
- Maintain progressive disclosure with clear visual hierarchy

#### Dynamic Measurement Requirements

**Single Vision Lenses:**
Required Measurements:
- Monocular Pupillary Distance (PD) - OD & OS
- Optical Center Height (OC Height) - OD & OS

Optional Measurements:
- Binocular PD (alternative to monocular)
- Near PD (for reading glasses)

**Progressive Lenses:**
Required Measurements:
- Monocular Pupillary Distance (PD) - OD & OS
- Fitting Height (Seg Height) - OD & OS
- Vertex Distance
- Pantoscopic Tilt
- Wrap Angle

Eye-Ruler 2 Enhanced Measurements:
- Near Vision Behavior Parameter (for Varilux X track series)
- Frame dimensions and positioning

**Bifocal Lenses:**
Required Measurements:
- Monocular Pupillary Distance (PD) - OD & OS
- Segment Height - OD & OS

Design-Specific Requirements:
- FT-28: Standard segment positioning
- FT-35: Larger segment considerations
- Round: Traditional positioning guidelines

#### User Interface Design

**Layout Structure:**
```
┌─────────────────────────────────────────────────────────────────┐
│                     STEP 7: MEASUREMENTS                        │
├─────────────────────────────────────────────────────────────────┤
│  [Progress Bar: 7/8 steps completed]                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────┐  ┌─────────────────────────────┐  │
│  │   Measurement Entry     │  │   Visual Guide Panel       │  │
│  │   (65% width)          │  │   (35% width)              │  │
│  │                        │  │                            │  │
│  │  Required Fields       │  │  - Measurement diagrams    │  │
│  │  Eye-Ruler Integration │  │  - Video tutorials         │  │
│  │  Manual Entry Options  │  │  - Tolerance indicators    │  │
│  │                        │  │  - Frame visualization     │  │
│  └─────────────────────────┘  └─────────────────────────────┘  │
│                                                                 │
│  [Back to Lens Options] [Import from Eye-Ruler] [Continue] │
└─────────────────────────────────────────────────────────────────┘
```

**Measurement Entry Panel:**

Header Section:
```
Selected Lens: Progressive - Varilux XR Series
Frame: Oliver Peoples Desmon
Required Measurements: 5 of 5 completed ✓
```

**Measurement Fields (Progressive Lens Example):**

Pupillary Distance Section:
```
┌─────────────────────────────────────────────────────────────────┐
│ 👁️ PUPILLARY DISTANCE                                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ ○ Monocular PD (Recommended for progressives)                   │
│   OD (Right): [31.5] mm    OS (Left): [32.0] mm                │
│                                                                 │
│ ○ Binocular PD                                                  │
│   Distance: [63.5] mm      Near: [61.0] mm                     │
│                                                                 │
│ [📏 Import from Eye-Ruler 2] [ℹ️ Measurement Guide]           │
└─────────────────────────────────────────────────────────────────┘
```

Fitting Height Section:
```
┌─────────────────────────────────────────────────────────────────┐
│ 📏 FITTING HEIGHT (Critical for Progressive Performance)         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ OD (Right): [22.0] mm    OS (Left): [22.5] mm                  │
│                                                                 │
│ ⚠️ Optimal Range: 18-26mm for this frame size                   │
│ 💡 Tip: Measure from lowest edge of lens to pupil center       │
│                                                                 │
│ [📱 Use Eye-Ruler 2] [📹 Watch Tutorial] [📊 Validate]        │
└─────────────────────────────────────────────────────────────────┘
```

**Eye-Ruler 2 Integration (Simulated):**
- Connection status display
- Guided two-photo process for distance/near
- Real-time measurement processing
- Data validation and selective import
- Manual override capability

**Measurement Validation System:**
- Real-time range checking
- Visual indicators (Green: Optimal, Yellow: Acceptable, Red: Outside range)
- Cross-measurement validation
- Prescription-specific warnings

## 4. Pricing Display System

### 4.1 Dual Pricing Columns
**Retail Price Column:**
- Shows full retail price for each selection
- Running subtotal
- Clear strike-through when insurance applies

**Patient Responsibility Column:**
- Shows actual patient cost after insurance
- Editable by optician for manual adjustments
- Automatic calculation from insurance benefits
- Highlighted in different color (green for savings)

### 4.2 Running Total Footer
Sticky footer showing:
- Retail total
- Insurance coverage amount
- Patient responsibility
- Estimated insurance reimbursement to practice

### 4.3 Insurance Integration

**Benefits Auto-Population:**
- Connect to insurance eligibility systems
- "Import insurance" button functionality
- Pre-fill coverage amounts
- Display remaining benefits
- Show frequency limitations

**Manual Override Capability:**
- Optician can manually adjust copays
- Add notes for special circumstances
- Flag items for insurance verification

## 5. Order Review Screen

### 5.1 Layout
- Clean, printable format
- Company branding at top
- Three distinct sections:
  1. Patient & Prescription Information
  2. Itemized Order Details
  3. Pricing Summary

### 5.2 Order Details Display (General Layout)
```
Frame:                                          Retail          Patient Responsibility   Insurance 
Desmon - Oliver Peoples                         $XX             $XX                       VSP

Lenses:                                          
- Vision type: Progressive lenses
- Lens brand: Varilux XR                        $XX              $XX                      VSP
- Lens type: Transitions® - light responsive    $XX              $XX                      VSP
- Treatment: Transitions® GEN S™
- Color: Grey Transitions
- Lens thickness: Extra thin High Index 1.74    $XX              $XX                      VSP  
- Coatings: Crizal® Sapphire™ HR &              $XX              $XX                      VSP
            anti-smudge coating, Scratch-resistant 
            UV protection                                        $XX                      VSP

Total Retail:                                   $1273.00
Insurance Coverage:                                             ($XX.00)                  VSP
---------------------------------------------------------------------------
Patient Responsibility:                                         $XX.00
```

### 5.3 Action Buttons
- **"Save Order"** - Saves to patient record for later purchase
- **"Add to Cart"** - Generates invoice and goes to checkout screen
- **"Email Summary"** - Sends to patient

## 6. Checkout Screen Design

### 6.1 Executive Summary
The checkout screen consolidates all services and products in an optician's order, handles multiple insurance providers across different service types, processes payments, and facilitates order submission to labs and insurance companies.

### 6.2 Key Objectives
- Consolidate all services (examinations, glasses, contacts) in one unified checkout
- Support multiple insurance providers for different services
- Enable transparent pricing with clear patient responsibility
- Streamline payment collection and order submission
- Maintain compliance with insurance billing requirements

### 6.3 Page Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                     CHECKOUT SUMMARY                         │
├─────────────────────────────────────────────────────────────┤
│  Patient Info Bar                                           │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────┐  ┌─────────────────────────┐  │
│  │   Order Items List      │  │   Payment Summary       │  │
│  │   (70% width)          │  │   (30% width)          │  │
│  │                        │  │                        │  │
│  │  - Examination         │  │  - Totals by Insurance │  │
│  │  - Glasses Orders      │  │  - Patient Balance     │  │
│  │  - Contact Orders      │  │  - Payment Options     │  │
│  │  - Additional Items    │  │                        │  │
│  └─────────────────────────┘  └─────────────────────────┘  │
│                                                             │
│  Action Buttons Bar   **"Submit order"**  **"Pay Now"**     │
└─────────────────────────────────────────────────────────────┘
```

### 6.4 Header Section
**Patient Information Bar:**
- Patient Name | DOB | Primary Phone
- Member ID(s) for active insurances
- Order Date | Order Number

### 6.5 Service/Product Cards
Each order item displays as an expandable card with:

**Card Header (Always Visible):**
```
[▼] Service Type                           Insurance Provider | Patient Responsibility
    Brief Description                      Retail: $XXX.XX   | Due Today: $XX.XX
```

**Example - Comprehensive Eye Examination Card:**
```
┌─────────────────────────────────────────────────────────────────┐
│ COMPREHENSIVE EYE EXAMINATION                                    │
├─────────────────────────────────────────────────────────────────┤
│ Provider: Dr. Sarah Johnson                                      │
│ Date: 07/27/2025                                                │
│ CPT Codes: 92004, 92015                                        │
│                                                                 │
│ INSURANCE COVERAGE:                                             │
│ Provider: VSP Vision Care                                       │
│ Member ID: 123456789                                           │
│ Group: ACME-001                                                 │
│                                                                 │
│ Retail Price:                              $185.00              │
│ Insurance responsibility:                  $165.00              │
│ ─────────────────────────────────────────────────               │
│ Patient Copay:                             $20.00               │
│                                                                 │
│ [Edit Insurance] [Remove Item]                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 6.6 Payment Summary Section

**Insurance Summary Panel:**
```
┌─────────────────────────────────────────┐
│ INSURANCE SUMMARY                       │
├─────────────────────────────────────────┤
│ VSP Vision Care                         │
│ • Eye Exam Coverage        -$165.00     │
│                                         │
│ EyeMed Vision Care                      │
│ • Glasses Coverage         -$558.00     │
│ • Remaining Benefits:       $0.00       │
│                                         │
│ Total Insurance Coverage: -$703.00    │
└─────────────────────────────────────────┘
```

**Payment Breakdown:**
```
┌─────────────────────────────────────────┐
│ PAYMENT SUMMARY                         │
├─────────────────────────────────────────┤
│ Subtotal (All Services):   $1,738.00    │
│ Insurance Coverage:         -$723.00    │
│ Discounts Applied:           -$28.00    │
│ ─────────────────────────────────────   │
│ TOTAL DUE TODAY:             $987.00    │
│                                         │
│ Payment Method:                         │
│ ○ Credit/Debit Card                     │
│ ○ Cash/Check                            │
│ ○ Split Payment                         │
│ ○ Payment Plan (CareCredit)             │
│                                         │
│ [+ Add Payment Method]                  │
└─────────────────────────────────────────┘
```

### 6.7 Action Bar
Located at bottom of screen, sticky positioning:
```
┌──────────────────────────────────────────────────────────────────────┐
│ [Save as Quote] [Print Summary]  |  [Submit to Insurance] [Pay Now]  │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.8 Action Workflows

**Save as Quote:**
- Saves current configuration without processing
- Generates quote number for future reference
- Allows patient to return later

**Submit to Insurance:**
- Validates all required fields
- Submits claims to respective insurance companies
- Shows confirmation with claim numbers

**Pay Now:**
- Opens payment modal
- Processes selected payment method
- Triggers order submission upon successful payment

## 7. Visual Design Specifications

### 7.1 Color Palette
- **Primary**: Clean white background (#FFFFFF)
- **Accent**: Professional blue (#0066CC) for CTAs
- **Success**: Green (#00A651) for savings/discounts
- **Text**: Dark gray (#333333) for readability
- **Borders**: Light gray (#E5E5E5) for subtle separation

### 7.2 Typography
**Headers:** Modern sans-serif (Helvetica Neue or similar)
- H1: 24px, Bold
- H2: 18px, Medium
- H3: 16px, Medium

**Body:** System font stack for optimal readability
- Regular text: 14px
- Small text: 12px

### 7.3 Component Design
**Selection Cards:**
- White background with subtle shadow
- 8px border radius
- Hover state with elevated shadow
- Selected state with blue border

**Buttons:**
- Primary: Blue background, white text
- Secondary: White background, blue text
- 40px height, 16px horizontal padding
- 4px border radius

### 7.4 Responsive Behavior
- **Tablet (768px - 1024px):** Stack image above selections
- **Mobile (<768px):** Full responsive stack with collapsible sections

## 8. Quality Assurance and Validation

### 8.1 Order Submission Validation
Before submission, system validates:
- All required prescriptions are attached
- Insurance authorizations are complete
- Payment covers patient responsibility
- Lab requirements are met

### 8.2 Post-Payment Actions
Upon successful payment:
1. Generate order confirmations
2. Submit lab orders with specifications
3. File insurance claims electronically
4. Send email receipts to patient
5. Update practice management system

### 8.3 Multi-Insurance Handling

**Insurance Selection Rules:**
- Each service type can have different insurance
- System remembers last-used insurance per service type
- Warns if benefits will be exceeded
- Shows real-time eligibility status

**Insurance Conflict Resolution:**
```
⚠️ INSURANCE ALERT
─────────────────────────────────────────
Your VSP benefits don't cover contact lenses.
Would you like to:
○ Use EyeMed for contacts (covers 100%)
○ Pay out of pocket
○ Check other insurance

[Update Selection]
```

## 9. Special Features

### 9.1 Insurance Benefit Tracker
Visual progress bars showing:
- Benefits used vs. available
- Frequency limitations (annual/bi-annual)
- Copay/coinsurance requirements

### 9.2 Progressive Disclosure
- Each step reveals only when previous step is completed
- Context preservation throughout the flow
- Clear progress indication
- Ability to go back and modify previous selections

### 9.3 Error Prevention and Handling
- Real-time validation of all inputs
- Clear error messages with guidance for correction
- Prevention of impossible combinations
- Graceful handling of system errors

## 10. Technical Implementation Notes

### 10.1 Data Integration Requirements
- Real-time insurance eligibility verification
- Lab integration for automated order submission
- Practice management system synchronization
- Patient history and preferences storage

### 10.2 Performance Considerations
- Progressive loading of product images
- Caching of insurance information
- Optimized rendering for mobile devices
- Offline capability for critical functions

### 10.3 Security and Compliance
- HIPAA compliance for patient data
- Secure payment processing
- Encrypted data transmission
- Audit trail for all transactions
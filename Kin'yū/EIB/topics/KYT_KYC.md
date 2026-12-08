# Know Your Customer (KYC) and Know Your Transaction (KYT)

## Purpose

Financial institutions, payment providers, fintech platforms, cryptocurrency exchanges, and regulated entities use KYC and KYT controls to comply with Anti-Money Laundering (AML), Counter-Terrorist Financing (CTF), sanctions, and regulatory obligations.

Although often mentioned together, KYC and KYT address different risks:

| Control | Focus | Question |
|----------|---------|----------|
| KYC | Customer identity and risk | Who is the customer? |
| KYT | Transaction behavior and activity risk | What is the customer doing? |

A mature AML framework requires both.

---

# KYC (Know Your Customer)

## Definition

KYC is the process of establishing and verifying the identity of customers, understanding their risk profile, and assessing whether a business relationship can be established or maintained.

KYC occurs primarily:

- During onboarding
- During periodic reviews
- Following material customer changes
- During enhanced compliance investigations

---

## Objectives

KYC aims to:

- Verify customer identity
- Identify beneficial ownership
- Assess AML/CTF risk
- Detect sanctioned parties
- Prevent fraud and identity theft
- Establish expected customer behavior

---

## Core KYC Components

### Customer Identification Program (CIP)

Collection of identifying information.

#### Individuals

Typical attributes:

- Full legal name
- Date of birth
- Nationality
- Residential address
- Government-issued identification
- Tax identification number

#### Legal Entities

Typical attributes:

- Registered company name
- Registration number
- Legal form
- Registered address
- Directors
- Ultimate Beneficial Owners (UBOs)

---

### Identity Verification

Verification using reliable independent sources.

Examples:

- Passport validation
- National ID validation
- eIDAS identity providers
- Utility bills
- Bank statements
- Video identification
- Biometric verification

---

### Sanctions Screening

Customers are screened against:

- UN Sanctions Lists
- EU Consolidated Sanctions List
- OFAC Specially Designated Nationals (SDN)
- UK HMT Sanctions List

Matches require investigation before onboarding.

---

### Politically Exposed Persons (PEP)

PEPs are individuals entrusted with prominent public functions.

Examples:

- Heads of State
- Ministers
- Members of Parliament
- Central Bank Governors
- Senior military officers

PEPs require enhanced scrutiny because of elevated corruption risks.

---

### Ultimate Beneficial Ownership (UBO)

Regulations typically require identification of natural persons ultimately controlling a legal entity.

Typical ownership threshold:

- 25% ownership or control

Jurisdictional rules may differ.

---

### Customer Risk Rating

Organizations classify customers into risk tiers.

Common factors:

- Geography
- Business activity
- Product usage
- Ownership structure
- Transaction volume
- PEP status
- Sanctions exposure

Example:

| Risk Level | Typical Customer |
|------------|------------------|
| Low | Local salaried employee |
| Medium | Domestic SME |
| High | Offshore structure with complex ownership |

---

# Enhanced Due Diligence (EDD)

EDD applies to higher-risk customers.

Additional measures may include:

- Source of Funds verification
- Source of Wealth verification
- Senior management approval
- More frequent reviews
- Increased transaction monitoring

---

# KYT (Know Your Transaction)

## Definition

KYT is the continuous monitoring and analysis of customer transactions to identify suspicious, anomalous, or prohibited activity.

If KYC asks:

> "Who is the customer?"

KYT asks:

> "Does the customer's behavior match the expected risk profile?"

---

## Objectives

KYT aims to:

- Detect money laundering
- Detect terrorist financing
- Identify sanctions evasion
- Detect fraud
- Detect unusual transactions
- Generate suspicious activity alerts

---

## Core KYT Controls

### Transaction Monitoring

Transactions are monitored in real time or near real time.

Examples:

- Payments
- Wire transfers
- Securities trades
- Cash operations
- Cryptocurrency transfers

---

### Behavioral Analysis

KYT compares actual behavior against expected behavior.

Example:

Expected profile:

- Local retail customer
- €2,000 monthly salary deposits

Observed behavior:

- Multiple incoming transfers totaling €500,000
- High-risk jurisdictions
- Immediate outbound transfers

This indicates elevated AML risk.

---

### Rule-Based Detection

Examples:

#### Large Transactions

```text
IF amount > €100,000
THEN generate alert
```

#### Structuring (Smurfing)

```text
IF 20 transfers of €9,900 occur
within 24 hours
THEN generate alert
```

#### Rapid Movement of Funds

```text
Funds received
Funds immediately transferred
Minimal account retention
```

Potential layering indicator.

---

### Risk Scoring

Transactions may be assigned risk scores.

Factors include:

- Amount
- Currency
- Country
- Counterparty
- Frequency
- Velocity
- Channel
- Historical behavior

Example:

| Score | Risk |
|---------|----------|
| 0-30 | Low |
| 31-70 | Medium |
| 71-100 | High |

---

### Network Analysis

Advanced KYT systems analyze relationships between:

- Accounts
- Customers
- Beneficiaries
- Wallets
- Legal entities

Used to uncover:

- Mule networks
- Fraud rings
- Layering schemes
- Terrorist financing networks

---

# KYT in Cryptocurrency

Cryptocurrency KYT platforms extend traditional monitoring using blockchain analytics.

Examples:

- Chainalysis
- TRM Labs
- Elliptic
- Merkle Science

Capabilities include:

- Wallet screening
- Mixer detection
- Darknet exposure analysis
- Sanctions monitoring
- Risk scoring of blockchain transactions

---

# KYC vs KYT

| Attribute | KYC | KYT |
|------------|-----|-----|
| Focus | Customer | Transaction |
| Timing | Onboarding and review | Continuous |
| Objective | Establish identity | Monitor behavior |
| Data Source | Customer documents | Transaction data |
| Risk Assessment | Static / periodic | Dynamic / ongoing |
| Main Output | Customer risk rating | Transaction alerts |

---

# Relationship Between KYC and KYT

KYC and KYT should not operate independently.

KYC establishes:

- Customer identity
- Expected activity
- Risk profile

KYT validates:

- Whether actual activity matches expectations

Example:

### Customer

- Local consulting company
- Annual turnover €250,000
- Low-risk jurisdiction

### Observed Activity

- Multiple €1 million transactions
- High-risk third countries
- Immediate fund transfers

Result:

- KYT generates alerts
- Customer risk profile is reassessed
- EDD may be triggered

---

# Typical AML Monitoring Workflow

```text
Customer Onboarding
        │
        ▼
      KYC
        │
        ▼
 Risk Scoring
        │
        ▼
 Transactions
        │
        ▼
      KYT
        │
        ▼
 Alert Generation
        │
        ▼
 Compliance Investigation
        │
        ▼
 SAR/STR Filing (if required)
```

---

# Regulatory Drivers

Common regulatory frameworks include:

## European Union

- AML Directives (AMLD)
- AML Regulation (AMLR)
- Anti-Money Laundering Authority (AMLA)

## FATF

Financial Action Task Force recommendations:

- Risk-based approach
- Customer Due Diligence (CDD)
- Enhanced Due Diligence (EDD)
- Ongoing monitoring

## United States

- Bank Secrecy Act (BSA)
- USA PATRIOT Act
- FinCEN regulations

---

# Common Failure Modes

## KYC Weaknesses

- Incomplete UBO identification
- Outdated customer information
- Excessive reliance on self-declaration
- Missing sanctions screening

## KYT Weaknesses

- Excessive false positives
- Poor rule calibration
- Alert backlogs
- Lack of behavioral baselines
- Weak risk scoring models

---

# Best Practices

1. Apply a risk-based approach.
2. Maintain continuous customer review.
3. Integrate sanctions, PEP, and adverse media screening.
4. Correlate customer risk and transaction risk.
5. Record audit evidence for regulatory review.
6. Use automated monitoring supplemented by human investigation.
7. Perform periodic model and rule validation.
8. Escalate suspicious activities through established compliance procedures.

---

# Key Takeaway

KYC determines **who the customer is**.

KYT determines **whether the customer's financial activity is consistent with that identity, stated purpose, and risk profile**.

KYC without KYT cannot detect evolving suspicious behavior.

KYT without KYC lacks the context necessary to determine whether a transaction is unusual.

[Back to topics](./README.md)

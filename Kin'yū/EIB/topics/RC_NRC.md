# RC / NRC Classification

## Overview

The **RC (Recurring Payment)** and **NRC (Non-Recurring Payment)** classification distinguishes payments based on whether they are expected to occur repeatedly according to an established schedule or are executed as one-time transactions.

This classification is commonly used in payment processing, treasury operations, direct debit management, cash-flow forecasting, reporting, and operational monitoring.

---

## Definitions

### RC – Recurring Payment

A **Recurring Payment (RC)** is a payment instruction that is executed repeatedly under a predefined agreement, mandate, or schedule.

Recurring payments are generally characterized by:

- Regular frequency (monthly, quarterly, annual, etc.)
- Predictable payment cycles
- Long-term contractual relationship
- Automated or scheduled processing

### Examples

| Payment Type | Classification |
|-------------|---------------|
| Monthly rent payment | RC |
| Mortgage repayment | RC |
| Monthly subscription fee | RC |
| Quarterly maintenance fee | RC |
| Annual insurance premium | RC |

---

### NRC – Non-Recurring Payment

A **Non-Recurring Payment (NRC)** is a one-time payment that is not expected to repeat automatically.

Such payments are typically triggered by a specific event, transaction, or operational need.

### Examples

| Payment Type | Classification |
|-------------|---------------|
| Supplier invoice settlement | NRC |
| Refund payment | NRC |
| Treasury transfer | NRC |
| One-off customer reimbursement | NRC |
| Exceptional adjustment payment | NRC |

---

## Business Purpose

The RC/NRC distinction enables organizations to:

### Cash Flow Forecasting

Recurring payments can be incorporated into:

- Liquidity forecasts
- Treasury planning
- Budget projections
- Funding requirements analysis

Because recurring payments are predictable, they generally provide higher confidence in cash-flow estimates.

---

### Operational Automation

Recurring payments are often eligible for:

- Automated scheduling
- Straight-through processing (STP)
- Automatic reconciliation
- Reduced manual intervention

Non-recurring payments generally require individual initiation and approval.

---

### Reporting and Analytics

Organizations may analyze RC and NRC payments separately to:

- Identify recurring revenue streams
- Monitor operational spending patterns
- Improve forecasting accuracy
- Detect unusual payment activity

---

## Processing Characteristics

| Characteristic | RC | NRC |
|---------------|----|-----|
| Scheduled | Yes | No |
| Repeated execution | Yes | No |
| Predictable timing | Yes | Usually No |
| Automated processing | Common | Less Common |
| Manual intervention | Minimal | Often Required |
| Forecastable | High | Lower |

---

## Typical Workflow

### Recurring Payment (RC)

```text
Agreement / Mandate
        ↓
Payment Schedule Defined
        ↓
Automatic Execution
        ↓
Settlement
        ↓
Repeat Until Termination
```

### Non-Recurring Payment (NRC)

```text
Business Event
        ↓
Payment Request Created
        ↓
Approval
        ↓
Execution
        ↓
Settlement
```

---

## Risk Considerations

### RC Payments

Potential risks include:

- Incorrect mandate duration
- Duplicate schedules
- Failure to terminate expired agreements
- Insufficient account balance

### NRC Payments

Potential risks include:

- Manual input errors
- Incorrect beneficiary details
- Fraudulent payment requests
- Duplicate transaction submission

---

## Data Model Example

```text
Payment
 ├─ Payment ID
 ├─ Beneficiary
 ├─ Amount
 ├─ Currency
 ├─ Payment Date
 ├─ Payment Type
 │      ├─ RC
 │      └─ NRC
 └─ Status
```

---

## Example Classification Logic

```text
IF Payment has predefined recurring schedule
    THEN Payment Type = RC
ELSE
    Payment Type = NRC
```

Additional criteria may include:

- Existence of a payment mandate
- Standing instruction indicator
- Direct debit agreement
- Subscription or contractual payment arrangement

---

## Benefits

- Improved liquidity forecasting
- Better cash management
- Increased automation
- Enhanced reporting capabilities
- Reduced operational effort
- Stronger payment monitoring controls

---

## Summary

RC (Recurring Payment) and NRC (Non-Recurring Payment) classifications help distinguish between scheduled, repeatable payment activities and one-time transactions. This distinction supports treasury management, operational efficiency, forecasting accuracy, reconciliation processes, and payment monitoring.

[Back to topics](./README.md)

# Decision Tables: Local Handicrafts E-commerce Platform

---

### **Document Information**

- **Document Title**: Business Logic Decision Tables
- **Version**: 1.0
- **Date**: November 2025
- **Purpose**: Conditional logic and business rules for system implementation
- **Related Documents**: [SRS_Documents.md](./SRS_Documents.md), [DFD.md](./DFD.md), [Decision_Tree.md](./Decision_Tree.md)

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [User Access & Authentication](#2-user-access--authentication)
3. [Artisan Verification & Status](#3-artisan-verification--status)
4. [Product Publication & Moderation](#4-product-publication--moderation)
5. [Shopping Cart & Checkout](#5-shopping-cart--checkout)
6. [Order Fulfillment & Payout Lifecycle](#6-order-fulfillment--payout-lifecycle)
7. [Review & Content Moderation](#7-review--content-moderation)
8. [Return & Refund Processing](#8-return--refund-processing)
9. [Commission Calculation](#9-commission-calculation)
10. [Usage Guidelines](#10-usage-guidelines)

---

## 1. Introduction

### 1.1 Purpose

Decision tables provide a structured method for documenting complex conditional logic and business rules. Each table maps specific combinations of conditions to their resulting actions, ensuring consistent implementation across the platform.

### 1.2 How to Read Decision Tables

**Table Structure**:

- **Rules (Columns)**: Each column represents a unique scenario (R1, R2, etc.)
- **Conditions (Rows)**: Input conditions that determine the rule
- **Actions (Bottom Section)**: Outcomes to execute when conditions are met
- **Symbols**:
  - `Yes` / `No` / `True` / `False`: Specific condition values
  - `—`: Condition doesn't matter (wildcard)
  - `Any`: Any value is acceptable

### 1.3 Implementation Notes

- Rules are evaluated in order (top to bottom, left to right)
- First matching rule wins (unless specified otherwise)
- Actions should be atomic and idempotent where possible
- Log all rule evaluations for audit compliance

---

## 2. User Access & Authentication

| Rule | Credentials Valid | 2FA Enabled | OTP Verified | Account Status | Actions                                                                    |
| ---- | ----------------- | ----------- | ------------ | -------------- | -------------------------------------------------------------------------- |
| R1   | No                | —           | —            | Any            | Reject login, increment failure counter, notify user if threshold met      |
| R2   | Yes               | No          | —            | Active         | Issue JWT + refresh token, record session, log success                     |
| R3   | Yes               | Yes         | Pending      | Active         | Send OTP via email/SMS, pause session issuance, log challenge              |
| R4   | Yes               | Yes         | Failed       | Active         | Reject login, increment failure counter, allow retry until lockout         |
| R5   | Yes               | Yes         | Passed       | Active         | Issue JWT + refresh token, record session, log success                     |
| R6   | Yes               | —           | —            | Suspended      | Reject login, display suspension notice, notify support                    |
| R7   | Yes               | —           | —            | Pending KYC    | Allow limited access (profile, verification upload), deny selling features |

**Business Context**: Authentication is the gateway to all platform features. This table ensures security while maintaining user experience.

**Related Requirements**: FR-003 (User Authentication), NFR-005 (Authentication Security)

---

## 3. Artisan Verification & Status

| Rule | Documents Submitted | Portfolio Quality | Business Registration | Previous Violations | Actions                                                                                   |
| ---- | ------------------- | ----------------- | --------------------- | ------------------- | ----------------------------------------------------------------------------------------- |
| R1   | Incomplete          | Any               | Any                   | Any                 | Return to artisan, specify missing documents, set status to "Pending Documents"           |
| R2   | Complete            | Poor/Unclear      | —                     | —                   | Request better portfolio images, provide guidelines, set status to "Pending Portfolio"    |
| R3   | Complete            | Good              | Not Verified          | —                   | Request business registration documents (if applicable), set status to "Pending Business" |
| R4   | Complete            | Good              | Verified              | None                | Approve artisan, grant verification badge, enable product listing, send welcome email     |
| R5   | Complete            | Good              | Verified              | Minor (1-2)         | Approve with probation period, enable listing, notify of probation status                 |
| R6   | Complete            | Any               | Any                   | Major (3+)          | Reject application, permanently block, log reason, notify applicant                       |
| R7   | —                   | —                 | —                     | Fraud Detected      | Immediate permanent ban, flag related accounts, notify legal team                         |

**Business Context**: Artisan verification ensures marketplace quality and protects customers from fraud.

**Related Requirements**: FR-006 (Artisan Verification Process), FR-038 (User Management Admin)

---

## 4. Product Publication & Moderation

| Rule | Verification Badge | Product Completeness | Media Quality | Compliance Review | Price Reasonableness  | Actions                                                                                 |
| ---- | ------------------ | -------------------- | ------------- | ----------------- | --------------------- | --------------------------------------------------------------------------------------- |
| R1   | Unverified         | Any                  | Any           | —                 | —                     | Block submission, redirect to verification, queue for re-verification                   |
| R2   | Verified           | Incomplete           | Any           | —                 | —                     | Reject submission, highlight missing fields (title, description, materials, price, SKU) |
| R3   | Verified           | Complete             | Fails Minimum | —                 | —                     | Reject media, specify resolution requirements (min 1200x1200px), allow resubmission     |
| R4   | Verified           | Complete             | Pass          | Pending           | —                     | Hold in moderation queue, notify admin, set status to "Under Review"                    |
| R5   | Verified           | Complete             | Pass          | Approved          | Reasonable            | Publish to catalog, trigger search indexing, notify artisan, send to email subscribers  |
| R6   | Verified           | Complete             | Pass          | Rejected          | —                     | Return with moderation notes, log compliance issue, allow resubmission after fixes      |
| R7   | Verified           | Complete             | Pass          | Approved          | Suspicious (Too Low)  | Flag for pricing review, request cost breakdown, hold publication                       |
| R8   | Verified           | Complete             | Pass          | Approved          | Suspicious (Too High) | Flag for pricing review, request justification, hold publication                        |

**Business Context**: Product moderation maintains marketplace integrity and prevents fraudulent or low-quality listings.

**Related Requirements**: FR-008 (Product Catalog), FR-012 (Product Approval)

---

## 5. Shopping Cart & Checkout

| Rule | Cart Status | Items Availability | Payment Method | Shipping Address | Customer Status | Actions                                                           |
| ---- | ----------- | ------------------ | -------------- | ---------------- | --------------- | ----------------------------------------------------------------- |
| R1   | Empty       | —                  | —              | —                | Any             | Block checkout, prompt to add items, suggest recommendations      |
| R2   | Has Items   | All Unavailable    | —              | —                | Any             | Clear cart, notify unavailability, suggest alternatives           |
| R3   | Has Items   | Partial Unavail.   | —              | —                | Any             | Show unavailable items, allow removal or wait, update totals      |
| R4   | Has Items   | All Available      | Not Selected   | —                | Any             | Block checkout, prompt payment method selection                   |
| R5   | Has Items   | All Available      | Selected       | Invalid/Missing  | Any             | Block checkout, prompt valid address, offer address validation    |
| R6   | Has Items   | All Available      | Selected       | Valid            | Guest           | Allow checkout, offer account creation, send order tracking link  |
| R7   | Has Items   | All Available      | Selected       | Valid            | Registered      | Proceed to payment, save cart for future, apply loyalty discounts |
| R8   | Has Items   | All Available      | COD            | Valid            | Verified Phone  | Proceed if within COD limit, require phone verification           |
| R9   | Has Items   | All Available      | COD            | Valid            | Unverified      | Require phone verification before proceeding                      |

**Business Context**: Checkout validation prevents order failures and ensures smooth transaction completion.

**Related Requirements**: FR-013 (Shopping Cart), FR-017 (Order Placement)

---

## 6. Order Fulfillment & Payout Lifecycle

| Rule | Payment Status | Inventory Availability | Multi-Artisan | Delivery Status | Return/Dispute | Days Since Delivery | Actions                                                                         |
| ---- | -------------- | ---------------------- | ------------- | --------------- | -------------- | ------------------- | ------------------------------------------------------------------------------- |
| R1   | Failed         | —                      | —             | —               | —              | —                   | Cancel order, release reservations, notify customer, suggest retry/alt payment  |
| R2   | Authorized     | Insufficient           | —             | —               | —              | —                   | Notify artisan, offer backorder (with timeline) or cancellation, await decision |
| R3   | Authorized     | Reserved               | —             | —               | —              | —                   | Capture payment, confirm inventory, proceed to fulfillment                      |
| R4   | Captured       | Reserved               | Yes           | Processing      | No             | —                   | Split fulfillment by artisan, create parallel tasks, coordinate shipping        |
| R5   | Captured       | Reserved               | No            | Processing      | No             | —                   | Assign single fulfillment task, generate packing slip, notify artisan           |
| R6   | Captured       | Reserved               | Any           | Shipped         | No             | 0-7                 | Track shipment, send updates to customer, hold payout until delivery            |
| R7   | Captured       | Reserved               | Any           | Delivered       | No             | 0-3                 | Wait for confirmation window, enable review prompt, hold payout                 |
| R8   | Captured       | Reserved               | Any           | Delivered       | No             | 4+                  | Release payout to artisan(s), update earnings, send payout notification         |
| R9   | Captured       | Reserved               | Any           | Delivered       | Return Init.   | 0-30                | Pause payout, create return label, await product inspection                     |
| R10  | Captured       | Reserved               | Any           | Delivered       | Dispute Filed  | Any                 | Freeze payout, escalate to admin, gather evidence, follow dispute SLA (14 days) |
| R11  | Captured       | Reserved               | Any           | Lost/Damaged    | Claim Filed    | —                   | Process insurance claim, issue refund, compensate artisan, investigate carrier  |
| R12  | Refunded       | Returned               | Any           | Completed       | Resolved       | —                   | Deduct from artisan payout, update inventory, close case, log resolution        |

**Business Context**: Order fulfillment and payout rules balance customer satisfaction, artisan earnings, and platform risk management.

**Related Requirements**: FR-018 (Order Processing), FR-024 (Commission & Payout System), FR-021 (Returns & Refunds)

---

## 7. Review & Content Moderation

| Rule | User Type  | Purchase Verified | Content Flags | Review Rating | Language    | Actions                                                                     |
| ---- | ---------- | ----------------- | ------------- | ------------- | ----------- | --------------------------------------------------------------------------- |
| R1   | Guest      | —                 | —             | —             | —           | Block review submission, require registration or order tracking ID          |
| R2   | Registered | No                | —             | —             | —           | Block review, show "Purchase to review" message                             |
| R3   | Registered | Yes               | Spam Detected | —             | —           | Auto-reject, flag account, notify moderator if repeat offender              |
| R4   | Registered | Yes               | Profanity     | —             | —           | Auto-reject, send warning, offer to edit and resubmit                       |
| R5   | Registered | Yes               | None          | 1-2 Stars     | Valid       | Publish with "Verified Purchase" badge, notify artisan, escalate if pattern |
| R6   | Registered | Yes               | None          | 3-5 Stars     | Valid       | Publish immediately, send confirmation, request photos if not included      |
| R7   | Registered | Yes               | Manual Report | Any           | —           | Hold publication, queue for manual review, notify moderator                 |
| R8   | Registered | Yes               | None          | Any           | Non-English | Auto-translate for display, publish with language tag, enable filtering     |

**Business Context**: Review moderation maintains trust while allowing authentic customer feedback.

**Related Requirements**: FR-030 (Product Reviews), FR-031 (Review Moderation)

---

## 8. Return & Refund Processing

| Rule | Return Window | Item Condition | Return Reason  | Original Payment | Restocking Fee | Actions                                                                        |
| ---- | ------------- | -------------- | -------------- | ---------------- | -------------- | ------------------------------------------------------------------------------ |
| R1   | Expired (>30) | —              | —              | —                | —              | Reject return, explain policy, offer exchange (artisan discretion)             |
| R2   | Valid (≤30)   | Damaged        | Shipping Issue | Any              | Waived         | Approve return, full refund, investigate carrier, file claim                   |
| R3   | Valid (≤30)   | Damaged        | Defective      | Any              | Waived         | Approve return, full refund, flag artisan quality issue, inspect product       |
| R4   | Valid (≤30)   | Used/Altered   | Changed Mind   | Any              | —              | Reject return, product not in original condition, explain policy               |
| R5   | Valid (≤30)   | Unused/Tags On | Changed Mind   | Credit Card      | 10%            | Approve return, refund minus fee, update inventory, notify artisan             |
| R6   | Valid (≤30)   | Unused/Tags On | Wrong Item     | Any              | Waived         | Approve return, full refund, investigate fulfillment error, send correct item  |
| R7   | Valid (≤30)   | Unused/Tags On | Not as Desc.   | Any              | Waived         | Approve return, full refund, review product listing accuracy, warn artisan     |
| R8   | Valid (≤30)   | Custom/OOAK    | Any            | Any              | —              | Review case-by-case, custom items typically non-returnable, artisan discretion |

**Business Context**: Return processing balances customer protection with artisan rights and platform sustainability.

**Related Requirements**: FR-021 (Returns and Refunds), FR-025 (Refund Processing)

---

## 9. Commission Calculation

| Rule | Product Type | Artisan Tier | Order Value | Promotion Active | Category | Commission Rate | Actions                                                 |
| ---- | ------------ | ------------ | ----------- | ---------------- | -------- | --------------- | ------------------------------------------------------- |
| R1   | Standard     | New (<6mo)   | Any         | No               | Any      | 12%             | Apply standard new artisan rate, track for tier upgrade |
| R2   | Standard     | Verified     | <$100       | No               | Any      | 15%             | Apply standard rate, calculate on item subtotal         |
| R3   | Standard     | Verified     | $100-$500   | No               | Any      | 13%             | Apply mid-tier rate for larger orders                   |
| R4   | Standard     | Verified     | >$500       | No               | Any      | 11%             | Apply volume discount rate                              |
| R5   | Standard     | Premium      | Any         | No               | Any      | 10%             | Apply premium artisan rate (min 50 sales, 4.5+ rating)  |
| R6   | Custom Order | Any          | Any         | No               | Any      | +2%             | Add custom order handling fee to base rate              |
| R7   | OOAK         | Any          | Any         | No               | High-End | 10%             | Lower rate for unique high-value items                  |
| R8   | Any          | Any          | Any         | Yes (Platform)   | Any      | Base - 2%       | Platform promotion discount, temporary rate reduction   |
| R9   | Any          | Featured     | Any         | Yes (Featured)   | Any      | Base + 3%       | Featured artisan promotional fee                        |

**Additional Calculations**:

- **Tax Handling**: Platform collects sales tax, not included in commission calculation
- **Shipping**: Commission applies to product price only, not shipping fees
- **Refunds**: Commission refunded proportionally on approved returns

**Business Context**: Tiered commission structure incentivizes artisan growth while maintaining platform sustainability.

**Related Requirements**: FR-024 (Commission and Payout System)

---

## 10. Usage Guidelines

### 10.1 For Developers

**Implementation Steps**:

1. Create dedicated service/module for each decision table
2. Implement condition evaluation as separate functions
3. Log all rule evaluations for debugging and audit
4. Use configuration files for thresholds and rates (avoid hardcoding)
5. Write unit tests for each rule scenario

**Example Code Pattern**:

```javascript
function evaluateAuthentication(credentials, account) {
  const rules = [
    {
      id: "R1",
      conditions: {
        validCredentials: false,
      },
      action: () => rejectLogin(account, "INVALID_CREDENTIALS"),
    },
    {
      id: "R2",
      conditions: {
        validCredentials: true,
        twoFactorEnabled: false,
        accountStatus: "Active",
      },
      action: () => issueJWT(account),
    },
    // ... more rules
  ];

  for (const rule of rules) {
    if (matchesConditions(rule.conditions, { credentials, account })) {
      logRuleEvaluation(rule.id, account.id);
      return rule.action();
    }
  }
}
```

### 10.2 For QA Engineers

**Test Case Creation**:

- Create one test case per rule (minimum)
- Test boundary conditions (e.g., exactly 30 days for returns)
- Test rule precedence (ensure R1 fires before R2 when both match)
- Verify all actions are executed correctly
- Test negative scenarios (no rule matches)

**Example Test Matrix**:
| Test ID | Rule | Input Conditions | Expected Action | Pass/Fail |
|---------|------|------------------|-----------------|-----------|
| TC-AUTH-01 | R1 | Invalid credentials | Reject login | ✓ |
| TC-AUTH-02 | R2 | Valid, no 2FA | Issue JWT | ✓ |
| TC-AUTH-03 | R3 | Valid, 2FA pending | Send OTP | ✓ |

### 10.3 For Business Analysts

**Updating Decision Tables**:

1. Document business requirement change
2. Identify affected decision table(s)
3. Propose new rule or modification
4. Review with stakeholders
5. Version control: increment table version
6. Communicate changes to dev/QA teams

**Change Request Template**:

```
Table: [Name]
Rule: [New / Modify R#]
Reason: [Business justification]
Conditions: [List conditions]
Actions: [List actions]
Impact: [Affected features/users]
Priority: [High/Medium/Low]
```

### 10.4 Maintenance Notes

**Periodic Review Schedule**:

- **Quarterly**: Review commission rates based on business performance
- **Bi-annually**: Review return windows and policies based on customer feedback
- **Annually**: Comprehensive audit of all decision logic

**Version Control**:

- Maintain decision table version history
- Document rule changes with business justification
- Keep deprecated rules for historical reference

**Performance Optimization**:

- Order rules by frequency (most common first)
- Cache frequently accessed condition data
- Monitor rule evaluation performance
- Optimize complex condition checks

---

## 11. Appendix: Rule Change Log

| Date       | Table | Rule | Change Type | Description                           | Approved By  |
| ---------- | ----- | ---- | ----------- | ------------------------------------- | ------------ |
| 2025-11-13 | All   | —    | Initial     | Created comprehensive decision tables | Product Team |
| —          | —     | —    | —           | Future changes logged here            | —            |

---

## 12. Glossary

- **Rule**: A unique scenario defined by specific condition combinations
- **Condition**: An input parameter that influences rule selection
- **Action**: The outcome or operation performed when a rule matches
- **Wildcard (—)**: Indicates the condition value doesn't affect rule selection
- **Precedence**: The order in which rules are evaluated
- **Atomic Action**: An indivisible operation that succeeds or fails completely

---

**Document Version**: 1.0  
**Last Updated**: November 13, 2025  
**Next Review**: February 2026  
**Maintained By**: Business Analysis & Engineering Teams

---

**Related Documentation**:

- [Software Requirements Specification](./SRS_Documents.md)
- [Data Flow Diagrams](./DFD.md)
- [Decision Tree](./Decision_Tree.md)
- [English Structure](./English_Structure.md)

**Revision History**:
| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | November 2025 | Business Analysis Team | Complete decision tables with 9 major workflows |

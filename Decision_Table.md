# Decision Tables: Local Handicrafts E-commerce Platform

---

### **Document Information**

- **Document Title**: Business Logic Decision Tables
- **Version**: 1.0
- **Date**: November 2025
- **Purpose**: Conditional logic and business rules for system implementation
- **Related Documents**: [SRS_Documents.md](./SRS_Documents.md), [DFD.md](./DFD.md)

---

## 1. User Access & Authentication

| Rule | Credentials Valid | 2FA Enabled | OTP Verified | Account Status | Actions |
|------|------------------|-------------|--------------|----------------|---------|
| R1 | No | — | — | Any | Reject login, increment failure counter |
| R2 | Yes | No | — | Active | Issue JWT + refresh token, log success |
| R3 | Yes | Yes | Pending | Active | Send OTP, pause session issuance |
| R4 | Yes | Yes | Failed | Active | Reject login, allow retry until lockout |
| R5 | Yes | Yes | Passed | Active | Issue JWT + refresh token, log success |
| R6 | Yes | — | — | Suspended | Reject login, display suspension notice |
| R7 | Yes | — | — | Pending KYC | Allow limited access, deny selling features |

**Related**: FR-003 (User Authentication), NFR-005 (Authentication Security)

---

## 2. Artisan Verification & Status

| Rule | Documents Submitted | Portfolio Quality | Business Registration | Previous Violations | Actions |
|------|-------------------|-------------------|----------------------|-------------------|---------|
| R1 | Incomplete | Any | Any | Any | Return to artisan, set "Pending Documents" |
| R2 | Complete | Poor/Unclear | — | — | Request better portfolio, set "Pending Portfolio" |
| R3 | Complete | Good | Not Verified | — | Request business docs, set "Pending Business" |
| R4 | Complete | Good | Verified | None | Approve, grant badge, enable listing |
| R5 | Complete | Good | Verified | Minor (1-2) | Approve with probation, enable listing |
| R6 | Complete | Any | Any | Major (3+) | Reject, permanently block |
| R7 | — | — | — | Fraud Detected | Immediate permanent ban, flag accounts |

**Related**: FR-006 (Artisan Verification), FR-038 (User Management Admin)

---

## 3. Product Publication & Moderation

| Rule | Verification Badge | Product Completeness | Media Quality | Compliance Review | Price Reasonableness | Actions |
|------|-------------------|---------------------|--------------|------------------|---------------------|---------|
| R1 | Unverified | Any | Any | — | — | Block submission, redirect to verification |
| R2 | Verified | Incomplete | Any | — | — | Reject, highlight missing fields |
| R3 | Verified | Complete | Fails Minimum | — | — | Reject media, specify requirements (min 1200x1200px) |
| R4 | Verified | Complete | Pass | Pending | — | Hold in moderation queue, notify admin |
| R5 | Verified | Complete | Pass | Approved | Reasonable | Publish, index search, notify artisan |
| R6 | Verified | Complete | Pass | Rejected | — | Return with notes, allow resubmission |
| R7 | Verified | Complete | Pass | Approved | Too Low | Flag for pricing review, hold publication |
| R8 | Verified | Complete | Pass | Approved | Too High | Flag for pricing review, hold publication |

**Related**: FR-008 (Product Catalog), FR-012 (Product Approval)

---

## 4. Shopping Cart & Checkout

| Rule | Cart Status | Items Availability | Payment Method | Shipping Address | Customer Status | Actions |
|------|------------|------------------|----------------|-----------------|----------------|---------|
| R1 | Empty | — | — | — | Any | Block checkout, prompt to add items |
| R2 | Has Items | All Unavailable | — | — | Any | Clear cart, notify, suggest alternatives |
| R3 | Has Items | Partial Unavail. | — | — | Any | Show unavailable, allow removal or wait |
| R4 | Has Items | All Available | Not Selected | — | Any | Block checkout, prompt payment selection |
| R5 | Has Items | All Available | Selected | Invalid/Missing | Any | Block checkout, prompt valid address |
| R6 | Has Items | All Available | Selected | Valid | Guest | Allow checkout, offer account creation |
| R7 | Has Items | All Available | Selected | Valid | Registered | Proceed to payment, apply discounts |
| R8 | Has Items | All Available | COD | Valid | Verified Phone | Proceed if within COD limit |
| R9 | Has Items | All Available | COD | Valid | Unverified | Require phone verification |

**Related**: FR-013 (Shopping Cart), FR-017 (Order Placement)

---

## 5. Order Fulfillment & Payout Lifecycle

| Rule | Payment Status | Inventory Availability | Multi-Artisan | Delivery Status | Return/Dispute | Days Since Delivery | Actions |
|------|---------------|----------------------|--------------|----------------|---------------|-------------------|---------|
| R1 | Failed | — | — | — | — | — | Cancel order, release reservations, notify customer |
| R2 | Authorized | Insufficient | — | — | — | — | Notify artisan, offer backorder or cancellation |
| R3 | Authorized | Reserved | — | — | — | — | Capture payment, proceed to fulfillment |
| R4 | Captured | Reserved | Yes | Processing | No | — | Split fulfillment by artisan, coordinate shipping |
| R5 | Captured | Reserved | No | Processing | No | — | Assign single fulfillment, notify artisan |
| R6 | Captured | Reserved | Any | Shipped | No | 0-7 | Track shipment, hold payout until delivery |
| R7 | Captured | Reserved | Any | Delivered | No | 0-3 | Wait for confirmation window, hold payout |
| R8 | Captured | Reserved | Any | Delivered | No | 4+ | Release payout, update earnings, notify artisan |
| R9 | Captured | Reserved | Any | Delivered | Return Init. | 0-30 | Pause payout, create return label |
| R10 | Captured | Reserved | Any | Delivered | Dispute Filed | Any | Freeze payout, escalate to admin (14-day SLA) |
| R11 | Captured | Reserved | Any | Lost/Damaged | Claim Filed | — | Process insurance, issue refund, investigate |
| R12 | Refunded | Returned | Any | Completed | Resolved | — | Deduct from payout, update inventory, close case |

**Related**: FR-018 (Order Processing), FR-024 (Commission & Payout), FR-021 (Returns & Refunds)

---

## 6. Review & Content Moderation

| Rule | User Type | Purchase Verified | Content Flags | Review Rating | Language | Actions |
|------|----------|------------------|--------------|--------------|----------|---------|
| R1 | Guest | — | — | — | — | Block review, require registration |
| R2 | Registered | No | — | — | — | Block review, show "Purchase to review" |
| R3 | Registered | Yes | Spam Detected | — | — | Auto-reject, flag account |
| R4 | Registered | Yes | Profanity | — | — | Auto-reject, send warning, offer edit |
| R5 | Registered | Yes | None | 1-2 Stars | Valid | Publish with badge, notify artisan, escalate if pattern |
| R6 | Registered | Yes | None | 3-5 Stars | Valid | Publish immediately, request photos |
| R7 | Registered | Yes | Manual Report | Any | — | Hold publication, queue for manual review |
| R8 | Registered | Yes | None | Any | Non-English | Auto-translate, publish with language tag |

**Related**: FR-030 (Product Reviews), FR-031 (Review Moderation)

---

## 7. Return & Refund Processing

| Rule | Return Window | Item Condition | Return Reason | Original Payment | Restocking Fee | Actions |
|------|--------------|---------------|--------------|-----------------|--------------|---------|
| R1 | Expired (>30) | — | — | — | — | Reject return, explain policy |
| R2 | Valid (≤30) | Damaged | Shipping Issue | Any | Waived | Approve return, full refund, investigate carrier |
| R3 | Valid (≤30) | Damaged | Defective | Any | Waived | Approve return, full refund, flag artisan |
| R4 | Valid (≤30) | Used/Altered | Changed Mind | Any | — | Reject return, explain policy |
| R5 | Valid (≤30) | Unused/Tags On | Changed Mind | Credit Card | 10% | Approve return, refund minus fee |
| R6 | Valid (≤30) | Unused/Tags On | Wrong Item | Any | Waived | Approve return, full refund, send correct item |
| R7 | Valid (≤30) | Unused/Tags On | Not as Desc. | Any | Waived | Approve return, full refund, review listing |
| R8 | Valid (≤30) | Custom/OOAK | Any | Any | — | Review case-by-case, artisan discretion |

**Related**: FR-021 (Returns and Refunds), FR-025 (Refund Processing)

---

## 8. Commission Calculation

| Rule | Product Type | Artisan Tier | Order Value | Promotion Active | Category | Commission Rate | Actions |
|------|-------------|-------------|------------|-----------------|----------|----------------|---------|
| R1 | Standard | New (<6mo) | Any | No | Any | 12% | Apply standard new artisan rate |
| R2 | Standard | Verified | <$100 | No | Any | 15% | Apply standard rate |
| R3 | Standard | Verified | $100-$500 | No | Any | 13% | Apply mid-tier rate |
| R4 | Standard | Verified | >$500 | No | Any | 11% | Apply volume discount rate |
| R5 | Standard | Premium | Any | No | Any | 10% | Apply premium rate (min 50 sales, 4.5+ rating) |
| R6 | Custom Order | Any | Any | No | Any | Base + 2% | Add custom order handling fee |
| R7 | OOAK | Any | Any | No | High-End | 10% | Lower rate for unique high-value items |
| R8 | Any | Any | Any | Yes (Platform) | Any | Base - 2% | Platform promotion discount |
| R9 | Any | Featured | Any | Yes (Featured) | Any | Base + 3% | Featured artisan promotional fee |

**Notes**: Commission on product price only (not shipping). Tax collected separately. Refunds adjust commission proportionally.

**Related**: FR-024 (Commission and Payout System)

---

## Usage Guidelines

**For Developers**: Implement as service modules, log rule evaluations, use config files for thresholds, write unit tests per rule.

**For QA**: Create one test case per rule, test boundary conditions, verify rule precedence, test negative scenarios.

**For Business Analysts**: Document requirement changes, identify affected tables, propose new rules, version control changes, communicate to teams.

---

**Document Version**: 1.0 | **Last Updated**: November 2025 | **Next Review**: February 2026

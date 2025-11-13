# Decision Tables: Local Handicrafts E-commerce Platform

## 1. User Access & Authentication

| Rule | Credentials Valid | 2FA Enabled | OTP Verified | Account Status | Actions |
|------|-------------------|-------------|--------------|----------------|---------|
| R1   | No                | —           | —            | Any            | Reject login, increment failure counter, notify user if threshold met |
| R2   | Yes               | No          | —            | Active         | Issue JWT + refresh token, record session, log success |
| R3   | Yes               | Yes         | Pending      | Active         | Send OTP via email/SMS, pause session issuance, log challenge |
| R4   | Yes               | Yes         | Failed       | Active         | Reject login, increment failure counter, allow retry until lockout |
| R5   | Yes               | Yes         | Passed       | Active         | Issue JWT + refresh token, record session, log success |
| R6   | Yes               | —           | —            | Suspended      | Reject login, display suspension notice, notify support |
| R7   | Yes               | —           | —            | Pending KYC    | Allow limited access (profile, verification upload), deny selling features |

## 2. Artisan Product Publication

| Rule | Verification Badge | Product Completeness | Media Quality | Compliance Review | Actions |
|------|--------------------|----------------------|---------------|-------------------|---------|
| R1   | Unverified         | Any                  | Any           | —                 | Queue for verification, block listing from storefront, request documents |
| R2   | Verified           | Incomplete           | Any           | —                 | Reject submission, highlight missing attributes (materials, pricing, SKU) |
| R3   | Verified           | Complete             | Fails Minimum | —                 | Reject media, request new assets meeting resolution guidelines |
| R4   | Verified           | Complete             | Pass          | Pending           | Hold product in moderation queue, notify admin |
| R5   | Verified           | Complete             | Pass          | Approved          | Publish product to catalog, trigger search indexing and notifications |
| R6   | Verified           | Complete             | Pass          | Rejected          | Return to artisan with moderation notes, log compliance issue |

## 3. Order Fulfillment & Payout Lifecycle

| Rule | Payment Status | Inventory Availability | Multi-Artisan | Delivery Status | Return/Dispute | Actions |
|------|----------------|------------------------|---------------|-----------------|----------------|---------|
| R1   | Failed         | —                      | —             | —               | —              | Cancel order, release reservations, notify customer, revert cart |
| R2   | Authorized     | Insufficient           | —             | —               | —              | Notify artisan, offer backorder or cancellation, await customer decision |
| R3   | Captured       | Reserved               | Yes           | In Progress     | No             | Split fulfillment tasks per artisan, coordinate labels, update tracking |
| R4   | Captured       | Reserved               | No            | Shipped         | No             | Mark order as shipped, send tracking, schedule payout hold |
| R5   | Captured       | Reserved               | Any           | Delivered       | No             | Release payouts after delivery confirmation window, update analytics |
| R6   | Captured       | Reserved               | Any           | Delivered       | Return Initiated | Pause payouts, create return workflow, notify stakeholders |
| R7   | Captured       | Reserved               | Any           | Delivered       | Dispute Filed   | Escalate to admin, freeze payouts, gather evidence, follow dispute SLA |



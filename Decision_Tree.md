# Decision Tree: Local Handicrafts E-commerce Platform

---

### **Document Information**

- **Document Title**: User Journey Decision Trees
- **Version**: 1.0
- **Date**: November 2025
- **Purpose**: Visual workflow representation from user entry to task completion
- **Related Documents**: [SRS_Documents.md](./SRS_Documents.md), [DFD.md](./DFD.md), [Decision_Table.md](./Decision_Table.md)

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Complete User Journey Tree](#2-complete-user-journey-tree)
3. [Customer-Specific Flows](#3-customer-specific-flows)
4. [Artisan-Specific Flows](#4-artisan-specific-flows)
5. [Admin & Moderation Flows](#5-admin--moderation-flows)
6. [Edge Cases & Exception Handling](#6-edge-cases--exception-handling)
7. [Integration Points](#7-integration-points)
8. [Usage Guidelines](#8-usage-guidelines)

---

## 1. Introduction

### 1.1 Overview

The decision tree captures the primary decisions from customer onboarding through fulfillment and post-sale handling, incorporating artisan and admin interventions when needed. These visual flows help teams understand user journeys, identify integration points, and design optimal experiences.

### 1.2 Tree Notation

**Symbols Used**:

- `((Start))`: Entry point for a user journey
- `[Process]`: An action or processing step
- `{Decision?}`: A decision point requiring evaluation
- `[End State]`: Terminal state or outcome
- `-->`: Flow direction
- `<-->`: Bidirectional flow

### 1.3 Color Coding (in Mermaid diagrams)

- **Green**: Successful/positive outcomes
- **Red**: Failures or rejections
- **Orange**: Warning or intermediate states
- **Blue**: Information or neutral states

---

## 2. Complete User Journey Tree

## 2. Mermaid Diagram

```mermaid
flowchart TD
  Start((Visitor Entry))
  Start --> GuestBrowse{Sign up?}
  GuestBrowse -- No --> Explore[Browse catalog, artisan stories, CMS content]
  GuestBrowse -- Yes --> Register[Register as Customer or Artisan]

  Register --> RoleChoice{Role Selected}
  RoleChoice -- Customer --> CAuth[Email/Phone verification + password setup]
  RoleChoice -- Artisan --> AOnboard[Submit profile + KYC packet]

  CAuth --> Login[(JWT Login)]
  Login --> ShopFlow{Add items to cart?}
  ShopFlow -- No --> Explore
  ShopFlow -- Yes --> Cart[Manage cart, wishlist, comparisons]
  Cart --> Checkout[Checkout & Payment Selection]
  Checkout --> Payment{Payment authorized?}
  Payment -- No --> Retry[Notify customer, allow retry or alternate method]
  Payment -- Yes --> OrderSplit{Multi-artisan order?}

  OrderSplit -- Yes --> SplitTasks[Create artisan-specific fulfillments]
  OrderSplit -- No --> SingleTask[Assign fulfillment to artisan]
  SplitTasks --> Fulfill[Artisan production, packaging, shipping]
  SingleTask --> Fulfill

  Fulfill --> ShipUpdate{Shipped?}
  ShipUpdate -- No --> TrackProgress[Send status reminders]
  ShipUpdate -- Yes --> Tracking[Send carrier tracking + notifications]

  Tracking --> Delivery{Delivered?}
  Delivery -- No --> Monitor[Monitor carrier updates]
  Delivery -- Yes --> PostSale{Customer satisfied?}

  PostSale -- Yes --> Complete[Trigger payout release, request review]
  PostSale -- No --> IssueType{Return or Dispute?}
  IssueType -- Return --> ReturnFlow[Validate window, coordinate shipment]
  IssueType -- Dispute --> DisputeFlow[Gather evidence, admin mediation]

  ReturnFlow --> Resolve[Process refund, update inventory, adjust payout]
  DisputeFlow --> Resolve
  Resolve --> Complete

  %% Artisan Path
  AOnboard --> Verify{Verification Approved?}
  Verify -- No --> Resubmit[Request more documents, coach artisan]
  Verify -- Yes --> ArtisanLive[Publish profile, enable listings]
  ArtisanLive --> Listing[Create products, upload media, request approval]
  Listing --> Moderation{Admin approves listing?}
  Moderation -- No --> Revise[Return feedback to artisan]
  Moderation -- Yes --> Catalog[Publish listing, index search]
  Catalog --> ShopFlow

  %% Admin Oversight
  Payment --> AdminAlert{Fraud or compliance flag?}
  AdminAlert -- Yes --> ReviewHold[Admin review, possible cancellation]
  ReviewHold --> Resolve
  AdminAlert -- No --> OrderSplit
```

### 2.2 Narrative Highlights

**Key Insights**:

- Visitors can remain guests, but full shopping flow requires registration and authentication
- Artisans undergo verification before listings appear; moderation gates each product
- Payment authorization branches into fraud review and determines fulfillment orchestration
- Post-delivery outcomes drive payouts, reviews, or exception handling (returns/disputes)
- Admin and support teams intervene on compliance, disputes, and verification loops

**Journey Statistics**:

- **Average Customer Journey**: 6-8 decision points from entry to purchase
- **Artisan Onboarding**: 10-12 steps including verification
- **Order Fulfillment**: 8-10 stages with multiple actor interventions

---

## 3. Customer-Specific Flows

### 3.1 Customer Registration & Authentication

```mermaid
flowchart TD
  START((New Visitor))

  START --> BROWSE{Browse without<br/>account?}
  BROWSE -- Yes --> GUEST[Explore as Guest]
  BROWSE -- No --> REGTYPE{Registration<br/>Method?}

  REGTYPE -- Email --> EMAIL[Enter Email & Password]
  REGTYPE -- Phone --> PHONE[Enter Phone & Password]
  REGTYPE -- Social --> SOCIAL[OAuth Provider]

  EMAIL --> VERIFY1[Send Email Verification]
  PHONE --> VERIFY2[Send SMS OTP]
  SOCIAL --> OAUTH[External Auth]

  VERIFY1 --> CONFIRM1{Email<br/>Confirmed?}
  VERIFY2 --> CONFIRM2{OTP<br/>Verified?}
  OAUTH --> CONFIRM3{OAuth<br/>Success?}

  CONFIRM1 -- No --> RESEND1[Resend Email]
  CONFIRM2 -- No --> RESEND2[Resend OTP]
  CONFIRM3 -- No --> ERROR1[Show Error]

  RESEND1 --> VERIFY1
  RESEND2 --> VERIFY2
  ERROR1 --> REGTYPE

  CONFIRM1 -- Yes --> CREATE[Create Account]
  CONFIRM2 -- Yes --> CREATE
  CONFIRM3 -- Yes --> CREATE

  CREATE --> PROFILE[Optional Profile Setup]
  PROFILE --> PREFS[Set Notification Preferences]
  PREFS --> WELCOME[Send Welcome Email]
  WELCOME --> DASHBOARD[Customer Dashboard]

  GUEST --> GUESTSHOP[Limited Shopping Features]
  GUESTSHOP --> GUESTCHECK{Try to<br/>Checkout?}
  GUESTCHECK -- Yes --> PROMPT[Prompt: Register or Guest Checkout]
  PROMPT --> REGTYPE

  style START fill:#4CAF50,stroke:#2E7D32,color:#fff
  style DASHBOARD fill:#4CAF50,stroke:#2E7D32,color:#fff
  style ERROR1 fill:#F44336,stroke:#C62828,color:#fff
```

### 3.2 Product Discovery & Wishlist

```mermaid
flowchart TD
  START([Customer Browsing])

  START --> SEARCH{Search or<br/>Browse?}
  SEARCH -- Search --> QUERY[Enter Search Query]
  SEARCH -- Browse --> CATEGORY[Select Category]

  QUERY --> RESULTS1[Display Search Results]
  CATEGORY --> RESULTS2[Display Category Products]

  RESULTS1 --> FILTER
  RESULTS2 --> FILTER[Apply Filters]

  FILTER --> SORT[Sort Results]
  SORT --> PRODUCT[View Product Detail]

  PRODUCT --> INTEREST{Interested?}

  INTEREST -- Not Now --> WISHLIST{Add to<br/>Wishlist?}
  INTEREST -- Buy Now --> ADDCART[Add to Cart]
  INTEREST -- Learn More --> ARTISAN[View Artisan Profile]

  WISHLIST -- Yes --> SAVEWISH[Save to Wishlist]
  WISHLIST -- No --> CONTINUE1[Continue Browsing]

  SAVEWISH --> NOTIFY[Set Price Alert?]
  NOTIFY -- Yes --> WATCHPRICE[Enable Price Notifications]
  NOTIFY -- No --> CONTINUE1

  ADDCART --> CARTPAGE[Go to Cart]
  CARTPAGE --> CHECKOUT

  ARTISAN --> VIEWOTHER[View Other Products]
  ARTISAN --> FOLLOW{Follow<br/>Artisan?}
  FOLLOW -- Yes --> SUBSCRIBE[Subscribe to Updates]
  FOLLOW -- No --> VIEWOTHER

  VIEWOTHER --> PRODUCT
  CONTINUE1 --> START

  CHECKOUT([Proceed to Checkout])

  style START fill:#2196F3,stroke:#1565C0,color:#fff
  style CHECKOUT fill:#4CAF50,stroke:#2E7D32,color:#fff
```

### 3.3 Checkout & Payment Flow

```mermaid
flowchart TD
  START([Cart Checkout])

  START --> VALIDCART{Cart Items<br/>Valid?}
  VALIDCART -- No --> INVALID[Show Unavailable Items]
  INVALID --> REMOVE{Remove or<br/>Wait?}
  REMOVE -- Remove --> UPDATE[Update Cart]
  REMOVE -- Wait --> NOTIFY1[Notify When Available]
  UPDATE --> START

  VALIDCART -- Yes --> LOGIN{Logged<br/>In?}
  LOGIN -- No --> LOGINPROMPT[Prompt Login/Guest Checkout]
  LOGIN -- Yes --> ADDRESS

  LOGINPROMPT --> GUESTCHECK[Guest Checkout]
  LOGINPROMPT --> LOGINPAGE[Login Page]
  LOGINPAGE --> ADDRESS

  ADDRESS[Enter/Select Shipping Address]
  ADDRESS --> VALIDATEADDR{Address<br/>Valid?}
  VALIDATEADDR -- No --> FIXADDR[Suggest Corrections]
  FIXADDR --> ADDRESS

  VALIDATEADDR -- Yes --> SHIPPING[Select Shipping Method]
  SHIPPING --> CALCSHIP[Calculate Shipping Cost]
  CALCSHIP --> PAYMENT[Select Payment Method]

  PAYMENT --> PAYTYPE{Payment<br/>Type?}

  PAYTYPE -- Card --> STRIPE[Stripe Payment Form]
  PAYTYPE -- PayPal --> PAYPAL[PayPal Redirect]
  PAYTYPE -- COD --> CODVERIFY{Phone<br/>Verified?}

  CODVERIFY -- No --> VERIFYPHONE[Verify Phone Number]
  CODVERIFY -- Yes --> CODCHECK{Within COD<br/>Limit?}
  VERIFYPHONE --> CODCHECK

  CODCHECK -- No --> PAYTYPE
  CODCHECK -- Yes --> REVIEW

  STRIPE --> PROCESS1[Process Payment]
  PAYPAL --> PROCESS2[Process Payment]

  PROCESS1 --> PAYSUCCESS{Payment<br/>Success?}
  PROCESS2 --> PAYSUCCESS

  PAYSUCCESS -- No --> PAYFAIL[Payment Failed]
  PAYFAIL --> RETRY{Retry or<br/>Change Method?}
  RETRY -- Retry --> PAYMENT
  RETRY -- Change --> PAYTYPE
  RETRY -- Cancel --> CANCEL[Cancel Order]

  PAYSUCCESS -- Yes --> REVIEW[Order Review & Confirm]
  REVIEW --> CONFIRM[Place Order]

  CONFIRM --> SUCCESS[Order Confirmation]
  SUCCESS --> EMAIL[Send Confirmation Email]
  SUCCESS --> TRACKING[Provide Tracking Page]

  style START fill:#2196F3,stroke:#1565C0,color:#fff
  style SUCCESS fill:#4CAF50,stroke:#2E7D32,color:#fff
  style PAYFAIL fill:#F44336,stroke:#C62828,color:#fff
  style CANCEL fill:#F44336,stroke:#C62828,color:#fff
```

---

## 4. Artisan-Specific Flows

### 4.1 Artisan Onboarding & Verification

```mermaid
flowchart TD
  START((Artisan Applicant))

  START --> INTEREST[View Artisan Program]
  INTEREST --> APPLY{Apply to<br/>Join?}
  APPLY -- No --> EXIT1([Exit])
  APPLY -- Yes --> REGFORM[Registration Form]

  REGFORM --> BASICINFO[Enter Basic Info]
  BASICINFO --> BUSINESS[Business Details]
  BUSINESS --> CRAFT[Craft Specialty & Experience]
  CRAFT --> STORY[Tell Your Story]
  STORY --> PORTFOLIO[Upload Portfolio Images]

  PORTFOLIO --> KYC[Upload KYC Documents]
  KYC --> BANK[Add Bank Account Info]
  BANK --> REVIEW1[Review Application]
  REVIEW1 --> SUBMIT[Submit Application]

  SUBMIT --> QUEUE[Application Queued]
  QUEUE --> NOTIF1[Email: Application Received]
  NOTIF1 --> WAIT[Wait for Admin Review]

  WAIT --> ADMIN([Admin Reviews])
  ADMIN --> DECISION{Approval<br/>Decision?}

  DECISION -- Rejected --> REJECT[Rejection Notice]
  REJECT --> REASON[Provide Detailed Reasons]
  REASON --> RESUBMIT{Allow<br/>Resubmission?}
  RESUBMIT -- Yes --> FIXISSUES[Fix Issues & Resubmit]
  RESUBMIT -- No --> PERMBAN[Permanent Ban]
  FIXISSUES --> SUBMIT

  DECISION -- Needs Docs --> REQMORE[Request Additional Documents]
  REQMORE --> NOTIF2[Email: Documents Needed]
  NOTIF2 --> UPLOAD[Artisan Uploads More Docs]
  UPLOAD --> ADMIN

  DECISION -- Approved --> APPROVE[Grant Verification Badge]
  APPROVE --> ENABLE[Enable Artisan Features]
  ENABLE --> WELCOME[Welcome Email & Guidelines]
  WELCOME --> DASHBOARD[Artisan Dashboard]
  DASHBOARD --> ONBOARD[Guided Product Creation]

  style START fill:#4CAF50,stroke:#2E7D32,color:#fff
  style DASHBOARD fill:#4CAF50,stroke:#2E7D32,color:#fff
  style REJECT fill:#F44336,stroke:#C62828,color:#fff
  style PERMBAN fill:#F44336,stroke:#C62828,color:#fff
```

### 4.2 Product Creation & Publishing

```mermaid
flowchart TD
  START([Artisan: Create Product])

  START --> VERIFIED{Artisan<br/>Verified?}
  VERIFIED -- No --> BLOCK[Block Product Creation]
  BLOCK --> PROMPT[Prompt: Complete Verification]
  PROMPT --> VERIFY([Go to Verification])

  VERIFIED -- Yes --> TEMPLATE{Product<br/>Type?}

  TEMPLATE -- Standard --> FORM1[Standard Product Form]
  TEMPLATE -- Custom --> FORM2[Custom Order Form]
  TEMPLATE -- OOAK --> FORM3[One-of-a-Kind Form]

  FORM1 --> DETAILS
  FORM2 --> DETAILS
  FORM3 --> DETAILS

  DETAILS[Enter Product Details]
  DETAILS --> TITLE[Title & Description]
  TITLE --> MATERIALS[Materials & Techniques]
  MATERIALS --> PRICING[Pricing & Variants]
  PRICING --> INVENTORY[Inventory Settings]

  INVENTORY --> MEDIA[Upload Media]
  MEDIA --> IMGCHECK{Images Meet<br/>Quality?}
  IMGCHECK -- No --> GUIDELINES[Show Quality Guidelines]
  GUIDELINES --> MEDIA

  IMGCHECK -- Yes --> STORY[Product Story Optional]
  STORY --> TAGS[Add Tags & Keywords]
  TAGS --> CATEGORY[Select Category]
  CATEGORY --> SHIPPING[Shipping Settings]

  SHIPPING --> PREVIEW[Preview Listing]
  PREVIEW --> COMPLETE{All Required<br/>Fields?}

  COMPLETE -- No --> ERRORS[Highlight Missing Fields]
  ERRORS --> DETAILS

  COMPLETE -- Yes --> SAVE[Save as Draft]
  SAVE --> SUBMITMOD{Submit for<br/>Moderation?}

  SUBMITMOD -- Later --> DRAFT[Keep as Draft]
  SUBMITMOD -- Yes --> MODQUEUE[Submit to Moderation]

  MODQUEUE --> ADMINREV([Admin Reviews])
  ADMINREV --> MODDEC{Moderation<br/>Decision?}

  MODDEC -- Rejected --> REJECT[Return with Notes]
  REJECT --> NOTIF1[Notify Artisan]
  NOTIF1 --> EDIT[Artisan Edits Product]
  EDIT --> SUBMITMOD

  MODDEC -- Needs Changes --> REQUEST[Request Specific Changes]
  REQUEST --> NOTIF2[Notify Artisan]
  NOTIF2 --> EDIT

  MODDEC -- Approved --> PUBLISH[Publish to Catalog]
  PUBLISH --> INDEX[Index in Search]
  INDEX --> NOTIF3[Notify Artisan: Published]
  NOTIF3 --> LIVE[Product Live on Platform]

  LIVE --> PROMOTE{Promote<br/>Product?}
  PROMOTE -- Yes --> FEATURED[Add to Featured]
  PROMOTE -- No --> MONITOR[Monitor Performance]

  style START fill:#2196F3,stroke:#1565C0,color:#fff
  style LIVE fill:#4CAF50,stroke:#2E7D32,color:#fff
  style REJECT fill:#FF9800,stroke:#E65100,color:#fff
```

### 4.3 Order Management for Artisans

```mermaid
flowchart TD
  START([New Order Notification])

  START --> REVIEW[Review Order Details]
  REVIEW --> TYPE{Order<br/>Type?}

  TYPE -- Standard --> CHECKSTOCK{Stock<br/>Available?}
  TYPE -- Custom --> REVIEWREQ[Review Custom Requirements]
  TYPE -- Made-to-Order --> PRODUCTION

  CHECKSTOCK -- No --> NOTIFY1[Notify Customer]
  NOTIFY1 --> BACKORDER{Offer<br/>Backorder?}
  BACKORDER -- Yes --> TIMELINE[Provide Timeline]
  BACKORDER -- No --> CANCEL1[Cancel Order]

  CHECKSTOCK -- Yes --> RESERVE[Reserve Inventory]
  REVIEWREQ --> FEASIBLE{Can<br/>Fulfill?}
  FEASIBLE -- No --> DECLINE[Decline Order]
  FEASIBLE -- Yes --> QUOTE[Provide Quote]
  QUOTE --> APPROVE{Customer<br/>Approves?}
  APPROVE -- No --> NEGOTIATE[Negotiate Terms]
  APPROVE -- Yes --> PRODUCTION

  RESERVE --> PRODUCTION[Start Production]
  TIMELINE --> PRODUCTION

  PRODUCTION --> UPDATE1[Update Order Status: In Progress]
  UPDATE1 --> CRAFT[Create Product]
  CRAFT --> QC[Quality Check]

  QC --> QCPASS{Pass<br/>QC?}
  QCPASS -- No --> REWORK[Rework Product]
  REWORK --> QC

  QCPASS -- Yes --> PHOTO[Take Completion Photos]
  PHOTO --> PACKAGE[Package Product]
  PACKAGE --> LABEL[Generate Shipping Label]
  LABEL --> SHIP[Ship Package]

  SHIP --> UPDATE2[Update Order Status: Shipped]
  UPDATE2 --> TRACKING[Add Tracking Number]
  TRACKING --> NOTIFYCUST[Notify Customer]
  NOTIFYCUST --> MONITOR[Monitor Delivery]

  MONITOR --> DELIVERED{Delivered?}
  DELIVERED -- No --> FOLLOWUP[Follow Up if Delayed]
  FOLLOWUP --> MONITOR

  DELIVERED -- Yes --> CONFIRM[Delivery Confirmed]
  CONFIRM --> WAITWINDOW[Wait for Return Window]
  WAITWINDOW --> PAYOUT{Issue or<br/>Dispute?}

  PAYOUT -- Issue --> HANDLE([Handle Issue])
  PAYOUT -- None --> RECEIVEPAY[Receive Payout]
  RECEIVEPAY --> REVIEWREQ2[Request Customer Review]
  REVIEWREQ2 --> COMPLETE[Order Complete]

  style START fill:#2196F3,stroke:#1565C0,color:#fff
  style COMPLETE fill:#4CAF50,stroke:#2E7D32,color:#fff
  style CANCEL1 fill:#F44336,stroke:#C62828,color:#fff
  style DECLINE fill:#F44336,stroke:#C62828,color:#fff
```

---

## 5. Admin & Moderation Flows

### 5.1 Admin: Artisan Verification Workflow

```mermaid
flowchart TD
  START([Admin Dashboard])

  START --> QUEUE[View Verification Queue]
  QUEUE --> SELECT[Select Application]
  SELECT --> LOAD[Load Application Details]

  LOAD --> REVIEWDOCS[Review KYC Documents]
  REVIEWDOCS --> DOCVALID{Documents<br/>Valid?}

  DOCVALID -- No --> REQMORE[Request Additional Documents]
  REQMORE --> SPECIFY[Specify Needed Documents]
  SPECIFY --> NOTIFY1[Notify Artisan]
  NOTIFY1 --> QUEUE

  DOCVALID -- Yes --> PORTFOLIO[Review Portfolio]
  PORTFOLIO --> QUALITYOK{Portfolio<br/>Quality Good?}

  QUALITYOK -- No --> FEEDBACK1[Provide Improvement Feedback]
  FEEDBACK1 --> NOTIFY2[Notify Artisan]
  NOTIFY2 --> QUEUE

  QUALITYOK -- Yes --> BUSINESS[Verify Business Info]
  BUSINESS --> BIZOK{Business<br/>Legitimate?}

  BIZOK -- No --> INVESTIGATE[Investigate Further]
  INVESTIGATE --> FRAUD{Fraud<br/>Suspected?}
  FRAUD -- Yes --> REJECT[Reject & Flag Account]
  FRAUD -- No --> REQMORE

  BIZOK -- Yes --> HISTORY[Check Violation History]
  HISTORY --> VIOLATIONS{Previous<br/>Violations?}

  VIOLATIONS -- Major --> REJECT
  VIOLATIONS -- Minor --> PROBATION[Approve with Probation]
  VIOLATIONS -- None --> APPROVE[Full Approval]

  PROBATION --> BADGE1[Grant Badge with Restrictions]
  APPROVE --> BADGE2[Grant Verification Badge]

  BADGE1 --> ENABLE1[Enable Limited Features]
  BADGE2 --> ENABLE2[Enable Full Features]

  ENABLE1 --> NOTIFY3[Notify Artisan: Approved with Probation]
  ENABLE2 --> NOTIFY4[Notify Artisan: Fully Approved]

  REJECT --> NOTIFY5[Notify Artisan: Rejected]
  NOTIFY5 --> LOGREASON[Log Rejection Reason]

  NOTIFY3 --> COMPLETE
  NOTIFY4 --> COMPLETE
  LOGREASON --> COMPLETE[Complete Review]

  COMPLETE --> QUEUE

  style START fill:#2196F3,stroke:#1565C0,color:#fff
  style APPROVE fill:#4CAF50,stroke:#2E7D32,color:#fff
  style REJECT fill:#F44336,stroke:#C62828,color:#fff
  style PROBATION fill:#FF9800,stroke:#E65100,color:#fff
```

### 5.2 Admin: Product Moderation

```mermaid
flowchart TD
  START([Moderation Dashboard])

  START --> QUEUE[View Moderation Queue]
  QUEUE --> FILTER{Filter<br/>By?}

  FILTER -- Priority --> HIGH[High Priority Items]
  FILTER -- Category --> CAT[Category Filter]
  FILTER -- Artisan --> ART[Artisan Filter]
  FILTER -- All --> ALL[All Pending]

  HIGH --> SELECT
  CAT --> SELECT
  ART --> SELECT
  ALL --> SELECT

  SELECT[Select Product]
  SELECT --> LOAD[Load Product Details]
  LOAD --> REVIEWCONTENT[Review Content]

  REVIEWCONTENT --> TITLE{Title<br/>Appropriate?}
  TITLE -- No --> FLAG1[Flag Title Issue]
  TITLE -- Yes --> DESC{Description<br/>Accurate?}

  DESC -- No --> FLAG2[Flag Description Issue]
  DESC -- Yes --> IMAGES{Images<br/>Quality OK?}

  IMAGES -- No --> FLAG3[Flag Image Quality]
  IMAGES -- Yes --> PRICE{Pricing<br/>Reasonable?}

  PRICE -- Suspicious --> PRICEREVIEW[Request Price Justification]
  PRICE -- OK --> COMPLIANCE{Compliant with<br/>Policies?}

  COMPLIANCE -- No --> VIOLATION{Violation<br/>Type?}

  VIOLATION -- Prohibited --> REMOVE[Remove Immediately]
  VIOLATION -- Restricted --> WARN[Warn Artisan]
  VIOLATION -- Mislabeled --> REQUEST[Request Correction]

  REMOVE --> NOTIFY1[Notify Artisan: Removed]
  WARN --> NOTIFY2[Notify Artisan: Warning]
  REQUEST --> NOTIFY3[Notify Artisan: Changes Needed]

  COMPLIANCE -- Yes --> AUTHENTICATE{Verify<br/>Authenticity?}

  AUTHENTICATE -- Doubtful --> VERIFY[Request Proof]
  AUTHENTICATE -- OK --> DECISION{Final<br/>Decision}

  DECISION -- Reject --> REJECT[Reject Product]
  REJECT --> FEEDBACK[Provide Detailed Feedback]
  FEEDBACK --> NOTIFY4[Notify Artisan]

  DECISION -- Request Changes --> CHANGES[List Required Changes]
  CHANGES --> NOTIFY5[Notify Artisan]

  DECISION -- Approve --> APPROVE[Approve Product]
  APPROVE --> PUBLISH[Publish to Catalog]
  PUBLISH --> INDEX[Trigger Search Index]
  INDEX --> NOTIFY6[Notify Artisan: Published]

  FLAG1 --> COLLECTFLAGS
  FLAG2 --> COLLECTFLAGS
  FLAG3 --> COLLECTFLAGS
  COLLECTFLAGS[Collect All Issues]
  COLLECTFLAGS --> CHANGES

  PRICEREVIEW --> NOTIFY3
  VERIFY --> NOTIFY3

  NOTIFY1 --> LOG
  NOTIFY2 --> LOG
  NOTIFY3 --> QUEUE
  NOTIFY4 --> LOG
  NOTIFY5 --> QUEUE
  NOTIFY6 --> LOG

  LOG[Log Moderation Action]
  LOG --> QUEUE

  style START fill:#2196F3,stroke:#1565C0,color:#fff
  style APPROVE fill:#4CAF50,stroke:#2E7D32,color:#fff
  style REMOVE fill:#F44336,stroke:#C62828,color:#fff
  style WARN fill:#FF9800,stroke:#E65100,color:#fff
```

---

## 6. Edge Cases & Exception Handling

### 6.1 Payment Failure Recovery

```mermaid
flowchart TD
  START([Payment Failed])

  START --> REASON{Failure<br/>Reason?}

  REASON -- Insufficient Funds --> NOTIFY1[Notify Customer]
  REASON -- Card Declined --> NOTIFY2[Notify Customer]
  REASON -- Network Error --> RETRY1[Auto Retry]
  REASON -- Gateway Down --> QUEUE1[Queue for Later]
  REASON -- Fraud Flag --> HOLD[Hold Order for Review]

  NOTIFY1 --> SUGGEST1[Suggest Alternative Payment]
  NOTIFY2 --> SUGGEST2[Suggest Different Card]

  SUGGEST1 --> OFFER{Customer<br/>Responds?}
  SUGGEST2 --> OFFER

  RETRY1 --> ATTEMPTCOUNT{Retry<br/>Count?}
  ATTEMPTCOUNT -- < 3 --> WAIT[Wait 5 Minutes]
  ATTEMPTCOUNT -- >= 3 --> NOTIFY3[Notify Customer]
  WAIT --> RETRY1
  NOTIFY3 --> OFFER

  QUEUE1 --> MONITOR[Monitor Gateway Status]
  MONITOR --> GATEWAYUP{Gateway<br/>Restored?}
  GATEWAYUP -- Yes --> PROCESS[Process Payment]
  GATEWAYUP -- No --> TIMEOUT{Timeout<br/>Exceeded?}
  TIMEOUT -- Yes --> CANCEL
  TIMEOUT -- No --> MONITOR

  HOLD --> ADMINREVIEW[Admin Reviews Order]
  ADMINREVIEW --> FRAUDCHECK{Legitimate?}
  FRAUDCHECK -- Yes --> RELEASE[Release Order]
  FRAUDCHECK -- No --> BLOCK[Block Order & Account]

  RELEASE --> PROCESS
  OFFER -- Yes --> NEWPAYMENT[New Payment Method]
  OFFER -- No --> CANCEL[Cancel Order]
  OFFER -- Timeout --> CANCEL

  NEWPAYMENT --> PROCESS
  PROCESS --> SUCCESS{Payment<br/>Success?}
  SUCCESS -- No --> START
  SUCCESS -- Yes --> PROCEED[Proceed to Fulfillment]

  CANCEL --> RELEASEINV[Release Inventory]
  RELEASEINV --> NOTIFYCANCEL[Notify Customer]
  NOTIFYCANCEL --> END([Order Cancelled])

  BLOCK --> NOTIFYBLOCK[Notify Customer]
  NOTIFYBLOCK --> END

  PROCEED --> SUCCESS_END([Order Confirmed])

  style START fill:#F44336,stroke:#C62828,color:#fff
  style SUCCESS_END fill:#4CAF50,stroke:#2E7D32,color:#fff
  style END fill:#9E9E9E,stroke:#616161,color:#fff
```

### 6.2 Return & Dispute Resolution

```mermaid
flowchart TD
  START([Customer Requests Return/Dispute])

  START --> TYPE{Request<br/>Type?}

  TYPE -- Return --> WINDOW{Within Return<br/>Window?}
  TYPE -- Dispute --> DISPUTETYPE{Dispute<br/>Category?}

  WINDOW -- No --> DENYREASON[Explain Policy]
  WINDOW -- Yes --> REASON{Return<br/>Reason?}

  REASON -- Damaged --> EVIDENCE1[Request Photos]
  REASON -- Wrong Item --> EVIDENCE2[Request Photos]
  REASON -- Not as Described --> EVIDENCE3[Request Photos & Details]
  REASON -- Changed Mind --> CONDITION{Item<br/>Condition?}

  CONDITION -- Used/Altered --> DENY[Deny Return]
  CONDITION -- Unused --> APPROVE1[Approve with Restocking Fee]

  EVIDENCE1 --> REVIEW1[Admin Reviews Evidence]
  EVIDENCE2 --> REVIEW1
  EVIDENCE3 --> REVIEW1

  REVIEW1 --> VALID{Valid<br/>Return?}

  VALID -- No --> DENY
  VALID -- Yes --> FAULT{At<br/>Fault?}

  FAULT -- Shipping --> APPROVE2[Approve Full Refund]
  FAULT -- Artisan --> APPROVE3[Approve Full Refund]
  FAULT -- Customer --> APPROVE1

  DISPUTETYPE -- Item Not Received --> TRACK[Check Tracking]
  DISPUTETYPE -- Quality Issue --> ARTISANRESP[Request Artisan Response]
  DISPUTETYPE -- Refund Not Received --> PAYMENTCHECK[Check Payment Status]

  TRACK --> DELIVERED{Tracking Shows<br/>Delivered?}
  DELIVERED -- Yes --> PROOFDELIVERY[Show Delivery Proof]
  DELIVERED -- No --> LOST{Item<br/>Lost?}

  LOST -- Yes --> INSURANCE[File Insurance Claim]
  LOST -- No --> INVESTIGATE[Investigate with Carrier]

  INSURANCE --> REFUNDCUST[Refund Customer]
  INVESTIGATE --> RESOLUTION

  ARTISANRESP --> RESPONSE{Artisan<br/>Responds?}
  RESPONSE -- No (Timeout) --> FAVOR_CUST[Rule in Favor of Customer]
  RESPONSE -- Yes --> MEDIATE[Admin Mediates]

  MEDIATE --> RESOLUTION{Resolution?}

  RESOLUTION -- Full Refund --> REFUNDCUST
  RESOLUTION -- Partial Refund --> PARTIALREFUND[Process Partial Refund]
  RESOLUTION -- No Refund --> CLOSEDISPUTE[Close Dispute - No Refund]
  RESOLUTION -- Replacement --> SENDREPLACE[Send Replacement]

  PAYMENTCHECK --> REFUNDSENT{Refund<br/>Sent?}
  REFUNDSENT -- Yes --> FOLLOWUP[Follow Up with Gateway]
  REFUNDSENT -- No --> PROCESSREFUND[Process Refund]

  APPROVE1 --> LABEL[Generate Return Label]
  APPROVE2 --> LABEL
  APPROVE3 --> LABEL
  FAVOR_CUST --> LABEL

  LABEL --> SENDLABEL[Send Label to Customer]
  SENDLABEL --> WAITRETURN[Wait for Return Shipment]
  WAITRETURN --> RECEIVED{Return<br/>Received?}

  RECEIVED -- No (Timeout) --> CANCELRETURN[Cancel Return]
  RECEIVED -- Yes --> INSPECT[Inspect Returned Item]

  INSPECT --> MATCHCOND{Matches<br/>Condition?}
  MATCHCOND -- No --> ADJUSTREFUND[Adjust Refund Amount]
  MATCHCOND -- Yes --> REFUNDCUST

  ADJUSTREFUND --> NOTIFYCUST1[Notify Customer of Adjustment]
  REFUNDCUST --> NOTIFYCUST2[Notify Customer: Refund Processed]
  PARTIALREFUND --> NOTIFYCUST3[Notify Customer: Partial Refund]

  DENY --> NOTIFYCUST4[Notify Customer: Return Denied]
  DENYREASON --> NOTIFYCUST4
  CLOSEDISPUTE --> NOTIFYCUST5[Notify: Dispute Closed]

  NOTIFYCUST1 --> ADJUSTREFUND2[Process Adjusted Refund]
  ADJUSTREFUND2 --> UPDATERECORDS
  NOTIFYCUST2 --> UPDATERECORDS
  NOTIFYCUST3 --> UPDATERECORDS
  NOTIFYCUST4 --> UPDATERECORDS
  NOTIFYCUST5 --> UPDATERECORDS

  UPDATERECORDS[Update Order & Financial Records]
  UPDATERECORDS --> ADJUSTPAYOUT[Adjust Artisan Payout if Needed]
  ADJUSTPAYOUT --> COMPLETE([Case Closed])

  style START fill:#FF9800,stroke:#E65100,color:#fff
  style COMPLETE fill:#4CAF50,stroke:#2E7D32,color:#fff
  style DENY fill:#F44336,stroke:#C62828,color:#fff
```

---

## 7. Integration Points

### 7.1 External Service Integration Map

```mermaid
flowchart LR
  subgraph Platform[Platform Processes]
    CHECKOUT[Checkout Flow]
    SHIPPING[Shipping Management]
    NOTIF[Notification System]
    SEARCH[Search & Discovery]
    MEDIA[Media Management]
  end

  subgraph Payment[Payment Services]
    STRIPE[Stripe]
    PAYPAL[PayPal]
    LOCAL[Local Gateway]
  end

  subgraph Carriers[Shipping Carriers]
    FEDEX[FedEx API]
    UPS[UPS API]
    USPS[USPS API]
  end

  subgraph Comm[Communication]
    SENDGRID[SendGrid]
    TWILIO[Twilio]
    FIREBASE[Firebase]
  end

  subgraph Infra[Infrastructure]
    S3[AWS S3]
    ELASTIC[Elasticsearch]
    CLOUDINARY[Cloudinary]
  end

  CHECKOUT -->|Payment| STRIPE
  CHECKOUT -->|Payment| PAYPAL
  CHECKOUT -->|Payment| LOCAL

  SHIPPING -->|Rates & Labels| FEDEX
  SHIPPING -->|Rates & Labels| UPS
  SHIPPING -->|Rates & Labels| USPS

  NOTIF -->|Email| SENDGRID
  NOTIF -->|SMS| TWILIO
  NOTIF -->|Push| FIREBASE

  SEARCH -->|Index/Query| ELASTIC
  MEDIA -->|Upload| S3
  MEDIA -->|Transform| CLOUDINARY

  style Platform fill:#4CAF50,stroke:#2E7D32,stroke-width:2px
  style Payment fill:#2196F3,stroke:#1565C0,stroke-width:2px
  style Carriers fill:#FF9800,stroke:#E65100,stroke-width:2px
  style Comm fill:#9C27B0,stroke:#6A1FA2,stroke-width:2px
  style Infra fill:#00BCD4,stroke:#00838F,stroke-width:2px
```

---

## 8. Usage Guidelines

### 8.1 For UX/UI Designers

**Design Considerations**:

- Use these trees to map user journeys to wireframes
- Identify points of friction (multiple decision points)
- Ensure error states have clear recovery paths
- Design progress indicators for multi-step flows
- Provide contextual help at decision points

**Key Design Patterns**:

- **Progressive Disclosure**: Reveal complexity gradually
- **Confirmation Dialogs**: At critical decision points (payment, submission)
- **Status Indicators**: Show where users are in the journey
- **Error Recovery**: Clear paths back to success states

### 8.2 For Developers

**Implementation Notes**:

- Each decision node maps to a conditional statement or state machine
- Use state management (Redux, Context API) for complex flows
- Implement route guards for authentication-required paths
- Log decision paths for analytics and debugging
- Handle edge cases explicitly (don't rely on implicit fallbacks)

**State Machine Example**:

```javascript
const artisanVerificationStates = {
  INITIAL: "initial",
  DOCUMENTS_PENDING: "documents_pending",
  UNDER_REVIEW: "under_review",
  APPROVED: "approved",
  REJECTED: "rejected",
  PROBATION: "probation",
};

const transitions = {
  [INITIAL]: ["DOCUMENTS_PENDING"],
  [DOCUMENTS_PENDING]: ["UNDER_REVIEW"],
  [UNDER_REVIEW]: ["APPROVED", "REJECTED", "DOCUMENTS_PENDING"],
  [APPROVED]: ["PROBATION", "REJECTED"],
  [PROBATION]: ["APPROVED", "REJECTED"],
};
```

### 8.3 For QA Engineers

**Testing Strategy**:

- **Happy Path**: Test main success scenarios
- **Alternate Paths**: Test all decision branches
- **Edge Cases**: Test boundary conditions and timeouts
- **Error Recovery**: Test failure and retry scenarios
- **State Persistence**: Ensure state survives interruptions

**Test Case Matrix**:
| Flow | Happy Path | Edge Cases | Error Recovery | Tested |
|------|------------|------------|----------------|--------|
| Customer Registration | ✓ | ✓ | ✓ | Yes |
| Product Publication | ✓ | ✓ | ✓ | Yes |
| Order Checkout | ✓ | ✓ | ✓ | Yes |
| Return Processing | ✓ | ✓ | ✓ | Pending |

### 8.4 For Product Managers

**Journey Optimization**:

- Identify longest paths and consider simplification
- Monitor conversion rates at each decision point
- A/B test alternate flows
- Gather user feedback on friction points
- Prioritize improvements based on user impact

**Metrics to Track**:

- Time to complete each flow
- Drop-off rates at decision points
- Retry rates after failures
- Support tickets by flow stage
- Conversion funnels

---

## 9. Conclusion

These decision trees provide a comprehensive visual guide to all major user journeys in the Local Handicrafts platform. They serve as:

1. **Design Reference**: For creating intuitive user experiences
2. **Development Blueprint**: For implementing state machines and workflows
3. **Testing Framework**: For comprehensive QA coverage
4. **Optimization Tool**: For identifying and improving friction points

**Key Takeaways**:

- ✅ Visual representation of complex workflows
- ✅ Clear decision points and action outcomes
- ✅ Edge case and error handling paths
- ✅ Integration points with external systems
- ✅ Cross-functional team alignment tool

---

**Document Version**: 1.0  
**Last Updated**: November 13, 2025  
**Next Review**: February 2026  
**Maintained By**: Product & UX Teams

---

**Related Documentation**:

- [Software Requirements Specification](./SRS_Documents.md)
- [Data Flow Diagrams](./DFD.md)
- [Decision Table](./Decision_Table.md)
- [English Structure](./English_Structure.md)

**Revision History**:
| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | November 2025 | Product Team | Complete decision trees with detailed flows and integration points |

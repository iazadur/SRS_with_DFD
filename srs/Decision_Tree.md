# Decision Tree: Local Handicrafts E-commerce Platform

---

### **Document Information**

- **Document Title**: User Journey Decision Trees
- **Version**: 1.0
- **Date**: November 2025
- **Purpose**: Visual workflow representation from user entry to task completion
- **Related Documents**: [SRS_Documents.md](./SRS_Documents.md), [DFD.md](./DFD.md)

---

## 1. Complete User Journey Tree

```mermaid
flowchart TD
  Start((Visitor Entry))
  Start --> GuestBrowse{Sign up?}
  GuestBrowse -- No --> Explore[Browse catalog, artisan stories]
  GuestBrowse -- Yes --> Register[Register as Customer or Artisan]

  Register --> RoleChoice{Role Selected}
  RoleChoice -- Customer --> CAuth[Email/Phone verification + password]
  RoleChoice -- Artisan --> AOnboard[Submit profile + KYC packet]

  CAuth --> Login[(JWT Login)]
  Login --> ShopFlow{Add items to cart?}
  ShopFlow -- No --> Explore
  ShopFlow -- Yes --> Cart[Manage cart, wishlist]
  Cart --> Checkout[Checkout & Payment Selection]
  Checkout --> Payment{Payment authorized?}
  Payment -- No --> Retry[Notify customer, allow retry]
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

  ReturnFlow --> Resolve[Process refund, update inventory]
  DisputeFlow --> Resolve
  Resolve --> Complete

  %% Artisan Path
  AOnboard --> Verify{Verification Approved?}
  Verify -- No --> Resubmit[Request more documents]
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

---

## 2. Customer Registration & Authentication

```mermaid
flowchart TD
  START((New Visitor))
  START --> BROWSE{Browse without account?}
  BROWSE -- Yes --> GUEST[Explore as Guest]
  BROWSE -- No --> REGTYPE{Registration Method?}

  REGTYPE -- Email --> EMAIL[Enter Email & Password]
  REGTYPE -- Phone --> PHONE[Enter Phone & Password]
  REGTYPE -- Social --> SOCIAL[OAuth Provider]

  EMAIL --> VERIFY1[Send Email Verification]
  PHONE --> VERIFY2[Send SMS OTP]
  SOCIAL --> OAUTH[External Auth]

  VERIFY1 --> CONFIRM1{Email Confirmed?}
  VERIFY2 --> CONFIRM2{OTP Verified?}
  OAUTH --> CONFIRM3{OAuth Success?}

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
  GUESTSHOP --> GUESTCHECK{Try to Checkout?}
  GUESTCHECK -- Yes --> PROMPT[Prompt: Register or Guest Checkout]
  PROMPT --> REGTYPE
```

---

## 3. Checkout & Payment Flow

```mermaid
flowchart TD
  START([Cart Checkout])
  START --> VALIDCART{Cart Items Valid?}
  VALIDCART -- No --> INVALID[Show Unavailable Items]
  INVALID --> REMOVE{Remove or Wait?}
  REMOVE -- Remove --> UPDATE[Update Cart]
  REMOVE -- Wait --> NOTIFY1[Notify When Available]
  UPDATE --> START

  VALIDCART -- Yes --> LOGIN{Logged In?}
  LOGIN -- No --> LOGINPROMPT[Prompt Login/Guest Checkout]
  LOGIN -- Yes --> ADDRESS

  LOGINPROMPT --> GUESTCHECK[Guest Checkout]
  LOGINPROMPT --> LOGINPAGE[Login Page]
  LOGINPAGE --> ADDRESS

  ADDRESS[Enter/Select Shipping Address]
  ADDRESS --> VALIDATEADDR{Address Valid?}
  VALIDATEADDR -- No --> FIXADDR[Suggest Corrections]
  FIXADDR --> ADDRESS

  VALIDATEADDR -- Yes --> SHIPPING[Select Shipping Method]
  SHIPPING --> CALCSHIP[Calculate Shipping Cost]
  CALCSHIP --> PAYMENT[Select Payment Method]

  PAYMENT --> PAYTYPE{Payment Type?}
  PAYTYPE -- Card --> STRIPE[Stripe Payment Form]
  PAYTYPE -- PayPal --> PAYPAL[PayPal Redirect]
  PAYTYPE -- COD --> CODVERIFY{Phone Verified?}

  CODVERIFY -- No --> VERIFYPHONE[Verify Phone Number]
  CODVERIFY -- Yes --> CODCHECK{Within COD Limit?}
  VERIFYPHONE --> CODCHECK

  CODCHECK -- No --> PAYTYPE
  CODCHECK -- Yes --> REVIEW

  STRIPE --> PROCESS1[Process Payment]
  PAYPAL --> PROCESS2[Process Payment]

  PROCESS1 --> PAYSUCCESS{Payment Success?}
  PROCESS2 --> PAYSUCCESS

  PAYSUCCESS -- No --> PAYFAIL[Payment Failed]
  PAYFAIL --> RETRY{Retry or Change Method?}
  RETRY -- Retry --> PAYMENT
  RETRY -- Change --> PAYTYPE
  RETRY -- Cancel --> CANCEL[Cancel Order]

  PAYSUCCESS -- Yes --> REVIEW[Order Review & Confirm]
  REVIEW --> CONFIRM[Place Order]
  CONFIRM --> SUCCESS[Order Confirmation]
  SUCCESS --> EMAIL[Send Confirmation Email]
  SUCCESS --> TRACKING[Provide Tracking Page]
```

---

## 4. Artisan Onboarding & Verification

```mermaid
flowchart TD
  START((Artisan Applicant))
  START --> INTEREST[View Artisan Program]
  INTEREST --> APPLY{Apply to Join?}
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
  ADMIN --> DECISION{Approval Decision?}

  DECISION -- Rejected --> REJECT[Rejection Notice]
  REJECT --> REASON[Provide Detailed Reasons]
  REASON --> RESUBMIT{Allow Resubmission?}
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
```

---

## 5. Product Creation & Publishing

```mermaid
flowchart TD
  START([Artisan: Create Product])
  START --> VERIFIED{Artisan Verified?}
  VERIFIED -- No --> BLOCK[Block Product Creation]
  BLOCK --> PROMPT[Prompt: Complete Verification]
  PROMPT --> VERIFY([Go to Verification])

  VERIFIED -- Yes --> TEMPLATE{Product Type?}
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
  MEDIA --> IMGCHECK{Images Meet Quality?}
  IMGCHECK -- No --> GUIDELINES[Show Quality Guidelines]
  GUIDELINES --> MEDIA

  IMGCHECK -- Yes --> STORY[Product Story Optional]
  STORY --> TAGS[Add Tags & Keywords]
  TAGS --> CATEGORY[Select Category]
  CATEGORY --> SHIPPING[Shipping Settings]
  SHIPPING --> PREVIEW[Preview Listing]
  PREVIEW --> COMPLETE{All Required Fields?}

  COMPLETE -- No --> ERRORS[Highlight Missing Fields]
  ERRORS --> DETAILS

  COMPLETE -- Yes --> SAVE[Save as Draft]
  SAVE --> SUBMITMOD{Submit for Moderation?}

  SUBMITMOD -- Later --> DRAFT[Keep as Draft]
  SUBMITMOD -- Yes --> MODQUEUE[Submit to Moderation]

  MODQUEUE --> ADMINREV([Admin Reviews])
  ADMINREV --> MODDEC{Moderation Decision?}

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
```

---

## 6. Payment Failure Recovery

```mermaid
flowchart TD
  START([Payment Failed])
  START --> REASON{Failure Reason?}

  REASON -- Insufficient Funds --> NOTIFY1[Notify Customer]
  REASON -- Card Declined --> NOTIFY2[Notify Customer]
  REASON -- Network Error --> RETRY1[Auto Retry]
  REASON -- Gateway Down --> QUEUE1[Queue for Later]
  REASON -- Fraud Flag --> HOLD[Hold Order for Review]

  NOTIFY1 --> SUGGEST1[Suggest Alternative Payment]
  NOTIFY2 --> SUGGEST2[Suggest Different Card]

  SUGGEST1 --> OFFER{Customer Responds?}
  SUGGEST2 --> OFFER

  RETRY1 --> ATTEMPTCOUNT{Retry Count?}
  ATTEMPTCOUNT -- < 3 --> WAIT[Wait 5 Minutes]
  ATTEMPTCOUNT -- >= 3 --> NOTIFY3[Notify Customer]
  WAIT --> RETRY1
  NOTIFY3 --> OFFER

  QUEUE1 --> MONITOR[Monitor Gateway Status]
  MONITOR --> GATEWAYUP{Gateway Restored?}
  GATEWAYUP -- Yes --> PROCESS[Process Payment]
  GATEWAYUP -- No --> TIMEOUT{Timeout Exceeded?}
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
  PROCESS --> SUCCESS{Payment Success?}
  SUCCESS -- No --> START
  SUCCESS -- Yes --> PROCEED[Proceed to Fulfillment]

  CANCEL --> RELEASEINV[Release Inventory]
  RELEASEINV --> NOTIFYCANCEL[Notify Customer]
  NOTIFYCANCEL --> END([Order Cancelled])

  BLOCK --> NOTIFYBLOCK[Notify Customer]
  NOTIFYBLOCK --> END

  PROCEED --> SUCCESS_END([Order Confirmed])
```

---

## Usage Guidelines

**For UX/UI Designers**: Map journeys to wireframes, identify friction points, design error recovery paths, provide contextual help.

**For Developers**: Map decision nodes to conditionals/state machines, use route guards, log decision paths, handle edge cases explicitly.

**For QA**: Test happy paths, alternate paths, edge cases, error recovery, state persistence.

**For Product Managers**: Identify longest paths, monitor conversion rates, A/B test flows, gather feedback, prioritize improvements.

---

**Document Version**: 1.0 | **Last Updated**: November 2025 | **Next Review**: February 2026

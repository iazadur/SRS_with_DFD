# Data Flow Diagrams (DFD): Local Handicrafts E-commerce Platform

---

### **Document Information**

- **Document Title**: Data Flow Diagrams
- **Version**: 1.0
- **Date**: November 2025
- **Purpose**: Visual representation of data flows, processes, and storage
- **Related Documents**: [SRS_Documents.md](./SRS_Documents.md), [Decision_Tree.md](./Decision_Tree.md)

---

## 1. Context Level (Level 0)

Shows the platform as a single process interacting with external entities and data stores.

```mermaid
flowchart TB
  CUST[👤 Customer]
  ART[🎨 Artisan]
  ADMIN[👨‍💼 Admin/Moderator]
  PG[💳 Payment Gateway]
  SHIP[📦 Shipping Carrier]
  EMAIL[✉️ Email/SMS Service]
  SEARCH[🔍 Search Engine]
  STORAGE[☁️ File Storage]
  ANALYTICS[📊 Analytics Platform]

  PLATFORM((🏪 Local Handicrafts<br/>E-commerce Platform))

  DB[(🗄️ Operational<br/>Database)]
  CACHE[(⚡ Cache &<br/>Queue Layer)]

  CUST <--> PLATFORM
  ART <--> PLATFORM
  ADMIN <--> PLATFORM
  PLATFORM <--> PG
  PLATFORM <--> SHIP
  PLATFORM --> EMAIL
  PLATFORM <--> SEARCH
  PLATFORM <--> STORAGE
  PLATFORM --> ANALYTICS

  PLATFORM <--> DB
  PLATFORM <--> CACHE
```

---

## 2. Level 1 - Major Subsystems

### 2.1 User Management & Authentication

```mermaid
flowchart LR
  CUST[Customer]
  ART[Artisan]
  ADMIN[Admin]
  EMAIL[Email/SMS]

  REG[1.1 User Registration]
  AUTH[1.2 Authentication & JWT]
  VERIFY[1.3 Artisan Verification]
  PROFILE[1.4 Profile Management]

  USERS[(D1: Users & Profiles)]
  DOCS[(D2: KYC Documents)]
  LOGS[(D3: Security Logs)]

  CUST --> REG
  ART --> REG
  REG --> USERS
  REG --> AUTH
  REG --> EMAIL

  CUST --> AUTH
  ART --> AUTH
  AUTH <--> USERS
  AUTH --> LOGS

  ART --> VERIFY
  VERIFY <--> USERS
  VERIFY --> DOCS
  VERIFY --> EMAIL
  ADMIN <--> VERIFY

  CUST --> PROFILE
  ART --> PROFILE
  PROFILE <--> USERS
```

### 2.2 Product, Search & Discovery

```mermaid
flowchart LR
  ART[Artisan]
  CUST[Customer]
  ADMIN[Admin]
  STORAGE[File Storage]
  SEARCH[Search Engine]

  PROD[2.1 Product Management]
  MOD[2.2 Product Moderation]
  INDEX[2.3 Search Indexing]
  BROWSE[2.4 Browse & Search]

  PRODUCTS[(D4: Products & Categories)]
  MEDIA[(D5: Product Media)]
  SEARCHIDX[(D6: Search Index)]

  ART --> PROD
  PROD <--> PRODUCTS
  PROD --> STORAGE
  STORAGE --> MEDIA
  PROD --> MOD

  ADMIN <--> MOD
  MOD <--> PRODUCTS
  MOD --> INDEX

  INDEX --> SEARCH
  SEARCH <--> SEARCHIDX

  CUST --> BROWSE
  BROWSE <--> SEARCHIDX
  BROWSE <--> PRODUCTS
```

### 2.3 Cart, Orders & Shipping

```mermaid
flowchart LR
  CUST[Customer]
  ART[Artisan]
  SHIP[Shipping Carrier]

  CART[3.1 Shopping Cart]
  CHECK[3.2 Checkout & Validation]
  ORDER[3.3 Order Processing]
  FULFILL[3.4 Fulfillment & Tracking]

  CARTDB[(D7: Carts)]
  ORDERS[(D8: Orders)]
  INVENTORY[(D9: Inventory)]

  CUST --> CART
  CART <--> CARTDB
  CART --> CHECK

  CHECK <--> INVENTORY
  CHECK <--> ORDERS
  CHECK --> ORDER

  ORDER <--> ORDERS
  ORDER --> ART
  ORDER --> FULFILL

  FULFILL --> SHIP
  SHIP --> FULFILL
  FULFILL --> ORDERS
  FULFILL --> CUST
```

### 2.4 Payments, Commission & Payouts

```mermaid
flowchart LR
  CUST[Customer]
  ART[Artisan]
  PG[Payment Gateway]

  PAY[4.1 Payment Processing]
  COMM[4.2 Commission Calculation]
  PAYOUT[4.3 Artisan Payouts]
  REFUND[4.4 Refund Processing]

  PAYMENTS[(D10: Payments & Transactions)]
  COMMISSION[(D11: Commission & Earnings)]
  ORDERS[(D8: Orders)]

  CUST --> PAY
  PAY <--> PG
  PAY <--> PAYMENTS
  PAY <--> ORDERS
  PAY --> COMM

  COMM <--> COMMISSION
  COMM <--> ORDERS
  COMM --> PAYOUT

  PAYOUT <--> COMMISSION
  PAYOUT --> PG
  PG --> ART

  CUST --> REFUND
  REFUND <--> PAYMENTS
  REFUND <--> ORDERS
  REFUND --> PG
```

### 2.5 Reviews & Messaging

```mermaid
flowchart LR
  CUST[Customer]
  ART[Artisan]
  ADMIN[Moderator]
  EMAIL[Email/SMS]

  REVIEW[5.1 Review & Rating]
  MSG[5.2 Messaging System]
  MODREV[5.3 Review Moderation]
  NOTIFY[5.4 Notifications]

  REVIEWS[(D12: Reviews & Ratings)]
  MESSAGES[(D13: Messages & Threads)]
  PRODUCTS[(D4: Products)]

  CUST --> REVIEW
  REVIEW <--> REVIEWS
  REVIEW <--> PRODUCTS
  REVIEW --> MODREV

  ADMIN <--> MODREV
  MODREV <--> REVIEWS

  CUST <--> MSG
  ART <--> MSG
  MSG <--> MESSAGES
  MSG --> NOTIFY

  NOTIFY --> EMAIL
  NOTIFY --> CUST
  NOTIFY --> ART
```

### 2.6 Admin, CMS & Analytics

```mermaid
flowchart LR
  ADMIN[Admin]
  ANALYTICS[Analytics Platform]
  STORAGE[File Storage]

  PANEL[6.1 Admin Dashboard]
  CMS[6.2 Content Management]
  REPORT[6.3 Reports & Analytics]
  AUDIT[6.4 Audit Logging]

  CONFIG[(D14: System Config)]
  CONTENT[(D15: CMS Content)]
  AUDITLOG[(D16: Audit Logs)]
  ALLDATA[(All Data Stores)]

  ADMIN <--> PANEL
  PANEL <--> CONFIG
  PANEL <--> AUDIT

  ADMIN <--> CMS
  CMS <--> CONTENT
  CMS --> STORAGE

  ADMIN <--> REPORT
  REPORT <--> ALLDATA
  REPORT --> ANALYTICS

  AUDIT <--> AUDITLOG
```

---

## 3. Level 2 - Detailed Processes

### 3.1 Authentication Flow

```mermaid
flowchart TB
  START([User Login Request])
  START --> INPUT[1.2.1 Validate Input]
  INPUT --> LOOKUP[1.2.2 Lookup User]
  LOOKUP <--> USERDB[(Users DB)]

  LOOKUP --> CHECK{User Found?}
  CHECK -->|No| FAIL1[Log Failed Attempt]
  FAIL1 --> LOCKCHECK{Exceed Attempts?}
  LOCKCHECK -->|Yes| LOCK[1.2.3 Lock Account]
  LOCKCHECK -->|No| END1([Return Error])
  LOCK --> END1

  CHECK -->|Yes| HASH[1.2.4 Verify Password]
  HASH --> PWCHECK{Password Match?}
  PWCHECK -->|No| FAIL1

  PWCHECK -->|Yes| TFA{2FA Enabled?}
  TFA -->|No| ISSUE[1.2.5 Issue JWT]
  TFA -->|Yes| GENOTP[1.2.6 Generate OTP]
  GENOTP --> REDIS[(Redis Cache)]
  GENOTP --> SEND[1.2.7 Send OTP]
  SEND --> EMAIL[Email/SMS Service]
  SEND --> WAIT[1.2.8 Wait for OTP]
  WAIT --> VEROTP{OTP Valid?}
  VEROTP -->|No| FAIL2[Increment Attempts]
  FAIL2 --> OTPCHECK{Max Attempts?}
  OTPCHECK -->|Yes| END1
  OTPCHECK -->|No| WAIT
  VEROTP -->|Yes| ISSUE

  ISSUE --> SESSION[(Session Store)]
  ISSUE --> SECLOG[(Security Logs)]
  ISSUE --> END2([Return JWT & User Data])
```

### 3.2 Artisan Verification Workflow

```mermaid
flowchart TB
  START([Artisan Submits Verification])
  START --> UPLOAD[1.3.1 Upload KYC Documents]
  UPLOAD --> STORAGE[File Storage]
  UPLOAD --> META[1.3.2 Save Document Metadata]
  META <--> USERDB[(Users DB)]
  META --> QUEUE[1.3.3 Queue for Admin Review]
  QUEUE --> REDIS[(Redis Queue)]

  QUEUE --> NOTIFY1[1.3.4 Notify Artisan]
  NOTIFY1 --> EMAIL1[Email Service]

  REDIS --> ADMIN([Admin Reviews])
  ADMIN --> REVIEW[1.3.5 Review Documents]
  REVIEW <--> USERDB
  REVIEW <--> STORAGE

  REVIEW --> DECIDE{Approve?}
  DECIDE -->|Rejected| REJECT[1.3.6 Request Resubmission]
  REJECT --> USERDB
  REJECT --> NOTIFY2[1.3.7 Notify Artisan]
  NOTIFY2 --> EMAIL2[Email Service]
  NOTIFY2 --> END1([Artisan Can Resubmit])

  DECIDE -->|Approved| BADGE[1.3.8 Grant Verification Badge]
  BADGE --> USERDB
  BADGE --> FEATURES[1.3.9 Enable Artisan Features]
  FEATURES --> NOTIFY3[1.3.10 Notify Artisan]
  NOTIFY3 --> EMAIL3[Email Service]
  NOTIFY3 --> END2([Artisan Can List Products])
```

### 3.3 Order Processing & Fulfillment

```mermaid
flowchart TB
  START([Customer Checkouts])
  START --> VALIDCART[3.2.1 Validate Cart Items]
  VALIDCART <--> CARTDB[(Cart DB)]
  VALIDCART <--> INVDB[(Inventory DB)]

  VALIDCART --> AVAIL{All Items Available?}
  AVAIL -->|No| NOTIFY1[Notify Unavailable Items]
  NOTIFY1 --> END1([Update Cart])

  AVAIL -->|Yes| RESERVE[3.2.2 Reserve Inventory]
  RESERVE --> INVDB

  RESERVE --> CALC[3.2.3 Calculate Totals]
  CALC --> SHIPAPI[Shipping API]
  CALC --> TAXDB[(Tax Rules)]

  CALC --> PAYMENT[3.2.4 Initiate Payment]
  PAYMENT --> PG[Payment Gateway]

  PG --> CALLBACK[3.2.5 Payment Callback]
  CALLBACK --> PAYOK{Payment Success?}

  PAYOK -->|No| RELEASE[Release Reservations]
  RELEASE --> INVDB
  RELEASE --> NOTIF2[Notify Payment Failed]
  NOTIF2 --> END1

  PAYOK -->|Yes| CREATE[3.3.1 Create Order Record]
  CREATE --> ORDERDB[(Orders DB)]
  CREATE --> PAYDB[(Payments DB)]

  CREATE --> MULTI{Multiple Artisans?}
  MULTI -->|Yes| SPLIT[3.3.2 Split Order by Artisan]
  MULTI -->|No| SINGLE[3.3.3 Single Artisan Order]

  SPLIT --> TASKS[3.3.4 Create Fulfillment Tasks]
  SINGLE --> TASKS

  TASKS --> ORDERDB
  TASKS --> NOTIFART[Notify Artisans]
  NOTIFART --> EMAIL[Email Service]

  TASKS --> LABEL[3.4.1 Generate Shipping Label]
  LABEL --> SHIPAPI
  LABEL --> SHIP[3.4.2 Ship Package]

  SHIP --> TRACK[3.4.3 Track Shipment]
  TRACK <--> SHIPAPI
  TRACK --> ORDERDB
  TRACK --> NOTIFCUST[Notify Customer]
  NOTIFCUST --> END2([Order Delivered])
```

---

## 4. Data Stores

| Store ID | Name | Technology | Purpose | Key Collections |
|----------|------|------------|---------|----------------|
| D1 | Users & Profiles | MongoDB | User accounts, authentication | users, profiles, sessions |
| D2 | KYC Documents | S3/Cloudinary | Identity verification files | documents, certifications |
| D3 | Security Logs | MongoDB | Auth events, security audits | security_events, login_history |
| D4 | Products & Categories | MongoDB | Product catalog | products, categories, variants |
| D5 | Product Media | S3/Cloudinary | Images, videos | media, galleries |
| D6 | Search Index | Elasticsearch | Fast product/artisan search | products_idx, artisans_idx |
| D7 | Carts | MongoDB/Redis | Shopping cart persistence | carts, wishlist |
| D8 | Orders | MongoDB | Order records | orders, order_items, fulfillment |
| D9 | Inventory | MongoDB | Stock tracking | inventory, stock_movements |
| D10 | Payments | MongoDB | Payment transactions | payments, transactions, refunds |
| D11 | Commission & Earnings | MongoDB | Artisan financials | commissions, payouts, earnings |
| D12 | Reviews & Ratings | MongoDB | Customer feedback | reviews, ratings, votes |
| D13 | Messages | MongoDB | User communications | messages, threads, conversations |
| D14 | System Config | MongoDB | Platform settings | config, settings, features |
| D15 | CMS Content | MongoDB | Blog, stories, content | content, articles, media |
| D16 | Audit Logs | MongoDB | Compliance tracking | audit_trail, admin_actions |

---

## 5. External Integrations

### Integration Architecture

```mermaid
flowchart TB
  subgraph Platform[Local Handicrafts Platform]
    API[API Gateway]
    PAY[Payment Service]
    SHIP[Shipping Service]
    NOTIF[Notification Service]
    SEARCH[Search Service]
    MEDIA[Media Service]
  end

  subgraph Payment[Payment Providers]
    STRIPE[Stripe API]
    PAYPAL[PayPal API]
    LOCAL[Local Gateway]
  end

  subgraph Shipping[Shipping Carriers]
    FEDEX[FedEx API]
    UPS[UPS API]
    USPS[USPS API]
  end

  subgraph Communication[Communications]
    SENDGRID[SendGrid Email]
    TWILIO[Twilio SMS]
  end

  subgraph Infrastructure[Infrastructure Services]
    S3[AWS S3]
    CLOUDINARY[Cloudinary]
    ELASTIC[Elasticsearch]
    CDN[CloudFront CDN]
  end

  API --> PAY
  API --> SHIP
  API --> NOTIF

  PAY <--> STRIPE
  PAY <--> PAYPAL
  PAY <--> LOCAL

  SHIP <--> FEDEX
  SHIP <--> UPS
  SHIP <--> USPS

  NOTIF --> SENDGRID
  NOTIF --> TWILIO

  MEDIA --> S3
  MEDIA --> CLOUDINARY
  SEARCH <--> ELASTIC
  MEDIA --> CDN
```

### Key Integrations

**Payment**: Stripe (primary), PayPal, local gateways - Webhooks for real-time updates

**Shipping**: FedEx, UPS, USPS, DHL - Rate calculation, label generation, tracking

**Communication**: SendGrid/SES (email), Twilio (SMS) - Transactional notifications, 2FA

**Storage**: AWS S3/Cloudinary, CDN - Media storage and delivery

**Search**: Elasticsearch - Product/artisan indexing and search

---

## 6. Security & Compliance

### Security Layers

- **Transport**: TLS 1.3 for all data in transit
- **Authentication**: JWT + 2FA, bcrypt password hashing
- **Authorization**: RBAC with role permissions
- **Input**: Schema validation, sanitization
- **Data at Rest**: AES-256 encryption
- **Secrets**: AWS Secrets Manager
- **Audit**: Centralized logging for compliance

### Compliance

- **PCI DSS**: Tokenization, no card data on backend
- **GDPR**: Data export, deletion, consent management
- **E-commerce**: Consumer protection, return policies
- **Fair Trade**: Transparent compensation, ethical sourcing

---

**Document Version**: 1.0 | **Last Updated**: November 2025 | **Next Review**: February 2026

# Data Flow Diagrams (DFD)

## Local Handicrafts E-commerce Platform

---

### **Document Information**

- **Document Title**: Data Flow Diagrams for Local Handicrafts E-commerce Platform
- **Version**: 1.0
- **Date**: November 2025
- **Purpose**: Visual representation of data flows, processes, and storage across the platform
- **Related Documents**: [SRS_Documents.md](./SRS_Documents.md), [Decision_Tree.md](./Decision_Tree.md), [Decision_Table.md](./Decision_Table.md)

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Context Level (Level 0)](#2-context-level-level-0)
3. [Level 1 - Major Subsystems](#3-level-1---major-subsystems)
4. [Level 2 - Detailed Processes](#4-level-2---detailed-processes)
5. [Data Stores](#5-data-stores)
6. [External Integrations](#6-external-integrations)
7. [Security & Compliance](#7-security--compliance)

---

## 1. Introduction

### 1.1 Purpose

This document provides comprehensive Data Flow Diagrams (DFD) that illustrate how data moves through the Local Handicrafts e-commerce platform. The diagrams span from high-level context (Level 0) through detailed process flows (Level 2), helping developers, architects, and stakeholders understand system interactions.

### 1.2 DFD Notation

**Symbols Used**:

- **Circle/Process**: `[Process Name]` - Represents a transformation or processing activity
- **Rectangle/External Entity**: `[Entity]` - External actors (users, services)
- **Open Rectangle/Data Store**: `[(Store Name)]` - Persistent or cached data
- **Arrow/Data Flow**: `-->` or `<-->` - Direction of data movement

### 1.3 Scope

- **Level 0**: System boundary and external entities
- **Level 1**: Major functional modules (6 subsystems)
- **Level 2**: Detailed process breakdowns for critical flows

---

## 2. Context Level (Level 0)

### 2.1 Overview

The Context Diagram shows the Local Handicrafts Platform as a single process, interacting with external entities and primary data stores.

**Key Insights**:

- **Platform Core** exchanges data with customers, artisans, administrators, payment gateways, shipping carriers, communication services, search engine, media storage, and analytics tools.
- **Primary Stores**: Operational database for persistent entities and cache/queue layer for asynchronous tasks.
- **Data Direction**: Bidirectional interactions for user-facing actors; platform pushes telemetry to analytics and consumes external service callbacks.

### 2.2 Context Diagram

```mermaid
flowchart TB
  %% External Entities
  CUST[👤 Customer]
  ART[🎨 Artisan]
  ADMIN[👨‍💼 Admin/Moderator]
  PG[💳 Payment Gateway]
  SHIP[📦 Shipping Carrier]
  EMAIL[✉️ Email/SMS Service]
  SEARCH[🔍 Search Engine]
  STORAGE[☁️ File Storage]
  ANALYTICS[📊 Analytics Platform]

  %% Central System
  PLATFORM((🏪 Local Handicrafts<br/>E-commerce Platform))

  %% Data Stores
  DB[(🗄️ Operational<br/>Database)]
  CACHE[(⚡ Cache &<br/>Queue Layer)]

  %% Customer Interactions
  CUST -->|Registration, Orders, Reviews| PLATFORM
  PLATFORM -->|Product Catalog, Order Status, Notifications| CUST

  %% Artisan Interactions
  ART -->|Products, Profile, KYC Docs| PLATFORM
  PLATFORM -->|Orders, Analytics, Payouts| ART

  %% Admin Interactions
  ADMIN -->|Verification, Moderation, Config| PLATFORM
  PLATFORM -->|Reports, Audit Logs, Dashboards| ADMIN

  %% External Services
  PLATFORM <-->|Payments, Refunds| PG
  PLATFORM <-->|Labels, Tracking| SHIP
  PLATFORM -->|Notifications| EMAIL
  PLATFORM <-->|Index, Query| SEARCH
  PLATFORM <-->|Upload, Retrieve| STORAGE
  PLATFORM -->|Events, Metrics| ANALYTICS

  %% Data Stores
  PLATFORM <-->|CRUD Operations| DB
  PLATFORM <-->|Sessions, Jobs| CACHE

  style PLATFORM fill:#4CAF50,stroke:#2E7D32,stroke-width:3px,color:#fff
  style DB fill:#2196F3,stroke:#1565C0,stroke-width:2px,color:#fff
  style CACHE fill:#FF9800,stroke:#E65100,stroke-width:2px,color:#fff
```

### 2.3 Key Data Flows

| Flow | From     | To              | Data Type           | Purpose                |
| ---- | -------- | --------------- | ------------------- | ---------------------- |
| F1   | Customer | Platform        | Registration Info   | New account creation   |
| F2   | Platform | Customer        | Product Catalog     | Browse and search      |
| F3   | Customer | Platform        | Order Details       | Purchase request       |
| F4   | Platform | Payment Gateway | Payment Info        | Transaction processing |
| F5   | Artisan  | Platform        | KYC Documents       | Identity verification  |
| F6   | Platform | Artisan         | Order Notifications | New order alerts       |
| F7   | Admin    | Platform        | Approval Decisions  | Moderation actions     |
| F8   | Platform | Email/SMS       | Notifications       | User communication     |
| F9   | Platform | Search Engine   | Product Data        | Index updates          |
| F10  | Platform | Analytics       | Usage Metrics       | Business intelligence  |

---

## 3. Level 1 - Major Subsystems

### 3.1 Overview

Level 1 decomposes the platform into six major functional modules, each handling specific domain responsibilities.

**Subsystems**:

1. User Management & Authentication
2. Product, Search & Discovery
3. Cart, Orders & Shipping
4. Payments, Commission & Payouts
5. Reviews & Messaging
6. Admin, CMS & Analytics

### 3.2 User Management & Authentication

**Responsibilities**:

- Registration, login, and verification processes manage users, profiles, and security events
- Two-factor authentication and KYC use email/SMS services and secure document storage
- Role-based access control and session management

```mermaid
flowchart LR
  %% External Entities
  CUST[Customer]
  ART[Artisan]
  ADMIN[Admin]
  EMAIL[Email/SMS]

  %% Processes
  REG[1.1<br/>User<br/>Registration]
  AUTH[1.2<br/>Authentication<br/>& JWT]
  VERIFY[1.3<br/>Artisan<br/>Verification]
  PROFILE[1.4<br/>Profile<br/>Management]

  %% Data Stores
  USERS[(D1: Users<br/>& Profiles)]
  DOCS[(D2: KYC<br/>Documents)]
  LOGS[(D3: Security<br/>Logs)]

  %% Flows
  CUST --> REG
  ART --> REG
  REG --> USERS
  REG --> AUTH
  REG --> EMAIL

  CUST --> AUTH
  ART --> AUTH
  AUTH <--> USERS
  AUTH --> LOGS
  AUTH --> CUST
  AUTH --> ART

  ART --> VERIFY
  VERIFY <--> USERS
  VERIFY --> DOCS
  VERIFY --> EMAIL
  ADMIN <--> VERIFY

  CUST --> PROFILE
  ART --> PROFILE
  PROFILE <--> USERS
```

### 3.3 Product, Search & Discovery

**Responsibilities**:

- Artisans perform CRUD operations on products and media, triggering moderation and indexing pipelines
- Customers query Elasticsearch-backed search indices enriched by moderation-approved content
- Category management and product approval workflows

```mermaid
flowchart LR
  %% External Entities
  ART[Artisan]
  CUST[Customer]
  ADMIN[Admin]
  STORAGE[File Storage]
  SEARCH[Search Engine]

  %% Processes
  PROD[2.1<br/>Product<br/>Management]
  MOD[2.2<br/>Product<br/>Moderation]
  INDEX[2.3<br/>Search<br/>Indexing]
  BROWSE[2.4<br/>Browse &<br/>Search]

  %% Data Stores
  PRODUCTS[(D4: Products<br/>& Categories)]
  MEDIA[(D5: Product<br/>Media)]
  SEARCHIDX[(D6: Search<br/>Index)]

  %% Flows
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
  BROWSE --> CUST
```

### 3.4 Cart, Orders & Shipping

**Responsibilities**:

- Persistent carts live in MongoDB/Redis; checkout validates inventory and calculates totals
- Orders interface with shipping carriers for label generation and tracking updates
- Multi-artisan order coordination

```mermaid
flowchart LR
  %% External Entities
  CUST[Customer]
  ART[Artisan]
  SHIP[Shipping<br/>Carrier]

  %% Processes
  CART[3.1<br/>Shopping<br/>Cart]
  CHECK[3.2<br/>Checkout &<br/>Validation]
  ORDER[3.3<br/>Order<br/>Processing]
  FULFILL[3.4<br/>Fulfillment &<br/>Tracking]

  %% Data Stores
  CARTDB[(D7: Carts)]
  ORDERS[(D8: Orders)]
  INVENTORY[(D9: Inventory)]

  %% Flows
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

### 3.5 Payments, Commission & Payouts

**Responsibilities**:

- Checkout interacts with payment gateways; callbacks update order and payment collections
- Commission calculation and payout scheduling manage artisan earnings and compliance logs
- Refund and dispute management

```mermaid
flowchart LR
  %% External Entities
  CUST[Customer]
  ART[Artisan]
  PG[Payment<br/>Gateway]

  %% Processes
  PAY[4.1<br/>Payment<br/>Processing]
  COMM[4.2<br/>Commission<br/>Calculation]
  PAYOUT[4.3<br/>Artisan<br/>Payouts]
  REFUND[4.4<br/>Refund<br/>Processing]

  %% Data Stores
  PAYMENTS[(D10: Payments<br/>& Transactions)]
  COMMISSION[(D11: Commission<br/>& Earnings)]
  ORDERS[(D8: Orders)]

  %% Flows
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

### 3.6 Reviews & Messaging

**Responsibilities**:

- Customers and artisans exchange messages tied to orders; moderation enforces content policies
- Review submissions feed analytics and storefront reputation metrics
- Rating and feedback management

```mermaid
flowchart LR
  %% External Entities
  CUST[Customer]
  ART[Artisan]
  ADMIN[Moderator]
  EMAIL[Email/SMS]

  %% Processes
  REVIEW[5.1<br/>Review &<br/>Rating]
  MSG[5.2<br/>Messaging<br/>System]
  MODREV[5.3<br/>Review<br/>Moderation]
  NOTIFY[5.4<br/>Notifications]

  %% Data Stores
  REVIEWS[(D12: Reviews<br/>& Ratings)]
  MESSAGES[(D13: Messages<br/>& Threads)]
  PRODUCTS[(D4: Products)]

  %% Flows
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

### 3.7 Admin, CMS & Analytics

**Responsibilities**:

- Admin panel surfaces configuration, audit trails, and content workflows
- CMS assets stored in media services; analytics pipelines export operational KPIs
- System monitoring and reporting

```mermaid
flowchart LR
  %% External Entities
  ADMIN[Admin]
  ANALYTICS[Analytics<br/>Platform]
  STORAGE[File Storage]

  %% Processes
  PANEL[6.1<br/>Admin<br/>Dashboard]
  CMS[6.2<br/>Content<br/>Management]
  REPORT[6.3<br/>Reports &<br/>Analytics]
  AUDIT[6.4<br/>Audit<br/>Logging]

  %% Data Stores
  CONFIG[(D14: System<br/>Config)]
  CONTENT[(D15: CMS<br/>Content)]
  AUDITLOG[(D16: Audit<br/>Logs)]
  ALLDATA[(All Data<br/>Stores)]

  %% Flows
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

## 4. Level 2 - Detailed Processes

### 4.1 Authentication Flow (Process 1.2)

**Detailed breakdown of login, JWT issuance, and 2FA challenge.**

```mermaid
flowchart TB
  START([User Login Request])

  START --> INPUT[1.2.1<br/>Validate Input<br/>Format]
  INPUT --> LOOKUP[1.2.2<br/>Lookup User<br/>Credentials]

  LOOKUP <--> USERDB[(Users DB)]

  LOOKUP --> CHECK{User<br/>Found?}
  CHECK -->|No| FAIL1[Log Failed Attempt]
  FAIL1 --> LOCKCHECK{Exceed<br/>Attempts?}
  LOCKCHECK -->|Yes| LOCK[1.2.3<br/>Lock Account]
  LOCKCHECK -->|No| END1([Return Error])
  LOCK --> END1

  CHECK -->|Yes| HASH[1.2.4<br/>Verify Password<br/>Hash]
  HASH --> PWCHECK{Password<br/>Match?}
  PWCHECK -->|No| FAIL1

  PWCHECK -->|Yes| TFA{2FA<br/>Enabled?}

  TFA -->|No| ISSUE[1.2.5<br/>Issue JWT &<br/>Refresh Token]

  TFA -->|Yes| GENOTP[1.2.6<br/>Generate OTP]
  GENOTP --> REDIS[(Redis Cache)]
  GENOTP --> SEND[1.2.7<br/>Send OTP]
  SEND --> EMAIL[Email/SMS Service]
  SEND --> WAIT[1.2.8<br/>Wait for OTP<br/>Verification]

  WAIT --> VEROTP{OTP<br/>Valid?}
  VEROTP -->|No| FAIL2[Increment<br/>OTP Attempts]
  FAIL2 --> OTPCHECK{Max<br/>Attempts?}
  OTPCHECK -->|Yes| END1
  OTPCHECK -->|No| WAIT

  VEROTP -->|Yes| ISSUE

  ISSUE --> SESSION[(Session Store)]
  ISSUE --> SECLOG[(Security Logs)]
  ISSUE --> END2([Return JWT<br/>& User Data])

  style START fill:#4CAF50,stroke:#2E7D32,color:#fff
  style END1 fill:#F44336,stroke:#C62828,color:#fff
  style END2 fill:#4CAF50,stroke:#2E7D32,color:#fff
```

### 4.2 Artisan Verification Workflow (Process 1.3)

**KYC document submission, admin review, and approval process.**

```mermaid
flowchart TB
  START([Artisan Submits<br/>Verification])

  START --> UPLOAD[1.3.1<br/>Upload KYC<br/>Documents]
  UPLOAD --> STORAGE[File Storage<br/>S3/Cloudinary]
  UPLOAD --> META[1.3.2<br/>Save Document<br/>Metadata]

  META <--> USERDB[(Users DB)]
  META --> QUEUE[1.3.3<br/>Queue for<br/>Admin Review]
  QUEUE --> REDIS[(Redis Queue)]

  QUEUE --> NOTIFY1[1.3.4<br/>Notify Artisan<br/>Submitted]
  NOTIFY1 --> EMAIL1[Email Service]

  REDIS --> ADMIN([Admin Reviews])
  ADMIN --> REVIEW[1.3.5<br/>Review Documents<br/>& Portfolio]

  REVIEW <--> USERDB
  REVIEW <--> STORAGE

  REVIEW --> DECIDE{Approve?}

  DECIDE -->|Rejected| REJECT[1.3.6<br/>Request<br/>Resubmission]
  REJECT --> USERDB
  REJECT --> NOTIFY2[1.3.7<br/>Notify Artisan<br/>Rejected]
  NOTIFY2 --> EMAIL2[Email Service]
  NOTIFY2 --> END1([Artisan Can<br/>Resubmit])

  DECIDE -->|Approved| BADGE[1.3.8<br/>Grant Verification<br/>Badge]
  BADGE --> USERDB
  BADGE --> FEATURES[1.3.9<br/>Enable Artisan<br/>Features]
  FEATURES --> NOTIFY3[1.3.10<br/>Notify Artisan<br/>Approved]
  NOTIFY3 --> EMAIL3[Email Service]
  NOTIFY3 --> END2([Artisan Can<br/>List Products])

  style START fill:#4CAF50,stroke:#2E7D32,color:#fff
  style END1 fill:#FF9800,stroke:#E65100,color:#fff
  style END2 fill:#4CAF50,stroke:#2E7D32,color:#fff
```

### 4.3 Product Publication Flow (Process 2.1 & 2.2)

**Product creation, moderation, and search indexing.**

```mermaid
flowchart TB
  START([Artisan Creates<br/>Product])

  START --> VERIFY{Artisan<br/>Verified?}
  VERIFY -->|No| BLOCK[Block Submission]
  BLOCK --> END1([Request<br/>Verification])

  VERIFY -->|Yes| FORM[2.1.1<br/>Fill Product<br/>Details]
  FORM --> MEDIA[2.1.2<br/>Upload Images<br/>& Media]

  MEDIA --> STORAGE[File Storage]
  MEDIA --> VALIDATE[2.1.3<br/>Validate<br/>Completeness]

  VALIDATE --> COMPLETE{All Required<br/>Fields?}
  COMPLETE -->|No| ERRORS[Show Validation<br/>Errors]
  ERRORS --> FORM

  COMPLETE -->|Yes| QUALITY[2.1.4<br/>Check Media<br/>Quality]
  QUALITY --> QUALOK{Meets<br/>Standards?}
  QUALOK -->|No| REQUAL[Request Better<br/>Images]
  REQUAL --> MEDIA

  QUALOK -->|Yes| SAVE[2.1.5<br/>Save Product<br/>Draft]
  SAVE --> PRODDB[(Products DB)]
  SAVE --> MODQUEUE[2.2.1<br/>Add to<br/>Moderation Queue]

  MODQUEUE --> REDIS[(Redis Queue)]
  MODQUEUE --> NOTIF1[Notify Admin]
  NOTIF1 --> EMAIL[Email Service]

  REDIS --> ADMIN([Admin Moderator])
  ADMIN --> MOD[2.2.2<br/>Review Product<br/>Content]

  MOD <--> PRODDB
  MOD <--> STORAGE

  MOD --> MODDEC{Approve?}

  MODDEC -->|Rejected| REJ[2.2.3<br/>Reject with<br/>Notes]
  REJ --> PRODDB
  REJ --> NOTIF2[Notify Artisan<br/>Rejected]
  NOTIF2 --> END1

  MODDEC -->|Approved| APPROVE[2.2.4<br/>Approve & Publish]
  APPROVE --> PRODDB
  APPROVE --> INDEX[2.3.1<br/>Index in<br/>Search Engine]

  INDEX --> ELASTIC[Elasticsearch]
  INDEX --> NOTIF3[Notify Artisan<br/>Published]
  NOTIF3 --> END2([Product Live<br/>on Platform])

  style START fill:#4CAF50,stroke:#2E7D32,color:#fff
  style END1 fill:#F44336,stroke:#C62828,color:#fff
  style END2 fill:#4CAF50,stroke:#2E7D32,color:#fff
```

### 4.4 Order Processing & Fulfillment (Process 3.2 & 3.3)

**Complete order flow from checkout to shipment tracking.**

```mermaid
flowchart TB
  START([Customer<br/>Checkouts])

  START --> VALIDCART[3.2.1<br/>Validate Cart<br/>Items]
  VALIDCART <--> CARTDB[(Cart DB)]
  VALIDCART <--> INVDB[(Inventory DB)]

  VALIDCART --> AVAIL{All Items<br/>Available?}
  AVAIL -->|No| NOTIFY1[Notify Unavailable<br/>Items]
  NOTIFY1 --> END1([Update Cart])

  AVAIL -->|Yes| RESERVE[3.2.2<br/>Reserve<br/>Inventory]
  RESERVE --> INVDB

  RESERVE --> CALC[3.2.3<br/>Calculate Totals<br/>Tax & Shipping]
  CALC --> SHIPAPI[Shipping API]
  CALC --> TAXDB[(Tax Rules)]

  CALC --> PAYMENT[3.2.4<br/>Initiate<br/>Payment]
  PAYMENT --> PG[Payment Gateway]

  PG --> CALLBACK[3.2.5<br/>Payment<br/>Callback]
  CALLBACK --> PAYOK{Payment<br/>Success?}

  PAYOK -->|No| RELEASE[Release<br/>Reservations]
  RELEASE --> INVDB
  RELEASE --> NOTIF2[Notify Payment<br/>Failed]
  NOTIF2 --> END1

  PAYOK -->|Yes| CREATE[3.3.1<br/>Create Order<br/>Record]
  CREATE --> ORDERDB[(Orders DB)]
  CREATE --> PAYDB[(Payments DB)]

  CREATE --> MULTI{Multiple<br/>Artisans?}

  MULTI -->|Yes| SPLIT[3.3.2<br/>Split Order by<br/>Artisan]
  MULTI -->|No| SINGLE[3.3.3<br/>Single Artisan<br/>Order]

  SPLIT --> TASKS[3.3.4<br/>Create Fulfillment<br/>Tasks]
  SINGLE --> TASKS

  TASKS --> ORDERDB
  TASKS --> NOTIFART[Notify Artisans<br/>New Orders]
  NOTIFART --> EMAIL[Email Service]

  TASKS --> LABEL[3.4.1<br/>Generate<br/>Shipping Label]
  LABEL --> SHIPAPI
  LABEL --> SHIP[3.4.2<br/>Ship Package]

  SHIP --> TRACK[3.4.3<br/>Track<br/>Shipment]
  TRACK <--> SHIPAPI
  TRACK --> ORDERDB
  TRACK --> NOTIFCUST[Notify Customer<br/>Updates]
  NOTIFCUST --> END2([Order<br/>Delivered])

  style START fill:#4CAF50,stroke:#2E7D32,color:#fff
  style END1 fill:#F44336,stroke:#C62828,color:#fff
  style END2 fill:#4CAF50,stroke:#2E7D32,color:#fff
```

### 4.5 Commission & Payout Processing (Process 4.2 & 4.3)

**Automated commission calculation and scheduled payout flow.**

```mermaid
flowchart TB
  START([Order<br/>Delivered])

  START --> WINDOW[4.2.1<br/>Wait Delivery<br/>Confirmation Window]
  WINDOW --> DISPUTE{Return or<br/>Dispute?}

  DISPUTE -->|Yes| HOLD[Hold Payout]
  HOLD --> RESOLVE([Dispute<br/>Resolution])

  DISPUTE -->|No| CALC[4.2.2<br/>Calculate<br/>Commission]
  CALC <--> ORDERDB[(Orders DB)]
  CALC <--> RATEDB[(Commission<br/>Rates)]

  CALC --> BREAKDOWN[4.2.3<br/>Breakdown<br/>Earnings]
  BREAKDOWN --> COMMDB[(Commission<br/>& Earnings)]

  BREAKDOWN --> SCHEDULE[4.3.1<br/>Check Payout<br/>Schedule]
  SCHEDULE --> READY{Payout<br/>Date?}

  READY -->|No| QUEUE[Add to Next<br/>Batch]
  QUEUE --> COMMDB

  READY -->|Yes| BATCH[4.3.2<br/>Create Payout<br/>Batch]
  BATCH <--> COMMDB
  BATCH --> VALIDATE[4.3.3<br/>Validate Artisan<br/>Bank Details]

  VALIDATE --> VALIDOK{Details<br/>Valid?}
  VALIDOK -->|No| NOTIF1[Notify Artisan<br/>Update Info]
  NOTIF1 --> END1([Payout<br/>Delayed])

  VALIDOK -->|Yes| PROCESS[4.3.4<br/>Process<br/>Payout]
  PROCESS --> PG[Payment Gateway]

  PG --> CALLBACK[4.3.5<br/>Payout<br/>Callback]
  CALLBACK --> SUCCESS{Transfer<br/>Success?}

  SUCCESS -->|No| RETRY[4.3.6<br/>Retry or<br/>Flag Issue]
  RETRY --> NOTIF2[Notify Support<br/>Team]
  NOTIF2 --> END1

  SUCCESS -->|Yes| RECORD[4.3.7<br/>Record Payout<br/>Transaction]
  RECORD --> COMMDB
  RECORD --> AUDITDB[(Audit Logs)]
  RECORD --> NOTIF3[Notify Artisan<br/>Payout Sent]
  NOTIF3 --> EMAIL[Email Service]
  NOTIF3 --> END2([Payout<br/>Complete])

  style START fill:#4CAF50,stroke:#2E7D32,color:#fff
  style END1 fill:#FF9800,stroke:#E65100,color:#fff
  style END2 fill:#4CAF50,stroke:#2E7D32,color:#fff
```

---

## 5. Data Stores

### 5.1 Primary Data Stores

| Store ID | Name                  | Technology    | Purpose                       | Key Collections/Tables           |
| -------- | --------------------- | ------------- | ----------------------------- | -------------------------------- |
| D1       | Users & Profiles      | MongoDB       | User accounts, authentication | users, profiles, sessions        |
| D2       | KYC Documents         | S3/Cloudinary | Identity verification files   | documents, certifications        |
| D3       | Security Logs         | MongoDB       | Auth events, security audits  | security_events, login_history   |
| D4       | Products & Categories | MongoDB       | Product catalog               | products, categories, variants   |
| D5       | Product Media         | S3/Cloudinary | Images, videos                | media, galleries                 |
| D6       | Search Index          | Elasticsearch | Fast product/artisan search   | products_idx, artisans_idx       |
| D7       | Carts                 | MongoDB/Redis | Shopping cart persistence     | carts, wishlist                  |
| D8       | Orders                | MongoDB       | Order records                 | orders, order_items, fulfillment |
| D9       | Inventory             | MongoDB       | Stock tracking                | inventory, stock_movements       |
| D10      | Payments              | MongoDB       | Payment transactions          | payments, transactions, refunds  |
| D11      | Commission & Earnings | MongoDB       | Artisan financials            | commissions, payouts, earnings   |
| D12      | Reviews & Ratings     | MongoDB       | Customer feedback             | reviews, ratings, votes          |
| D13      | Messages              | MongoDB       | User communications           | messages, threads, conversations |
| D14      | System Config         | MongoDB       | Platform settings             | config, settings, features       |
| D15      | CMS Content           | MongoDB       | Blog, stories, content        | content, articles, media         |
| D16      | Audit Logs            | MongoDB       | Compliance tracking           | audit_trail, admin_actions       |

### 5.2 Data Store Relationships

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ PRODUCTS : creates
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ MESSAGES : sends
    USERS ||--o{ KYC_DOCS : submits

    PRODUCTS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ REVIEWS : receives
    PRODUCTS ||--o{ INVENTORY : tracks
    PRODUCTS }o--|| CATEGORIES : belongs_to
    PRODUCTS ||--o{ MEDIA : has

    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDERS ||--|| PAYMENTS : has
    ORDERS ||--o{ FULFILLMENT : generates
    ORDERS ||--o{ COMMISSIONS : creates

    PAYMENTS ||--o{ REFUNDS : may_have
    COMMISSIONS ||--o{ PAYOUTS : aggregated_into

    USERS ||--o{ CARTS : owns
    CARTS ||--o{ CART_ITEMS : contains

    PRODUCTS ||--|| SEARCH_INDEX : indexed_as
    USERS ||--|| SEARCH_INDEX : indexed_as
```

### 5.3 Cache & Queue Strategy

| Store            | Type       | Purpose                 | TTL/Retention   |
| ---------------- | ---------- | ----------------------- | --------------- |
| Session Store    | Redis      | JWT sessions, blacklist | 24 hours        |
| Rate Limiting    | Redis      | API throttling          | 1 hour          |
| OTP Cache        | Redis      | 2FA codes               | 10 minutes      |
| Product Cache    | Redis      | Hot products            | 1 hour          |
| Search Cache     | Redis      | Popular queries         | 30 minutes      |
| Job Queues       | Redis/Bull | Async processing        | Until processed |
| Email Queue      | Redis/Bull | Notification dispatch   | Until sent      |
| Analytics Buffer | Redis      | Event batching          | 5 minutes       |

---

## 6. External Integrations

### 6.1 Integration Architecture

```mermaid
flowchart TB
  subgraph Platform[Local Handicrafts Platform]
    API[API Gateway]
    AUTH[Auth Service]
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
    DHL[DHL API]
  end

  subgraph Communication[Communications]
    SENDGRID[SendGrid Email]
    TWILIO[Twilio SMS]
    FCM[Firebase Push]
  end

  subgraph Infrastructure[Infrastructure Services]
    S3[AWS S3]
    CLOUDINARY[Cloudinary]
    ELASTIC[Elasticsearch]
    CDN[CloudFront CDN]
  end

  subgraph Analytics[Analytics & Monitoring]
    GA[Google Analytics]
    MIXPANEL[Mixpanel]
    SENTRY[Sentry]
    DATADOG[Datadog]
  end

  API --> AUTH
  API --> PAY
  API --> SHIP
  API --> NOTIF

  PAY <--> STRIPE
  PAY <--> PAYPAL
  PAY <--> LOCAL

  SHIP <--> FEDEX
  SHIP <--> UPS
  SHIP <--> USPS
  SHIP <--> DHL

  NOTIF --> SENDGRID
  NOTIF --> TWILIO
  NOTIF --> FCM

  MEDIA --> S3
  MEDIA --> CLOUDINARY
  SEARCH <--> ELASTIC
  MEDIA --> CDN

  API --> GA
  API --> MIXPANEL
  API --> SENTRY
  API --> DATADOG

  style Platform fill:#4CAF50,stroke:#2E7D32,stroke-width:2px
  style Payment fill:#2196F3,stroke:#1565C0,stroke-width:2px
  style Shipping fill:#FF9800,stroke:#E65100,stroke-width:2px
  style Communication fill:#9C27B0,stroke:#6A1B9A,stroke-width:2px
  style Infrastructure fill:#00BCD4,stroke:#00838F,stroke-width:2px
  style Analytics fill:#FF5722,stroke:#D84315,stroke-width:2px
```

### 6.2 Integration Details

#### 6.2.1 Payment Integrations

| Provider      | Purpose                 | Data Flow                       | Webhooks                                      |
| ------------- | ----------------------- | ------------------------------- | --------------------------------------------- |
| Stripe        | Primary payment gateway | Checkout → Stripe → Callback    | payment_intent.succeeded, refund.created      |
| PayPal        | Alternative payment     | Checkout → PayPal → Callback    | PAYMENT.SALE.COMPLETED, PAYMENT.SALE.REFUNDED |
| Local Gateway | Regional payments       | Checkout → Local API → Callback | transaction.success, transaction.failed       |

**Key Operations**:

- Payment authorization and capture
- Refund processing
- Subscription billing (future)
- Payout transfers to artisans
- Webhook validation and security

#### 6.2.2 Shipping Integrations

| Carrier | Purpose           | Data Flow                        | Features                 |
| ------- | ----------------- | -------------------------------- | ------------------------ |
| FedEx   | Express shipping  | Generate Label → Track → Updates | Domestic & International |
| UPS     | Standard shipping | Generate Label → Track → Updates | Domestic & International |
| USPS    | Economy shipping  | Generate Label → Track → Updates | Domestic primarily       |
| DHL     | International     | Generate Label → Track → Updates | International focus      |

**Key Operations**:

- Rate calculation
- Label generation
- Tracking number retrieval
- Real-time tracking updates
- Delivery confirmation

#### 6.2.3 Communication Services

| Service  | Purpose             | Trigger Events                       | Rate Limits  |
| -------- | ------------------- | ------------------------------------ | ------------ |
| SendGrid | Transactional email | Order, Payment, Payout, Verification | 100k/day     |
| Twilio   | SMS notifications   | 2FA, Order Updates, Alerts           | Configurable |
| Firebase | Push notifications  | Real-time updates (mobile app)       | Unlimited    |

**Key Operations**:

- Template management
- Personalization
- Delivery tracking
- Bounce/complaint handling
- Preference management

### 6.3 Data Synchronization Patterns

```mermaid
sequenceDiagram
    participant Platform
    participant External as External Service
    participant Queue as Job Queue
    participant Webhook as Webhook Endpoint

    Note over Platform,External: Synchronous Request-Response
    Platform->>External: API Request (Auth, Data)
    External-->>Platform: Immediate Response
    Platform->>Queue: Queue follow-up tasks

    Note over Platform,External: Asynchronous Webhook
    External->>Webhook: Event Notification
    Webhook->>Queue: Queue processing job
    Queue->>Platform: Process event
    Platform-->>External: Acknowledge (optional)

    Note over Platform,External: Polling Pattern
    loop Every N minutes
        Platform->>External: Check for updates
        External-->>Platform: Return changes
        Platform->>Queue: Queue updates
    end
```

---

## 7. Security & Compliance

### 7.1 Data Security Layers

```mermaid
flowchart TB
    subgraph Client[Client Layer]
        BROWSER[Web Browser]
        MOBILE[Mobile App]
    end

    subgraph Edge[Edge Security]
        WAF[Web Application<br/>Firewall]
        DDOS[DDoS Protection]
        CDN_EDGE[CDN Edge]
    end

    subgraph Gateway[API Gateway Layer]
        RATELIMIT[Rate Limiting]
        AUTHZ[Authorization]
        VALID[Input Validation]
    end

    subgraph Application[Application Layer]
        JWT[JWT Verification]
        RBAC[RBAC Enforcement]
        SANITIZE[Data Sanitization]
        ENCRYPT[Encryption]
    end

    subgraph Data[Data Layer]
        DBENC[Database Encryption<br/>at Rest]
        BACKUP[Encrypted Backups]
        AUDIT[Audit Logging]
    end

    BROWSER --> WAF
    MOBILE --> WAF
    WAF --> DDOS
    DDOS --> CDN_EDGE
    CDN_EDGE --> RATELIMIT

    RATELIMIT --> AUTHZ
    AUTHZ --> VALID
    VALID --> JWT

    JWT --> RBAC
    RBAC --> SANITIZE
    SANITIZE --> ENCRYPT

    ENCRYPT --> DBENC
    DBENC --> BACKUP
    DBENC --> AUDIT

    style Client fill:#E3F2FD,stroke:#1976D2
    style Edge fill:#FFF3E0,stroke:#F57C00
    style Gateway fill:#F3E5F5,stroke:#7B1FA2
    style Application fill:#E8F5E9,stroke:#388E3C
    style Data fill:#FFF9C4,stroke:#F9A825
```

### 7.2 Data Flow Security Controls

| Layer          | Control    | Implementation                  | Purpose                 |
| -------------- | ---------- | ------------------------------- | ----------------------- |
| Transport      | TLS 1.3    | HTTPS, WSS                      | Encrypt data in transit |
| Authentication | JWT + 2FA  | Token-based auth                | Verify user identity    |
| Authorization  | RBAC       | Role permissions                | Control access          |
| Input          | Validation | Schema validation, sanitization | Prevent injection       |
| Output         | Encoding   | HTML/JSON encoding              | Prevent XSS             |
| Data at Rest   | AES-256    | MongoDB encryption              | Protect stored data     |
| Secrets        | Vault/KMS  | AWS Secrets Manager             | Secure credentials      |
| Audit          | Logging    | Centralized logs                | Compliance & forensics  |

### 7.3 Compliance Data Flows

#### PCI DSS Compliance Flow

```mermaid
flowchart LR
    CUST[Customer] -->|Card Details| STRIPE[Stripe.js<br/>Tokenization]
    STRIPE -->|Token Only| BACKEND[Backend API]
    BACKEND -->|Token| PG[Payment Gateway]
    PG -->|Status| BACKEND
    BACKEND -->|Confirmation| CUST

    Note1[No card data<br/>touches backend]

    style STRIPE fill:#4CAF50,stroke:#2E7D32,color:#fff
    style Note1 fill:#FFF9C4,stroke:#F9A825
```

#### GDPR Data Subject Request Flow

```mermaid
flowchart TB
    USER[Data Subject] -->|Request| PORTAL[User Portal]
    PORTAL --> TYPE{Request<br/>Type?}

    TYPE -->|Access| EXPORT[Export User Data]
    TYPE -->|Rectification| UPDATE[Update Records]
    TYPE -->|Deletion| DELETE[Delete Account]
    TYPE -->|Portability| DOWNLOAD[Generate Data Package]

    EXPORT --> GATHER[Gather from<br/>All Stores]
    UPDATE --> VALIDATE[Validate Changes]
    DELETE --> ANONYMIZE[Anonymize or Purge]
    DOWNLOAD --> PACKAGE[JSON/CSV Package]

    GATHER --> DELIVER[Deliver to User]
    VALIDATE --> DELIVER
    ANONYMIZE --> AUDIT[Log Action]
    PACKAGE --> DELIVER

    AUDIT --> COMPLY[Compliance<br/>Confirmed]
    DELIVER --> COMPLY
```

### 7.4 Audit Trail Requirements

**Mandatory Logged Events**:

- User authentication (success/failure)
- Authorization changes (role assignments)
- Financial transactions (payments, refunds, payouts)
- Data access (sensitive user data)
- Administrative actions (approvals, suspensions)
- Moderation decisions (product/review approval)
- Configuration changes (system settings)
- Data exports (GDPR requests)

**Log Format**:

```json
{
  "timestamp": "2025-11-13T10:30:00Z",
  "event_type": "PAYMENT_PROCESSED",
  "user_id": "usr_123",
  "ip_address": "192.168.1.100",
  "action": "order.payment.captured",
  "resource_id": "order_456",
  "amount": 125.0,
  "status": "success",
  "metadata": {}
}
```

---

## 8. Governance & Observability

### 8.1 Monitoring Architecture

```mermaid
flowchart TB
    subgraph Application[Application Services]
        API[API Service]
        WORKER[Background Workers]
        SCHEDULER[Job Schedulers]
    end

    subgraph Instrumentation[Instrumentation Layer]
        LOGS[Log Aggregation]
        METRICS[Metrics Collection]
        TRACES[Distributed Tracing]
        EVENTS[Event Streaming]
    end

    subgraph Storage[Time-Series Storage]
        ELASTIC_LOG[Elasticsearch<br/>Logs]
        PROMETHEUS[Prometheus<br/>Metrics]
        JAEGER[Jaeger<br/>Traces]
    end

    subgraph Visualization[Monitoring Dashboards]
        GRAFANA[Grafana Dashboards]
        KIBANA[Kibana Logs]
        SENTRY[Sentry Errors]
        DATADOG_D[Datadog APM]
    end

    subgraph Alerting[Alerting & Response]
        RULES[Alert Rules]
        ONCALL[On-Call Rotation]
        INCIDENT[Incident Management]
    end

    API --> LOGS
    API --> METRICS
    API --> TRACES
    API --> EVENTS

    WORKER --> LOGS
    WORKER --> METRICS
    SCHEDULER --> LOGS

    LOGS --> ELASTIC_LOG
    METRICS --> PROMETHEUS
    TRACES --> JAEGER
    EVENTS --> METRICS

    ELASTIC_LOG --> KIBANA
    PROMETHEUS --> GRAFANA
    JAEGER --> DATADOG_D
    ELASTIC_LOG --> SENTRY

    GRAFANA --> RULES
    KIBANA --> RULES
    SENTRY --> RULES

    RULES --> ONCALL
    ONCALL --> INCIDENT

    style Application fill:#4CAF50,stroke:#2E7D32,stroke-width:2px
    style Instrumentation fill:#2196F3,stroke:#1565C0,stroke-width:2px
    style Storage fill:#FF9800,stroke:#E65100,stroke-width:2px
    style Visualization fill:#9C27B0,stroke:#6A1B9A,stroke-width:2px
    style Alerting fill:#F44336,stroke:#C62828,stroke-width:2px
```

### 8.2 Key Performance Indicators

| Category     | Metric                  | Target   | Alert Threshold |
| ------------ | ----------------------- | -------- | --------------- |
| Availability | System Uptime           | 99.9%    | < 99.5%         |
| Performance  | API Response Time (p95) | < 500ms  | > 1000ms        |
| Performance  | Page Load Time          | < 2s     | > 3s            |
| Performance  | Search Response         | < 1s     | > 2s            |
| Reliability  | Error Rate              | < 0.1%   | > 0.5%          |
| Reliability  | Payment Success Rate    | > 99%    | < 95%           |
| Capacity     | CPU Utilization         | < 70%    | > 85%           |
| Capacity     | Memory Usage            | < 80%    | > 90%           |
| Capacity     | Queue Depth             | < 1000   | > 5000          |
| Security     | Failed Login Attempts   | < 100/hr | > 500/hr        |

### 8.3 Backup & Disaster Recovery

```mermaid
flowchart LR
    subgraph Production[Production Environment]
        PROD_DB[(Primary<br/>Database)]
        PROD_FILES[File Storage]
        PROD_SEARCH[Search Index]
    end

    subgraph Backup[Backup Systems]
        SNAP[Automated<br/>Snapshots]
        REPLIC[Replica<br/>Sets]
        ARCHIVE[Cold Storage<br/>Archive]
    end

    subgraph DR[Disaster Recovery]
        DR_DB[(Standby<br/>Database)]
        DR_FILES[DR File<br/>Storage]
        DR_SEARCH[DR Search<br/>Index]
    end

    PROD_DB -->|Every 6 hours| SNAP
    PROD_DB -->|Continuous| REPLIC
    PROD_FILES -->|Daily| SNAP
    SNAP -->|After 30 days| ARCHIVE

    REPLIC -.->|Failover| DR_DB
    PROD_FILES -.->|Geo-replication| DR_FILES
    PROD_SEARCH -.->|Snapshot| DR_SEARCH

    style Production fill:#4CAF50,stroke:#2E7D32,stroke-width:2px
    style Backup fill:#2196F3,stroke:#1565C0,stroke-width:2px
    style DR fill:#FF5722,stroke:#D84315,stroke-width:2px
```

**Recovery Objectives**:

- **RTO (Recovery Time Objective)**: 4 hours
- **RPO (Recovery Point Objective)**: 1 hour
- **Backup Retention**: 30 days online, 1 year archive
- **Test Frequency**: Quarterly DR drills

---

## 9. Conclusion

This comprehensive Data Flow Diagram documentation provides a complete visual and textual representation of how data moves through the Local Handicrafts e-commerce platform. The multi-level approach ensures:

1. **High-Level Understanding**: Context diagrams for stakeholders
2. **Subsystem Clarity**: Level 1 decomposition for architects
3. **Implementation Details**: Level 2 flows for developers
4. **Operational Insights**: Integration, security, and monitoring patterns

**Key Takeaways**:

- ✅ Clear separation of concerns across 6 major subsystems
- ✅ Comprehensive security controls at every layer
- ✅ Robust integration patterns with external services
- ✅ Compliance-ready audit trails and data governance
- ✅ Proactive monitoring and disaster recovery capabilities

**Usage Guidelines**:

- **Developers**: Use Level 2 diagrams for implementation
- **Architects**: Reference Level 1 for system design
- **Operations**: Follow monitoring and backup patterns
- **Compliance**: Verify audit and security flows
- **Stakeholders**: Review Context Level for business alignment

---

**Document Version**: 1.0  
**Last Updated**: November 13, 2025  
**Next Review**: February 2026  
**Maintained By**: System Architecture Team

---

**Related Documentation**:

- [Software Requirements Specification](./SRS_Documents.md)
- [Decision Tree](./Decision_Tree.md)
- [Decision Table](./Decision_Table.md)
- [English Structure](./English_Structure.md)

**Revision History**:
| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | November 2025 | Architecture Team | Complete DFD documentation with Mermaid diagrams |

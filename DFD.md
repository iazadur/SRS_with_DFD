# Data Flow Diagram Summary

## 1. Context Level (Level 0)
- **Platform Core** exchanges data with customers, artisans, administrators, payment gateways, shipping carriers, communication services, search engine, media storage, and analytics tools.
- **Primary Stores**: Operational database for persistent entities and cache/queue layer for asynchronous tasks.
- **Data Direction**: Bidirectional interactions for user-facing actors; platform pushes telemetry to analytics and consumes external service callbacks.

## 2. Level 1 Highlights
### 2.1 User Management & Authentication
- Registration, login, and verification processes manage users, profiles, and security events.
- Two-factor authentication and KYC use email/SMS services and secure document storage.

### 2.2 Product, Search & Discovery
- Artisans perform CRUD operations on products and media, triggering moderation and indexing pipelines.
- Customers query Elasticsearch-backed search indices enriched by moderation-approved content.

### 2.3 Cart, Orders & Shipping
- Persistent carts live in MongoDB/Redis; checkout validates inventory and calculates totals.
- Orders interface with shipping carriers for label generation and tracking updates.

### 2.4 Payments, Commission & Payouts
- Checkout interacts with payment gateways; callbacks update order and payment collections.
- Commission calculation and payout scheduling manage artisan earnings and compliance logs.

### 2.5 Reviews & Messaging
- Customers and artisans exchange messages tied to orders; moderation enforces content policies.
- Review submissions feed analytics and storefront reputation metrics.

### 2.6 Admin, CMS & Analytics
- Admin panel surfaces configuration, audit trails, and content workflows.
- CMS assets stored in media services; analytics pipelines export operational KPIs.

## 3. Level 2 Drill-Downs
### 3.1 Authentication
- Credential validation, password hashing, and session issuance recorded in security logs.
- Optional 2FA challenge routes through notification services and depends on Redis session store.

### 3.2 Artisan Verification
- Document uploads stored in object storage with metadata persisted alongside artisan profiles.
- Moderators approve or request additional evidence; outcomes reflect in artisan status.

### 3.3 Order Fulfillment
- Stock reservation, tax/shipping estimation, and payment capture precede task distribution.
- Multi-artisan orders spawn independent fulfillment tasks while maintaining unified customer updates.

## 4. Data Stores & Integrations
- **MongoDB**: Users, products, orders, financial transactions, content, admin configurations.
- **Redis**: Session management, cache, task queues.
- **Elasticsearch**: Search index for products and artisans.
- **Object Storage (S3/Cloudinary)**: Media and verification documents.
- **External Services**: Stripe, PayPal, shipping APIs, email/SMS, analytics, and CDN distribution.

## 5. Governance & Observability
- Audit logging across moderation, payouts, and disputes ensures traceability.
- Monitoring spans uptime, error rates, and queue depths for proactive incident response.
- Backups, disaster recovery, and compliance audits map to the data flows identified above.



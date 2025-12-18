# Software Requirements Specification (SRS)

## Local Handicrafts E-commerce Platform

---

### **Document Information**

- **Document Title**: Software Requirements Specification for Local Handicrafts E-commerce Platform
- **Version**: 1.0
- **Date**: October 2025
- **Project**: Local Handicrafts Multi-Artisan E-commerce Platform

---

## **1. Introduction**

### **1.1 Purpose**

This SRS outlines functional and non-functional requirements for a multi-artisan marketplace enabling local craftspeople to showcase and sell handmade products while customers discover authentic, culturally significant handicrafts.

### **1.2 Scope**

- Multi-artisan marketplace with artisan profiles and storytelling
- Product catalog with craft-specific categories and customization
- Artisan verification and authenticity certification
- Shopping cart, order management, and custom order support
- Multi-gateway payment processing
- Inventory management for unique and limited-edition items
- Shipping and delivery management
- Admin panel with role-based access control
- CMS for cultural stories and craft heritage
- Rating and review system
- Commission and payment distribution system

### **1.3 Definitions**

- **SRS**: Software Requirements Specification
- **JWT**: JSON Web Token
- **KYC**: Know Your Customer
- **OOAK**: One of a Kind (unique handmade items)
- **COD**: Cash on Delivery
- **PCI DSS**: Payment Card Industry Data Security Standard
- **GDPR**: General Data Protection Regulation

### **1.4 References**

Node.js Express, MongoDB, Payment Gateway APIs (Stripe, PayPal), JWT Standards, Fair Trade Guidelines

---

## **2. Overall Description**

### **2.1 Product Perspective**

**Technology Stack**:

- **Backend**: Node.js with Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT-based with artisan verification
- **Payment**: Multi-gateway (Stripe, PayPal, local options)
- **Storage**: AWS S3 or Cloudinary for media
- **Architecture**: RESTful API with microservices
- **Search**: Elasticsearch
- **Email**: SendGrid or similar

### **2.2 Product Functions**

**Core E-commerce**: User management, artisan management, product management, shopping experience, payment processing, inventory management, order fulfillment

**Community Features**: Artisan discovery, customer engagement, educational content

**Administrative**: Admin panel, artisan verification, content management, financial management

### **2.3 User Classes**

**Primary**: Customers (browse, purchase, review), Artisans (create listings, fulfill orders), Guest Users (limited browsing)

**Administrative**: Super Admin, Admin, Moderators, Support Team, Finance Team

### **2.4 Operating Environment**

Linux cloud servers, MongoDB cluster, Elasticsearch cluster, AWS S3/Cloudinary, Docker/Kubernetes, monitoring tools

### **2.5 Constraints**

- Must comply with e-commerce regulations
- Multi-gateway payment integration
- Multi-language support
- Mobile-first responsive design
- Fair trade compliance
- GDPR and PCI DSS compliance
- WCAG 2.1 AA accessibility

### **2.6 Assumptions**

Reliable internet, payment gateway stability, cloud service availability, MongoDB stability, shipping service integration, artisan ability to document products

---

## **3. Specific Requirements**

### **3.1 Functional Requirements**

#### **3.1.1 User Management**

**FR-001: Customer Registration**

- Register with email/phone, validate formats, send verification codes, support social login, store profiles securely

**FR-002: Artisan Registration**

- Separate registration process, collect business info, require craft specialty, submit verification documents, portfolio submission

**FR-003: User Authentication**

- Authenticate with email/phone and password, JWT-based sessions, optional 2FA, password reset, login history tracking

**FR-004: Role-Based Access Control**

- Multiple roles (Customer, Artisan, Admin, Moderator), enforce permissions, role assignment by admins, role hierarchies

#### **3.1.2 Artisan Profile and Verification**

**FR-005: Artisan Profile Management**

- Detailed profiles, biography and craft story, workshop showcase, craft specialty documentation, certifications display, photo/video galleries

**FR-006: Artisan Verification Process**

- Multi-step verification, KYC document verification, portfolio review, document upload/review, status tracking, notification of decisions, re-submission support, verification badges

**FR-007: Artisan Rating and Reviews**

- Customer ratings, written reviews, average rating calculation, artisan responses, review moderation, verified purchase badges

#### **3.1.3 Product Management**

**FR-008: Product Catalog**

- Craft-specific categories, detailed product creation, multiple variants, high-quality images (min resolution), image galleries with zoom, material/technique descriptions, product stories, unique SKUs, tags/keywords

**FR-009: Product Types**

- Standard inventory, made-to-order (with production time), OOAK items, limited editions, customizable items, seasonal availability

**FR-010: Custom Order Management**

- Custom order requests, request form, artisan review, quote generation, negotiation, convert quotes to orders, track progress

**FR-011: Product Search and Filtering**

- Advanced search, filter by craft type/material/technique/price/artisan/region, full-text search, sorting (relevance/price/popularity/newest), suggestions/autocomplete

**FR-012: Product Approval and Moderation**

- Admin approval required, verify authenticity/quality, check descriptions, track approval status, notify artisans, user flagging, moderation workflow

#### **3.1.4 Shopping Experience**

**FR-013: Shopping Cart**

- Add products, persist across sessions, real-time availability validation, calculate totals (taxes/shipping), quantity updates/removal, handle made-to-order/custom items, show production/delivery times

**FR-014: Wishlist and Favorites**

- Save products, multiple wishlists/collections, sharing, price change notifications, availability alerts

**FR-015: Product Comparison**

- Compare similar products, side-by-side specs, compare materials/techniques/pricing, up to 4 products

**FR-016: Gift Options**

- Gift purchase, gift messages, gift wrapping, direct shipping to recipients, hide prices, gift registry

#### **3.1.5 Order Management**

**FR-017: Order Placement**

- Place from cart, validate items, multiple delivery addresses, calculate total costs, unique order numbers, confirmation emails, guest checkout with tracking

**FR-018: Order Processing**

- Notify artisans, track status, artisan progress updates, multi-artisan order handling, packing slips/invoices, coordinate shipping, authenticity certificates

**FR-019: Order Tracking**

- Real-time status updates, carrier tracking integration, status change notifications, delivery date estimates, customer-artisan communication, modification requests

**FR-020: Order History**

- Complete history for customers/artisans, reordering, search/filter, order reports

**FR-021: Returns and Refunds**

- Return requests (within defined period), approval workflow, return shipping tracking, refund processing, partial returns, return history

#### **3.1.6 Payment Processing**

**FR-022: Payment Gateway Integration**

- Stripe, PayPal, local payment methods, COD support, payment callbacks, PCI compliance

**FR-023: Payment Management**

- Track payment status, partial payments (deposits), handle failures, multiple payment methods per order, receipts/invoices, transaction logs

**FR-024: Commission and Payout System**

- Calculate platform commission, track artisan earnings, configurable rates per artisan, hold until completion, scheduled payouts, payout reports/tax docs, multiple payout methods, handle failures/retries

**FR-025: Refund Processing**

- Full/partial refunds, refund to original method, adjust artisan payouts, refund history

#### **3.1.7 Inventory Management**

**FR-026: Stock Management**

- Track standard inventory, unlimited for made-to-order, mark OOAK as sold immediately, track limited editions, low stock alerts, prevent overselling, inventory adjustments

**FR-027: Production Management**

- Track production time estimates, manage production queues, deadline alerts, seasonal capacity tracking, production status updates

#### **3.1.8 Shipping and Delivery**

**FR-028: Shipping Integration**

- Major carrier integration, multiple shipping options, calculate costs (weight/destination), generate labels, real-time tracking, international shipping

**FR-029: Delivery Management**

- Multiple addresses per customer, validate addresses, delivery time estimates, special packaging, fragile item coordination, delivery preferences

#### **3.1.9 Review and Rating System**

**FR-030: Product Reviews**

- Customer reviews for purchased products, star ratings (1-5), written reviews, photo uploads, verify purchase, verified purchase badges, artisan responses, moderation, average ratings

**FR-031: Review Moderation**

- Flag inappropriate content, user reporting, moderator workflow, notify of removals, moderation history

#### **3.1.10 Communication System**

**FR-032: Messaging System**

- Direct customer-artisan messaging, notifications, message history, file attachments, moderation, automated order update messages

**FR-033: Notification System**

- Email notifications, optional SMS, in-app notifications, user preferences, notifications for orders/shipments/messages/reviews/payouts

#### **3.1.11 Content Management**

**FR-034: Educational Content**

- Blog posts about crafts/techniques, artisan tutorials, video embedding, organize by craft type, search/filter, engagement metrics

**FR-035: Cultural Heritage Stories**

- Showcase craft heritage, artisan stories/traditions, rich media, organize by region/craft type, multilingual content

**FR-036: Banner and Promotion Management**

- Create promotional banners, scheduled display, user segment targeting, click-through tracking, A/B testing

#### **3.1.12 Administrative Functions**

**FR-037: Admin Dashboard**

- Analytics dashboard, KPIs, sales trends/revenue, user growth/engagement, top products/artisans, real-time monitoring, data export

**FR-038: User Management (Admin)**

- Manage all accounts, role assignments, activity monitoring, account suspension/deletion, violation tracking

**FR-039: Artisan Management (Admin)**

- Verification workflow, performance metrics, support tickets, commission rate management, payout oversight

**FR-040: Dispute Resolution**

- Dispute filing, tracking system, evidence submission, admin mediation, resolution outcomes, dispute history

**FR-041: Reports and Analytics**

- Sales reports, artisan performance reports, financial reports, customer behavior reports, custom reports, scheduling/export

---

### **3.2 Non-Functional Requirements**

#### **3.2.1 Performance Requirements**

**NFR-001: Response Time**

- User requests: <2s under normal load
- Product pages: <1.5s
- Search results: <1s
- API calls: <500ms (95th percentile)
- Image optimization with lazy loading and CDN

**NFR-002: Throughput**

- 5,000 concurrent users
- 50,000 requests/minute
- 500 orders/hour (peak)
- 100 simultaneous file uploads

**NFR-003: Scalability**

- Horizontal scaling, database sharding/replication, handle traffic spikes, independent search scaling, auto-scaling

**NFR-004: Image and Media Performance**

- Optimize for web, responsive sizing, progressive loading, CDN delivery, format conversion (WebP, AVIF)

#### **3.2.2 Security Requirements**

**NFR-005: Authentication and Authorization**

- Secure JWT authentication, RBAC on all endpoints, configurable session timeout, account lockout after failed attempts, 2FA support, TLS 1.3 encryption, data encryption at rest

**NFR-006: Data Protection**

- GDPR compliance, bcrypt password hashing (12+ rounds), security event logging, encrypted backups, secure file upload validation, input sanitization, CSRF protection, data deletion support

**NFR-007: Payment Security**

- PCI DSS compliance, no complete card storage, tokenization, 3D Secure, encrypted transactions, payment audit logs

**NFR-008: API Security**

- Rate limiting, input validation/sanitization, CORS policies, API authentication tokens, webhook request signing, suspicious activity monitoring

#### **3.2.3 Reliability and Availability**

**NFR-009: System Availability**

- 99.9% uptime (excluding planned maintenance), health check monitoring, graceful degradation, automated failover, scheduled maintenance, downtime notifications

**NFR-010: Error Handling**

- Graceful error handling, user-friendly messages, detailed error logging, retry mechanisms, error reporting, circuit breakers

**NFR-011: Data Backup and Recovery**

- Daily automated backups, 30-day retention, geo-separate storage, quarterly restoration tests, point-in-time recovery, disaster recovery procedures

#### **3.2.4 Usability Requirements**

**NFR-012: User Interface**

- Intuitive, aesthetically pleasing, consistent design, mobile-first responsive, touch gestures, visual feedback, minimal input, keyboard navigation, high-quality images

**NFR-013: Accessibility**

- WCAG 2.1 Level AA, screen reader support, alternative text, color contrast (4.5:1 minimum), keyboard navigation, video captions, semantic HTML, text resizing

**NFR-014: User Experience**

- Minimize clicks to purchase, contextual help, breadcrumb navigation, clear CTAs, progressive disclosure, save progress, search suggestions

**NFR-015: Multilingual Support**

- Multiple languages (English + local), easy switching, UI translation, RTL support, multilingual product descriptions, currency localization

#### **3.2.5 Compatibility Requirements**

**NFR-016: Browser Support**

- Latest Chrome, Firefox, Safari, Edge, mobile browsers, graceful degradation, various screen sizes, portrait/landscape

**NFR-017: Device Support**

- Desktop, tablets (iOS/Android), smartphones (iOS/Android), adaptive interface, touch targets (min 44x44px)

**NFR-018: Integration Requirements**

- Stripe/PayPal, shipping carriers (FedEx, UPS, USPS, DHL), email/SMS services, Google Analytics, social media sharing, webhooks, RESTful APIs

#### **3.2.6 Maintainability Requirements**

**NFR-019: Code Quality**

- Consistent coding standards, code documentation, 80%+ unit test coverage, integration testing, version control (Git), code reviews, linting

**NFR-020: Monitoring and Logging**

- Comprehensive logging, performance metrics, error tracking, database monitoring, API usage tracking, alerting, 90-day log retention

**NFR-021: Documentation**

- API documentation, user guides, admin documentation, deployment procedures, architecture docs, developer onboarding

#### **3.2.7 Operational Requirements**

**NFR-022: Deployment**

- Docker containerization, Kubernetes orchestration, CI/CD, blue-green deployment, rollback capability, automated testing

**NFR-023: Environment Management**

- Separate environments (dev/staging/prod), environment-specific configs, secrets management, no production data in non-prod, staging mirrors production

---

## **4. External Interface Requirements**

### **4.1 User Interfaces**

- **Customer Web**: Responsive browsing, product discovery, cart/checkout, profile/order history, wishlist, reviews, messaging
- **Artisan Dashboard**: Product management, order management, inventory, analytics, profile/portfolio, customer communication, financial dashboard
- **Admin Panel**: Administrative dashboard, user/artisan management, product moderation, order/dispute management, content management, financial management, analytics, system configuration

### **4.2 Hardware Interfaces**

- Cloud-based servers (AWS, GCP, Azure), load balancers, containerized app servers, MongoDB cluster, Elasticsearch cluster, Redis cluster, S3/equivalent storage

### **4.3 Software Interfaces**

**Backend**: Linux (Ubuntu 20.04+), Node.js 18+, Express.js 4.x, MongoDB 6.x, Elasticsearch 8.x, Redis 7.x, Bull job queue

**Frontend**: React.js/Vue.js with TypeScript, Redux/Vuex, Tailwind CSS/Material-UI, Webpack/Vite

**Third-Party**: Stripe/PayPal APIs, AWS S3/Cloudinary, SendGrid/AWS SES, Twilio, FedEx/UPS/USPS APIs, Google Analytics/Mixpanel, CloudFront/Cloudflare

### **4.4 Communications Interfaces**

- **Protocols**: HTTP/HTTPS (TLS 1.3), WebSocket (real-time), SMTP (port 587, TLS)
- **API**: REST JSON format, JWT authentication, 1000 requests/hour/user rate limiting, URL versioning, OpenAPI/Swagger docs, webhooks
- **Data Formats**: JSON (primary), CSV (export), PDF (invoices/reports), JPEG/PNG/WebP/AVIF (images), MP4/WebM (videos)

---

## **5. System Features**

### **5.1 Authentication and Authorization**

Multi-method auth (email/phone/social), JWT sessions, RBAC with granular permissions, password reset, 2FA support, social integration, session management, security audit logging

### **5.2 Artisan Management**

Registration/onboarding, multi-step verification (KYC, portfolio), detailed profiles with storytelling, craft specialty documentation, rating/reputation, verification badges, portfolio/gallery management

### **5.3 Product Management**

Craft-specific categories, multiple product types (standard/OOAK/made-to-order), variants, high-quality galleries with zoom, material/technique descriptions, product stories, custom orders, SKU generation, approval workflow, authenticity certificates

### **5.4 Advanced Search and Discovery**

Elasticsearch full-text search, faceted filtering, search suggestions/autocomplete, artisan discovery, featured showcases, personalized recommendations, recently viewed, trending items

### **5.5 Shopping and Order Management**

Persistent cart, wishlist/favorites, product comparison, gift options, multi-address support, order placement/validation, real-time tracking, order history, returns/refunds, invoice generation

### **5.6 Payment Processing**

Multi-gateway integration (Stripe/PayPal), secure checkout (PCI DSS), various payment methods, payment status tracking, refunds, commission calculation/distribution, scheduled payouts, payment analytics, transaction history

### **5.7 Commission and Financial Management**

Configurable commission rates, automated calculation, earnings tracking, scheduled payouts, financial reporting, tax documentation, dispute/chargeback handling, multi-currency support

### **5.8 Inventory Management**

Real-time stock tracking, support for standard/made-to-order/OOAK/limited editions, production time management, low stock alerts, seasonal availability, inventory adjustments

### **5.9 Shipping and Fulfillment**

Multi-carrier integration, automated cost calculation, label generation, real-time tracking, multiple shipping options, special packaging, delivery estimation, address validation, multi-artisan coordination

### **5.10 Review and Rating System**

Product/artisan reviews with star ratings, photo reviews, verified purchase badges, artisan responses, moderation/flagging, helpful voting, average ratings, review analytics

### **5.11 Communication System**

Direct customer-artisan messaging, order-specific threads, file attachments, message notifications, automated order updates, message moderation, conversation history

### **5.12 Notification System**

Multi-channel (email/SMS/in-app), event-driven notifications (orders/shipments/payments/messages/reviews/payouts), user preferences, notification history

### **5.13 Content Management System**

Educational blog/articles, craft tutorials, cultural heritage stories, video embedding, banner/promotion management, SEO tools, content scheduling, multilingual support

### **5.14 Analytics and Reporting**

Sales analytics, product performance, artisan dashboards, customer behavior, traffic/conversion, inventory reports, financial reports, custom report builder, data export, real-time dashboards

### **5.15 Administrative System**

Comprehensive admin dashboard, user/artisan management, product approval/moderation, order oversight, dispute resolution, content moderation, system configuration, role/permission management, audit logging, support tickets

---

## **6. Other Non-Functional Requirements**

### **6.1 Regulatory Requirements**

**E-commerce**: Local e-commerce law compliance, consumer protection, return/refund policy compliance, pricing transparency, tax collection/reporting

**Data Protection**: GDPR compliance (EU customers), local data protection laws, privacy by design, user consent management, data portability, right to be forgotten

**Payment**: PCI DSS Level 1, AML compliance, KYC requirements, transaction reporting

**Fair Trade**: Fair trade certification support, artisan fair compensation, ethical sourcing verification, sustainability standards

### **6.2 Legal Requirements**

Terms of service, privacy policy, cookie policy, return/refund policy, shipping policy, artisan agreement/commission terms, intellectual property protection, user consent tracking, data processing agreements, vendor agreements

### **6.3 Cultural and Localization**

Multi-language support, localized date/time/currency formats, address format localization, cultural sensitivity, regional craft customization, cultural heritage respect, craft origin documentation, traditional knowledge protection

### **6.4 Environmental and Sustainability**

Eco-friendly packaging options, carbon footprint tracking, sustainable materials promotion, waste reduction, digital receipts, fair pricing, transparent compensation, direct trade support

---

## **7. System Constraints**

### **7.1 Technical**

Node.js/Express backend, MongoDB database, specified payment gateways, modern browsers only, third-party API limitations, cloud service constraints

### **7.2 Business**

Competitive commission rates, profitability with fair artisan compensation, budget constraints, MVP within 6 months, cost-effective scaling

### **7.3 Time**

Phase 1 (MVP): 6 months, Phase 2: 12 months, regular release cycles, minimal downtime

### **7.4 Resource**

Limited initial team, budget for third-party services, initial infrastructure limits, content creation resource limitations

---

## **8. Appendices**

### **8.1 Glossary**

- **Artisan**: Skilled craftsperson creating handmade products
- **OOAK**: One of a Kind - unique handmade items
- **Made-to-Order**: Products crafted after order placement
- **Commission**: Platform fee percentage on sales
- **Payout**: Payment to artisan for sales
- **KYC**: Know Your Customer - identity verification
- **SKU**: Stock Keeping Unit - product identifier
- **JWT**: JSON Web Token - authentication token
- **Verified Artisan**: Completed verification process
- **Custom Order**: Bespoke item per customer specifications
- **Certificate of Authenticity**: Document verifying handmade origin
- **Fair Trade**: Trading partnership based on transparency and respect
- **Handicraft**: Product made skillfully by hand
- **Heritage Craft**: Traditional technique passed through generations

### **8.2 Acronyms**

SRS, API, REST, HTTP/HTTPS, JWT, OTP, KYC, SKU, CMS, CDN, CRUD, UI/UX, SEO, OOAK, MOQ, COD, PCI DSS, GDPR, WCAG, AWS, S3, TLS, SMTP, JSON, CSV, PDF

### **8.3 Assumptions**

**Market**: Growing demand for handmade products, customers pay premium, artisans have internet access, customer trust online purchasing

**Technical**: Stable internet, third-party service availability, cloud reliability, browser compatibility

**Business**: Artisans can photograph products, customers accept longer delivery times, acceptable commission rates, sufficient initial inventory

**Operational**: Customer support availability, artisans manage orders, reliable shipping carriers, payment gateway uptime

### **8.4 Dependencies**

**External Services**: Payment gateways (Stripe, PayPal), shipping carriers, email/SMS services, cloud hosting (AWS, GCP, Azure), CDN, Elasticsearch

**Technical**: Node.js runtime, MongoDB, npm packages, SSL certificates, domain services

**Business**: Artisan recruitment, initial inventory, marketing, customer trust, brand development

**Legal**: Terms of service, privacy policy, payment agreements, shipping insurance, business licenses

### **8.5 Future Enhancements**

**Mobile**: Native iOS/Android apps, push notifications, offline browsing

**Advanced**: AR product preview, virtual workshops, subscription boxes, craft kits, social shopping, livestream events, artisan collaboration

**International**: Multi-currency, international shipping optimization, regional warehouses, localized payments, regional marketing

**AI**: AI recommendations, visual search, chatbot support, predictive inventory, personalized homepage

**Community**: Artisan forums, craft challenges, user-generated content, skill-sharing, virtual craft fairs

### **8.6 Success Metrics**

**Business**: GMV, active artisans/customers, average order value, CAC, CLV, commission revenue

**Operational**: Order fulfillment time, return rate, CSAT, artisan satisfaction, product approval time, payout processing time

**Technical**: System uptime (99.9%), API response time (<500ms p95), search performance (<1s), page load (<2s), error rate (<0.1%)

**Engagement**: DAU/MAU, product views/session, cart abandonment, review submission rate, return customer rate, social sharing

### **8.7 Data Flow Diagrams (DFD)**

#### **8.7.1 Level 0 – Context Diagram**

```mermaid
flowchart LR
  C[Customer]
  A[Artisan]
  AD[Admin/Moderator]
  PG[Payment Gateway]
  SH[Shipping Carrier]
  EM[Email/SMS Service]
  SE[Search Engine]
  ST[File Storage]
  AN[Analytics]

  P((Local Handicrafts Platform))

  DB[(Operational DB)]
  CA[(Cache/Queue)]

  C <--> P
  A <--> P
  AD <--> P
  P <--> PG
  P <--> SH
  P <--> EM
  P <--> SE
  P <--> ST
  P --> AN

  P <--> DB
  P <--> CA
```

#### **8.7.2 Level 1 – User Management & Authentication**

```mermaid
flowchart LR
  C[Customer]
  A[Artisan]
  AD[Admin]
  EM[Email SMS]

  UM[Process User Management]
  AU[Process Authentication JWT 2FA]
  VF[Process Artisan Verification KYC]
  DSU[(Users and Profiles DB)]
  DSC[(KYC Docs Media Storage)]

  C --> UM
  A --> UM
  UM <--> DSU
  UM --> AU
  AU <--> DSU
  AU --> C
  AU --> A

  A --> VF
  VF <--> DSU
  VF <--> DSC
  VF --> AD

  UM --> EM
  AU --> EM
  VF --> EM
```

#### **8.7.3 Level 1 – Product, Search & Discovery**

```mermaid
flowchart LR
  A[Artisan] --> PM[Process: Product Management]
  AD[Admin] --> MOD[Process: Product Moderation]
  C[Customer] --> SR[Process: Search & Browse]

  DSP[(Products/Categories: MongoDB)]
  DSI[(Images/Media: S3/Cloudinary)]
  DSE[(Index: Elasticsearch)]

  PM <--> DSP
  PM --> DSI
  PM --> MOD
  MOD <--> DSP

  SR <--> DSE
  SR --> C

  PM --> IDX[Process: Indexer]
  IDX --> DSE
```

#### **8.7.4 Level 1 – Cart, Orders, Shipping**

```mermaid
flowchart LR
  C[Customer] --> CART[Process: Cart]
  CART <--> DSCt[(Cart: MongoDB/Redis)]
  CART --> ORD[Process: Order Placement]
  ORD <--> DSO[(Orders: MongoDB)]
  ORD --> SH[Shipping Carrier]
  SH --> TRK[Process: Tracking Updates]
  TRK --> DSO
  TRK --> C
```

#### **8.7.5 Level 1 – Payments, Commission & Payouts**

```mermaid
flowchart LR
  C[Customer] --> CHK[Process: Checkout]
  CHK --> PG[Payment Gateway]
  PG --> PMR[Process: Payment Callback]

  DSO[(Orders: MongoDB)]
  DSPY[(Payments/Transactions: MongoDB)]
  DSCM[(Commission/Payouts: MongoDB)]

  CHK <--> DSO
  PMR <--> DSPY
  PMR --> DSO

  CALC[Process: Commission Calc] --> DSCM
  PAYO[Process: Artisan Payouts] --> PG
  PAYO <--> DSCM
```

#### **8.7.6 Level 1 – Reviews & Messaging**

```mermaid
flowchart LR
  C[Customer] --> REV[Process: Reviews]
  A[Artisan] --> REV
  REV <--> DSR[(Reviews: MongoDB)]
  MOD[Moderator] --> REV

  C --> MSG[Process: Messaging]
  A --> MSG
  MSG <--> DSM[(Messages/Threads: MongoDB)]
  MSG --> EM[Email/SMS]
```

#### **8.7.7 Level 1 – Admin, CMS & Analytics**

```mermaid
flowchart LR
  AD[Admin/Moderator] --> ADM[Process: Admin Panel]
  ADM <--> DSA[(Admin Config/Audit: MongoDB)]

  AD --> CMS[Process: CMS]
  CMS <--> DSCMS[(Content: MongoDB)]
  CMS --> ST[File Storage]

  FEED[Process: Analytics Feed] --> AN[Analytics]
  ADM --> FEED
  CMS --> FEED
```

---

## **9. Conclusion**

This SRS provides a comprehensive framework for developing the Local Handicrafts e-commerce platform. The system empowers artisans, delights customers, preserves culture, ensures quality, and scales sustainably.

**Next Steps**: Requirement review, technical design, project planning, MVP definition, development kickoff

---

**Document Version**: 1.0 | **Date**: October 2025 | **Next Review**: January 2026

**Revision History**:
| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | October 2025 | Product Team | Initial SRS document creation |

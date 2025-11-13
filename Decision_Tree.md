# Decision Tree: Local Handicrafts E-commerce Platform

## 1. Overview
The tree captures the primary decisions from customer onboarding through fulfillment and post-sale handling, incorporating artisan and admin interventions when needed.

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

## 3. Narrative Highlights
- Visitors can remain guests, but full shopping flow requires registration and authentication.
- Artisans undergo verification before listings appear; moderation gates each product.
- Payment authorization branches into fraud review and determines fulfillment orchestration.
- Post-delivery outcomes drive payouts, reviews, or exception handling (returns/disputes).
- Admin and support teams intervene on compliance, disputes, and verification loops.



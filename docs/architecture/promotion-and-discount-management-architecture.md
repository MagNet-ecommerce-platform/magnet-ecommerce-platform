
# Promotion and Discount Management Architecture

## 1. Purpose

Define how MagNet creates, manages, validates, and applies promotional campaigns, discount rules, and coupon codes.

## 2. Responsibilities

Promotion Service owns:
- Promotion campaigns and discount rules.
- Coupon creation and validation.
- Promotion eligibility.
- Usage limits and redemption records.
- Campaign scheduling.
- Promotion analytics.

Checkout applies validated promotion results. Pricing Service remains responsible for authoritative price calculation if a separate Pricing Service is introduced.

## 3. Promotion Types

- Percentage discount.
- Fixed amount discount.
- Product-specific discount.
- Category discount.
- Buy-one-get-one offers.
- Free shipping.
- Minimum-order discount.
- Customer-segment promotion.
- Coupon-based promotion.

## 4. Promotion Lifecycle

DRAFT → PENDING_APPROVAL → SCHEDULED → ACTIVE → PAUSED → EXPIRED or CANCELLED.

## 5. Business Rules

- Start and end dates must be validated.
- Minimum order value must be supported.
- Maximum discount amount may be configured.
- Coupon usage limits must be enforced atomically.
- Customer eligibility must be evaluated.
- Promotion stacking rules must be explicit.
- Currency must be considered during calculation.
- Expired or inactive promotions must not be applied.
- Promotion redemption must be idempotent.

## 6. Database Design

Tables:
- promotions
- promotion_rules
- promotion_conditions
- promotion_actions
- coupons
- coupon_redemptions
- promotion_usage
- customer_segments
- promotion_audit_history

## 7. APIs

POST /api/v1/promotions
GET /api/v1/promotions
GET /api/v1/promotions/{id}
PUT /api/v1/promotions/{id}
POST /api/v1/promotions/{id}/activate
POST /api/v1/promotions/validate
POST /api/v1/coupons
POST /api/v1/coupons/validate
GET /api/v1/customers/me/promotions

## 8. Events

PromotionCreated
PromotionActivated
PromotionExpired
PromotionUpdated
CouponRedeemed
PromotionApplied
PromotionRejected

## 9. Integration

- Product Service: product and category information.
- Customer Service: customer eligibility.
- Checkout Service: promotion validation and application.
- Pricing Service: price calculation.
- Order Service: redemption confirmation.
- Notification Service: campaign communication.

## 10. Security and Reliability

- Restrict promotion administration.
- Prevent coupon brute-force attempts.
- Enforce usage limits transactionally.
- Use idempotency keys.
- Audit rule changes.
- Protect customer data.
- Use Kafka retry and dead-letter handling.

## 11. Testing

Test discount calculations, coupon limits, concurrent redemption, expiry, stacking rules, currency handling, and checkout integration.

## 12. Implementation Status

This document defines the target Promotion and Discount Management Architecture. Implementation will proceed incrementally.

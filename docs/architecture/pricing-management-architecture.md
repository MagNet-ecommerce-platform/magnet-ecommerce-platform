
# Pricing Management Architecture

## 1. Purpose

Define centralized product pricing, price calculation, price rules, and price history.

## 2. Responsibilities

Pricing Service owns:
- Product selling prices.
- Currency-specific prices.
- Price lists.
- Customer-specific pricing rules.
- Effective pricing dates.
- Price history.
- Price calculation.

Product Service owns product catalogue information. Promotion Service owns promotion eligibility and discount campaigns.

## 3. Pricing Components

- Base price.
- Selling price.
- Currency.
- Tax treatment.
- Customer price list.
- Quantity-based pricing.
- Effective date.
- Approved discount adjustments.

## 4. Pricing Rules

- Store monetary values using appropriate decimal precision.
- Never use floating-point types for financial calculations.
- Define rounding rules.
- Define tax-inclusive or tax-exclusive pricing.
- Record price changes.
- Validate currency compatibility.
- Preserve order price snapshots.
- Revalidate prices during checkout.

## 5. Database Design

Tables:
- price_lists
- product_prices
- customer_price_assignments
- pricing_rules
- price_history
- currency_configuration
- pricing_audit_history

## 6. APIs

GET /api/v1/pricing/products/{productId}
POST /api/v1/pricing/quotes
POST /api/v1/pricing/bulk-quotes
GET /api/v1/pricing/price-lists
POST /api/v1/pricing/price-lists
PUT /api/v1/pricing/products/{productId}

## 7. Events

ProductPriceCreated
ProductPriceUpdated
PriceListCreated
PriceListUpdated
PricingRuleChanged

## 8. Integration

- Product Service: product identifiers.
- Customer Service: customer pricing eligibility.
- Promotion Service: promotion calculations.
- Checkout Service: authoritative checkout quote.
- Order Service: immutable order price snapshot.
- Search Service: derived price indexing.

## 9. Security

Restrict price modifications, require appropriate approvals, validate currency, and maintain a complete audit history.

## 10. Testing

Test price calculations, rounding, currency handling, effective dates, concurrent updates, and checkout price consistency.

## 11. Implementation Status

This document defines the target Pricing Management Architecture.

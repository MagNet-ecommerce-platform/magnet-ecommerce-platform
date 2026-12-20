
# Review and Rating Management Architecture

## 1. Purpose

Define how customers submit product reviews, ratings, and feedback.

## 2. Responsibilities

Review Service owns:
- Product reviews.
- Star ratings.
- Review moderation.
- Review approval and rejection.
- Review responses.
- Review reporting.
- Rating aggregation.

## 3. Review Rules

- Only eligible customers may submit reviews.
- Verified-purchase status must be checked against order information.
- One review per customer per product may be enforced, with controlled editing.
- Reviews may contain text, ratings, and approved images.
- Reviews must support moderation.
- Inappropriate or fraudulent reviews may be rejected.
- Customers may edit or delete reviews according to policy.

## 4. Rating Model

Support ratings from 1 to 5 stars.

Calculate:
- Average rating.
- Total review count.
- Rating distribution.
- Verified-purchase review count.

Rating aggregation must be recalculated reliably when reviews change.

## 5. Review Lifecycle

PENDING_MODERATION → APPROVED or REJECTED.

Approved reviews may later become HIDDEN or REMOVED according to moderation policy.

## 6. Database Design

Tables:
- reviews
- review_images
- review_ratings
- review_responses
- review_reports
- review_moderation_history
- product_rating_summaries

## 7. APIs

POST /api/v1/products/{productId}/reviews
GET /api/v1/products/{productId}/reviews
GET /api/v1/reviews/{id}
PUT /api/v1/reviews/{id}
DELETE /api/v1/reviews/{id}
POST /api/v1/reviews/{id}/report
POST /api/v1/reviews/{id}/moderate
GET /api/v1/products/{productId}/rating-summary

## 8. Events

ReviewSubmitted
ReviewApproved
ReviewRejected
ReviewUpdated
ReviewDeleted
ProductRatingUpdated

## 9. Integration

- Customer Service: reviewer identity.
- Order Service: purchase verification.
- Product Service: product information.
- Search Service: review rating indexing.
- Notification Service: moderation and response notifications.

## 10. Security

- Validate customer permissions.
- Prevent spam and abusive submissions.
- Apply rate limits.
- Validate uploaded images.
- Protect personal information.
- Audit moderation actions.

## 11. Testing

Test review eligibility, duplicate submissions, rating aggregation, moderation, permissions, image validation, and concurrent updates.

## 12. Implementation Status

This document defines the target Review and Rating Management Architecture.

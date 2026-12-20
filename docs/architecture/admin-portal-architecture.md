
# Admin Portal Architecture

## 1. Purpose

Define the architecture of the MagNet administrative portal used to manage platform operations.

## 2. Technology

- React and TypeScript.
- Responsive UI.
- REST APIs.
- OpenAPI-generated API clients.
- OAuth2/OIDC authentication.
- Role-based access control.

## 3. Administrative Modules

- Dashboard.
- Customer management.
- Product management.
- Category management.
- Inventory management.
- Order management.
- Payment management.
- Fulfillment management.
- Promotion management.
- Review moderation.
- Pricing management.
- Notification management.
- Reports and analytics.
- User and role administration.
- Audit history.
- System configuration.

## 4. Architecture

The Admin Portal communicates with backend services through the API Gateway.

It must not connect directly to microservice databases.

## 5. Security

- Authorization Code with PKCE where appropriate.
- MFA for privileged accounts.
- Role-based permissions.
- Session management.
- Secure token storage.
- CSRF and XSS protection.
- Administrative action confirmation.
- Audit logging.
- Least-privilege access.

## 6. Proposed Roles

- SUPER_ADMIN
- ADMIN
- PRODUCT_MANAGER
- INVENTORY_MANAGER
- ORDER_MANAGER
- FINANCE_MANAGER
- SUPPORT_AGENT
- FULFILLMENT_MANAGER
- MARKETING_MANAGER
- REPORT_VIEWER

Permissions should be granular and configurable.

## 7. Frontend Structure

apps/admin-portal/
- src/app
- src/features
- src/components
- src/layouts
- src/services
- src/hooks
- src/routes
- src/types
- src/utils
- src/styles

## 8. API Integration

All backend requests pass through the API Gateway.

API clients should use typed contracts and centralized error handling.

## 9. Testing

- Component testing.
- Unit testing.
- API integration testing.
- Role and permission testing.
- End-to-end testing.
- Accessibility testing.
- Security testing.

## 10. Deployment

Build the frontend as a versioned artifact or container image and deploy through the established CI/CD and GitOps pipelines.

## 11. Implementation Status

This document defines the target Admin Portal Architecture.

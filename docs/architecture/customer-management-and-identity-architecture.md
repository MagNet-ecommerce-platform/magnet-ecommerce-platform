
# Customer Management and Identity Architecture

## 1. Purpose

This document defines the customer management and identity architecture of the MagNet eCommerce Platform.

It describes customer registration, authentication, authorization, customer profile management, address management, account security, and integration with other microservices.

The architecture separates identity and authentication responsibilities from customer business information.

## 2. Architecture Objectives

- Provide secure customer registration.
- Support customer authentication and authorization.
- Manage customer profiles.
- Manage customer addresses.
- Support account verification.
- Support password recovery.
- Support customer account activation and deactivation.
- Implement role-based access control.
- Protect customer information.
- Support administrative customer management.
- Provide secure APIs for other microservices.

## 3. Service Responsibilities

### 3.1 Identity Service

Identity Service manages:

- User registration credentials.
- Authentication.
- Password management.
- Password hashing.
- Access tokens.
- Refresh tokens.
- Token validation.
- Multi-factor authentication.
- Account verification.
- Password recovery.
- Login history and security events.
- Roles and permissions.
- Account lockout policies.

Identity Service is responsible for answering:

Who is the user, and is the user authenticated?

### 3.2 Customer Service

Customer Service manages:

- Customer profiles.
- First name and last name.
- Email address.
- Phone number.
- Customer preferences.
- Customer addresses.
- Customer account status.
- Customer communication preferences.
- Customer profile history.

Customer Service is responsible for answering:

What customer information is associated with this identity?

### 3.3 Service Boundary

Identity Service owns authentication and identity records.

Customer Service owns customer business profiles.

Other microservices must not directly access either service's database.

## 4. High-Level Architecture

```mermaid
flowchart TD
    CUSTOMER[Customer]
    ADMIN[Administrator]
    FRONTEND[Storefront / Admin Portal]
    GATEWAY[API Gateway]

    IDENTITY[Identity Service]
    CUSTOMER_SERVICE[Customer Service]

    IDB[(Identity Database)]
    CDB[(Customer Database)]
    KAFKA[Apache Kafka]

    CUSTOMER --> FRONTEND
    ADMIN --> FRONTEND
    FRONTEND --> GATEWAY

    GATEWAY --> IDENTITY
    GATEWAY --> CUSTOMER_SERVICE

    IDENTITY --> IDB
    CUSTOMER_SERVICE --> CDB

    IDENTITY --> KAFKA
    CUSTOMER_SERVICE --> KAFKA
```

## 5. Customer Registration Workflow

Proposed registration process:

1. Customer opens the registration page.
2. Customer submits registration information.
3. Frontend sends the request to API Gateway.
4. Identity Service validates registration credentials.
5. Identity Service creates the identity account.
6. Customer Service creates the customer profile.
7. Verification process is initiated.
8. Customer verifies email or phone number.
9. Account becomes eligible for login according to the configured verification policy.

The registration workflow should handle partial failures.

For example, if identity creation succeeds but customer profile creation fails, the system should provide a retry or reconciliation mechanism.

Avoid assuming that a distributed transaction can atomically update both databases.

## 6. Customer Authentication Workflow

The proposed authentication architecture uses OAuth 2.0 and OpenID Connect.

For public clients, use Authorization Code Flow with PKCE.

Authentication process:

1. Customer opens the application.
2. Customer initiates login.
3. Identity Service authenticates the customer.
4. Identity Service issues appropriate tokens.
5. Client uses the access token when calling protected APIs.
6. API Gateway validates the access token.
7. Business services enforce the permissions relevant to their operations.

Token security requirements:

- Short-lived access tokens.
- Secure refresh-token handling.
- Refresh-token rotation where supported.
- Token revocation.
- Appropriate issuer and audience validation.
- Secure HTTPS communication.
- Protection against token leakage.

## 7. Customer Data Model

Recommended customer fields:

| Field | Description |
|---|---|
| id | Unique customer identifier |
| identity_id | Corresponding identity account |
| first_name | Customer first name |
| last_name | Customer last name |
| email | Customer email |
| phone_number | Customer phone |
| status | Customer status |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Example customer table:

```sql
CREATE TABLE customers (
    id UUID PRIMARY KEY,
    identity_id UUID NOT NULL UNIQUE,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255),
    phone_number VARCHAR(30),
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The identity_id is a reference to an Identity Service identifier.

It is not a cross-database foreign key.

The Customer Service must validate identity references through service integration or trusted events.

## 8. Customer Address Management

Customers should be able to maintain multiple addresses.

Address types may include:

- HOME.
- WORK.
- BILLING.
- SHIPPING.
- OTHER.

Recommended address fields:

```text
id
customer_id
address_type
recipient_name
phone_number
country
region
city
sub_city
street
postal_code
additional_information
is_default
created_at
updated_at
```

Address management capabilities:

- Add address.
- Update address.
- Delete address.
- Set default address.
- Retrieve customer addresses.
- Validate required address fields.

The design should support different address formats across countries.

## 9. Customer Account Lifecycle

Proposed customer statuses:

- PENDING_VERIFICATION.
- ACTIVE.
- SUSPENDED.
- LOCKED.
- DEACTIVATED.

Example lifecycle:

```mermaid
stateDiagram-v2
    [*] --> PENDING_VERIFICATION
    PENDING_VERIFICATION --> ACTIVE
    ACTIVE --> SUSPENDED
    SUSPENDED --> ACTIVE
    ACTIVE --> LOCKED
    LOCKED --> ACTIVE
    ACTIVE --> DEACTIVATED
    SUSPENDED --> DEACTIVATED
```

Account status and authentication status should remain separate concepts.

For example, a customer profile can be active while the identity account is temporarily locked due to repeated failed login attempts.

## 10. Roles and Permissions

Initial proposed roles:

### Customer roles

- CUSTOMER.
- VIP_CUSTOMER.

### Administrative roles

- ADMIN.
- CUSTOMER_SUPPORT.
- CUSTOMER_MANAGER.
- SECURITY_ADMIN.

Example permissions:

```text
customer:read
customer:create
customer:update
customer:deactivate
customer:address:read
customer:address:update
identity:account:lock
identity:account:unlock
identity:role:assign
```

Administrative permissions should follow the principle of least privilege.

Customer users must only access their own profile and addresses.

Administrative access must be explicitly authorized and audited.

## 11. Password and Account Security

Security requirements:

- Store passwords using a strong adaptive password hashing algorithm such as Argon2id or BCrypt.
- Never store plaintext passwords.
- Enforce secure password policies.
- Apply login rate limiting.
- Apply account lockout or progressive delay policies.
- Support secure password reset.
- Protect verification tokens.
- Use short-lived verification links.
- Support MFA where appropriate.
- Log security-related events.
- Never include passwords, access tokens, or sensitive authentication data in logs.

Password reset must not reveal whether an email address or phone number is registered.

## 12. Customer REST APIs

### Customer APIs

```text
POST   /api/v1/customers
GET    /api/v1/customers/me
PUT    /api/v1/customers/me
PATCH  /api/v1/customers/me
GET    /api/v1/customers/{id}
PATCH  /api/v1/customers/{id}/status
```

### Customer Address APIs

```text
POST   /api/v1/customers/me/addresses
GET    /api/v1/customers/me/addresses
GET    /api/v1/customers/me/addresses/{addressId}
PUT    /api/v1/customers/me/addresses/{addressId}
DELETE /api/v1/customers/me/addresses/{addressId}
PATCH  /api/v1/customers/me/addresses/{addressId}/default
```

### Identity APIs

```text
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
POST /api/v1/auth/verify-email
POST /api/v1/auth/verify-phone
POST /api/v1/auth/forgot-password
POST /api/v1/auth/reset-password
POST /api/v1/auth/change-password
```

Authentication endpoints should follow the selected OAuth2/OIDC provider's supported protocols rather than implementing token issuance independently without a clear security design.

## 13. Database Architecture

Identity Service:

```text
identity_database
├── users
├── credentials
├── roles
├── permissions
├── user_roles
├── role_permissions
├── refresh_tokens
├── account_verification
├── password_reset_requests
└── security_events
```

Customer Service:

```text
customer_database
├── customers
├── customer_addresses
├── customer_preferences
├── customer_contacts
└── customer_audit_history
```

Each service owns its database.

Use Flyway for database schema migrations.

Use UUID identifiers for distributed service references.

Sensitive identity information must have stricter access controls than ordinary customer profile information.

## 14. Integration with Other Microservices

Customer Service and Identity Service integrate with:

- Order Service.
- Cart Service.
- Checkout Service.
- Payment Service.
- Notification Service.
- Promotion Service.
- API Gateway.

Example:

```mermaid
flowchart TD
    IDENTITY[Identity Service]
    CUSTOMER[Customer Service]
    ORDER[Order Service]
    CART[Cart Service]
    CHECKOUT[Checkout Service]
    PAYMENT[Payment Service]
    NOTIFICATION[Notification Service]

    IDENTITY --> CUSTOMER
    CUSTOMER --> ORDER
    CUSTOMER --> CART
    CUSTOMER --> CHECKOUT
    CHECKOUT --> PAYMENT
    CUSTOMER --> NOTIFICATION
```

Services should use stable customer identifiers rather than querying the Customer Service database directly.

Use REST for synchronous operations and Kafka events for asynchronous integration where appropriate.

## 15. Customer Events

Proposed events:

```text
CustomerRegistered
CustomerProfileCreated
CustomerProfileUpdated
CustomerAddressCreated
CustomerAddressUpdated
CustomerDeactivated
IdentityVerified
IdentityAccountLocked
IdentityAccountUnlocked
PasswordChanged
```

Events should include:

- eventId.
- eventType.
- eventVersion.
- occurredAt.
- producer.
- correlationId.
- customerId or identityId.
- event data.

Avoid including passwords, authentication tokens, or unnecessary personal information in events.

## 16. Privacy and Data Protection

The platform should implement:

- Data minimization.
- Purpose limitation.
- Encryption in transit.
- Encryption at rest.
- Access logging.
- Role-based access controls.
- Secure data retention.
- Customer data correction processes.
- Account deletion or anonymization workflows where legally appropriate.
- Protection of personal information in application logs.

Personal data must not be exposed through unauthorized APIs or monitoring dashboards.

## 17. Testing Strategy

Required test areas:

### Identity Service

- Registration.
- Login.
- Invalid credentials.
- Token validation.
- Token expiration.
- Refresh-token rotation.
- Password reset.
- Account lockout.
- MFA.
- Authorization.

### Customer Service

- Profile creation.
- Profile update.
- Duplicate identity reference.
- Address creation.
- Address update.
- Default address management.
- Customer access isolation.
- Administrative access control.

### Integration Testing

- Identity and Customer Service integration.
- Kafka event publication.
- Event consumer reliability.
- API Gateway token validation.
- Registration failure and recovery.
- Service unavailability and retry handling.

## 18. Implementation Roadmap

1. Establish Identity Service.
2. Establish Customer Service.
3. Configure PostgreSQL databases.
4. Configure Flyway migrations.
5. Implement identity account management.
6. Implement customer profile management.
7. Implement customer address management.
8. Integrate OAuth2/OIDC.
9. Implement JWT validation.
10. Implement RBAC.
11. Implement email and phone verification.
12. Implement password recovery.
13. Integrate Notification Service.
14. Implement Kafka events.
15. Add automated tests.
16. Containerize both services.
17. Integrate CI/CD and GitOps deployment.

## 19. Implementation Status

This document defines the target customer management and identity architecture.

Identity Service and Customer Service will be implemented incrementally.

The final identity provider, MFA mechanisms, verification channels, and account security policies must be confirmed during implementation and security review.

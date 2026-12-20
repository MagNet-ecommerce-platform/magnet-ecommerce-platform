
# Application Development Standards and Coding Guidelines

## 1. Purpose

This document defines software development standards and coding guidelines for the MagNet eCommerce Platform.

All microservices should follow these standards to ensure consistency, maintainability, security, testability, and reliability.

## 2. Technology Standards

| Area | Standard Technology |
|---|---|
| Programming Language | Java 21 |
| Backend Framework | Spring Boot |
| Security | Spring Security |
| ORM | Hibernate |
| Persistence | Spring Data JPA |
| Database | PostgreSQL |
| Caching | Redis |
| Messaging | Apache Kafka |
| Build Tool | Maven |
| Unit Testing | JUnit 5 |
| Mocking | Mockito |
| Integration Testing | Testcontainers |
| API Documentation | OpenAPI / Swagger |
| Containerization | Docker |
| CI/CD | GitHub Actions |

Framework and library versions must be managed consistently and updated through controlled dependency changes.

## 3. Microservice Development Principles

Every microservice should:

- Have a clearly defined business responsibility.
- Own its business data.
- Expose documented APIs.
- Maintain independent deployment capability.
- Implement authentication and authorization.
- Provide health and readiness endpoints.
- Support centralized logging and monitoring.
- Include automated tests.
- Follow consistent error-handling standards.
- Avoid unnecessary coupling with other services.

## 4. Recommended Project Structure

Use package-by-feature organization.

Example Product Service:

```text
product-service/
├── src/
│   ├── main/
│   │   ├── java/com/magnet/product/
│   │   │   ├── ProductServiceApplication.java
│   │   │   ├── config/
│   │   │   ├── common/
│   │   │   ├── product/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   ├── dto/
│   │   │   │   ├── mapper/
│   │   │   │   └── exception/
│   │   │   └── category/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── entity/
│   │   │       └── dto/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/migration/
│   └── test/
│       └── java/com/magnet/product/
├── Dockerfile
├── pom.xml
└── README.md
```

## 5. Package Responsibilities

### Controller

Responsibilities:
- Receive HTTP requests.
- Validate request input.
- Call application services.
- Return appropriate HTTP responses.

Controllers must not contain complex business logic.

### Service

Responsibilities:
- Implement business rules.
- Coordinate repositories.
- Manage transactions.
- Coordinate domain operations.

### Repository

Responsibilities:
- Database access.
- Query execution.
- Persistence operations.

### Entity

Responsibilities:
- Represent service-owned database records.
- Define persistence relationships and constraints.

Entities should not be exposed directly through public REST APIs.

### DTO

Responsibilities:
- Define API request and response structures.
- Control which information is exposed.
- Support input validation.

### Mapper

Responsibilities:
- Convert between entities and DTOs.
- Keep transformation logic consistent.

## 6. Naming Conventions

| Component | Convention | Example |
|---|---|---|
| Class | PascalCase | ProductService |
| Method | camelCase | createProduct() |
| Variable | camelCase | productName |
| Constant | UPPER_SNAKE_CASE | MAX_RETRY_COUNT |
| Package | lowercase | com.magnet.product |
| Database table | snake_case | product_categories |
| Database column | snake_case | created_at |
| REST endpoint | lowercase plural | /api/v1/products |

Use descriptive names that communicate business meaning.

## 7. REST API Development Standards

Use RESTful resource-based APIs.

Example endpoints:

```text
GET    /api/v1/products
GET    /api/v1/products/{id}
POST   /api/v1/products
PUT    /api/v1/products/{id}
PATCH  /api/v1/products/{id}
DELETE /api/v1/products/{id}
```

Standards:

- Use appropriate HTTP methods.
- Return correct HTTP status codes.
- Validate incoming requests.
- Use pagination for collection endpoints.
- Use consistent error responses.
- Document APIs with OpenAPI.
- Avoid exposing internal database structures.
- Use API versioning for breaking changes.

## 8. DTO and Validation Standards

Example request DTO:

```java
public record CreateProductRequest(

    @NotBlank
    @Size(max = 255)
    String name,

    @NotBlank
    String sku,

    @NotNull
    @DecimalMin("0.01")
    BigDecimal price,

    @NotBlank
    @Pattern(regexp = "^[A-Z]{3}$")
    String currency

) {}
```

Validation must occur at API boundaries and important business rules must also be enforced in the service layer.

## 9. Exception Handling

Use centralized exception handling through @RestControllerAdvice.

Example:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            EntityNotFoundException exception) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(exception.getMessage());
    }
}
```

Production implementations should return a consistent structured error response and avoid exposing stack traces or internal technical details.

## 10. Logging Standards

Use structured application logging.

Recommended levels:

- ERROR: Unexpected failures requiring investigation.
- WARN: Potential problems or recoverable failures.
- INFO: Important business and application lifecycle events.
- DEBUG: Diagnostic information for development.

Include correlation identifiers where possible.

Never log:

- Passwords.
- Access tokens.
- Secret keys.
- Full payment card information.
- Sensitive customer information.

## 11. Transaction Management

Use Spring @Transactional where appropriate.

Example:

```java
@Transactional
public Product createProduct(CreateProductRequest request) {
    Product product = productMapper.toEntity(request);
    return productRepository.save(product);
}
```

Guidelines:

- Keep transactions short.
- Avoid remote API calls inside database transactions.
- Use appropriate transaction boundaries.
- Use Saga patterns for multi-service workflows.
- Use idempotency for retryable operations.

## 12. Security Standards

All services must follow:

- Spring Security.
- OAuth2 and OpenID Connect where applicable.
- JWT validation.
- Role-based access control.
- Input validation.
- HTTPS.
- Secure secrets management.
- Least-privilege access.
- Rate limiting at appropriate boundaries.
- Audit logging for sensitive operations.

Authorization must be enforced at the appropriate service boundary, not only at the API Gateway.

## 13. Testing Standards

### Unit Testing

Use JUnit 5 and Mockito.

Test:
- Business rules.
- Service methods.
- Validation logic.
- Error conditions.

### Integration Testing

Use Testcontainers where practical to test integration with real dependencies such as PostgreSQL and Kafka.

Test:
- Database operations.
- Repository queries.
- REST endpoints.
- Messaging integrations.
- Security configuration.

### API Testing

Use automated integration tests and API collections where useful.

### Test Coverage

Coverage thresholds should be established as project quality gates. Coverage percentage alone does not guarantee test quality.

## 14. Code Quality Standards

Recommended practices:

- Follow SOLID principles.
- Avoid duplicated business logic.
- Prefer constructor injection.
- Keep methods focused.
- Avoid unnecessary complexity.
- Use immutable objects where practical.
- Handle exceptions explicitly.
- Avoid hardcoded configuration.
- Remove unused code.
- Review dependencies regularly.

## 15. Git and Pull Request Standards

Use feature branches.

Example:

```text
main
develop
feature/product-management
feature/customer-registration
bugfix/payment-validation
hotfix/order-processing
release/v1.0.0
```

Pull requests should include:

- Clear description.
- Related issue or task.
- Implementation summary.
- Testing evidence.
- Configuration or migration changes.
- Reviewer approval.

Do not push unreviewed changes directly to protected branches.

## 16. API Documentation

Every service should maintain OpenAPI documentation.

Documentation should include:

- Endpoint description.
- Request parameters.
- Request body.
- Response schema.
- HTTP status codes.
- Authentication requirements.
- Error responses.
- Example requests and responses.

## 17. Dependency Management

- Use Maven dependency management.
- Keep dependencies updated.
- Avoid unnecessary libraries.
- Scan dependencies for known vulnerabilities.
- Pin and review versions.
- Avoid introducing unmaintained libraries.
- Use automated dependency update tools where appropriate.

## 18. Definition of Done

A feature is considered complete when:

- Business requirements are implemented.
- Code follows project standards.
- Unit tests pass.
- Integration tests pass where applicable.
- Security requirements are addressed.
- API documentation is updated.
- Code review is completed.
- CI pipeline succeeds.
- Deployment configuration is updated where necessary.
- Relevant technical documentation is updated.

## 19. Implementation Status

These standards define the target development practices for MagNet.

They will be applied incrementally as the microservices are implemented.

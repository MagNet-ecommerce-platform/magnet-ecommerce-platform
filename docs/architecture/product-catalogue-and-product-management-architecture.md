
# Product Catalogue and Product Management Architecture

## 1. Purpose

This document defines the product catalogue architecture and product management capabilities of the MagNet eCommerce Platform.

It establishes product data structures, business rules, product lifecycle management, product APIs, database design, and integration with other microservices.

## 2. Objectives

- Maintain centralized product catalogue information.
- Support product creation and management.
- Support product categories and subcategories.
- Support unique SKU identification.
- Support product variants and attributes.
- Support product images and media.
- Support product pricing information.
- Enable product search and filtering.
- Support product publication workflows.
- Provide secure product management APIs.

## 3. Product Service Responsibilities

Product Service is responsible for:

- Product creation.
- Product updates.
- Product deletion or deactivation.
- Product catalogue management.
- Category management.
- SKU management.
- Product attributes.
- Product variants.
- Product images and media references.
- Product descriptions.
- Product publication.
- Product search metadata.

Product Service does not own:

- Stock quantities.
- Stock reservations.
- Payment transactions.
- Customer shopping carts.
- Order lifecycle.

These responsibilities belong to their respective microservices.

## 4. Product Architecture

```mermaid id="j4s0kz"
flowchart TD
    ADMIN[Admin Portal]
    CUSTOMER[Customer Storefront]

    ADMIN --> API[API Gateway]
    CUSTOMER --> API

    API --> PRODUCT[Product Service]

    PRODUCT --> DB[(PostgreSQL)]
    PRODUCT --> MEDIA[Media Storage]
    PRODUCT --> KAFKA[Kafka]

    KAFKA --> SEARCH[Search Service - Future]
    KAFKA --> OTHER[Other Consumers]

    CUSTOMER --> INV[Inventory Service]
    INV --> INVDB[(Inventory Database)]
```

Product information is managed by Product Service.

Media files should be stored in object storage or an approved media platform, with references and metadata maintained by Product Service.

Inventory availability is retrieved from Inventory Service or an appropriate read model.

## 5. Product Data Model

A product should contain the following information:

| Field | Description |
|---|---|
| id | Unique product identifier |
| sku | Product stock keeping unit |
| name | Product name |
| slug | SEO-friendly product identifier |
| description | Product description |
| brand | Product brand |
| category_id | Product category |
| status | Product publication status |
| currency | Product pricing currency |
| base_price | Base product price |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Recommended data type:

- UUID for product identifiers.
- VARCHAR for SKU.
- VARCHAR for product name.
- TEXT for description.
- NUMERIC for monetary values.
- TIMESTAMPTZ for timestamps.

## 6. Product Categories

Categories organize products into logical groups.

Example:

```text
Electronics
├── Computers
│   ├── Laptops
│   └── Desktop Computers
├── Mobile Devices
│   ├── Smartphones
│   └── Tablets
└── Accessories
    ├── Keyboards
    └── Mice

Fashion
├── Men
├── Women
└── Children
```

Category capabilities:

- Create category.
- Update category.
- Delete or deactivate category.
- Define parent category.
- Assign products.
- Manage category ordering.
- Manage category images.

Categories should support hierarchical relationships.

## 7. Product Variants

Products may have multiple variants.

Examples:

- Size.
- Color.
- Storage capacity.
- Material.
- Model.

Example:

```text
Product: Smartphone

Variants:
- Black / 128GB
- Black / 256GB
- White / 128GB
- White / 256GB
```

Each purchasable variant should have its own unique SKU.

Inventory should be tracked against the appropriate purchasable SKU or variant identifier.

## 8. Product Attributes

Product attributes provide additional product characteristics.

Examples:

| Product Type | Attributes |
|---|---|
| Laptop | Processor, RAM, Storage |
| Smartphone | Screen Size, Camera, Storage |
| Clothing | Size, Color, Material |
| Furniture | Width, Height, Material |

Attributes should support category-specific definitions where required.

## 9. Product Pricing

Product Service maintains catalogue pricing information.

Pricing capabilities may include:

- Base price.
- Currency.
- Sale price.
- Effective pricing period.
- Price history.

The initial design should define whether Product Service owns the authoritative selling price or whether a separate Pricing Service will be introduced.

Promotion Service manages discount eligibility and campaign rules.

Checkout must validate the final payable amount using authoritative pricing and promotion rules.

Use NUMERIC rather than floating-point data types for monetary values.

## 10. Product Lifecycle

Proposed product statuses:

- DRAFT.
- PENDING_APPROVAL.
- ACTIVE.
- INACTIVE.
- ARCHIVED.

Example lifecycle:

```mermaid id="y62r4c"
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_APPROVAL
    PENDING_APPROVAL --> ACTIVE
    PENDING_APPROVAL --> DRAFT
    ACTIVE --> INACTIVE
    INACTIVE --> ACTIVE
    INACTIVE --> ARCHIVED
    ACTIVE --> ARCHIVED
```

Only authorized users should publish or archive products.

## 11. Product Image and Media Management

Product images should be stored in object storage or an approved media service.

Product Service should maintain:

- Media identifier.
- Product identifier.
- Media URL or storage reference.
- Image type.
- Display order.
- Primary image indicator.
- Alternative text.

Recommended capabilities:

- Multiple product images.
- Image validation.
- Image resizing.
- Thumbnail generation.
- Image optimization.
- Secure upload.
- Content-type validation.

Large image files should not be stored directly in PostgreSQL.

## 12. Product Database Design

Recommended initial tables:

```text
products
categories
product_variants
product_attributes
product_attribute_values
product_images
product_category_mappings
```

Example product table:

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY,
    sku VARCHAR(100) NOT NULL UNIQUE,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL UNIQUE,
    description TEXT,
    brand VARCHAR(150),
    category_id UUID,
    base_price NUMERIC(19, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The category relationship should be enforced within the Product Service database.

If categories are shared across multiple product groupings, a separate mapping table may be used.

## 13. Product REST APIs

Recommended endpoints:

### Product Management

```text
POST   /api/v1/products
GET    /api/v1/products
GET    /api/v1/products/{id}
PUT    /api/v1/products/{id}
PATCH  /api/v1/products/{id}
DELETE /api/v1/products/{id}
```

### Category Management

```text
POST   /api/v1/categories
GET    /api/v1/categories
GET    /api/v1/categories/{id}
PUT    /api/v1/categories/{id}
DELETE /api/v1/categories/{id}
```

### Product Variants

```text
POST   /api/v1/products/{id}/variants
GET    /api/v1/products/{id}/variants
PUT    /api/v1/products/{id}/variants/{variantId}
DELETE /api/v1/products/{id}/variants/{variantId}
```

### Product Publication

```text
POST /api/v1/products/{id}/publish
POST /api/v1/products/{id}/deactivate
POST /api/v1/products/{id}/archive
```

## 14. Product Search and Filtering

Product search should support:

- Product name.
- SKU.
- Brand.
- Category.
- Price range.
- Product status.
- Product attributes.
- Sorting.
- Pagination.

The initial implementation may use PostgreSQL search capabilities.

A dedicated search engine such as Elasticsearch or OpenSearch may be introduced when search complexity and scale justify it.

## 15. Product Events

Product Service should publish relevant business events.

Examples:

```text
ProductCreated
ProductUpdated
ProductPublished
ProductDeactivated
ProductArchived
ProductVariantCreated
ProductPriceUpdated
```

Events should contain:

- Event identifier.
- Event type.
- Event version.
- Occurrence timestamp.
- Product identifier.
- Correlation identifier.
- Relevant event data.

Use the transactional outbox pattern to improve reliability between database updates and event publication.

## 16. Product Security

Security requirements:

- Only authorized users can manage products.
- Product publication requires appropriate permission.
- Validate all incoming data.
- Validate uploaded media.
- Restrict media upload size.
- Protect administrative APIs.
- Audit product changes.
- Prevent unauthorized price modifications.
- Use secure service-to-service communication.

## 17. Product Testing

Testing should cover:

- Product creation.
- Product update.
- Duplicate SKU validation.
- Category assignment.
- Variant management.
- Product publication.
- Product deactivation.
- Product search.
- Pagination.
- Authorization.
- Media upload validation.
- Database migration.

## 18. Implementation Roadmap

1. Create Product Service.
2. Establish Spring Boot project structure.
3. Configure PostgreSQL.
4. Integrate Flyway.
5. Implement Product entity and repository.
6. Implement Category management.
7. Implement Product APIs.
8. Implement product validation.
9. Implement product variants.
10. Implement product media management.
11. Implement product search.
12. Integrate Kafka events.
13. Add automated tests.
14. Containerize the service.
15. Integrate the service into CI/CD and GitOps.

## 19. Implementation Status

This document defines the target Product Catalogue architecture.

Product Service implementation, database schemas, APIs, media management, and event integration will be developed incrementally.

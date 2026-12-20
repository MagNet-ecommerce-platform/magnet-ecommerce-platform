
# Search and Product Discovery Architecture

## 1. Purpose

This document defines the Search and Product Discovery Architecture of the MagNet eCommerce Platform.

It describes how customers discover products through search, categories, filters, sorting, autocomplete, and product recommendations.

The architecture aims to provide fast, relevant, scalable, and user-friendly product discovery.

## 2. Architecture Objectives

- Provide fast product searches.
- Support full-text search.
- Support product filtering.
- Support sorting and pagination.
- Provide autocomplete suggestions.
- Support category-based browsing.
- Support product attribute searches.
- Improve search relevance.
- Support product indexing and synchronization.
- Provide search analytics.
- Support future personalized recommendations.

## 3. Search Service Responsibilities

The Search Service owns:

- Product search queries.
- Search index management.
- Search filtering.
- Search sorting.
- Autocomplete.
- Search suggestions.
- Search result ranking.
- Search analytics.
- Search index synchronization.

The Search Service does not own the authoritative product catalogue.

Product Service remains the source of truth for product information.

## 4. High-Level Architecture

```mermaid
flowchart TD
    CUSTOMER[Customer Storefront]
    ADMIN[Admin Portal]
    GATEWAY[API Gateway]
    SEARCH[Search Service]
    INDEX[(OpenSearch / Elasticsearch)]
    PRODUCT[Product Service]
    KAFKA[Apache Kafka]
    ANALYTICS[Search Analytics]

    CUSTOMER --> GATEWAY
    ADMIN --> GATEWAY
    GATEWAY --> SEARCH
    SEARCH --> INDEX

    PRODUCT --> KAFKA
    KAFKA --> SEARCH
    SEARCH --> INDEX
    SEARCH --> ANALYTICS
```

## 5. Search Technology

Proposed technologies:

- OpenSearch or Elasticsearch for distributed product search.
- Spring Boot for Search Service APIs.
- Apache Kafka for product indexing events.
- PostgreSQL as the authoritative product data store.
- Redis optionally for frequently requested search results.
- Prometheus and Grafana for monitoring.

Technology selection should consider operational complexity, licensing, performance, and hosting requirements.

For initial development, PostgreSQL full-text search may be sufficient. OpenSearch or Elasticsearch can be introduced when search requirements and product volume justify a dedicated search engine.

## 6. Searchable Product Information

Search indexes may contain:

- Product ID.
- Product name.
- SKU.
- Product description.
- Brand.
- Category.
- Subcategory.
- Product attributes.
- Product tags.
- Search keywords.
- Price information.
- Availability information.
- Product status.
- Product image references.

The search index is a derived representation, not the authoritative product database.

## 7. Search Capabilities

### 7.1 Full-Text Search

Customers should be able to search using:

- Product names.
- Product descriptions.
- SKU.
- Brand names.
- Product categories.
- Product keywords.

Example:

```text
GET /api/v1/search?q=wireless+headphones
```

### 7.2 Filtering

Supported filters may include:

- Category.
- Brand.
- Price range.
- Availability.
- Product attributes.
- Rating.
- Discount status.

Example:

```text
GET /api/v1/search?category=electronics&minPrice=100&maxPrice=500
```

### 7.3 Sorting

Supported sorting options:

- Relevance.
- Price ascending.
- Price descending.
- Newest.
- Best rated.
- Popularity.

### 7.4 Pagination

Example:

```text
GET /api/v1/search?q=laptop&page=0&size=20
```

Use appropriate pagination strategies for large result sets. Deep pagination should be limited where search-engine performance would be affected.

## 8. Autocomplete and Search Suggestions

The search experience should provide suggestions while customers type.

Example:

Customer types:

```text
wire...
```

Suggestions:

```text
wireless headphones
wireless mouse
wireless keyboard
wireless charger
```

Autocomplete may use:

- Prefix matching.
- Search-as-you-type fields.
- Popular search terms.
- Product names.
- Product categories.
- Brand names.

Apply appropriate rate limiting to autocomplete requests.

## 9. Product Indexing Architecture

Product Service remains the authoritative source.

When a product is created or updated:

1. Product Service saves the product.
2. Product Service publishes a product event.
3. Search Service consumes the event.
4. Search Service transforms the product information.
5. Search Service updates the search index.
6. Product becomes searchable.

Proposed events:

```text
ProductCreated
ProductUpdated
ProductActivated
ProductDeactivated
ProductDeleted
ProductPriceUpdated
ProductAvailabilityUpdated
```

Use transactional outbox publishing to avoid losing events when database updates succeed but event publication fails.

## 10. Search Index Structure

Example index:

```text
magnet-products-v1
```

Illustrative document:

```json
{
  "productId": "uuid",
  "sku": "MAG-001",
  "name": "Wireless Headphones",
  "description": "Bluetooth wireless headphones",
  "brand": "Example Brand",
  "category": "Electronics",
  "price": 250.00,
  "currency": "USD",
  "availability": "IN_STOCK",
  "status": "ACTIVE",
  "tags": [
    "wireless",
    "bluetooth",
    "audio"
  ]
}
```

Search index fields and mappings should be designed according to actual product catalogue requirements.

## 11. Search Relevance

Search ranking may consider:

- Exact product-name matches.
- SKU matches.
- Brand matches.
- Category matches.
- Description matches.
- Product popularity.
- Customer engagement.
- Product availability.

Relevance rules should be configurable and tested using representative search queries.

Business ranking must not silently override accurate search results or hide products that customers are entitled to see.

## 12. Search APIs

### Product Search

```text
GET /api/v1/search
```

### Autocomplete

```text
GET /api/v1/search/autocomplete
```

### Search Suggestions

```text
GET /api/v1/search/suggestions
```

### Category Search

```text
GET /api/v1/search/categories/{categoryId}
```

### Search Filters

```text
GET /api/v1/search/filters
```

### Search Analytics

```text
POST /api/v1/search/analytics
```

Analytics endpoints should validate input and avoid collecting unnecessary personal information.

## 13. Search Database and Index Management

Recommended logical structure:

```text
search_service
├── search_configuration
├── search_synonyms
├── search_stop_words
├── search_analytics
├── popular_search_terms
└── search_index_metadata
```

The search engine maintains its own derived product index.

Search configuration and analytics may be stored in PostgreSQL.

## 14. Index Synchronization and Recovery

The architecture should support:

- Event-driven incremental updates.
- Full index rebuilds.
- Scheduled reconciliation.
- Index versioning.
- Failed indexing retries.
- Dead Letter Queue.
- Index health monitoring.

Use versioned indexes and aliases to support controlled index replacement.

Example:

```text
magnet-products-v1
magnet-products-v2
magnet-products-current
```

A new index should be populated and validated before switching the application alias.

## 15. Search Caching

Redis may cache:

- Popular searches.
- Category results.
- Autocomplete suggestions.
- Frequently requested filters.

Caching should use appropriate expiration policies.

Invalidate or refresh affected cache entries after relevant product updates.

Avoid caching customer-specific results under shared cache keys.

## 16. Security Requirements

- Protect administrative search configuration.
- Validate and sanitize search input.
- Apply API rate limits.
- Prevent unauthorized access to unpublished products.
- Avoid exposing internal product information.
- Secure service-to-service communication.
- Apply role-based access control.
- Audit administrative search configuration changes.

## 17. Monitoring and Observability

Monitor:

- Search request volume.
- Search response time.
- Search error rate.
- Search index size.
- Indexing delay.
- Failed indexing events.
- Kafka consumer lag.
- Cache hit ratio.
- Zero-result search queries.
- Autocomplete response time.

Integrate with:

- Prometheus.
- Grafana.
- Loki.
- OpenTelemetry.

## 18. Testing Strategy

### Functional Testing

- Product search.
- Full-text search.
- Filtering.
- Sorting.
- Pagination.
- Autocomplete.
- Category browsing.
- Search relevance.

### Integration Testing

- Product Service integration.
- Kafka event processing.
- OpenSearch or Elasticsearch integration.
- Redis caching.

### Performance Testing

- Concurrent search requests.
- Large product catalogue.
- Autocomplete performance.
- Indexing throughput.
- Search latency.

### Reliability Testing

- Search engine unavailable.
- Duplicate product events.
- Failed indexing.
- Full index rebuild.
- Delayed Kafka events.

## 19. Technology Stack

| Component | Technology |
|---|---|
| Backend | Java 21 |
| Framework | Spring Boot |
| Search Engine | OpenSearch / Elasticsearch |
| Messaging | Apache Kafka |
| Database | PostgreSQL |
| Cache | Redis |
| API | REST / OpenAPI |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Deployment | Helm / Argo CD |
| Monitoring | Prometheus / Grafana |
| Logging | Loki |
| Tracing | OpenTelemetry |

## 20. Implementation Roadmap

1. Establish Search Service.
2. Configure Spring Boot.
3. Define search API contracts.
4. Configure PostgreSQL for search configuration.
5. Deploy the selected search engine.
6. Define product search mappings.
7. Implement product indexing.
8. Integrate Kafka product events.
9. Implement full-text search.
10. Implement filtering.
11. Implement sorting and pagination.
12. Implement autocomplete.
13. Implement search suggestions.
14. Implement search analytics.
15. Implement index rebuild and recovery.
16. Integrate Redis caching where justified.
17. Implement automated tests.
18. Containerize Search Service.
19. Integrate CI/CD and GitOps.

## 21. Implementation Status

This document defines the target Search and Product Discovery Architecture.

Search capabilities, indexing, autocomplete, and search analytics will be implemented incrementally as part of the MagNet eCommerce Platform development.
```

## 3. Commit the file

Commit message:

`Add search and product discovery architecture`

Click **Commit changes**.

## 4. Important architecture decision

For MagNet, I recommend starting with PostgreSQL full-text search during early development if the catalogue and search requirements are still modest.

Introduce OpenSearch or Elasticsearch when advanced relevance, autocomplete, faceted filtering, or search scale justify the additional infrastructure.

This avoids adding unnecessary infrastructure too early.

---

## Next: Step 39 — Promotion and Discount Management Architecture

We will cover promotion campaigns, coupon codes, discount rules, eligibility, validation, usage limits, and integration with Checkout and Pricing Services.

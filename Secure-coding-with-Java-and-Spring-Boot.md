# Secure coding with Java and Spring Boot
* [OWASP API Top 10](https://owasp.org/www-project-api-security/)
* [OWASP Top 10 API Security Risks – 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)

## Demo with Spring Boot
* spring-boot-starter-web
* spring-boot-starter-validation
* spring-boot-starter-security
  * For Authentication and Authorization.
* spring-boot-starter-data-jpa


## 
OWASP API Risk (2023) | Mitigation Strategy in Spring Boot | Code Implementation Notes
-- | -- | --
API1: Broken Object Level Authorization (BOLA) | Implement resource-level authorization checks. | Use SecurityContextHolder or @AuthenticationPrincipal to get the current user's ID/Role. Always check that the resource being accessed (e.g., a specific Product) is owned by or authorized for the current user before proceeding with any operation (Read, Update, Delete).
API2: Broken Authentication | Use secure, standard authentication mechanisms. | Implement robust Spring Security configuration (e.g., JWT, OAuth 2.0). Ensure strong password hashing (e.g., bcrypt) and secure token storage/transmission (HTTPS only).
API3: Broken Object Property Level Authorization | Use Data Transfer Objects (DTOs) for all external data interactions. | NEVER pass entity objects directly into controllers/services. Use separate DTOs for Create, Update, and Read operations to explicitly control which properties can be viewed or modified by the user.
API4: Unrestricted Resource Consumption | Implement Rate Limiting and Payload Size Limits. | Rate Limiting: Use libraries like Bucket4j or Spring Cloud Gateway. Payload Limits: Configure application servers (e.g., Tomcat) to limit max request size.
API5: Broken Function Level Authorization (BFLA) | Enforce access control based on roles/permissions. | Use Spring Security's expression-based access control (@PreAuthorize("hasRole('ADMIN')")) on controller methods to ensure only authorized roles can access functions (e.g., only 'ADMIN' can delete a product).
API6: Unrestricted Access to Sensitive Business Flows | Implement advanced controls for business logic. | Apply multi-factor authentication, CAPTCHAs, or complex throttling/logic checks on high-value business flows (e.g., checkout, money transfer, account creation).
API7: Server Side Request Forgery (SSRF) | Validate all user-supplied URLs and destinations. | If your API processes external URLs, strictly validate the protocol (only http/https), enforce allow-lists for domains/IPs, and block reserved IPs (127.0.0.1, private networks).
API8: Injection | Use Parameterized Queries/Prepared Statements and input validation. | Spring Data JPA handles SQL injection. Always use @Valid and JSR-303 annotations (@NotNull, @Size, etc.) on DTOs to validate and sanitize all user input.
API9: Improper Inventory Management | Versioning and Deprecation Strategy. | Use proper API versioning (/v1/products). Clearly deprecate and remove older, insecure versions.
API10: Unsafe Consumption of APIs | Treat all external services as untrusted. | Use a dedicated service (ExternalApiService) with: 1. Timeouts (HttpClient connection/request), 2. Circuit Breaker (to block traffic after successive failures), and 3. Strict Output Validation (Deserialization to a strong-typed DTO to prevent schema or type manipulation).

## Demo
* Authentication & BFLA (API2 & API5): Basic Spring Security setup with roles
  * Username and password
  * Token-based such as JWT
* BOLA (API1): Authorization check (if (!product.getOwnerId().equals(currentUserId))) before performing an action on a specific resource
* DTOs (API3): Separation of the internal Product entity from the external ProductCreateDTO and ProductResponseDTO
* API4: Unrestricted Resource Consumption (Rate Limiting)
  * [Bucket4j](https://github.com/bucket4j/bucket4j)
    * Java rate-limiting library based on token-bucket algorithm
* API7: Server Side Request Forgery (SSRF) 
  * fetch external resource

## API Testing

Goal | Method/Endpoint | User | Expected Result | OWASP Principle Tested
-- | -- | -- | -- | --
API2: Broken Auth | GET /api/v1/products | Unauthenticated (No Auth header) | 401 Unauthorized | Authentication Failure
API5: BFLA | DELETE /api/v1/products/p001 | user1 (ROLE_USER) | 403 Forbidden | Function Level Auth (USER cannot DELETE)
API1: BOLA Success | PUT /api/v1/products/p003 | user1 (Owner) | 200 OK | Object Level Auth (Owner can UPDATE)
API1: BOLA Failure | PUT /api/v1/products/p002 | user1 (Not Owner) | 403 Forbidden | Broken Object Level Auth (Cannot touch admin's resource)
API3/8: DTO/Injection | POST /api/v1/products | user1 | 400 Bad Request | Input Validation Failure (@Size, @NotBlank)
API4: Server Side Request Forgery (SSRF)  | GET /api/v1/fetch-external | - | - | -


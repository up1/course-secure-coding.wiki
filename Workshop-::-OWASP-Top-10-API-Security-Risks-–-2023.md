# OWASP Top 10 API Security Risks – 2023
* https://owasp.org/API-Security/editions/2023/en/0x11-t10/
* Workshop
  * NodeJS
  * Docker

## 1. Broken Object Level Authorization (BOLA)
* Insecure access to objects by ID (e.g., /api/users/123)

* Working with 
  * Check token
  * RBAC (Role-Based Access Control)
  * JWT-based authentication

## 2. Broken Authentication
* Flaws in login/token logic
  * Insecure Login with Hardcoded Check

* Working with 
  * bcrypt + JWT
  * Rate limiting
  * 2FA
  * Refresh token strategy

## 3. Broken Object Property Level Authorization
* Users modify restricted properties (e.g., role: 'admin')
* Attackers can manipulate sensitive properties (like role, isAdmin, or accountStatus) by sending extra fields in their request payload. This often happens when devs blindly trust the client input.

* Working with
  * role-based authorization logic
  * input validation

## 4. Unrestricted Resource Consumption
* Abuse of APIs with large payloads or many requests
* When an API does not limit resource usage, attackers can
  * Send large payloads
  * Spam requests (DoS)
  * Exploit pagination to dump all records

## 5. Broken Function Level Authorization
* Accessing admin-only routes as a regular user
* APIs expose sensitive admin routes, and the backend does not check user roles before allowing access
* This leads to unauthorized users accessing restricted functionality (like deleting users, changing roles, etc.)

## 6. Unrestricted Access to Sensitive Business Flows
* Abuse of workflows like password resets or promotions
* APIs expose sensitive business logic (like coupon redemption, password reset, etc.) without any abuse protection
  * no rate limiting, no CAPTCHA, no validation.

## 7. Server Side Request Forgery (SSRF)
* Backend fetches URLs based on user input
* When APIs fetch remote URLs based on user input, attackers can abuse them to:
  * Access internal services (e.g., http://localhost:8000)
  * Read metadata (e.g., AWS EC2 instance metadata)
  * Scan internal network

## 8. Security Misconfiguration
* Missing headers, verbose errors, misconfigured CORS
* APIs expose sensitive data or behaviors due to insecure defaults, such as:
  * Missing HTTP security headers
  * Verbose error messages
  * Misconfigured CORS
  * Debug endpoints left open

## 9. Improper Inventory Management
* Exposure of undocumented/dev/staging endpoints
* APIs are exposed without proper tracking or control. Examples:
  * Undocumented dev/staging/test endpoints accessible in production
  * Old/deprecated APIs still deployed
  * Hidden APIs easily discoverable via brute force or tools

## 10. Unsafe Consumption of APIs
* Trusting external APIs without validation
* An API consumes data from external sources without validating it. If the response is:
  * Malicious
  * Poorly structured
  * Unexpected
* It can lead to:
  * Remote code execution (RCE)
  * Business logic failures
  * Denial of service (DoS)

* Solutions
  * validation
  * domain allowlisting
  * logging/alerting for invalid sources

Target endpoint
```
{
  "username": "<script>alert('xss')</script>",
  "role": "admin",
  "isActive": true
}
```


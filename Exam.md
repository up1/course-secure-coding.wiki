
## 1. What is the main purpose of secure coding practices in system development ?
* A. Reduce code complexity
* **B. Prevent security vulnerabilities**
* C. Improve system performance only
* D. Minimize development time

## 2. In STRIDE, what does the "S" stand for ?
* **A. Spoofing**
* B. Spamming
* C. Security
* D. Stealth

## 3. Which of the following is NOT part of STRIDE ?
* A. Denial of Service
* B. Information Disclosure
* C. Repudiation
* D. **Penetration Testing**

## 4. Which vulnerability is at the top of the OWASP Top 10 list ?
* A. **Broken Access Control**
* B. SQL Injection
* C. Security Misconfiguration
* D. Cross-Site Scripting (XSS)

## 5. SQL Injection primarily affects which part of a system ?
* **A. Database queries**
* B. Operating system kernel
* C. File storage system
* D. Application UI design

## 6. In ISO 27001 A.14, why is security testing important before system deployment ?
* A. To reduce user training needs
* B. To meet compliance requirements
* **C. To identify and fix vulnerabilities early**
* D. To increase coding speed

## 7. Which of the following is a secure coding best practice ?
* A. Hardcoding passwords
* **B. Input validation and sanitization**
* C. Disabling security logs
* D. Ignoring API error handling

## 8. In STRIDE, which threat type corresponds to unauthorized modification of data ?
* A. Spoofing
* **B. Tampering**
* C. Information Disclosure
* D. Repudiation

## 9. OWASP Top 10 includes “Security Misconfiguration.” Which example best illustrates it ?
* **A. Leaving default admin credentials enabled**
* B. Using parameterized queries
* C. Enabling HTTPS with strong TLS
* D. Implementing input sanitization

## 10. Under ISO 27001 A.14, secure development policy requires ?
* A. Disabling error logs in production
* B. Using open-source libraries without review
* **C. Following coding standards and secure design principles**
* D. Avoiding software updates to maintain stability

## 11. An attacker intercepts communication and reads sensitive data. In STRIDE, this is ?
* A. Spoofing
* B. Tampering
* **C. Information Disclosure**
* D. Denial of Service

## 12. Which of the following is an example of Broken Access Control in OWASP Top 10 ?
* **A. User accessing admin panel without authorization**
* B. SQL Injection in login form
* C. Cross-Site Scripting on profile page
* D. Weak hashing algorithm for passwords

## 13. What is the key difference between STRIDE “Repudiation” and “Spoofing” ?
* **A. Repudiation denies an action; Spoofing pretends to be someone else**
* B. Repudiation modifies data; Spoofing deletes data
* C. Repudiation targets servers; Spoofing targets clients
* D. Repudiation is about DoS; Spoofing is about SQL Injection

## 14. What is the most effective way to ensure security requirements are integrated into the software development life cycle (SDLC) ?
* A. Perform penetration testing only at the end of development
* **B. Integrate security requirements into design, coding, and testing phases (shift-left security)**
* C. Outsource all development to third parties
* D. Rely only on automated static code analysis tools

## 15. A microservices-based application is vulnerable to Broken Object Level Authorization (BOLA). Which strategy is most effective for mitigation ?
* A. Relying on client-side validation of requests
* **B. Enforcing authorization checks on every object reference at the API level**
* C. Using input sanitization only
* D. Deploying a Web Application Firewall (WAF) without code changes

## 16. Which OWASP Top 10 risk is most relevant when an API leaks sensitive data due to overly verbose error messages ?
* A. Security Misconfiguration
* B. Cryptographic Failures
* **C. Information Disclosure (A03:2021 Sensitive Data Exposure)**
* D. Insecure Design

## 17. Which mitigation best reduces the risk of mass assignment vulnerabilities in APIs (where attackers bind unexpected parameters to objects) ?
* A. Disable API documentation
* **B. Implement strict whitelisting of accepted input fields**
* C. Use only GET methods
* D. Encrypt all incoming API requests

## 18. A web app fails to properly validate user input before processing, resulting in possible business logic flaws. Which OWASP category applies ?
* **A. Insecure Design**
* B. Cryptographic Failures
* C. Security Misconfiguration
* D. Injection

## 19. A vulnerable web application allows an attacker to force the backend to fetch malicious external resources via crafted URLs. This is an example of ?
* A. Broken Access Control
* **B. Server-Side Request Forgery (SSRF)**
* C. Cryptographic Failures
* D. Security Misconfiguration

## 20. To avoid XSS attacks (part of Injection category), which secure coding practice should be followed ?
* A. Store all scripts in external files only
* **B. Use output encoding and proper input validation**
* C. Disable browser caching
* D. Restrict user password length
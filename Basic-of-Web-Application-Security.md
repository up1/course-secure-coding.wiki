# Basic of Web Application Security

## 1.SQL Injection (SQLi)
* Attacker injects malicious SQL queries into an input field to manipulate the database.

SQL
```
SELECT * FROM users WHERE username = 'admin' AND password = 'password';
```

Input
```
' OR 1=1 --
```

After concatenation
```
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

## 2. Cross-Site Scripting (XSS)
* Attacker injects malicious JavaScript into a webpage, which executes on users' browsers

HTML code
```
<input type="text" name="comment" placeholder="Enter your comment">

```

Input
```
<script>alert('Hacked!');</script>
```

## 3. Cross-Site Request Forgery (CSRF)
* Attacker tricks a user into unknowingly making a request that changes data 
  * Changing a password 
  * Transferring money

HTML code
```
<form action="https://bank.com/change-password" method="POST">
  <input type="hidden" name="new-password" value="hacked123">
  <input type="submit" value="Submit">
</form>
```

User input
* If a logged-in user clicks on a malicious link, their password is changed without consent.

## 4. Insecure Authentication & Session Management
* Attackers exploit weak password policies, session hijacking, or missing MFA to gain unauthorized access

Example :: stores session IDs in URL 
* https://example.com/dashboard?sessionid=123456
  * If an attacker steals this URL, they can impersonate the user

## 5. Security Misconfigurations
* Exposing sensitive data due to misconfigured security settings

Examples
* Default configuration
* API responses leaking sensitive details

```
{
  "error": "Invalid login",
  "debug_info": "Password does not match for user: admin"
}
```

## 6. Sensitive Data Exposure
* Storing credentials or personal data in plaintext

```
INSERT INTO users (username, password) VALUES ('admin', 'password123');
```




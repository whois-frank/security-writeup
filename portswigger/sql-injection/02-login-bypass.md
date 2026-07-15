# SQL Injection Vulnerability Allowing Login Bypass

**Platform:** PortSwigger Web Security Academy
**Category:** SQL Injection
**Difficulty:** Apprentice
**Status:** Solved
**Lab:** [Login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass)

## Summary

Bypassed application authentication entirely by injecting a SQL comment into the login form's username field, eliminating the password check without needing valid credentials. Demonstrates how the same class of vulnerability that leaks data can also fully compromise access control.

## Objective

The login function is vulnerable to SQL injection. Goal: log in as the `administrator` user without knowing the password.

## Recon

- The login form submits a `username` and `password`, which almost certainly build a query like:
```sql
  SELECT * FROM users WHERE username = 'x' AND password = 'y'
```
- Since the goal is authentication bypass rather than data extraction, the approach is to make the query true for the `administrator` row while nullifying the password check entirely.

## Exploitation Steps

1. Intercepted the login POST request in Burp Suite.
2. Modified the `username` parameter to inject a known valid username followed by a comment that strips out the password check: username=administrator'--
3. 3. Left the `password` field as an arbitrary value (or blank) since it's commented out of the query and never evaluated.
4. Forwarded the request.

## Payload
  administrator'--
This closes the string after `administrator`, then comments out the rest of the query (`AND password = '...'`), so the query effectively becomes:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'
```

Only the `username = 'administrator'` condition is evaluated — no password required.

## Result

Logged in directly as `administrator`, no valid password needed. Lab marked as solved.

## Lessons Learned

- Login bypass via SQLi doesn't require guessing or extracting a password at all — commenting out the password check entirely is often faster and simpler than trying to make a `password = ''` condition true.
- This reinforces why parameterized queries/prepared statements matter: the vulnerability exists purely because user input is concatenated directly into the query string instead of being treated as data.
- Compared to the previous lab (data retrieval via `OR 1=1`), this is a good example of the *same underlying flaw* being exploited toward a completely different objective (auth bypass vs. data disclosure) — the technique adapts to the goal.

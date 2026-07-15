# SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

**Platform:** PortSwigger Web Security Academy
**Category:** SQL Injection
**Difficulty:** Apprentice
**Status:** Solved
**Lab:** [Retrieve hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)

## Summary

Identified and exploited a classic SQL injection vulnerability in a product filter, using an always-true condition to bypass an application-level restriction and expose data the app was designed to hide. A foundational demonstration of how unsanitized input in a `WHERE` clause can override intended access logic.

## Objective

The application filters products by category using a query structured like:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

Goal: perform a SQL injection attack that forces the application to display one or more unreleased products, bypassing the `released = 1` restriction.

## Recon

- Browsed the shop and identified the category filter as the injectable parameter — clicking a category changes the URL to something like `/filter?category=Gifts`.
- Sent this request to Burp Suite's Proxy/Repeater to manipulate it directly instead of going through the UI.
- The query structure (filter + a hidden `released` flag) suggested the injection point sits inside a `WHERE` clause with an `AND` condition I needed to neutralize.

## Setup Notes

This was one of my first labs using Burp Suite Community Edition end-to-end, so the initial setup had some friction worth documenting: Proxy was capturing traffic from every tab and background request, which buried the actual lab traffic in noise. I fixed this by narrowing HTTP history to the lab's specific host/scope instead of trying to read the full unfiltered traffic list, which made isolating the category filter request straightforward.

## Exploitation Steps

1. Intercepted the request that sets the `category` parameter in Burp Suite.
2. Modified the `category` value to break out of the string literal and inject a condition that's always true, which also short-circuits the `released = 1` check via operator precedence:
3. 3. Forwarded the modified request.

## Payload
    OR 1=1--
  This closes the original string (`'`), adds `OR 1=1` (always true), and comments out the rest of the query with `--` so the trailing `AND released = 1` is never evaluated.

## Result

The response returned all products in the table, including unreleased ones — confirming the query became:

```sql
SELECT * FROM products WHERE category = '' OR 1=1--' AND released = 1
```

Lab marked as solved.

## Lessons Learned

- Injection into a `WHERE` clause doesn't just need to make the query "true" — it needs to neutralize *every* condition that follows, which is why the SQL comment (`--`) at the end matters as much as the injected logic itself.
- Always confirm the exact query shape from lab context before guessing payloads — knowing there was a second `AND released = 1` condition made the comment placement obvious rather than trial-and-error.
- This is the simplest form of SQLi (auth/filter bypass via always-true condition) and is the foundation every later, more complex UNION-based attack builds on.
- Beyond the SQL technique itself, this lab taught me a practical Burp Suite lesson: setting scope/target filters early saves significant time versus scrolling through unrelated noise in the Proxy history.

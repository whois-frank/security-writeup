# SQL Injection UNION Attack — Retrieving Multiple Values in a Single Column

**Platform:** PortSwigger Web Security Academy
**Category:** SQL Injection — UNION attacks
**Difficulty:** Practitioner
**Status:** Solved
**Lab:** [Retrieve multiple values in a single column](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column)

## Summary

Extracted administrator credentials via UNION-based SQL injection under a constrained scenario with only one usable text column, using string concatenation to smuggle multiple data fields through it. Demonstrates that limited injection surface doesn't limit attacker creativity.

## Objective

Same end goal as the previous lab — dump `users.username` and `users.password` and log in as `administrator` — but this time the underlying query only returns **one** string-compatible column out of two total, forcing both values to be combined into that single column.

## Recon

- Confirmed column count and type as 2 columns total, but only *one* accepts string data:'+UNION+SELECT+NULL,'abc'--
This succeeded (second position is string-compatible); putting a string in the first position instead threw an error, ruling it out.
- With only one usable text column, `username` and `password` can't occupy separate columns like in the previous lab — they need to be concatenated into one string.

## Exploitation Steps

1. Confirmed the single usable string column (see Recon above).
2. Built a payload that concatenates `username` and `password` together into that one column, using a separator (`~`) so the two values are still readable/distinguishable in the output:'+UNION+SELECT+NULL,username||'~'||password+FROM+users--
3.  Forwarded the request and reviewed the response.
4. Split each returned string on the `~` separator to recover the individual username and password pairs.
5. Located the `administrator` row and logged in with the extracted credentials.

## Payload
'+UNION+SELECT+NULL,username||'~'||password+FROM+users--

## Result

The response displayed concatenated `username~password` strings for every row in the `users` table. Split the `administrator` entry on `~`, recovered the password, and logged in successfully. Lab marked as solved.

This one took a few attempts to get the concatenation syntax right before the response came back clean — worth expecting some iteration here rather than assuming the first payload will land.

## Lessons Learned

- A limited number of usable columns doesn't stop a UNION attack — string concatenation (`||` in this database, `+` or `CONCAT()` on others depending on the DBMS) lets you smuggle multiple fields through a single column.
- Choosing a separator that's unlikely to appear in the actual data (here, `~`) matters — a common character could make the output ambiguous to parse back apart.
- This lab is a good reminder that database differences matter: `||` is the concatenation operator on Oracle/PostgreSQL/SQLite-style databases, while MySQL would need `CONCAT()` instead — worth confirming the backend DBMS (via error messages or lab context) before assuming syntax.

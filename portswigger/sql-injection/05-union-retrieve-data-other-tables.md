# SQL Injection UNION Attack — Retrieving Data from Other Tables

**Platform:** PortSwigger Web Security Academy
**Category:** SQL Injection — UNION attacks
**Difficulty:** Practitioner
**Status:** Solved
**Lab:** [Retrieve data from other tables](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)

## Summary

Chained column-count and data-type reconnaissance into a full UNION-based attack that extracted administrator credentials from an unrelated database table, then used them to authenticate. Illustrates the real-world impact of SQL injection: a single input field led to complete account takeover.

## Objective

Combine the techniques from the previous two labs (column count + string-compatible columns) to pull real credentials out of a completely different table (`users`, with `username` and `password` columns) and use them to log in as `administrator`.

## Recon

- This lab's underlying query returns **two columns**, both string-compatible — confirmed with:'+UNION+SELECT+'abc','def'--
  Both test strings rendered without error, so both positions can safely hold text data.
- Knowing the target table/column names (`users.username`, `users.password`) up front removed the need for separate schema enumeration in this lab — in a real engagement without that information, this step would need `information_schema` enumeration first.

## Exploitation Steps

1. Confirmed both columns accept strings (see Recon above).
2. Replaced the two placeholder strings with an actual cross-table `SELECT` against `users`:'+UNION+SELECT+username,+password+FROM+users--
3. Forwarded the request and reviewed the response for the dumped credentials.
4. Located the `administrator` row among the returned username/password pairs.
5. Used those credentials on the login form to authenticate as `administrator`.

## Payload
'+UNION+SELECT+username,+password+FROM+users--
## Result

The product listing page rendered every row from the `users` table — usernames and passwords — directly alongside the normal product data. Logged in as `administrator` using the recovered credentials. Lab marked as solved.

## Lessons Learned

- This lab is where the previous two labs' techniques compound: column count + type identification aren't academic exercises, they're the exact prerequisites a UNION-based data exfiltration attack needs to succeed on the first real attempt.
- A UNION attack isn't limited to the original table at all — `FROM users` proves the injected query can pull from *any* table the database user has access to, which is the real danger of this class of vulnerability beyond just "reading hidden products."
- In a real-world/unlabeled scenario, table and column names wouldn't be handed to you — the next logical step beyond this lab is learning to enumerate schema via `information_schema.tables` / `information_schema.columns` before attempting extraction.

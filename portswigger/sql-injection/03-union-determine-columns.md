# SQL Injection UNION Attack — Determining the Number of Columns Returned by the Query

**Platform:** PortSwigger Web Security Academy
**Category:** SQL Injection — UNION attacks
**Difficulty:** Practitioner
**Status:** Solved
**Lab:** [Determine number of columns](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns)

## Summary

Performed the reconnaissance stage of a UNION-based SQL injection attack by systematically identifying the exact number of columns returned by a backend query. This step is a hard prerequisite for any subsequent data-extraction attack via UNION.

## Objective

Before any UNION-based attack can retrieve data from other tables, the number of columns returned by the original query must match the number of columns in the injected `UNION SELECT`. This lab's goal: determine that column count.

## Recon

- The product category filter reflects query results directly into the page, making it a UNION attack candidate (the response has to actually display the data for this technique to be useful).
- Sent the category filter request to Burp Repeater to iterate quickly.

## Exploitation Steps

1. Injected a single-column `UNION SELECT` with a null placeholder:'+UNION+SELECT+NULL--
   Result: error — the original query returns more than one column, so the column counts don't match.
2. Incremented the number of `NULL` values by one each attempt:'+UNION+SELECT+NULL,NULL--
'+UNION+SELECT+NULL,NULL,NULL--
3. Kept adding `NULL` columns until the error disappeared and the response rendered normally, now including an extra row of null values.

## Payload

Final working payload (this lab resolved at 2 columns):'+UNION+SELECT+NULL,NULL--
## Result

The response loaded without error and displayed an additional blank row where the `NULL,NULL` values were echoed back — confirming the underlying query returns exactly two columns. Lab marked as solved.

I didn't land on this immediately — my first couple of attempts errored out before I hit the right count, which is expected with this technique since it's inherently trial and error until the database stops complaining.

## Lessons Learned

- `NULL` is the standard placeholder for this technique because it's implicitly compatible with almost any data type in SQL — using a string or number risks a type-mismatch error that gives a false negative on the column count.
- An `ORDER BY n--` approach (incrementing `n` until it errors) is a faster alternative to reach the same result, but the direct `UNION SELECT NULL...` method used here doubles as a first confirmation that the UNION technique itself is viable on this injection point.
- This step is a hard prerequisite for every later UNION-based lab — get the column count wrong and every subsequent payload silently fails or errors out, so it's worth confirming carefully before moving on.

# SQL Injection UNION Attack — Finding a Column Containing Text

**Platform:** PortSwigger Web Security Academy
**Category:** SQL Injection — UNION attacks
**Difficulty:** Practitioner
**Status:** Solved
**Lab:** [Find a column containing text](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text)

## Summary

Fingerprinted which columns in a vulnerable query accept string data, a required step before any UNION-based attack can extract text like usernames or passwords. Shows how database type-checking behavior itself can be turned into a reconnaissance tool.

## Objective

Knowing the column count isn't enough — a UNION attack that extracts string data (like usernames or passwords) needs to know *which specific column(s)* accept string data. Goal: get the lab's provided random string value to appear in the response, proving that column is string-compatible.

## Recon

- Reused the column count established in the previous lab: this query returns **three columns**.
- The lab provides a unique random value to test with, so success is unambiguous — either that exact string shows up in the page or it doesn't.

## Exploitation Steps

1. Confirmed the 3-column baseline still works cleanly:'+UNION+SELECT+NULL,NULL,NULL--
2. Replaced each `NULL` with the lab's provided string value, one column position at a time:'+UNION+SELECT+'abcdef',NULL,NULL--
 If this errored (type mismatch), moved the string to the next position:'+UNION+SELECT+NULL,'abcdef',NULL--
...and so on until no error occurred and the value appeared on the page.

## Payload

Working payload (string-compatible column identified at position 2 in this run):'+UNION+SELECT+NULL,'abcdef',NULL--
## Result

The provided random string rendered directly in the product listing, confirming that column accepts string/text data — safe to use for extracting usernames, passwords, or other text fields in later attacks. Lab marked as solved.

Getting here took a few tries — my first placement of the string threw a type-mismatch error, so I had to shift it to the next column position before it worked. That back-and-forth is basically the whole technique.

## Lessons Learned

- Databases enforce type consistency across a `UNION`, so placing a string literal into a numeric or date column throws an error — this "trial by error" is actually a reliable, deterministic way to fingerprint each column's type, not just guesswork.
- Testing with a random/unique value (rather than something generic like `'test'`) removes ambiguity — there's no chance of confusing the injected value with pre-existing page content.
- This lab is the direct bridge between "I know how many columns exist" (previous lab) and "I can actually pull real data out" (next lab) — skipping this step and guessing wrong wastes far more time later.

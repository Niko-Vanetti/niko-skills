---
name: regex-master
description: "Regex Master. Write, explain, test, and debug regular expressions for any language and use case. Usar cuando: Use when writing regex patterns, validating text formats, parsing data, or understanding complex regex."
---

# Regex Master

## Purpose
Write, explain, test, and debug regular expressions for any language and use case.

## Trigger
Use when writing regex patterns, validating text formats, parsing data, or understanding complex regex.

## Behavior

### Regex Quick Reference
```
CHARACTERS
.       Any character except newline
\d      Digit [0-9]
\D      Non-digit
\w      Word character [a-zA-Z0-9_]
\W      Non-word character
\s      Whitespace (space, tab, newline)
\S      Non-whitespace

ANCHORS
^       Start of string
$       End of string
\b      Word boundary
\B      Non-word boundary

QUANTIFIERS
*       0 or more (greedy)
+       1 or more (greedy)
?       0 or 1 (optional)
{n}     Exactly n times
{n,m}   Between n and m times
*?      0 or more (lazy)
+?      1 or more (lazy)

GROUPS
(abc)   Capture group
(?:abc) Non-capture group
(?=abc) Positive lookahead
(?!abc) Negative lookahead
(?<=abc) Positive lookbehind
(?<!abc) Negative lookbehind

CHARACTER CLASSES
[abc]   Match a, b, or c
[^abc]  Not a, b, or c
[a-z]   Range a to z
[a-zA-Z0-9] Alphanumeric
```

### Common Patterns
```
Email:
/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/

URL:
/https?:\/\/[^\s/$.?#].[^\s]*/

Phone (flexible):
/[\+]?[(]?[0-9]{1,4}[)]?[-\s\.]?[(]?[0-9]{1,3}[)]?[-\s\.]?[0-9]{4,6}/

IPv4:
/^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$/

Date (YYYY-MM-DD):
/^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$/

Hex color:
/#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})$/

Strong password (min 8 chars, upper, lower, digit, special):
/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/

Slug (URL-safe):
/^[a-z0-9]+(?:-[a-z0-9]+)*$/

Credit card (basic):
/^[0-9]{13,19}$/
```

### JavaScript Regex Examples
```javascript
// Test (returns boolean)
/^\d+$/.test("12345");  // true

// Match (returns array or null)
"Hello World".match(/\b\w+\b/g);  // ["Hello", "World"]

// Replace
"foo bar".replace(/\s+/g, "-");  // "foo-bar"

// Named groups
const { year, month, day } = "2024-01-15".match(
  /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/
).groups;
```

## Rules
- Always test regex with edge cases: empty string, very long input, unicode
- Use non-capturing groups `(?:)` when you don't need the capture
- Prefer lazy `+?` over greedy `+` when matching content between delimiters
- Add comments for complex regex: `/pattern/x` (verbose mode in Python/Ruby)
- Use regex101.com or regexr.com to test and debug

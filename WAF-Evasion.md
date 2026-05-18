StingXSS detects WAFs automatically and applies the right evasion transforms before sending payloads.

## Auto-detection

```bash
stingxss -u "https://waf-protected.com/search?q=test" -v
# [*] WAF detected: Cloudflare (confidence: high)
# [*] Evasion strategy: unicode_escape
```

Supported WAFs: Cloudflare, Akamai, Imperva, AWS WAF, ModSecurity, Sucuri, F5 BIG-IP, Barracuda, Wordfence, FortiWeb.

## Manual override

Use `--evasion` to specify a transform chain. Transforms are applied left to right:

```bash
stingxss -u "https://target.com/search?q=test" --evasion unicode,case
```

Available transforms:

| Name | What it does |
|------|-------------|
| `case` | Mixed upper/lower case (`<ScRiPt>`) |
| `html` | HTML entity encode (`&lt;`, `&#60;`, etc.) |
| `unicode` | Unicode escape sequences (`<`) |
| `double` | Double URL encode (`%253c`) |
| `chunked` | Break tags with zero-width characters |
| `null` | Null byte injection |
| `newline` | Newline injection inside tags |
| `comment` | Break keywords with HTML comments (`<scr<!---->ipt>`) |
| `backtick` | Backtick attribute delimiters |
| `css` | CSS expression wrapping |
| `fromcharcode` | `String.fromCharCode(...)` encoding |
| `unescape` | `unescape('%3c')` encoding |

## Randomise payload order

Combine with `--randomize-payloads` to shuffle injection order and break sequential-pattern WAF rate limiting:

```bash
stingxss -u "https://target.com/search?q=test" --randomize-payloads
stingxss -u "https://target.com/search?q=test" --evasion unicode,case --randomize-payloads
```

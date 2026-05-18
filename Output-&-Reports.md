## JSON output

Raw findings as machine-readable JSON — pipe into other tools or store for later processing:

```bash
stingxss -u "https://target.com/search?q=test" -o results.json
stingxss -L urls.txt --level 2 -o results.json
```

## HTML report

Self-contained single file, no external dependencies:

```bash
stingxss -u "https://target.com/search?q=test" --report-html report.html
```

## SARIF

SARIF 2.1.0 output for GitHub code scanning, VS Code SARIF viewer, and other SAST tools:

```bash
stingxss -u "https://target.com/search?q=test" --report-sarif results.sarif
```

Upload to GitHub via the [code scanning API](https://docs.github.com/en/code-security/code-scanning), or open in any SARIF-compatible viewer.

## Combining outputs

```bash
stingxss -L urls.txt --level 2 \
  --report-html report.html \
  --report-sarif results.sarif \
  -o raw.json
```

## PoC generation

After confirming XSS, `--poc` prints ready-to-use exploitation payloads — cookie stealers, localStorage exfil, stealth wrappers:

```bash
stingxss -u "https://target.com/search?q=test" --poc
```

Combine with `--browser` to only generate PoC for browser-confirmed findings:

```bash
stingxss -u "https://target.com/" --crawl --level 2 --browser --poc -o results.json
```

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | No findings |
| `1` | One or more findings |
| `2` | Scan error |

Use exit codes in CI to fail pipelines on findings.

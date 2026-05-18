## Filter probing

Filter probing runs automatically on every reflected parameter. Before injecting XSS payloads, stingxss sends a single probe to map which special characters the server encodes or strips:

```
< > ' " \ / ; = ( )
```

Payloads that require blocked characters are skipped — fewer requests, fewer false starts, faster results.

Disable with `--no-probe-filter` if you need raw coverage with no pre-probing:

```bash
stingxss -u "https://target.com/search?q=test" --no-probe-filter
```

## Scan levels

`--level` controls payload depth and breadth:

| Level | Description |
|-------|-------------|
| `1` | Fast — small payload set, common contexts only |
| `2` | Balanced — default; broader payload set |
| `3` | Thorough — full payload set, all contexts, slower |

```bash
stingxss -u "https://target.com/" --crawl --level 3
```

## Custom payloads

Load extra payload files with `-f`. Files support `{marker}` template substitution:

```bash
stingxss -u "https://target.com/search?q=test" -f my_payloads.txt -f community.txt
```

## Rate limiting and delays

```bash
# Add a delay between requests (seconds)
stingxss -u "https://target.com/search?q=test" --delay 0.5

# Route through a proxy
stingxss -u "https://target.com/search?q=test" --proxy http://127.0.0.1:8080
```

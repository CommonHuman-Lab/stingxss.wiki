# Target Discovery via Dorking

`--dork` queries a search engine and prepends the discovered URLs to the target list before scanning. No API key required.

## Basic usage

```bash
# Discover injectable search pages on a domain, then scan them
stingxss --dork "site:example.com inurl:search"

# Combine with crawling for thorough coverage
stingxss --dork "inurl:q= filetype:php" --crawl --level 2 -o results.json
```

## Options

```bash
# Limit result count (default: 20)
stingxss --dork "site:example.com inurl:id=" --dork-max 50

# Choose search engine
stingxss --dork "site:example.com inurl:search" --dork-engine bing
stingxss --dork "inurl:q= site:example.com" --dork-engine all --dork-max 100
```

Supported engines: `ddg` (DuckDuckGo), `bing`, `yahoo`, `all`.

## Useful dork patterns

```
site:example.com inurl:search
site:example.com inurl:q=
site:example.com inurl:query=
inurl:id= filetype:php site:example.com
site:example.com inurl:redirect=
```

Discovered URLs are treated the same as `-u` or `-L` targets — all scan flags apply.

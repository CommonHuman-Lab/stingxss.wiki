## Form login

Authenticate once before scanning — stingxss maintains the session across all requests:

```bash
stingxss -u "https://target.com/app" \
  --login-url "https://target.com/login" \
  --login-user admin --login-pass secret
```

## HTTP authentication

```bash
# Basic
stingxss -u "https://target.com/api/search?q=test" \
  --auth-type basic --auth-cred "admin:secret"

# Digest
stingxss -u "https://target.com/api/search?q=test" \
  --auth-type digest --auth-cred "user:pass"

# NTLM (requires stingxss[ntlm])
stingxss -u "https://corp-intranet.example.com/search?q=test" \
  --auth-type ntlm --auth-cred "DOMAIN\\user:pass"
```

Install NTLM support:

```bash
pip install stingxss[ntlm]
```

## Session cookies and headers

Pass cookies and custom headers directly:

```bash
stingxss -u "https://target.com/dashboard" -c "session=abc123"
stingxss -u "https://target.com/api" -H "Authorization: Bearer <token>"
```

## OpenAPI / Swagger

Import all endpoints from a spec and scan them in one command:

```bash
stingxss -u "https://target.com/" --openapi https://target.com/openapi.json
stingxss -u "https://target.com/" --openapi /path/to/swagger.yaml --base-url https://target.com
```

## Browser crawl

Headless Chromium discovers JS-rendered routes before scanning. Use this for SPAs where the standard crawler misses dynamically loaded endpoints:

```bash
stingxss -u "https://target.com/" --browser-crawl --level 2
```

`--browser-crawl` is for discovery only. Use `--browser` separately for XSS execution confirmation.

```bash
pip install stingxss[browser]
```

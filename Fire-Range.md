The **StingXSS Fire Range** is a deliberately vulnerable Flask app that ships with [OctoRig](https://github.com/CommonHuman-Lab/OctoRig) (lab slot 8). It provides injectable endpoints that the scanner is verified against on every change.

## Starting the lab

```bash
# Start Fire Range (OctoRig required)
./octorig.sh start 8
```

## Running the scanner against it

```bash
stingxss -u "http://127.0.0.1:17477" --crawl --max-pages 100 --level 2 --report-html report.html
```

The Fire Range covers reflected, DOM, stored, CRLF, and header-injection endpoints — enough to exercise the full scanner surface.

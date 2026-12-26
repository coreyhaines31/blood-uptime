# blood-uptime

A small uptime checker written in [Blood](https://github.com/anomalyco/blood). Give it URLs; it requests each one and reports the HTTP status, the response time, whether the URL is up, and, for HTTPS, when the TLS certificate expires. It exits non-zero when something needs attention, so it fits in cron jobs, CI, and shell scripts.

It is one binary with no accounts, no hosted service, and no telemetry. It only talks to the URLs you give it.

> [!WARNING]
> **Blood is early pre-alpha.** The language and its libraries change between releases with no backward compatibility, and Blood's TLS and cryptography are unaudited. Treat this tool as a working v1 for monitoring your own services, not as a hardened security component.

```console
$ blood-uptime -t 1 http://127.0.0.1:18080/ok http://127.0.0.1:18080/broken http://127.0.0.1:18080/slow https://example.com/
UP      200      0 ms  http://127.0.0.1:18080/ok
ERROR   503      0 ms  http://127.0.0.1:18080/broken
DOWN      -         -  http://127.0.0.1:18080/slow  timed out (total)
UP      200     54 ms  https://example.com/  cert ok, expires 2027-02-22 (58 days)
4 checked: 2 up, 1 error status, 1 down
$ echo $?
1
```

## Build

You need:

- Blood **0.0.24**. `package.blood` pins this version, and it is the version the tests and CI run on.
- Clang 16 or newer.
- Linux x86-64 (Haswell, Zen, or newer), Linux arm64, or macOS 15+ on Apple Silicon. Blood's Windows support is experimental and this project has not been tried there.

Install Blood with its installer, then build:

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/coreyhaines31/blood-uptime
cd blood-uptime
blood pkg fetch                  # Blood's http and tls packages, pinned in package.lock
blood test                       # all tests run against loopback servers
blood build -o blood-uptime      # native binary in the current folder
```

If you already have a newer Blood, it reads the `toolchain: "0.0.24"` pin and switches to that version, asking before it downloads it.

## Run

```sh
blood-uptime https://example.com/ https://api.example.com/health
blood-uptime --file urls.txt
blood-uptime --json --timeout 5 --warn-days 30 --file urls.txt
```

| Option | Meaning |
|---|---|
| `URL...` | URLs to check, `http://` or `https://`. |
| `-f`, `--file PATH` | Read URLs from a file, one per line. Blank lines and lines starting with `#` are skipped. Repeatable; combines with URLs on the command line. |
| `-t`, `--timeout TIME` | Time limit per URL, in seconds (`10`) or milliseconds (`500ms`). Default 10 seconds. |
| `-w`, `--warn-days DAYS` | Fail when a certificate expires within this many days. Default 14. |
| `--json` | Print the report as JSON. |
| `-h`, `--help` / `-V`, `--version` | Help and version. |

Each URL gets one of three states:

- **up**: the server answered with a status below 400. Redirects are not followed, so a `301` counts as up and is reported as `301`.
- **error**: the server answered with 400 or above.
- **down**: no answer: a bad URL, DNS failure, refused connection, TLS failure (including an expired or untrusted certificate), or timeout.

For an HTTPS URL that answered, the report adds the certificate's expiry date, days remaining, and `ok`, `expiring` (within `--warn-days`), or `expired`.

The exit status is:

- `0` when every URL is up and no certificate is expired or expiring.
- `1` when any URL is down, answered 400 or above, or has an expired or expiring certificate.
- `2` when the command line or a URL file can't be used.

### JSON

`--json` prints the same results. Missing values are `null`, `ok` at the top is the run's verdict, and each result's `ok` says whether that URL passed.

```json
{
  "ok": true,
  "checked_at": "2026-12-26T20:46:21Z",
  "timeout_ms": 10000,
  "warn_days": 14,
  "results": [
    {
      "url": "https://example.com/",
      "state": "up",
      "ok": true,
      "http_status": 200,
      "response_ms": 40,
      "error": null,
      "cert": {
        "not_after": "2027-02-22T23:53:08Z",
        "days_remaining": 58,
        "state": "ok"
      },
      "cert_error": null
    }
  ]
}
```

`state` is `up`, `error`, or `down`. `cert_error` explains an HTTPS URL that answered but whose certificate could not be read.

## How it works

- The HTTP check sends one `GET` with Blood's `http` client and stops at the response headers, so `response_ms` is the time to the headers and large pages don't slow the check. The timeout applies to connecting, to waiting for headers, and to the whole request.
- The certificate check opens a second connection and runs a TLS 1.3 handshake with Blood's `tls` package, verifying the chain against the system's trusted roots. It keeps the leaf certificate's expiry date and hangs up without sending a request.
- Plain `http://` and private addresses such as `127.0.0.1` or `10.0.0.5` are allowed on purpose, so you can check internal health endpoints.

## Tests

`blood test` runs 27 tests, none of which use the internet:

- HTTP checks run against a loopback HTTP server started inside the test, covering 200, 301, 404, 503, a server slower than the timeout, a closed port, and an unsupported scheme.
- HTTPS checks run against a loopback TLS 1.3 server that presents certificates the tests mint with Blood's certificate writer: one expiring in 10 or 40 days, one already expired, one from an untrusted CA, and a server that never answers. A test CA stands in for the system's roots. This tests reading the expiry from a real handshake, not just the date arithmetic.
- Unit tests cover the date math at its edges (the exact warning boundary, one second past expiry, leap days, years 1950 and 9999), argument parsing, URL files, the exact text report, the JSON fields, and the exit status.

## Limits of v1

- **TLS 1.3 only.** Blood's TLS speaks TLS 1.3, so an HTTPS server that only supports TLS 1.2 is reported down, with a note that it may not support TLS 1.3.
- **IPv4 only.** A host with only IPv6 addresses is reported down.
- **An expired or untrusted certificate has no date.** Verification fails before the date can be kept, so the URL is reported down with the reason (for example `TLS: certificate expired`).
- **Leaf expiry only.** No revocation (OCSP or CRL) checks, and intermediate certificates' dates are not reported.
- **One request shape.** `GET` only, no redirects followed, no custom headers or authentication, and no checks on the response body.
- **One URL at a time.** URLs are checked in order, so a list of slow URLs takes up to the timeout for each.
- **No scheduling or alerting.** Run it from cron, CI, or a systemd timer and act on the exit status or JSON.
- Built and tested on Linux x86-64 only.

## License

MIT. See [LICENSE](LICENSE).

## Related

For security scans and alerts for small SaaS teams, see [HoneyWarden](https://www.honeywarden.com/).

## Other Blood primitives

Other small open-source tools in the same set of Blood primitives:

- [blood-analytics](https://github.com/coreyhaines31/blood-analytics): a small self-hosted collector for pageviews and custom events
- [blood-seo-crawler](https://github.com/coreyhaines31/blood-seo-crawler): crawls a site and reports SEO problems
- [blood-forms](https://github.com/coreyhaines31/blood-forms): a single-binary endpoint that stores HTML form submissions
- [blood-links](https://github.com/coreyhaines31/blood-links): a short-link and UTM redirector with click reports
- [blood-email-verifier](https://github.com/coreyhaines31/blood-email-verifier): checks whether an email address can receive mail
- [blood-sitemap](https://github.com/coreyhaines31/blood-sitemap): checks sitemaps and robots.txt, and generates sitemaps
- [blood-structured-data](https://github.com/coreyhaines31/blood-structured-data): checks a page's JSON-LD structured data
- [blood-og-image](https://github.com/coreyhaines31/blood-og-image): writes 1200x630 Open Graph PNG images
- [blood-link-preview](https://github.com/coreyhaines31/blood-link-preview): reads a page's title, description, and Open Graph and Twitter tags
- [blood-webhooks](https://github.com/coreyhaines31/blood-webhooks): stores incoming webhooks and forwards them with retries
- [blood-invoice](https://github.com/coreyhaines31/blood-invoice): renders an invoice PDF from JSON
- [blood-email-auth](https://github.com/coreyhaines31/blood-email-auth): checks a domain's SPF, DMARC, and DKIM records
- [blood-llms-txt](https://github.com/coreyhaines31/blood-llms-txt): checks that a site's llms.txt exists and has the usual shape

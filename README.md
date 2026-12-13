# http-headers-audit

A single-file Bash tool for passive HTTP(S) header recon of one target (domain, IP, or both).

For each target it:

1. Fetches the HTTPS and HTTP response headers
2. Checks whether HTTP redirects to HTTPS, and how
3. Audits 8 security headers and prints the **risk and impact** of each missing one

Optionally everything is written to one report file (colors in the terminal, plain text in the file). In interactive mode the tool asks whether to save, then for a directory and file name with defaults prefilled; press **Tab** in the directory field to complete folder names.

## Requirements

`bash` 4+, `curl`. Optional: `dig` (for domain/IP discovery).

## Usage

```bash
./http_headers_audit.sh -h

./http_headers_audit.sh                         # prompts for domain and IP
./http_headers_audit.sh example.com
./http_headers_audit.sh 203.0.113.10:8080       # custom port
./http_headers_audit.sh -d example.com:8443 -i 203.0.113.10:8443
./http_headers_audit.sh -p 8080 example.com     # default port for targets without one
./http_headers_audit.sh -L -o report.txt example.com   # follow redirects, custom report path
```

| Option | Meaning |
|---|---|
| `-d, --domain NAME[:PORT]` | Target domain |
| `-i, --ip ADDR[:PORT]` | Target IP (IPv6 needs brackets with a port: `[::1]:8443`) |
| `-p, --port PORT` | Default port for targets without their own |
| `-o, --output FILE` | Save the report to FILE without asking (suggested default `raw/headers/<target>_headers_report.txt`) |
| `--no-save` | Do not save a report and do not ask |
| `-L, --follow` | Audit the final page after following redirects |
| `-t, --timeout SEC` | Request timeout (default 10) |
| `-k, --insecure` | Ignore TLS errors (always on for IP targets) |

### Interactive discovery

- **Only an IP given:** offers to look up domains hosted on it (reverse DNS + reverse-IP lookup) and lets you pick one from a numbered menu.
- **Only a domain given:** offers to resolve its IP(s) and audit one.

With no terminal (piped / cron) no questions are asked; only the targets you supplied are audited.

## Notes

- The IP → domain lookup sends the IP (without the port) to `api.hackertarget.com`. Decline the prompt if you don't want that.
- The audit reads the first HTTPS response. A 3xx redirect carries no security headers, so use `-L` to audit the page the redirect lands on. If HTTPS is unavailable it falls back to the HTTP response.

## Legal

Only run this against systems you own or are explicitly authorized to test.

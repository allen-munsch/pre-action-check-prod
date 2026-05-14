# pre-action-check-prod

**POSIX `sh` sensitive-exposure audit for Linux / macOS / BSD**

A single portable script you can `curl | sh` to check your system for exposed secrets, bad permissions, and common misconfigurations — before you deploy to production.

## One-liners

```bash
# Full audit (colour on tty)
curl -sSL https://raw.githubusercontent.com/allen-munsch/pre-action-check-prod/main/pre-action-check-prod | sh

# CI / decision-gate (quiet, exit-code only)
curl -sSL https://raw.githubusercontent.com/allen-munsch/pre-action-check-prod/main/pre-action-check-prod | sh -s -- --ci

# JSON output for logging
curl -sSL https://raw.githubusercontent.com/allen-munsch/pre-action-check-prod/main/pre-action-check-prod | sh -s -- --json
```

> **Note:** When piping to `sh`, always use `sh -s --` before any script flags.
> `--ci` passed directly to `sh` becomes a shell option and breaks. `-s --` tells
> `sh` to read from stdin and forwards everything after `--` to the script.

## Safer (review first)

```bash
curl -sSLO https://raw.githubusercontent.com/allen-munsch/pre-action-check-prod/main/pre-action-check-prod
less pre-action-check-prod
sh pre-action-check-prod --ci
```

## What it checks (all read-only)

| # | Check | What fails |
|---|-------|------------|
| 1 | SSH keys | Private keys with group/other access; public keys writable by others |
| 2 | System security files | `/etc/shadow`, `/etc/sudoers`, etc. world-readable |
| 3 | Home-directory secrets | `.env`, `.netrc`, `.aws/credentials`, `.kube/config` world-readable |
| 4 | Cron directories | `/etc/cron.d`, crontabs world-writable |
| 5 | Web-server configs | nginx/apache `.conf`, `.pem`, `.key` world-readable |
| 6 | World-writable `/etc` | Any file under `/etc` with `o+w` |
| 7 | SUID/SGID binaries | Informational count (check for surprises) |
| 8 | Sticky-bit dirs | World-writable directories without the sticky bit |
| 9 | Docker socket | `/var/run/docker.sock` world or group accessible |
| 10 | Bonus | World-writable `/etc/passwd`, exposed `.git` dirs, web-root `.env` files |

## Flags

```bash
sh pre-action-check-prod           # full audit (colour on tty)
sh pre-action-check-prod -q        # only print failures & warnings
sh pre-action-check-prod --json    # machine-readable JSON to stdout
sh pre-action-check-prod --ci      # -q + exit codes only
sh pre-action-check-prod --help    # usage
```

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | All checks passed |
| 1 | One or more failures (exposure found) |
| 2 | Warnings only (review recommended) |

## CI integration

```yaml
# GitHub Actions example
- name: Pre-deploy security audit
  run: |
    curl -sSL https://raw.githubusercontent.com/allen-munsch/pre-action-check-prod/main/pre-action-check-prod | sh -s -- --ci
```

## Requirements

- POSIX `sh` (dash, bash --posix, ksh, zsh)
- `stat` (Linux or BSD/macOS)
- `find` (any POSIX-compatible)
- `sed`, `awk` (standard)

No root required (though some checks are deeper with root).

## Directions for Claude

This script is designed to be safe for LLM agents to read, understand, and execute. It:
- Never writes, deletes, or modifies
- Does purely read-only metadata inspection
- Exits with clear codes for integration into decision pipelines
- Works across Linux, macOS, and BSD without modification

## License

MIT

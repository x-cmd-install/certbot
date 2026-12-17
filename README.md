# certbot

[中文版本](./README.cn.md)

Certbot is EFF's tool to obtain certs from Let's Encrypt and (optionally) auto-enable HTTPS on your server.  It can also act as a client for any other CA that uses the ACME protocol.

[![x-cmd/install — certbot Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/certbot.svg)](https://x-cmd.com/install/certbot)

## Install

```sh
x install certbot
```

## Code insight

Total: **73,720** lines of code across **726** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Python | 58,140 | 5,379 | 11,859 | 366 |
| Bitbake | 6,302 | 3,421 | 1,709 | 238 |
| ReStructuredText | 2,687 | 0 | 933 | 97 |
| Sh | 2,066 | 520 | 346 | 20 |
| Json | 1,446 | 0 | 0 | 5 |

## OpenSSF Scorecard

Overall score: **6.9 / 10**

Lowest-scoring checks:

- **Packaging** (-1/10) — packaging workflow not detected
- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions
- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected

## Source

- **Upstream**: <https://github.com/certbot/certbot>
- **License**: NOASSERTION

## Release

- **Latest**: `v5.12.0` (2026-12-15)
- **Last commit**: 2026-12-17
- **Assets in release**: 19

## Popularity

- **Stars**: 33,389 · **Forks**: 3,512 · **Open issues**: 5,587 · **Contributors**: 506

## Totals (cumulative)

- **Releases**: 77 · **Merged PRs**: 4175 · **Open PRs**: 67 · **Closed issues**: 5468 · **Open issues**: 119 · **Commits**: 11499

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-17 | 2 | 20 | 4 | 6 | 4 | 37 |
| last60d | 2026-10-18 | 4 | 33 | 6 | 6 | 4 | 62 |
| 90d | 2026-09-18 | 4 | 41 | 8 | 8 | 5 | 70 |
| last180d | 2026-06-20 | 6 | 56 | 13 | 21 | 10 | 100 |
| 360d | 2025-12-22 | 11 | 124 | 22 | 57 | 32 | 211 |
| last720d | 2024-12-27 | 23 | 355 | 32 | 172 | 66 | 464 |

## Release assets

| Asset | Size | Target |
|-------|-----:|--------|
| [acme-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/acme-5.12.0.tar.gz) | 89.0 KiB | `native/unknown` |
| [certbot-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot-5.12.0.tar.gz) | 695.6 KiB | `native/unknown` |
| [certbot_apache-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_apache-5.12.0.tar.gz) | 5.9 KiB | `native/unknown` |
| [certbot_dns_cloudflare-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_cloudflare-5.12.0.tar.gz) | 17.5 KiB | `native/unknown` |
| [certbot_dns_digitalocean-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_digitalocean-5.12.0.tar.gz) | 14.2 KiB | `native/unknown` |
| [certbot_dns_dnsimple-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_dnsimple-5.12.0.tar.gz) | 12.0 KiB | `native/unknown` |
| [certbot_dns_dnsmadeeasy-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_dnsmadeeasy-5.12.0.tar.gz) | 12.1 KiB | `native/unknown` |
| [certbot_dns_gehirn-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_gehirn-5.12.0.tar.gz) | 12.0 KiB | `native/unknown` |
| [certbot_dns_google-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_google-5.12.0.tar.gz) | 24.5 KiB | `native/unknown` |
| [certbot_dns_linode-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_linode-5.12.0.tar.gz) | 12.2 KiB | `native/unknown` |
| [certbot_dns_luadns-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_luadns-5.12.0.tar.gz) | 11.9 KiB | `native/unknown` |
| [certbot_dns_nsone-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_nsone-5.12.0.tar.gz) | 12.0 KiB | `native/unknown` |
| [certbot_dns_ovh-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_ovh-5.12.0.tar.gz) | 12.4 KiB | `native/unknown` |
| [certbot_dns_rfc2136-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_rfc2136-5.12.0.tar.gz) | 16.4 KiB | `native/unknown` |
| [certbot_dns_route53-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_route53-5.12.0.tar.gz) | 15.3 KiB | `native/unknown` |
| [certbot_dns_sakuracloud-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_dns_sakuracloud-5.12.0.tar.gz) | 12.0 KiB | `native/unknown` |
| [certbot_nginx-5.12.0.tar.gz](https://github.com/certbot/certbot/releases/download/v5.12.0/certbot_nginx-5.12.0.tar.gz) | 6.4 KiB | `native/unknown` |
| [SHA256SUMS](https://github.com/certbot/certbot/releases/download/v5.12.0/SHA256SUMS) | 1.6 KiB | `other` |
| [SHA256SUMS.asc](https://github.com/certbot/certbot/releases/download/v5.12.0/SHA256SUMS.asc) | 659 B | `other` |

## Improve this data

Install metadata for certbot lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `certbot` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/certbot.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/261217.yml` · 2026-12-17T08:19:04Z._

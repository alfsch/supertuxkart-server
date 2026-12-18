# Vulnerabilities of 1.5.12 (linux/arm64)

Image: `ghcr.io/alfsch/supertuxkart-server@sha256:ffea121dacd73e4c2cfe4350652950256b87b80e55e24ca694f871c05f9e9818`

Releases with this image: `1.5.12`

Scanned 2026-12-18 UTC: **0 critical, 5 high** (fixable vulnerabilities of the Debian packages; the libraries compiled into the STK binary and the game data are not covered).

| Package | Installed | Fixed in | Severity | CVEs |
|---|---|---|---|---|
| `libc-bin` | `2.41-12+deb13u5` | `2.41-12+deb13u6` | HIGH | 1: CVE-2026-136270 |
| `libc6` | `2.41-12+deb13u5` | `2.41-12+deb13u6` | HIGH | 1: CVE-2026-136270 |
| `libzstd1` | `1.5.7+dfsg-1` | `1.5.7+dfsg-1+deb13u1` | HIGH | 1: CVE-2026-124851 |
| `login.defs` | `1:4.17.4-2` | `1:4.17.5-0+deb13u1` | HIGH | 1: CVE-2026-150246 |
| `passwd` | `1:4.17.4-2` | `1:4.17.5-0+deb13u1` | HIGH | 1: CVE-2026-150246 |


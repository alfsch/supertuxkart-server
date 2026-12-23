# Vulnerabilities of 1.5.10 (linux/amd64)

Image: `ghcr.io/alfsch/supertuxkart-server@sha256:5c5cbe5c08cb1e6dbbca14731dd010d27267237fed738137a19a1c9c24f55078`

Releases with this image: `1.5.10`

Scanned 2026-12-23 UTC: **0 critical, 11 high** (fixable vulnerabilities of the Debian packages; the libraries compiled into the STK binary and the game data are not covered).

| Package | Installed | Fixed in | Severity | CVEs |
|---|---|---|---|---|
| `libc-bin` | `2.41-12+deb13u5` | `2.41-12+deb13u6` | HIGH | 1: CVE-2026-136270 |
| `libc6` | `2.41-12+deb13u5` | `2.41-12+deb13u6` | HIGH | 1: CVE-2026-136270 |
| `libssl3t64` | `3.5.9-1~deb13u1` | `3.5.10-1~deb13u1` | HIGH | 2: CVE-2026-107494, CVE-2026-124709 |
| `libzstd1` | `1.5.7+dfsg-1` | `1.5.7+dfsg-1+deb13u1` | HIGH | 1: CVE-2026-124851 |
| `login.defs` | `1:4.17.4-2` | `1:4.17.5-0+deb13u1` | HIGH | 1: CVE-2026-150246 |
| `openssl` | `3.5.9-1~deb13u1` | `3.5.10-1~deb13u1` | HIGH | 2: CVE-2026-107494, CVE-2026-124709 |
| `openssl-provider-legacy` | `3.5.9-1~deb13u1` | `3.5.10-1~deb13u1` | HIGH | 2: CVE-2026-107494, CVE-2026-124709 |
| `passwd` | `1:4.17.4-2` | `1:4.17.5-0+deb13u1` | HIGH | 1: CVE-2026-150246 |


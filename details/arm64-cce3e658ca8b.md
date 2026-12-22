# Vulnerabilities of 1.5.0 to 1.5.4 (linux/arm64)

Image: `ghcr.io/alfsch/supertuxkart-server@sha256:cce3e658ca8bab13625affbe3410273d331288a537867a7f2a058a8d144a6bb6`

Releases with this image: `1.5.0`, `1.5.1`, `1.5.2`, `1.5.3`, `1.5.4`

Scanned 2026-12-22 UTC: **0 critical, 67 high** (fixable vulnerabilities of the Debian packages; the libraries compiled into the STK binary and the game data are not covered).

| Package | Installed | Fixed in | Severity | CVEs |
|---|---|---|---|---|
| `libc-bin` | `2.41-12+deb13u4` | `2.41-12+deb13u6` | HIGH | 1: CVE-2026-136270 |
| `libc6` | `2.41-12+deb13u4` | `2.41-12+deb13u6` | HIGH | 1: CVE-2026-136270 |
| `libgssapi-krb5-2` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` | HIGH | 14: CVE-2026-107364, CVE-2026-112315, CVE-2026-112316, CVE-2026-112317, CVE-2026-112318, CVE-2026-112319, ... |
| `libk5crypto3` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` | HIGH | 14: CVE-2026-107364, CVE-2026-112315, CVE-2026-112316, CVE-2026-112317, CVE-2026-112318, CVE-2026-112319, ... |
| `libkrb5-3` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` | HIGH | 14: CVE-2026-107364, CVE-2026-112315, CVE-2026-112316, CVE-2026-112317, CVE-2026-112318, CVE-2026-112319, ... |
| `libkrb5support0` | `1.21.3-5+deb13u1` | `1.21.3-5+deb13u2` | HIGH | 14: CVE-2026-107364, CVE-2026-112315, CVE-2026-112316, CVE-2026-112317, CVE-2026-112318, CVE-2026-112319, ... |
| `libssl3t64` | `3.5.9-1~deb13u1` | `3.5.10-1~deb13u1` | HIGH | 2: CVE-2026-107494, CVE-2026-124709 |
| `libzstd1` | `1.5.7+dfsg-1` | `1.5.7+dfsg-1+deb13u1` | HIGH | 1: CVE-2026-124851 |
| `login.defs` | `1:4.17.4-2` | `1:4.17.5-0+deb13u1` | HIGH | 1: CVE-2026-150246 |
| `openssl` | `3.5.9-1~deb13u1` | `3.5.10-1~deb13u1` | HIGH | 2: CVE-2026-107494, CVE-2026-124709 |
| `openssl-provider-legacy` | `3.5.9-1~deb13u1` | `3.5.10-1~deb13u1` | HIGH | 2: CVE-2026-107494, CVE-2026-124709 |
| `passwd` | `1:4.17.4-2` | `1:4.17.5-0+deb13u1` | HIGH | 1: CVE-2026-150246 |


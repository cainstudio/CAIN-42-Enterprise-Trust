# SOFTWARE DEVELOPMENT SECURITY POSTURE (Phase 11)

**CAIN-42 Enterprise Trust Initiative · 17 December 2026**
**Status: ASSESSMENT + PARTIAL LOCAL CHECKS. No external scan or score is claimed.**

This records the actual software-development security posture as verifiable from this environment.
Where a tool was not run, it is reported as NOT RUN — no score is fabricated.

## CRITICAL FINDING — private key material in the source tree

A secret scan (pattern-based, run 17 Dec 2026) found private key material committed on disk:

| Location | Material |
|---|---|
| `/app/certs/ca.key` | CA private key (`-----BEGIN PRIVATE KEY-----`) |
| `/app/certs/node2.key`, `node3.key`, `node4.key` | node private keys |
| `/opt/cain/data/identity/node_ed25519.pem` | identity private key |

**Risk:** if `/app` or `/opt/cain/data` is published to GitHub, the private keys leak, undermining the
entire trust fabric (HMAC/token signing, TLS, attestation). **Remediation (P0):** remove these from any
publishable path, rotate every affected key, add `.gitignore`/secret-scan exclusions, and verify no
public repo already contains them.

## Dependency inventory (actual)

- `/app`: Python stdlib (`hmac`, `hashlib`, `secrets`, `sqlite3`, `asyncio`) plus `fastapi`, `pydantic`.
- `/opt/cain/requirements.txt`: `fastapi`, `uvicorn[standard]`, `pydantic`, `httpx`, `cryptography`, `structlog` (all `>=` ranges — **not pinned**; no lockfile found).

**Finding:** dependencies use floating `>=` ranges with no lockfile or hash-pinning. Remediation:
pin exact versions + hashes; enable automated dependency updates.

## Software-security controls — honest status

| Control | Status | Evidence |
|---|---|---|
| OpenSSF Scorecard | **NOT RUN** (requires the scorecard CLI + GitHub; no score is reported) | — |
| Dependency vulnerability scanning | **NOT RUN** | — |
| Dependabot / automated updates | **NOT VERIFIED** | — |
| Secret scanning (GitHub) | **NOT VERIFIED**; local pattern scan found private keys (above) | local grep 17 Dec 2026 |
| CodeQL / SAST | **NOT RUN** | — |
| Branch protection / required reviews | **NOT VERIFIED** (no `.github` config found in canonical repo) | — |
| CODEOWNERS | **MISSING** | — |
| SECURITY.md / vulnerability disclosure | **MISSING** | — |
| Signed commits / releases | **NOT VERIFIED** | — |
| SBOM (SPDX/CycloneDX) | **NOT GENERATED** | — |
| Sigstore / SLSA provenance | **NOT ESTABLISHED** | — |

## Local checks actually performed today

1. Test suite executed: **222 passed** (`/app`).
2. Pattern-based secret scan: found the private-key material listed above.
3. Dependency inventory: listed above; unpinned.

## Verdict

The real authorization/audit code exists and is tested, but the **software-supply-chain and
development-security controls are essentially absent**: no SBOM, no signing, no SAST, no SECURITY.md,
no CODEOWNERS, unpinned dependencies, and — critically — **private keys present in the tree**. These are
P0/P1 remediation items before any enterprise release posture is claimed.

*No security score is claimed. This is a timestamped local assessment only.*

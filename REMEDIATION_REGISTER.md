# Remediation Register

Priority-ordered. "Documented only" = no backing code; "Unverified" = asserted without evidence.

| # | Gap | Component | Required change | Verification | Status |
|---|---|---|---|---|---|
| 1 | Docs claim "Certification" / "Certified Auditor: CAIN-42 Automated Compliance Engine" | `CAIN42_SOC2_COMPLIANCE.md`, `CAIN42_GDPR_COMPLIANCE.md` | Rewrite as "readiness mapping"; remove self-certification language | grep confirms no "Certification:" claim remains | **CLOSED 2026-12-17** |
| 2 | GDPR data-subject rights / consent / DPIA / breach / transfers cited but unimplemented | `cain_governance_compliance.py`, `cain_federation.py`, `cain_security_engine.py` (all missing) | Implement the handlers OR delete the claims | unit tests for each handler | **PARTIAL 2026-12-17** — `cain_gdpr_rights.py` added: `ConsentManager` (record/verify/withdraw, HMAC-signed) + `DataSubjectRights` (access/erasure); 5 new tests pass (227/227 total). Rectification/portability/restriction/objection/DPIA/breach/transfers still missing. |
| 3 | Cited non-existent modules (`cain_adversarial_engine.py`, `cain_deployment_integration.py`) | docs | Correct module names or implement the modules | `ls`/import check | OPEN |
| 4 | "99.99% uptime", "3-node BFT cluster at 3 IPs", "45ms/3ms p99" | docs | Publish real operational telemetry or remove the numbers | evidence-backed metric | OPEN |
| 5 | "FIPS 140-2 compatible", "AES-256 at rest", "TLS 1.3 in transit" | docs | Confirm and document, or downgrade to "intended" | crypto review | OPEN |
| 6 | Controller/processor role not analyzed | GDPR | Determine per deployment; draft DPA template | privacy counsel review | OPEN ⚠ |
| 7 | No independent attestation of any kind | org | Commission SOC 2 Type I / pen test / external review | independent report exists | OPEN |

## What is NOT a gap

The security core (MCPGate default-deny, ActionProof chain, SecurityContext, TrustStateEngine, TrustGraph,
EnterpriseTenantManager RBAC/isolation/audit-integrity) is **implemented and passing 222/222 tests** — verified
in this audit.

## Closure rule

A row is closed only when the engineering change exists and its verification test passes (and, for legal rows,
when qualified counsel has reviewed it). Documentation changes alone do not close a row.

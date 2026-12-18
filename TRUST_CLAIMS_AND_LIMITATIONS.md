# Trust Claims and Limitations

**This is the load-bearing honest disclosure. Read this first.**

## 1. The two documents misstate their own status

`/app/CAIN42_SOC2_COMPLIANCE.md` ends with:

> **Certifying Auditor:** CAIN-42 Automated Compliance Engine · **Certification Date:** 2026-09-22

`/app/CAIN42_GDPR_COMPLIANCE.md` ends with:

> **Compliance Certification:** CAIN-42-GDPR-20260922 · **Assessor:** CAIN-42 Automated Compliance Engine

**These are self-certifications.** No independent CPA, no independent auditor, and no external privacy
assessment produced them. They are **readiness mappings**, not certifications. Presenting them as
"certification" is misleading and must be corrected (see `REMEDIATION_REGISTER.md`).

## 2. What is actually implemented and evidenced

Verified by re-running the test suite on 17 Dec 2026: **222/222 tests pass** (`pytest`, 15.25 s). The
per-module test counts in the docs are accurate (28 ActionProof, 26 MCPGate, 28 SecurityContext, 37 TrustGraph,
26 TrustStateEngine, 31 enterprise, 13 adversarial, 21 BFT, 12 integration = 222).

Real modules (exist in `/app/`, with real classes and passing tests):

- `cain_mcpgate.py` — `MCPGate.authorize()` default-deny; token validation (expired/revoked/invalid);
  capability matching; dangerous-operation gate.
- `cain_actionproof.py` — `ActionProof` / `ActionProofChain` / `ActionProofRegistry`: identity→intent→action→effect
  cryptographic chain with HMAC signatures and `verify()`.
- `cain_security_context.py` — boundary / authority enforcement.
- `cain_trust_state_engine.py`, `cain_trust_graph.py` — evidence-weighted trust scoring, quarantine.
- `cain_enterprise.py` — `EnterpriseTenantManager` (SHARED/HARD/VPC isolation), RBAC roles (AGENT/OPERATOR/OVERSEER),
  `AuditEvent` + `verify_audit_integrity()`, `IncidentRecord`, `EncryptionKeyMetadata`, `DataProcessingRecord`,
  `ComplianceReportingEngine`, `AirGappedDeploymentManager`, `ObservabilityManager`.
- `cain_mcpgate_api.py`, `cert_manager.py`.

## 3. What is documented-only (cited but does not exist)

The following **files** are cited as implementations but do not exist in `/app/`:

- `cain_security_engine.py`  (real file is `cain_security_context.py`)
- `cain_adversarial_engine.py`  (a `test_adversarial.py` exists; the cited engine file does not)
- `cain_governance_compliance.py`
- `cain_federation.py`
- `cain_deployment_integration.py`

The following **GDPR classes** are cited but are **not defined anywhere** in the codebase:

`ConsentManager`, `EnterpriseConsentManager`, `ConsentRecord`, `DSARHandler`, `DataRectification`,
`RightToErasure`, `DataPortability`, `RestrictionHandler`, `ObjectionHandler`, `PrivacyByDesignEnforcer`,
`RecordsOfProcessing`, `DataBreachHandler`, `DPIAHandler`, `InternationalTransferHandler`.

Consequence: the GDPR document's coverage of **consent (Art 7), data-subject rights (Art 15–22), privacy by
design (Art 25), records of processing (Art 30), breach notification (Art 33–34), DPIA (Art 35), and
international transfers (Art 46) is documentation with no backing implementation.**

## 4. What is unverified

- "99.99% uptime", "45 ms p99 authorization", "3 ms token validation" — no operational telemetry published.
- A 3-node BFT cluster at `45.76.60.231`, `45.76.169.191`, `207.246.66.130` — no evidence these are deployed or operational.
- "FIPS 140-2 compatible HMAC", "AES-256 at rest", "TLS 1.3 in transit" — asserted, not independently confirmed in this audit.

## 5. Design vs operating effectiveness

The 222 tests demonstrate **design effectiveness** (the controls are coded and pass unit/integration tests on this
machine). They do **not** demonstrate **operating effectiveness** over an audit period, which SOC 2 Type II requires.
No independent examination has occurred.

## Status declarations

**SOC 2 Type II: NOT ATTESTED — readiness mapping only.**
**GDPR: NOT CERTIFIED — implementation assessment only; several obligations require qualified privacy counsel.**
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED · Independent scientific replication of an RSI result: none yet.**

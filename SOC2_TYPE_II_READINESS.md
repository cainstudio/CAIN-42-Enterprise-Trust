# SOC 2 Type II — Readiness Assessment (NOT certification)

**Status: READINESS MAPPING. No SOC 2 Type I or Type II examination has occurred.**
This is an internal mapping of the AICPA Trust Services Criteria (Security) to CAIN-42's actual code and tests.

## Classification key

| Class | Meaning |
|---|---|
| IMPLEMENTED+EVIDENCED | Real module + passing unit/integration tests (verified 17 Dec 2026, 222/222 pass) |
| PARTIALLY IMPLEMENTED | Real code exists but is incomplete vs the stated criterion |
| DOCUMENTED ONLY | Cited in `CAIN42_SOC2_COMPLIANCE.md` but the module/class does not exist |
| UNVERIFIED | Asserted with no operational evidence |

## Common Criteria (Security) register

| CC | Criterion (short) | Implementation reality | Classification |
|---|---|---|---|
| CC1.1 | Commitment to integrity/ethics | cited `cain_security_engine.py` (does not exist) | DOCUMENTED ONLY |
| CC1.2 | Oversight | `TrustStateEngine`/`TrustGraph` (real) | IMPLEMENTED+EVIDENCED |
| CC1.3 | Structure/authority/responsibility | `EnterpriseTenantManager` RBAC + isolation (real) | IMPLEMENTED+EVIDENCED |
| CC2.1 | Competence | cited `cain_deployment_integration.py` (does not exist) | DOCUMENTED ONLY |
| CC2.2 | Performance/communication | `TrustStateEngine` (real) | IMPLEMENTED+EVIDENCED |
| CC3.1 | Objectives with clarity | `MCPGate` capability spec (real) | IMPLEMENTED+EVIDENCED |
| CC3.2 | Risk identification | cited `cain_adversarial_engine.py`; only `test_adversarial.py` exists | PARTIALLY IMPLEMENTED |
| CC4.1 | Select/develop controls | `SecurityContext` (real) | IMPLEMENTED+EVIDENCED |
| CC4.2 | General technology controls | `cain_mcpgate.py` (real) | IMPLEMENTED+EVIDENCED |
| CC5.1 | Ongoing/separate evaluations | `TrustGraph` (real) | IMPLEMENTED+EVIDENCED |
| CC5.2 | Communicate deficiencies | `ActionProof` (real) | IMPLEMENTED+EVIDENCED |
| CC6.1 | Logical access controls | `MCPGate` default-deny (real) | IMPLEMENTED+EVIDENCED |
| CC6.2 | Registration/authorization | capability-based authZ (real) | IMPLEMENTED+EVIDENCED |
| CC6.3 | Access to tech/info | `SecurityContext` boundary (real) | IMPLEMENTED+EVIDENCED |
| CC6.4 | Malware prevention | cited `cain_adversarial_engine.py` (does not exist) | DOCUMENTED ONLY |
| CC6.5 | Boundary protection | `SecurityContext`+`TrustGraph` (real) | IMPLEMENTED+EVIDENCED |
| CC6.6 | Transaction authorization | `ActionProof`+`MCPGate` (real) | IMPLEMENTED+EVIDENCED |
| CC6.7 | Vulnerable systems | `TrustStateEngine` quarantine (real) | IMPLEMENTED+EVIDENCED |
| CC6.8 | Role-based access | `EnterpriseAuthorizationEngine` RBAC (real) | IMPLEMENTED+EVIDENCED |
| CC7.1 | System operations | `TrustStateEngine`+`TrustGraph` (real) | IMPLEMENTED+EVIDENCED |
| CC7.2 | Change management | `ActionProof` state-change manifest (real) | IMPLEMENTED+EVIDENCED |
| CC7.3 | Incident management | `IncidentRecord`/quarantine (real) | IMPLEMENTED+EVIDENCED |
| CC8.1 | Business continuity/DR | 3-node BFT claimed; no operational evidence | UNVERIFIED |
| CC8.2 | Backup and recovery | tamper-evident audit (real); DR not evidenced | PARTIALLY IMPLEMENTED |

## Availability / Processing Integrity / Confidentiality / Privacy

The source document covers only the Security (Common Criteria) category in detail. **Availability,
Processing Integrity, Confidentiality, and Privacy criteria are not meaningfully mapped**, and the privacy
category in particular is contradicted by the GDPR assessment (the data-subject-rights machinery is
documented-only).

## Summary

- **Implemented + evidenced:** ~19 of 24 CC controls (the core authorization/audit/trust machinery).
- **Documented only / not implemented:** CC1.1, CC2.1, CC6.4 (cited non-existent modules), plus the entire
  Privacy category.
- **Unverified:** CC8.1 (DR/cluster).

**Readiness: partial for Security criteria; NOT ready for a Type II examination.** Operating effectiveness over
a period, independent review, and the missing privacy/availability controls are the principal gaps.

# CAIN-42 — Enterprise Trust Center

**CAIN-42 | Enterprise Autonomous AI Control Infrastructure**
*Authorization, execution enforcement, auditability, and security-conscious governance for autonomous AI systems.*

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED · Independent scientific replication of an RSI result: none yet**

This is the canonical, evidence-backed enterprise trust package. It states what CAIN-42 has **verified
through implementation and testing**, what is **documented but not implemented**, and what is **not
established** (requiring independent external assessment). It contains no certifications, because none
have been earned.

## Architecture

```
AGENT PROPOSES  →  CAIN DECIDES  →  MCPGATE ENFORCES  →  SYSTEM EXECUTES  →  EVIDENCE REMEMBERS
```

## Products

- **CAIN Studio** — hosted autonomous AI control infrastructure.
- **MCPGate** — customer-controlled execution authorization and enforcement (default-deny).
- **ClawX** — local agent interaction, oversight, and approval interface.

## What is verified (17 Dec 2026)

- MCPGate implements default-deny authorization (7 bypass patterns, token validation, capability check).
- ActionProof implements HMAC-SHA256 non-repudiation with tamper detection.
- RBAC (AGENT/OPERATOR/OVERSEER), TrustStateEngine, TrustGraph, SecurityContext are real and tested.
- **222 tests pass** (`python3 -m pytest -q` → 222 passed in 16.70s).
- TLA+ specs exist for MCPGate, SecurityContext, TrustStateEngine.

## Documents

| Document | Contents |
|---|---|
| [TRUST_CLAIMS_AND_LIMITATIONS.md](TRUST_CLAIMS_AND_LIMITATIONS.md) | **Start here.** Verified vs documented-only vs not-established. |
| [SECURITY_ARCHITECTURE.md](SECURITY_ARCHITECTURE.md) | Actual components and their verified behavior. |
| [SOC2_TYPE_II_READINESS.md](SOC2_TYPE_II_READINESS.md) + [SOC2_CONTROL_REGISTER.csv](SOC2_CONTROL_REGISTER.csv) | SOC 2 readiness mapping (not a certification). |
| [GDPR_IMPLEMENTATION_ASSESSMENT.md](GDPR_IMPLEMENTATION_ASSESSMENT.md) + [GDPR_REQUIREMENTS_REGISTER.csv](GDPR_REQUIREMENTS_REGISTER.csv) | GDPR implementation mapping (not a legal opinion). |
| [AGENTIC_AI_THREAT_MODEL.md](AGENTIC_AI_THREAT_MODEL.md) | OWASP/NIST-aligned threat mapping; honest residual risks. |
| [SECURITY_POSTURE.md](SECURITY_POSTURE.md) | Supply-chain/dev-security posture incl. critical findings. |
| [CERTIFICATION_ROADMAP.md](CERTIFICATION_ROADMAP.md) | Realistic path to independent assurance. |
| [REMEDIATION_REGISTER.md](REMEDIATION_REGISTER.md) | Prioritized open remediation items. |

## Status vocabulary

`VERIFIED IMPLEMENTATION` · `IMPLEMENTED, EVIDENCE INCOMPLETE` · `PARTIALLY IMPLEMENTED` ·
`DOCUMENTED ONLY` · `READINESS GAP` · `NOT ESTABLISHED` · `INDEPENDENTLY ATTESTED` (unused — no
independent attestation exists).

## Critical open items (see REMEDIATION_REGISTER.md)

1. **P0** Private key material present in the source tree (`/app/certs/*.key`) — must be removed and rotated.
2. **P0** Prior compliance docs claim "Certification" via an in-house "Automated Compliance Engine" — false; corrected to "readiness mapping" here.
3. **P1** Compliance docs cite files and GDPR handlers that do not exist as code.

## Boundary

Enterprise security posture and the Project Genesis RSI research program are separate domains and are
reported separately. No enterprise claim implies any scientific RSI result, and vice versa.

*No SOC 2, ISO, or GDPR certification is claimed. No outside party has re-run these security tests. Outside checks of other CAIN-42 work (Darla Brown's signed, self-declared independent re-run of the frozen KSR-81R engine; Amanda's signed, paid offline review) are listed at https://github.com/cainstudio/cainstudio/blob/main/VERIFICATION_STATUS.md.*

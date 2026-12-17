# AGENTIC AI THREAT MODEL (CAIN Studio · MCPGate · ClawX)

**CAIN-42 Enterprise Trust Initiative · 17 December 2026**
**Status: THREAT MODEL / MAPPING — not a penetration test, not a security guarantee.**

CAIN-42's product *is* autonomous-AI control infrastructure, so the OWASP agentic-AI and LLM threat
categories are directly relevant. This model maps threats to the controls that actually exist and states
honestly what each control does and does not do. No claim of complete protection is made for prompt
injection or other fundamentally hard AI risks.

## Trust boundaries

1. **Agent → MCPGate → Tool/System** (execution authorization boundary — MCPGate).
2. **Customer (controller) vs CAIN Studio (processor)** (tenant isolation).
3. **Operator vs Overseer** (RBAC authority boundary).
4. **Evidence ledger** (append-only audit; integrity by HMAC).

## Threat mapping

| Threat (OWASP / NIST category) | Relevant control | What the control actually does | Residual risk / limitation |
|---|---|---|---|
| Excessive agency / unauthorized execution | MCPGate default-deny + capability check | Denies unregistered tools, unapproved capabilities, revoked/expired tokens | Correctness depends on capability catalog completeness |
| Human approval bypass | MCPGate bypass detection (7 patterns) | Detects replay, alias, stale-token, direct-socket, cached-cap attempts | Detection is heuristic; not a proof against novel bypasses |
| Privilege escalation / role confusion | EnterpriseRBAC (3 roles) | Enforces max trust level + boundaries per role | Role assignment trustworthiness is organizational, not purely technical |
| Insecure MCP integration | MCPGate tool registration + alias detection | Unknown/alias tools denied | MCP server implementations themselves are out of CAIN's scope |
| Sensitive info disclosure | (limited) boundary enforcement | Boundary checks constrain cross-context access | No data-loss-prevention or content filter verified |
| Audit evidence manipulation | ActionProof HMAC chain | Tampering detected via `hmac.compare_digest` | Key management is a separate control; not audited here |
| Prompt injection / indirect prompt injection | **No dedicated control found** | — | **Not protected.** Documented as a residual risk dependent on model behavior and human judgment |
| Memory/context poisoning | **No dedicated control found** | — | Not protected |
| Resource exhaustion | **Not verified** | systemd memory guard exists (`cain-safety-guard`) but not in the audited trust path | Not verified |
| Unsafe fallback | MCPGate default-deny | Denies unknown tools (fail-closed) | Fallback on errors is otherwise unverified |
| Supply chain (model/dependency) | **Not established** | No SBOM/signing found | Requires Phase 12 work |

## Honest bottom line

MCPGate and ActionProof provide **real, tested** execution-authorization and audit-integrity controls —
these are the core of CAIN-42's differentiation. They **enforce** authorization and **detect** tampering.
They do **not** protect against prompt injection, context poisoning, or supply-chain compromise, which
remain open residual risks that depend on model behavior, dependency management, and human oversight.

*This is a threat model, not a penetration-test report. No independent security test has been performed.*

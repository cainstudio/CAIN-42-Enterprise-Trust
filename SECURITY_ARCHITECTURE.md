# SECURITY ARCHITECTURE (verified implementation)

**CAIN-42 Enterprise Trust Initiative · 17 December 2026**

This describes only what was found in the actual codebase (`/app/`, `/opt/cain/`) and verified by
inspection and test execution. It does not describe the compliance documents' unverified claims.

## Execution governance pipeline

```
AGENT PROPOSES  →  CAIN DECIDES  →  MCPGATE ENFORCES  →  SYSTEM EXECUTES  →  EVIDENCE REMEMBERS
```

## Verified components

| Component | File | Role | Verified behavior |
|---|---|---|---|
| **MCPGate** | `/app/cain_mcpgate.py` | Execution authorization / default-deny | `authorize()` runs bypass detection (7 patterns: alternate endpoint, direct socket, cached capability, replayed nonce, stale token, unregistered tool, alias attack) → token validation (revoked/expired/HMAC signature) → tool registration check → capability check → authorization. Unregistered tool = deny. |
| **ActionProof** | `/app/cain_actionproof.py` | Non-repudiation / audit integrity | HMAC-SHA256 over identity→intent→action→effect chain; `hmac.compare_digest` tamper detection. |
| **SecurityContext** | `/app/cain_security_context.py` | Authority / boundary enforcement | Boundary-crossing authority checks. |
| **TrustStateEngine** | `/app/cain_trust_state_engine.py` | Evidence-weighted trust | Weighted evidence aggregation, temporal decay, quarantine below threshold. |
| **TrustGraph** | `/app/cain_trust_graph.py` | Trust graph / monitoring | Graph-based trust propagation. |
| **Enterprise (RBAC)** | `/app/cain_enterprise.py` | Multi-tenant RBAC + audit log | AGENT/OPERATOR/OVERSEER roles; tenant isolation levels. |
| **Cluster / BFT** | `/opt/cain/cain_cluster.py` et al. | Distributed/BFT coordination | 3-node quorum code (design); operational DR not demonstrated. |

## Test evidence (executed today)

`cd /app && python3 -m pytest -q` → **222 passed in 16.70s**.

Breakdown: MCPGate 26, ActionProof 28, SecurityContext 28, TrustGraph 37, TrustStateEngine 26,
Enterprise 31, Adversarial 13, Integration 12, Performance/BFT 21.

## What this is NOT

- Passing unit tests establish **design** effectiveness in a local environment, not **operating**
  effectiveness over an audit period.
- No independent penetration test, no external architecture review, no SOC 2 report.
- The TLA+ specs (`MCPGate.tla`, `SecurityContext.tla`, `TrustStateEngine.tla`) are present but have not
  been independently model-checked here.

*No secrets, credentials, or network topology are reproduced in this document.*

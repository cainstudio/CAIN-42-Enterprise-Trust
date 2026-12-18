# Security Test Results — verified 17 Dec 2026

## What was run

```
cd /app && python3 -m pytest -q
222 passed in 15.25s
```

Environment: Python 3.14, the CAIN-42 server, 17 Dec 2026. This is an **internal re-run**, not an external
assessment.

## Per-module test counts (verified against the docs' claims — they match)

| Test file | Tests | Pass |
|---|---|---|
| test_actionproof.py | 28 | ✓ |
| test_adversarial.py | 13 | ✓ |
| test_cain_enterprise.py | 31 | ✓ |
| test_integration.py | 12 | ✓ |
| test_mcpgate.py | 26 | ✓ |
| test_performance_bft.py | 21 | ✓ |
| test_security_context.py | 28 | ✓ |
| test_trust_graph.py | 37 | ✓ |
| test_trust_state_engine.py | 26 | ✓ |
| **Total** | **222** | **222 pass** |

## What this does and does not establish

- **Does establish:** the authorization/audit/trust modules contain working code whose unit and integration
  tests pass (design effectiveness on this machine). Specifically, the `MCPGate` default-deny path, `ActionProof`
  chain verification, `SecurityContext` boundary enforcement, `EnterpriseTenantManager` audit-integrity
  verification, and trust/quarantine logic are exercised by tests that pass.
- **Does not establish:** operating effectiveness over an audit period; that the cited-but-missing modules
  (`cain_security_engine.py`, `cain_governance_compliance.py`, `cain_federation.py`, …) exist; that the 99.99%
  uptime / 3-node BFT cluster claims are true; or any independent (third-party) assurance.

## Adversarial coverage (from test_adversarial.py, 13 tests)

The source doc claims "7 bypass patterns blocked: replay, NULL principal, expired token, scope mismatch,
tampered args, revoked cap, cross-tenant". The 13 adversarial tests exercise the MCPGate rejection paths
(EXPIRED/REVOKED/INVALID/dangerous-op) and pass, but the exact "7 patterns" enumeration was **not** independently
re-derived in this audit. Treated as **partially verified**.

## Limitations

- Unit tests only; no fuzzing, no independent pen test, no external review.
- No evidence was collected that these controls operated continuously over any period.
- Independent external replications of CAIN-42's security claims: **none yet** (no outside party has re-run these tests).

# VerifyEverything.ai

Verifiable evidence for autonomous systems and regulated supply chains.

Verify Everything has two deliberately separate tracks:

| Track | Purpose | Status |
|---|---|---|
| Public agent receipts | Publish and independently verify signed agent-action receipts | Live reference service |
| Costa Rica sovereign traceability | Privacy-preserving import-to-retail evidence and human review | Phase 0, synthetic data only |

## Repositories

- [`www`](https://github.com/verifyeverythingai/www) — public website and
  published schema copies
- [`verify-worker`](https://github.com/verifyeverythingai/verify-worker) —
  receipt publication and verification API
- [`schemas`](https://github.com/verifyeverythingai/schemas) — canonical public
  agent-governance schemas
- [`sovereign-traceability`](https://github.com/verifyeverythingai/sovereign-traceability) —
  Costa Rica sovereign evidence-plane reference implementation

The public receipt service and sovereign evidence plane are separate security
and disclosure boundaries. Protected trace data never belongs in the public
receipt service.

Verify Everything builds on the public-domain
[Human Root of Trust](https://humanrootoftrust.org) accountability framework.

# Security Hardening Summary

## Implemented

- Added strict backend request payload bounds and validation responses.
- Added backend global exception handler for consistent error envelopes.
- Added event-hash format validation in `/api/verify-event/{event_hash}`.
- Enforced SQLite foreign key checks and safer connection parameters.
- Hardened `ClaimsProcessor` claim invariants:
  - non-zero claimed amount
  - non-empty attack type
  - breach timestamp cannot be in the future
  - non-zero fraud report hash
- Added backend authority rotation with `updateBackendSystem`.
- Added CI security audit workflow (`npm audit --audit-level=high`) for root and frontend.

## Operational Requirements

- Keep `.env` excluded from source control.
- Use dedicated backend key for `backendSystem` and rotate via on-chain function.
- Review weekly security audit workflow results and patch high vulnerabilities promptly.

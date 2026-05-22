# Project Spec Traceability Matrix

This document maps the authoritative project specification in `/Master System Specifications.md` to the current repository implementation.

---

## 1) Smart Contract Layer (8 contracts)

**Specification source:** Section 1 (Smart Contract Layer)  
**Implementation evidence:** `contracts/`

- `CyberToken.sol` — ERC20 payout token with owner-controlled minting.
- `AuditRegistry.sol` — immutable AI action hash logging + time-range query.
- `PostureRegistry.sol` — posture snapshots + security hygiene score retrieval.
- `PolicyEngine.sol` — insurer-controlled policy rules.
- `ClaimsProcessor.sol` — hybrid claim adjudication with payout logic.
- `Governance.sol` — signer-based approval/rejection governance.
- `DailyReportRegistry.sol` — on-chain daily report registry.
- `MaliciousAttacker.sol` — adversarial test harness for security testing.

---

## 2) Hybrid Integration Logic (on-chain + AI signals)

**Specification source:** Section 2 (Hybrid Integration Logic)  
**Implementation evidence:** `contracts/ClaimsProcessor.sol`

- Claim processing uses posture score + AI fraud score + pre-breach audit actions.
- 7-day action-count lookup is sourced from `AuditRegistry.getActionCountByTimeRange`.
- Decision paths include approved, partial, and denied outcomes.
- Payouts execute through `CyberToken` transfers when eligibility is met.

---

## 3) Off-chain Backend (FastAPI + AI + SQLite)

**Specification source:** Section 3 (Off-Chain Backend)  
**Implementation evidence:** `backend/main.py`, `backend/agents/`, `backend/database.py`, `backend/notarizer.py`, `backend/hasher.py`

- API endpoints for alert analysis, daily-log analysis, and claim analysis.
- Read endpoints for activity feed, AI decisions, alerts, claim-analysis lookup, and system stats.
- Notarization and hashing pipeline for integrity-preserving event logging.
- SQLite persistence for decisions, actions, alerts, claim analyses, and summaries.

---

## 4) Full-stack Wallet Integration (React + ethers.js)

**Specification source:** Section 4 (Frontend Wallet Integration)  
**Implementation evidence:** `frontend/src/`

- Role-based admin/client views and operational dashboards.
- Browser wallet integration with `ethers` provider/signer flow.
- Contract-facing transaction flows with pending/success/failure UI feedback.

---

## 5) Automated Testing Suite

**Specification source:** Section 5 (Automated Testing)  
**Implementation evidence:** `test/`, `hardhat.config.js`

- Hardhat-based smart-contract test suite.
- Coverage includes claim processing decisions, access control, and reentrancy defense behavior.
- Local compiler/network settings and testnet configuration are defined in Hardhat config.

---

## 6) Deployment & Seeding Architecture

**Specification source:** Section 6 (Deployment & Seeding)  
**Implementation evidence:** `scripts/`

- `deploy.js` deploys core contracts and writes deployment addresses.
- `setup-policy.js` seeds policy and posture prerequisites.
- `seed-audit-data.js` seeds audit and demo data flows for visibility.

---

## 7) Documentation Suite Alignment

**Specification source:** Section 7 (Project Documentation Suite)  
**Implementation evidence:** `README.md`, `docs/`

- `docs/index.md` provides generated Solidity API docs.
- `docs/A_TO_Z_SCOPE.md`, `docs/BASELINE_HEALTH_CHECK.md`, and `docs/SECURITY_HARDENING.md` capture scope, validation, and hardening status.
- `docs/RELEASE_CHECKLIST.md` provides release, rollback, and monitoring checkpoints.

---

## Verification Commands

Use the repository’s existing quality gates:

- Root contracts: `npm test`
- Frontend quality: `cd frontend && npm run lint && npm run build`
- Backend sanity: `python3 -m py_compile backend/*.py backend/agents/*.py`

> Note: in restricted sandboxes, `npm test` may fail if the Solidity compiler endpoint is unreachable; CI remains the source of truth for contract test execution.

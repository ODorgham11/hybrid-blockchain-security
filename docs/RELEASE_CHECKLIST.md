# Release Checklist

## Pre-release

- [ ] Root contract tests passing in CI
- [ ] Frontend lint/build passing in CI
- [ ] Backend dependency install + compile checks passing in CI
- [ ] Security audit workflow reviewed (no untriaged high findings)
- [ ] Deployment addresses validated for target network
- [ ] README/docs updated for any API/contract changes

## Deployment

- [ ] Deploy contracts
- [ ] Update `backend/deployed_addresses.json`
- [ ] Sync frontend config addresses/ABIs
- [ ] Smoke test key API endpoints and claim flow

## Rollback

- [ ] Preserve previous address/config snapshot
- [ ] Revert frontend/backend address config to known-good deployment
- [ ] Re-run smoke tests and verify chain state pointers

## Post-release Monitoring

- [ ] Watch notarization and batch logs for failures
- [ ] Confirm claim processing events are emitted as expected
- [ ] Confirm activity feed and system stats are updating

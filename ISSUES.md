# PayNetStell Contracts (Soroban / Stellar) — Wave Issue Board

Stack: Rust, Soroban SDK 23.x, Cargo workspace (`example-contract`, `payment-processing-contract`, `upgradeable-proxy-contract`).

Smart-contract issues carry higher point values by default given the security stakes and review overhead.

| ID | Title | Area | Difficulty | Points |
|----|-------|------|-----------|--------|
| SC-01 | Add fuzz tests for `payment-processing-contract` amount edge cases | Testing | Intermediate | 12 |
| SC-02 | Add events emission for payment success/failure in `payment-processing-contract` | Feature | Intermediate | 10 |
| SC-03 | Add multi-sig authorization checks documented in `MULTISIG_README.md` | Security | Advanced | 20 |
| SC-04 | Write upgrade-path integration tests for `upgradeable-proxy-contract` | Testing | Advanced | 18 |
| SC-05 | Add gas/resource-usage benchmarks and document in README | Performance | Intermediate | 10 |
| SC-06 | Expand `example-contract` into a documented "getting started" template with comments | Docs | Good First Issue | 6 |
| SC-07 | Add negative-path tests (overflow, unauthorized caller) across all 3 contracts | Security / Testing | Intermediate | 12 |
| SC-08 | Add CI workflow to run `cargo test` + `cargo clippy` on PRs | DevOps | Good First Issue | 6 |
| SC-09 | Audit and document all `panic!`/`unwrap()` call sites for safer error handling | Security | Advanced | 15 |
| SC-10 | Add reentrancy/replay protection review + tests for proxy upgrades | Security | Advanced | 20 |

## Issue template

```
### Wave Task ID
SC-xx

### Summary
<one paragraph>

### Acceptance criteria
- [ ] `cargo test` passes for affected crate(s)
- [ ] `cargo clippy --all-targets -- -D warnings` passes
- [ ] Test snapshots updated intentionally (not silently regenerated)
- [ ] Security-relevant changes include a written rationale in the PR description

### Points
<copied from table above>
```

> Security-labeled issues (SC-03, SC-07, SC-09, SC-10) require two maintainer reviewers before merge, per Wave program rules in [WAVE_PROGRAM.md](../../WAVE_PROGRAM.md).

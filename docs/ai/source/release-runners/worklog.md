# Worklog

## 2026-12-23: unblock ordinary CI on this branch

CI failed at job setup because `actions-rs/audit-check@v2` does not exist.
Cherry-picked the repair from PR #5 (`97f1427`): use `rustsec/audit-check@v2.0.0`,
run `cargo fmt` per crate (the root has no `Cargo.toml`), and format both crates.
No check was removed or relaxed. The release workflow is not affected.

---

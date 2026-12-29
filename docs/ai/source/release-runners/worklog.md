# Worklog

## 2026-12-23: unblock ordinary CI on this branch

CI failed at job setup because `actions-rs/audit-check@v2` does not exist.
Cherry-picked the repair from PR #5 (`97f1427`): use `rustsec/audit-check@v2.0.0`,
run `cargo fmt` per crate (the root has no `Cargo.toml`), and format both crates.
No check was removed or relaxed. The release workflow is not affected.

---

## 2026-12-29: fix Windows packaging on branches with a slash

`Compress-Archive` failed on manual runs because the full branch name went into
the ZIP path. The Windows step now keeps only the last segment of the ref name,
as the Linux/macOS step already does. Tag builds keep the same archive names.
Merged `main`, so checkout and upload-artifact stay on v6.

---

# Architecture Quality Audit

**Status:** advisory pilot enabled for pushes to `main`, pull requests targeting `main`, and manual dispatch.  
**Workflow:** `.github/workflows/architecture-audit.yml`  
**Scope:** discovered TypeScript and JavaScript projects.

## Toolchain

- `deslop-please` pinned to commit `cfabfb9ee417e150d5342e8ef0d6a0fe725cc9a0`;
- Rust `1.99.0` to build the CLI;
- `@sourcegraph/scip-typescript` `0.5.2`.

These tools run only on ephemeral CI runners. They are not added to application/runtime dependencies or lockfiles. The tool does not rewrite source code.

## Diagnostics

The scanner reports module cycles, tangled dependency groups, object-field leaks, shallow module interfaces, wide directories, and long files. A diagnostic is a structural signal, not proof of a defect. Review real dependency and ownership boundaries before changing code.

## Execution

JSON diagnostics and indexer stderr are uploaded as a 14-day Actions artifact.

- Exit `0`: no architectural findings.
- Exit `1`: findings were reported.
- Exit `2`: the scan could not complete.

The scan step is advisory and does not block existing CI. Toolchain/indexer installation failures still fail this separate workflow. No allowlist is configured, and the workflow never runs `--update-allow`.

## Local execution

```bash
cargo install --git https://github.com/Bor4brn/deslop-please --rev cfabfb9ee417e150d5342e8ef0d6a0fe725cc9a0 --locked deslop-please
npm install --global --no-audit --no-fund @sourcegraph/scip-typescript@0.5.2
deslop-please --language auto --json
```

## Coverage limits

Solidity contracts are not scanned. JavaScript field-leak coverage is partial and limited by what the upstream TypeScript indexer resolves. This is not a smart-contract audit and does not replace Hardhat, Slither, or adversarial tests.

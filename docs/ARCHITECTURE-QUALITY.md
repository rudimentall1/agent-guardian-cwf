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

## Initial scan baseline — 2026-11-28

The first completed scan is [Architecture Audit run #46113435612](https://github.com/rudimentall1/agent-guardian-cwf/actions/runs/46113435612) against source head `9b835126965b1934ceb0fb3dac3872fddfba823c`. The analyzer returned exit code `1` with **1 diagnostics** (1 wide-directory). This is a review baseline, not a list of confirmed defects.

`contracts-test/` contains 20 entries. No module cycles, tangles, field leaks, shallow modules, or long files were reported in the discovered TypeScript/JavaScript projects. Solidity contracts were not scanned.

The JSON report and indexer stderr are available in [artifact 15250049000](https://github.com/rudimentall1/agent-guardian-cwf/actions/runs/46113435612/artifacts/15250049000), retained for 14 days. No application source was changed and no diagnostic was suppressed. Keep this as a dated snapshot rather than a claim about later commits.

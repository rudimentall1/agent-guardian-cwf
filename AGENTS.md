# Agent Guardian CWF — Agent Instructions

- Read `README.md`, contract interfaces, runtime/API docs, threat model, and tests before changing tool requests, canonical intents, risk intelligence, signing, or execution.
- Preserve exact EIP-712 binding, registered tool targets, replay protection, owner-controlled recovery, and fail-closed execution.
- The advisory structural scan covers TypeScript/JavaScript tooling only. Solidity contracts are not scanned.
- Treat diagnostics as architecture prompts, not confirmed vulnerabilities. Do not change contract behavior or public SDK/API contracts merely to reduce the report.
- Do not add blanket allowlists or use `--update-allow` without a narrowly reviewed and documented exception.
- This is not a smart-contract audit and does not replace Hardhat, Slither, or adversarial tests.

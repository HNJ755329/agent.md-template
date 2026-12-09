# AGENTS.md

## Overview

- Purpose: [1-2 line summary of the tool/project]
- Stack: [e.g., Rust / Python / TypeScript]

## Commands

- Build: `cargo build` (or `uv run ...` / `npm run build`)
- Test: `cargo test`
- Lint / Format: `cargo clippy -- -D warnings && cargo fmt --check`

## Coding & Design Rules

- Separate pure logic from side effects (file I/O, network, CLI argument parsing).
- Keep types and error handling explicit at public function and module boundaries.
- Do not refactor unrelated existing code or add new dependencies without explicit instruction.

## Verification

- Run relevant tests and lint/format checks after every change and verify they pass before finishing.

# Contributing

Thank you for considering a contribution to Central Intelligence. This repository is a public collaboration surface; contributions are reviewed before acceptance and are not automatically incorporated into the private TradingDashboard application.

## Before starting

- Read the project [charter](docs/CHARTER.md), [architecture](docs/ARCHITECTURE.md), and [integration boundary](docs/INTEGRATION-BOUNDARY.md).
- Search existing issues and pull requests before opening a duplicate.
- For substantial changes, open an issue first and agree on the problem and intended approach.
- Do not submit secrets, private data, copied proprietary code, or material whose publication rights are unclear.

## Development workflow

1. Fork the repository and create a focused branch from `main`.
2. Keep changes small enough to review independently.
3. Add tests for changed behavior and update relevant documentation.
4. Run the available checks locally; include the exact commands and outcomes in your pull request.
5. Submit a pull request against `main`.

## Pull request expectations

A pull request should explain:

- The problem being solved and the intended user or system benefit.
- The proposed design and important alternatives considered.
- Public interfaces, schemas, or behavior that change.
- Security, privacy, reliability, and operational implications.
- Tests performed, known gaps, and migration considerations.

Avoid combining unrelated changes. Do not claim a feature is implemented when it is only proposed or documented.

## Engineering expectations

- Prefer explicit types and versioned contracts at system boundaries.
- Make data provenance, freshness, and uncertainty visible.
- Handle missing, malformed, stale, and contradictory inputs.
- Keep agent responsibilities narrow and permissions minimal.
- Do not add a dependency without explaining why it is needed.
- Never put credentials or sensitive values in source, tests, fixtures, logs, screenshots, or examples.

## Review and integration

Maintainers may request changes, defer a proposal, or close it if it conflicts with project scope or safety requirements. Acceptance into this repository does not authorize deployment or direct integration into the private TradingDashboard project. That integration is a separate maintainer-controlled decision.

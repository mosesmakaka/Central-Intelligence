# TradingDashboard Central Intelligence

**Status:** Foundational scaffold — architecture and implementation contracts are under active definition.

Central Intelligence is the decision-support and coordination layer for the TradingDashboard ecosystem. Its purpose is to turn market, portfolio, system, and agent-produced information into traceable, explainable outputs that help people understand what is happening, why it may matter, and what deserves attention next.

This repository is the **public collaboration space** for the Central Intelligence layer. It is separate from the private TradingDashboard application repository. Contributors can propose and develop reusable components here; nothing in this repository automatically changes or deploys the private application.

## Project goals

- Establish a clear, modular architecture for intelligence services and agent coordination.
- Make analytical outputs explainable, attributable to evidence, and appropriately uncertainty-aware.
- Define stable contracts between Central Intelligence and consuming applications.
- Support independent testing, review, and contribution by external developers.
- Keep the system maintainable, secure, observable, and economical to operate.

## What belongs here

- Architecture documents and technical decision records.
- Agent role definitions, boundaries, and collaboration protocols.
- Public schemas, API contracts, event formats, and integration examples.
- Reusable, non-sensitive intelligence components and tests.
- Contributor documentation, issue discussions, and implementation proposals.

## What does not belong here

- Private TradingDashboard application source code unless explicitly approved for publication.
- Production credentials, API keys, tokens, private certificates, or environment files.
- Investor, customer, or personal data; private portfolio records; account identifiers.
- Proprietary infrastructure details or private operational data.
- Any material copied from another repository without confirming its publication rights.

## Working principles

1. **Evidence before conclusions.** Every material output should identify its inputs, timestamp, and limitations.
2. **Human accountability.** Intelligence can inform decisions; it must not imply certainty or silently take consequential actions.
3. **Separation of concerns.** Data collection, analysis, orchestration, presentation, and execution are distinct responsibilities.
4. **Fail safely.** Missing, stale, contradictory, or low-quality data must be visible—not silently treated as valid.
5. **Least privilege.** Agents and services receive only the access required for their defined task.
6. **Reviewable change.** Work is proposed through pull requests and tested before acceptance.
7. **Sustainable engineering.** Prefer simple, observable, cost-conscious solutions over unnecessary complexity.

## Repository map

- `docs/CHARTER.md` — mission, scope, and boundaries.
- `docs/ARCHITECTURE.md` — initial logical architecture.
- `docs/AGENT-MODEL.md` — agent responsibilities and coordination principles.
- `docs/INTEGRATION-BOUNDARY.md` — safe integration with the private TradingDashboard application.
- `docs/ROADMAP.md` — staged delivery plan.
- `CONTRIBUTING.md` — contribution workflow and quality bar.
- `SECURITY.md` — vulnerability reporting and sensitive-data rules.

These documents establish a starting point, not a claim that all components already exist. Implementation status must be demonstrated by code, tests, and reviewed changes.

## Contribution workflow

1. Open an issue to discuss a substantial change or new component.
2. Work in a focused branch.
3. Add or update tests and documentation.
4. Submit a pull request describing the problem, design, risks, and verification.
5. Wait for maintainer review and explicit approval.

Approved work may later be adapted or integrated into the private TradingDashboard repository through a separate, controlled process. A merge here is not approval to deploy to production.

## License

No open-source license has been selected yet. Until a license is added, normal copyright applies and reuse beyond what applicable law permits is not granted. Please do not assume this repository is MIT, Apache-2.0, or otherwise permissively licensed.

## Disclaimer

This project is software infrastructure and decision-support research. It is not investment advice, does not guarantee outcomes, and must not present model-generated analysis as certainty. Any future trading or execution integration requires separate risk controls, authorization, and explicit approval.

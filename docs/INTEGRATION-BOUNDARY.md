# Integration Boundary: Public Central Intelligence and Private TradingDashboard

## Repository separation

This repository is public and intended for collaboration on Central Intelligence components and contracts. The TradingDashboard application repository remains private. The two repositories have separate histories, access controls, review processes, and release decisions.

## Permitted public material

- Generic algorithms and reusable components that are approved for publication.
- Public API specifications and schemas.
- Synthetic fixtures and non-sensitive examples.
- Architecture, agent specifications, tests, and contributor documentation.
- Integration adapters that contain no private endpoints, credentials, or proprietary application logic.

## Private material that must stay out

- Secrets, tokens, private keys, certificates, and populated environment files.
- Investor, customer, or user information.
- Private portfolio data, account identifiers, and personal records.
- Proprietary business logic or source code not explicitly cleared for publication.
- Production hostnames, internal network maps, private infrastructure configuration, and operational logs where disclosure would create risk.

## Approved source import

The maintainer has explicitly approved importing the existing Central Intelligence implementation from the private TradingDashboard repository into this public collaboration repository under the proprietary notice in `LICENSE`. This approval applies to the imported Central Intelligence source only. It does not authorize publication of the wider TradingDashboard application, private application-level dependencies, production configuration, credentials, investor data, or third-party assets whose redistribution rights have not been checked.

## Integration model

1. Define a public, versioned contract in this repository.
2. Review the contract for security, privacy, compatibility, and operational impact.
3. Implement and test the public component independently.
4. Submit changes through pull requests and obtain maintainer approval.
5. In the private application repository, implement or update a controlled adapter to the accepted contract.
6. Test compatibility in a non-production environment.
7. Promote through the private project's own release and deployment process.

A public merge does not trigger or authorize a private merge, production deployment, or data exchange.

## Contract requirements

Any integration contract should define:

- Authentication and authorization expectations without publishing credentials.
- Request and response schemas, versioning, and compatibility rules.
- Timeouts, rate limits, retries, idempotency, and error semantics.
- Data classification, retention, and permitted use.
- Provenance and freshness metadata.
- Observability requirements that avoid sensitive payload logging.
- Deprecation and migration policy.

## Safe examples

Use synthetic symbols, generated records, placeholder URLs, and fake credentials such as `EXAMPLE_API_KEY`. Never use copied production payloads, even if names have been removed, unless the data has been formally reviewed and approved for publication.

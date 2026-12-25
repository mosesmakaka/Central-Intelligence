# Central Intelligence

**Status:** Initial implementation imported for controlled collaboration. The code is not yet certified for independent production deployment.

Central Intelligence is the research, analysis, and coordination service developed for the TradingDashboard ecosystem. It collects permitted market and company information, normalizes evidence, coordinates specialist analysis, and exposes structured intelligence through a Cloudflare Worker.

This repository is the public collaboration surface for the Central Intelligence codebase. It is separate from the private TradingDashboard application repository. Public changes do not automatically enter the private application or deploy to production.

## Repository layout

- `src/` — Central Intelligence Worker and supporting modules.
- `src/schema.sql` — D1 database schema.
- `docs/` — project charter, architecture, agent model, integration boundary, roadmap, and decision records.
- `CONTRIBUTING.md` — contribution workflow.
- `CONTRIBUTOR-AGREEMENT-TEMPLATE.md` — agreement template; it must be completed and signed before a contributor is granted permission to modify or reuse proprietary source.
- `LICENSE` — proprietary rights notice.

## Implementation modules

| Module | Responsibility |
|---|---|
| `worker.mjs` | HTTP API entry point, routing, authentication checks, and service orchestration |
| `collector.mjs` | Scheduled collection and refresh workflow |
| `analysis.mjs` | Market and issuer analysis |
| `research.mjs` | Research synthesis and evidence handling |
| `team.mjs` | Specialist model coordination |
| `desk.mjs` | Research desk and follow-up logic |
| `feed.mjs` | Intelligence feed construction |
| `events.mjs` | Event classification |
| `indicators.mjs` | Market indicators and derived measurements |
| `questions.mjs` | Research question handling |
| `sources.mjs` | Source registry and source classification |
| `lab.mjs` | Experimental research workflows |
| `schema.sql` | D1 persistence schema |

The implementation is an initial source import, not a claim that every feature has been independently tested or is ready for production.

## Development notes

- Runtime target: Cloudflare Workers with D1 and Workers AI bindings.
- The deployment configuration is intentionally not included. Create and review environment-specific configuration separately; never commit account IDs, database identifiers, tokens, secrets, or populated environment files.
- Required runtime bindings and secrets must be documented and configured in the deployment environment, not hard-coded.
- Apply `src/schema.sql` to a development D1 database before exercising persistence paths.
- Add tests and a reproducible local verification workflow before treating the service as release-ready.

## Collaboration and integration

1. Read the project charter, architecture, agent model, and integration boundary.
2. Complete and sign a separate contributor permission agreement with the maintainer before modifying or reusing proprietary source.
3. Discuss substantial work in an issue before implementation.
4. Submit focused pull requests with tests, risks, and verification evidence.
5. Wait for maintainer review and explicit approval.

A pull request merge does not authorize deployment or direct integration into the private TradingDashboard application. Integration remains a separate maintainer-controlled process.

## License and rights

This repository is proprietary. The `LICENSE` file states the applicable rights and restrictions for material owned by Moses Makaka. No open-source license is granted. Public visibility does not grant permission to copy, modify, redistribute, sublicense, or commercially exploit the proprietary source.

Contributor access to modify the source requires a separate written agreement signed and stamped by the maintainer. The agreement must define the contributor's permitted scope. Do not begin work on proprietary source until that agreement is in place.

Third-party components, services, data, and marks remain subject to their own terms and licenses. No ownership claim is made over third-party material.



## Current implementation status

The initial Central Intelligence source modules have been imported under `src/`. This is a source transfer, not a verified standalone release. The Worker entry point still imports three application-level modules from the private TradingDashboard repository: `scripts/market-data.js`, `public/js/market-history.js`, and `scripts/issuer-intelligence.mjs`. They are intentionally not copied here. The Worker therefore requires an adapter/extraction step before it can run independently from this repository. No production Wrangler configuration, account identifiers, or database IDs are included. The imported source currently has no accompanying automated test suite in this repository.

See [implementation status and private dependencies](docs/IMPLEMENTATION-STATUS.md) before attempting to run or deploy it.

## Disclaimer

Central Intelligence is a software and research decision-support system. Its outputs may be incomplete, delayed, or incorrect and are not investment advice. Human review and independent risk controls remain necessary.

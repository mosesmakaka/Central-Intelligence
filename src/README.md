# Central Intelligence — Source

This directory contains the initial Worker implementation imported from the private TradingDashboard project for controlled collaboration.

## Runtime

The service targets Cloudflare Workers and uses D1 and Workers AI bindings. Environment-specific deployment configuration is deliberately excluded from this public repository.

## Files

- `worker.mjs`: Worker entry point and HTTP routing.
- `collector.mjs`: scheduled collection workflow.
- `analysis.mjs`, `research.mjs`, `indicators.mjs`, `events.mjs`: analysis and research pipeline.
- `team.mjs`: specialist model coordination.
- `desk.mjs`, `feed.mjs`, `questions.mjs`: research desk, feed, and question workflows.
- `sources.mjs`: source registry and classification.
- `lab.mjs`: experimental workflows.
- `schema.sql`: D1 schema.

## Configuration

Create a local development configuration from current Cloudflare documentation and the binding requirements in the code. Keep all identifiers and credentials in local, ignored configuration or managed secrets. Do not copy production account identifiers, database IDs, secrets, or live environment settings into this repository.

The code has not yet been independently validated in this public repository. The Worker entry point imports three private application modules that are not included here: `../scripts/market-data.js`, `../public/js/market-history.js`, and `../scripts/issuer-intelligence.mjs`. Extract or replace these behind documented adapters before standalone execution. No Wrangler deployment configuration or production database identifiers are included. Add automated tests and document local setup before making deployment claims.

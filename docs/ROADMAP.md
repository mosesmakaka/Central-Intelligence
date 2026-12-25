# Roadmap

This is a proposed sequence, not a promise of delivery dates. Work should advance only when the previous stage has produced reviewable evidence.

## Stage 0 — Establish governance
- [x] Create the public collaboration repository.
- [x] Publish initial scope, contribution, security, and integration-boundary documents.
- [ ] Select and approve an open-source license.
- [ ] Confirm maintainers and review expectations.
- [ ] Add issue templates and pull-request checklist.

## Stage 1 — Specify the contracts
- [ ] Inventory actual Central Intelligence capabilities and existing implementation.
- [ ] Agree on canonical terminology and component boundaries.
- [ ] Define versioned input and output schemas.
- [ ] Define provenance, freshness, uncertainty, and error semantics.
- [ ] Record major architecture decisions.

## Stage 2 — Build a small vertical slice
- [ ] Select one bounded intelligence use case.
- [ ] Implement input validation and a deterministic baseline.
- [ ] Add evidence-linked output and failure handling.
- [ ] Add unit and contract tests with synthetic data.
- [ ] Document operational and cost characteristics.

## Stage 3 — Orchestration and evaluation
- [ ] Add bounded task orchestration where justified.
- [ ] Define conflict handling and escalation.
- [ ] Build repeatable quality and regression evaluations.
- [ ] Add observability without sensitive-data logging.

## Stage 4 — Controlled private integration
- [ ] Review public contracts for production suitability.
- [ ] Implement a private adapter in the TradingDashboard repository.
- [ ] Test compatibility and failure modes outside production.
- [ ] Release through the private application's normal approval process.

## Stage 5 — Mature the contributor ecosystem
- [ ] Publish stable contribution areas and component ownership.
- [ ] Add CI and security automation appropriate to the codebase.
- [ ] Publish versioned releases and migration notes.
- [ ] Review architecture, reliability, and operating cost periodically.

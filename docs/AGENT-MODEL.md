# Agent Model and Responsibilities

**Status:** Role framework for discussion. Names, counts, and responsibilities must be finalized against the actual implementation before being represented as deployed capabilities.

## Design rule

An agent is a bounded specialist, not an unrestricted autonomous operator. Each agent must have a defined purpose, permitted inputs, output contract, tools, access scope, escalation path, and evaluation method.

## Candidate responsibility domains

| Domain | Responsibility | Expected output |
|---|---|---|
| Data quality | Check completeness, freshness, consistency, and anomalies in inputs | Quality findings and data warnings |
| Market context | Summarize relevant market conditions and observable changes | Evidence-linked market context |
| Technical analysis | Calculate and explain selected technical indicators or chart structures | Reproducible measurements and caveats |
| Fundamental context | Organize relevant company or instrument fundamentals where reliable data is available | Sourced fundamental observations |
| Portfolio analysis | Assess exposures, concentration, and portfolio-level context within authorized data boundaries | Exposure analysis and risk flags |
| Risk review | Challenge assumptions, identify downside scenarios, and surface uncertainty | Risk findings and escalation flags |
| Research synthesis | Combine evidence from multiple sources without erasing disagreement | Structured synthesis with citations |
| Orchestration | Route tasks, manage dependencies, and reconcile incomplete or conflicting results | Execution state and synthesis envelope |
| Evaluation | Test output quality, consistency, calibration, and regression behavior | Evaluation results and release gates |

These are capability domains, not a fixed agent count. A domain may be implemented as a normal service, a deterministic function, a model-backed agent, or a combination. Do not create an agent merely to fit an organizational chart.

## Required agent specification

Every implemented agent should document:

1. Identifier, name, owner, and version.
2. Mission and explicit non-goals.
3. Accepted input schema and validation rules.
4. Output schema and provenance requirements.
5. Tools and data sources it may access.
6. Permissions and prohibited actions.
7. Timeout, retry, and failure behavior.
8. Uncertainty and escalation behavior.
9. Tests and evaluation criteria.
10. Cost and operational expectations.

## Coordination rules

- The orchestrator assigns work; specialists do not independently expand their authority.
- Agents should not fabricate missing data or source references.
- Conflicting findings must remain visible until resolved by evidence or explicitly reported as unresolved.
- An agent's output is an input to review, not an unquestionable instruction.
- No agent may execute trades, transfer funds, or change production state without a separately designed and explicitly authorized control path.
- Record enough metadata to reproduce and audit material outputs.

## Central Intelligence

Central Intelligence is the coordinating capability across these domains: it maintains shared context, dispatches bounded analysis, evaluates evidence, exposes disagreement and uncertainty, and produces a coherent result for authorized clients. It is not simply another name for an unconstrained master agent.

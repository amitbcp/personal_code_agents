---
name: experiment-analysis
description: Analyze and audit results from ML, retrieval, RAG, and multi-turn agent experiments, including paired outcomes, failure traces, metric validity, and quality-latency-cost tradeoffs. Use for interpreting existing results or a scoped evaluation analysis, not general hypothesis formulation or training setup.
---

# Experiment analysis

- Answer the requested decision with evidence from the existing study, run records, source and outputs. Read project instructions, the relevant register and primary evidence first; reuse its analysis, scoring and plotting tools. Identify source versions, cohort, protocol, unit and intended comparison before aggregating.
- Reconcile assigned cases and their attempts, outputs and grades. Preserve missing or invalid measurements as missing; report coverage, denominator and exclusions, including failures. Check identity and ground-truth joins, duplicates and cardinality before calculating outcomes. Do not infer validity from a successful command alone.
- Compare paired systems on the same eligible tasks when supported; define the estimator, group-level uncertainty, missingness and confounders. Distinguish task or conversation from turn, metric value and retry. Separate exploratory patterns from predeclared confirmation; report negative and inconclusive results.
- When a result is used in a paper, trace the reported effect and its scope to the frozen run, score definition, analysis population, and exact output. Test the strongest alternative explanation against existing evidence before proposing new compute.
- Trace representative wins and failures to source evidence and calibrated labels; separate retrieval, generation, simulation, tool, judge and data failures. Do not turn an observed association or diagnostic replay into a causal finding.
- For multi-turn, retrieval and judge analysis, read [measurement and error analysis](references/measurement-and-errors.md). For run provenance, reproduction checks, performance, and reporting, read [runs and reporting](references/runs-and-reporting.md).
- Preserve active work, original results and the project's established data paths. Queue ideas and follow-ups in the existing record; do not pivot the active study unless explicitly directed or a major pivot is confirmed. Use the existing hypothesis-generation skill for discriminating follow-up designs and research-knowledge-map for authorized durable knowledge updates.
- Deliver the measured answer, comparison and denominator, uncertainty, evidence links, limitations, and an actionable next test or queued idea when warranted. Do not claim unseen execution, full coverage, calibrated judges or causal effects.

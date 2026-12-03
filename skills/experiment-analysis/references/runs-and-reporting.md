# Runs, traces and reporting

## Evidence and continuity

Use the project's canonical register, data layout and version-control conventions. Link a stable study ID to distinct run and attempt IDs, frozen inputs and split, code commits for each participating repository, config/model/prompt/scorer versions, execution environment, commands, outputs and logs. Record deviations, failures, recoveries, negative and null outcomes. Retain immutable originals; write analysis and revised scores separately and preserve earlier grades. Existing task records and wiki are indexes to evidence, not replacement stores. At project-required milestones retain dated protocol/register snapshots; a shared filesystem alone is not version history or a verified backup.

Inspect current state and ownership before changing code or resuming work. Preserve healthy jobs, checkpoints, dirty work and existing paths. Do not change source under an active run or launch duplicate generation/grading. Reuse compatible saved outputs only after confirming their generation bindings; system changes require affected generation to be rerun, while a scorer-only correction may regrade compatible immutable outputs with provenance and old scores retained. Track untested ideas in the existing queue with rationale and evidence; continue the authorized study unless the user explicitly redirects it or confirms a major pivot. Follow each project’s repository ownership and remote-access rules. Keep source changes in their owning checkouts.

## Reanalysis and reproduction

- State which check actually ran and what it covered: inspection of saved artifacts, rescoring of saved outputs, a rerun of the original experiment, or a repeat with deliberately changed inputs or conditions. A scorer replay checks scoring on those outputs. Evidence that generation would repeat requires a separate check.
- For an authorized rerun, identify the original inputs, command, environment, and outputs. Define the metric or artifact comparison and its acceptance criterion before inspecting rerun results. Use the study's protocol or a justified criterion for the claim. Expect exact equality only where the contract promises it. Assess stochastic outcomes across the planned repeats and environment-sensitive measurements under comparable conditions.
- Keep rerun artifacts separate and link the original and repeat run IDs. Record deviations and what those changes prevent comparing. If inputs or the execution environment cannot be recovered, report which parts can still be checked and leave reproduction unverified.

## Performance and tradeoffs

Use measured end-to-end wall time and timestamped spans with clock and trace coverage recorded. Report per-stage latency distributions, queueing, timeouts, retries, throughput, active concurrency, actual request rate, workload size, environment, hardware/allocation and warm/cold cache or runtime epochs. Asynchronous stages can overlap: their duration sum is work time, not necessarily elapsed or critical-path latency. Reconstruct dependency/overlap from spans when supported; otherwise mark critical path unknown. Separate observed load from a capacity claim and avoid attributing a change to one factor when restart, traffic, cache, routing or hardware also changed.

Present quality, completion/reliability, latency and observed or estimated cost together under matched workload and documented conditions. Do not invent missing costs or treat throughput from a small ramp as a production maximum. Use confidence/uncertainty and coverage appropriate to each measure; assess the practical tradeoff against the actual decision criteria, not a score alone.

## Deliverable

Lead with the decision and measured comparison. Include source identities and versions; assigned/valid/paired denominators; primary metric definitions, effect and uncertainty; failure accounting; selected trace/evidence links; quality, latency and cost conditions; confounds and evidence gaps; and the reproducible analysis command or source. Differentiate observations, interpretations and recommendations. If artifacts or inputs are incomplete, give the bounded conclusion and exact missing evidence rather than silently filling it in. Follow project figure and wiki conventions and use existing report scripts when applicable.

---
name: deep-research-review
description: Run an explicitly requested deep research or novelty review with complementary searches, full-paper readings, independent evidence checks, and a synthesis that can guide a research decision.
---

# Deep Research and Novelty Review

Use this workflow for a consequential research question or novelty claim. For routine lookups and small literature updates, use the project's normal research workflow.

## Set the research boundary

- Identify the decision and the specific claim the review must assess. Record the question, comparison, task or population, cutoff date, inclusion criteria, and stopping condition.
- Consult the project's existing bibliography, paper notes, and wiki first. Preserve existing identifiers and distinguish recently checked evidence from inherited records.
- Choose complementary search perspectives that could change the answer. For example, search the same task under alternate names, the proposed mechanism in adjacent fields, and work that might contradict the claim.

## Discover and read

- For a larger review, give separate `scientific-literature-researcher` assignments distinct queries or source families. Ask each worker to return search coverage, stable paper IDs, and reasons for including close comparators.
- Record search terms, sources, dates, and inaccessible material using `literature-survey` when available. Follow citations around the strongest comparators and check whether the included corpus misses a relevant method, dataset, or research community.
- Deduplicate by the underlying study. Link preprints and proceedings versions, retaining substantive differences when they change the evidence.
- If the team already knows close work, use it to check whether the search and selection recovered the expected evidence. Distinguish a missed retrieval from an exclusion. Use a missed paper to improve the search and record how you found it.
- Screen candidates by title and abstract. Read every paper selected for the review in full using the versioned primary source. Inspect tables, figures, and in-paper appendices. Use linked supplements or artifacts when they affect a claim.
- Record partial or unavailable access and which sections are missing. Keep those records out of the full-text evidence set. Save one indexed, bullet-based note per completed reading in the project's established location, using `paper-reading` when available.

## Verify and challenge

- Select claims whose reversal would affect the research decision. Give a separate literature verifier the claim, cited version, and required evidence. For a blinded verdict, use a fresh worker without inherited chat history or visible prior analyses. Record the verdict before sharing other conclusions. If that isolation is unavailable or unverified, disclose the limitation.
- Have the verifier check identity and claim support separately. Record the exact passage, table, or figure, the conditions it covers, and whether the claim is supported, qualified, contradicted, or unresolved.
- For a material novelty or scientific claim, ask `research-methods-reviewer` to challenge the closest comparator, evaluation contract, confounds, or alternative interpretation. Separate author-reported weaknesses from reviewer inference. Link supported objections to a test or narrower claim.
- Use the active profile's model policy. If delegation is unavailable, do the checks sequentially, disclose that the same agent performed them, and preserve material uncertainty. Independent passes can share model limitations.

## Synthesize and deliver

- The lead reconciles disagreements against the original sources. Distinguish actual contradictions from differences in tasks, data, metrics, or budgets. Preserve conflicting evidence and narrow claims when it cannot be reconciled.
- Deliver one brief or update the existing survey. Include the answer and decision, a compact evidence matrix, checked source locations, search boundaries, and unresolved questions. Use a bounded novelty statement such as "we did not find a matching comparison in these sources by the cutoff date."
- Link completed paper notes and update affected wiki pages and indexes under the project's routine OKF policy. Reuse the existing study register for proposed experiments. A research brief does not by itself authorize a run, publication, or external disclosure.
- When handing off to study design or writing, reuse the existing task record. Link the question, current evidence matrix, unresolved claims, and the next research decision. If a protocol was registered, link the original record and version.

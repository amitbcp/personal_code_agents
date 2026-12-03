# Team research workflows

Use these opt-in workflows for conference-grade research across projects. They build on the project's existing protocols, survey records, run register, bibliography, and OKF wiki.

| Need | Explicit invocation | Main output |
| --- | --- | --- |
| A substantial literature or novelty review | `Use $deep-research-review to map the closest work and verify the central claims.` | Compared primary sources, coverage, full-paper notes, and a bounded novelty assessment |
| A design, manuscript, revision, or rebuttal audit | `Use $study-submission-readiness to audit the design against the frozen protocol.` | Evidence-linked findings and an actionable readiness assessment for the requested stage |

Install the complete skill folders, including `agents/openai.yaml`, to preserve explicit-only invocation. Ordinary single-paper questions, literature searches, analysis, or writing still use the corresponding narrow skills. Use the `research-methods-reviewer` for scientific design and inference, `scientific-literature-researcher` for sources, `eval-engineer` for measurement, and `reviewer` for code correctness. The lead reconciles findings and coordinates shared writes. The new methods profile defaults to Luna Max; honor each host's effective profile.

## Delegate and resume across stages

- Give each worker the exact claim or task, source or artifact version, criteria to apply, and where to put findings. The brief should work without access to the lead's chat. For a blinded pass, use fresh context, such as `fork_turns="none"` where supported. Supply only the brief and relevant evidence. Withhold peer findings and the response letter from that context. If the runtime inherits prior conclusions or visibility is uncertain, report the pass as unblinded or isolation unverified, as applicable.
- When a decision or stage depends on earlier work, put the reviewed artifact versions, completed checks and their limits, pending decision, and next authorized step in the existing project record. On resume, check those versions and repeat only checks affected by changes.

## Intact upstream workflow, when needed

ARS's formal study screening is the optional external workflow for a project with explicit eligibility criteria and a corpus that needs independent screening and adjudication. Spot checks and targeted surveys usually need a lighter approach. Obtain permission covering the intended use before using the upstream package for work outside its noncommercial license. See the [pinned ARS license](https://github.com/Imbad0202/academic-research-skills-codex/blob/d300ddcccb3d0de6ea76c27b41b1c3da775e3d4b/LICENSE).

| Upstream component | Reference |
| --- | --- |
| ARS-Codex package | [3.24.5+codex.1 at d300ddc](https://github.com/Imbad0202/academic-research-skills-codex/tree/d300ddcccb3d0de6ea76c27b41b1c3da775e3d4b) |
| Study screening procedure | [Unmodified upstream `sr-screener/WORKFLOW.md`](https://github.com/Imbad0202/academic-research-skills-codex/blob/d300ddcccb3d0de6ea76c27b41b1c3da775e3d4b/skills/academic-research-suite/ars/sr-screener/WORKFLOW.md) |
| Dependencies and dispatch | [Suite entrypoint](https://github.com/Imbad0202/academic-research-skills-codex/blob/d300ddcccb3d0de6ea76c27b41b1c3da775e3d4b/skills/academic-research-suite/SKILL.md) · [Codex screening team](https://github.com/Imbad0202/academic-research-skills-codex/blob/d300ddcccb3d0de6ea76c27b41b1c3da775e3d4b/skills/academic-research-suite/codex/agents/sr-screener-team.md) |

For a permitted pilot, check out the full pinned commit shown above. Copy the complete `skills/academic-research-suite/` directory into the verified discovery path of a separate Codex profile. Start a fresh session and verify that the suite is discoverable. The upstream installation examples track `main`, so use the pinned checkout for this pilot. Keep the suite intact because the screener uses shared contracts, templates, and helpers. Ask the suite explicitly for screening, begin with a small known-label set, and record adjudication, exclusions, and observed isolation. A model persona or repeated calls with the same evidence do not establish independent review. Full systematic-review reporting remains subject to the study's actual protocol and completed screening evidence.

For protocol-driven screening in our own tools, keep a stable record ID after deduplication and record the criteria version used for each decision. Calibrate with known eligible and ineligible examples before scaling. Keep independent decisions separate until adjudication, record explicit reasons for exclusions, and sample joint exclusions for missed inclusions. Reconcile counts against the deduplicated input and disclose unfinished or inaccessible records before reporting completed selection. For ordinary prior-art searches, keep the simpler survey screening record.

The team library's two native workflows are original instructions. They have no dependency on ARS, its hooks, its external reviewer transport, or a provider key. See [the adoption review](../review/2026-12-03-ars-research-workflows.md) for provenance and the pilot criteria.

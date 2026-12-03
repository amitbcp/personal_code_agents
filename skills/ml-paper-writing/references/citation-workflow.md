# Verified citations

## Identity and claim support are separate checks

1. Start with the existing bibliography and papers already used by the project. Reuse valid citation keys. Search only for missing or uncertain sources using available tools; no particular provider, plugin, or paid service is required.
2. Resolve the intended paper from an authoritative source such as the publisher, official proceedings, or the paper's arXiv record. Match title, authors, year, and identifier; distinguish a preprint from its published version. Use another source when metadata conflict or identity remains uncertain.
3. Read the relevant passage, equation, table, or experimental setup. Record where it supports the proposed claim and retain its qualifications. Metadata, abstracts, or keyword matches alone cannot verify detailed empirical or mathematical claims.
4. Retrieve bibliography metadata from the authoritative record where available. Check it against the paper. If formatting metadata manually, transcribe only verified fields; omit unknown fields rather than guessing them. Preserve the venue's required bibliography system and existing key conventions.
5. Insert the citation near the supported statement. Check every new key resolves, remove accidental duplicates, and verify title capitalization and author names survive the bibliography build.

## Keep a lightweight evidence record

For a substantial literature update, retain the citation key, canonical URL/identifier, version, access date, claim, and supporting page/section/table in the project's existing notes. This is a research record, not text to dump into the manuscript.

If the full text is unavailable, state the access limitation. A verified abstract may support an abstract-level statement; it cannot support unseen methodological details. Leave a visible unresolved citation marker in a working draft or remove the unsupported claim. Never invent a plausible source to complete a sentence.

## Audit a draft or bibliography

- Distinguish a missing reference or wrong paper, a real source that does not support the claim, evidence you could not inspect, and a style defect. An inaccessible source is an unresolved check. A formatting correction alone does not establish support.
- When a claim cites a specific version, verify that version. If only a related preprint or later revision is available, record the access gap and identify separately which version you could inspect.
- For each material finding, record the draft location, citation key, version or identifier, and the evidence or smallest recommended correction. Keep proposed fixes separate when the task is review-only.
- When revisions change references or move cited claims, recheck the changed links between claim and evidence in the actual draft and bibliography being handed off. Keep earlier review results associated with the versions they inspected.

## Optional automation

Use the project's existing bibliography tooling when it helps. API results need the same identity/content checks as browser results. Bound requests with timeouts and retry limits, respect the provider's current rate limits, cache successful metadata, and preserve existing bibliography entries. Do not automatically cite the first search result, treat an error response as a verified record, overwrite a bibliography with a batch result, or turn failed verification into a successful cached citation.

- Treat malformed or incomplete API data as unavailable even on HTTP 200. A valid query with no match is a separate outcome. Indexes that replicate the same metadata do not provide independent corroboration.

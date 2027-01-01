# PUB-GOV-001 v0.1 — Proposed publication policy

## Release types
- Methodological proposal: a proposed approach, not established effectiveness.
- Preregistration: timestamped protocol/analysis plan, preserved with dated amendments; an already completed analysis must not be described as prospectively registered.
- Working paper: preliminary analysis or theory.
- White paper: explanatory or technical synthesis; evidence status stated for each substantive claim.
- Empirical finding: supported by documented methods, data provenance and limitations.
- Peer-reviewed work: identify the actual external scholarly review or venue; internal or AI-assisted critique alone is not peer review.
- Correction, retraction, null or negative result: linked to the relevant publication.

## Gates before public upload (including branches, pull requests, commits and issues)
1. Author prepares a public-safe release candidate in restricted workspace.
2. Methodological review checks source provenance, evidence scope, competing explanations, uncertainty, and reproducibility; log actual reviewer roles and independence.
3. Privacy, permissions and licensing review checks data and code rights, personal/third-party identifiers, contractual restrictions, and prohibited disclosures. No raw confidential evidence.
4. Authorized owner explicitly clears the exact public-safe version for upload. A public PR is already a disclosure; do not use it to seek initial clearance of confidential content.
5. Submit a public PR for final publication/merge review. Merge only with owner approval. Register version, date, stable identifier and review status; link any earlier versions and subsequent corrections.

No automated synchronization from private repositories. Do not create a release tag, DOI, license, authorship attribution, or public claim without the appropriate authority. A repository is publicly readable but that alone does not grant a reuse license. Decide licensing per material before release.

## Scientific integrity
Preserve null and negative findings where authorized; document deviations and failed tests, avoid selective reporting, and distinguish descriptive evidence from prediction or causal inference. Disclose material AI assistance and human accountability. Avoid implying independence or peer review that did not occur.

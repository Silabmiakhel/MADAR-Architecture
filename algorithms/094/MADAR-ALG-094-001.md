# MADAR-ALG-094-001 — Semantic Claim Candidate Blocking
Load snapshot, concept IDs and related concepts; retrieve candidates; filter unauthorized/incompatible records; rank; preserve mandatory candidates; expand if needed. O(nk) comparisons excluding retrieval, vs n(n-1)/2 exhaustive.
توابع: [normalize_claim](../../functions/094/MADAR-FN-094-001.md)، [resolve_claim_concepts](../../functions/094/MADAR-FN-094-002.md)، [retrieve_conflict_candidates](../../functions/094/MADAR-FN-094-003.md)
قوانین: [SCR-001](../../rules/094/SCR-001.md)، [SCR-006](../../rules/094/SCR-006.md)، [SCR-013](../../rules/094/SCR-013.md)، [SCR-014](../../rules/094/SCR-014.md)
[ساختار](../../project_structure/094/structure.md)
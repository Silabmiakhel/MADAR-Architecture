# MADAR-ALG-087-001 — Material Condition Detection
وضعیت: تأییدشده؛ آزمایش نشده.
ورودی: Request Requirements, Known Conditions, Required Conditions, Active Snapshot.
مراحل:
1. Resolve request intent.
2. Resolve known context.
3. Load applicable scientific conditions.
4. Match known conditions.
5. Identify unknown conditions.
6. Identify conflicting conditions.
7. Detect material conditions.
8. Ignore irrelevant ambiguity.
9. Evaluate conditional answer eligibility.
10. Select resolution strategy.
خروجی: Resolved Requirements, Missing Material Conditions, Resolution Decision.
Decision Table، Hash Lookup، Constraint Evaluation و Short-Circuit ابتدا؛ Slot Filling و Coreference موجود؛ Value of Information: V=R_before−E[R_after]−C، مقیاس مشترک؛ Entropy/Bayesian/Active Learning مشروط به آزمایش.
پیچیدگی: lookup میانگین O(1)، n شرط مستقل O(n)، گراف O(V+E)، انتخاب k گزینه امتیازدار O(k)، VOI با ورودی آماده O(1). هزینه مدل و retrieval جداست.
توابع: [resolve_intent](../../functions/087/MADAR-FN-087-001.md)، [load_required_conditions](../../functions/087/MADAR-FN-087-002.md)، [match_known_conditions](../../functions/087/MADAR-FN-087-003.md)، [detect_missing_conditions](../../functions/087/MADAR-FN-087-004.md)، [detect_material_ambiguity](../../functions/087/MADAR-FN-087-005.md)، [evaluate_condition_conflicts](../../functions/087/MADAR-FN-087-006.md)، [estimate_information_value](../../functions/087/MADAR-FN-087-007.md)، [select_clarification](../../functions/087/MADAR-FN-087-008.md)، [build_conditional_requirements](../../functions/087/MADAR-FN-087-009.md)، [resolve_request_requirements](../../functions/087/MADAR-FN-087-010.md)، [record_resolution_outcome](../../functions/087/MADAR-FN-087-011.md)
قوانین: [AMR-001](../../rules/087/AMR-001.md)، [AMR-002](../../rules/087/AMR-002.md)، [AMR-003](../../rules/087/AMR-003.md)، [AMR-004](../../rules/087/AMR-004.md)، [AMR-005](../../rules/087/AMR-005.md)، [AMR-006](../../rules/087/AMR-006.md)، [AMR-007](../../rules/087/AMR-007.md)، [AMR-008](../../rules/087/AMR-008.md)، [AMR-009](../../rules/087/AMR-009.md)، [AMR-010](../../rules/087/AMR-010.md)، [AMR-011](../../rules/087/AMR-011.md)، [AMR-012](../../rules/087/AMR-012.md)، [AMR-013](../../rules/087/AMR-013.md)، [AMR-014](../../rules/087/AMR-014.md)
[ساختار](../../project_structure/087/structure.md) | [معماری](../../architecture/MADAR-ARCH-087.md)

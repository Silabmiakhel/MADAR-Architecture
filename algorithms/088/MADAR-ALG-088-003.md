# MADAR-ALG-088-003 — Adaptive Retry with Full Jitter
B_n=min(B_max,B_0*2^n), D_n uniform(0,B_n). Bounded attempts, checked arithmetic, honor Retry-After, no retry permanent errors; ambiguous outcome handled separately.
توابع: [classify_delivery_error](../../functions/088/MADAR-FN-088-011.md)، [calculate_retry_delay](../../functions/088/MADAR-FN-088-012.md)، [schedule_retry](../../functions/088/MADAR-FN-088-013.md)
قوانین: [RDL-006](../../rules/088/RDL-006.md)، [RDL-007](../../rules/088/RDL-007.md)
[معماری](../../architecture/MADAR-ARCH-088.md) | [ساختار](../../project_structure/088/structure.md)

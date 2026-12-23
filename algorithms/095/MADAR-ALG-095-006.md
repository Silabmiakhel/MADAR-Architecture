# MADAR-ALG-095-006 — Incremental Hierarchy Maintenance
Detect changed source spans; identify affected children/parents; rebuild necessary metadata/index entries; invalidate incompatible references; validate hierarchy; atomic snapshot release via 042/063/073/084.
توابع: [validate_hierarchy_integrity](../../functions/095/MADAR-FN-095-013.md)، [identify_affected_spans](../../functions/095/MADAR-FN-095-014.md)، [update_hierarchy_metadata](../../functions/095/MADAR-FN-095-015.md)
قوانین: [EGR-002](../../rules/095/EGR-002.md)، [EGR-007](../../rules/095/EGR-007.md)، [EGR-016](../../rules/095/EGR-016.md)، [EGR-021](../../rules/095/EGR-021.md)
[ساختار](../../project_structure/095/structure.md)
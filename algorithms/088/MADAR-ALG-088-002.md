# MADAR-ALG-088-002 — Atomic Response Persistence
One transaction: persist ValidatedResponse, complete scientific task, insert delivery outbox; commit all or rollback all. No network call inside transaction.
توابع: [persist_validated_response](../../functions/088/MADAR-FN-088-006.md)، [enqueue_delivery](../../functions/088/MADAR-FN-088-007.md)
قوانین: [RDL-003](../../rules/088/RDL-003.md)، [RDL-004](../../rules/088/RDL-004.md)، [RDL-014](../../rules/088/RDL-014.md)
[معماری](../../architecture/MADAR-ARCH-088.md) | [ساختار](../../project_structure/088/structure.md)

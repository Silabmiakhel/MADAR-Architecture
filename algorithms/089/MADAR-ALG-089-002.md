# MADAR-ALG-089-002 — Dependency-Aware Cancellation Propagation
Bounded BFS of affected dependency graph; preserve nodes with active subscribers, required dependencies or authorized objectives. HashMap, HashSet, VecDeque; O(V+E) time and O(V) extra memory. Atomic counter alone insufficient; serialize membership and state transitions.
توابع: [detach_task_subscriber](../../functions/089/MADAR-FN-089-002.md)، [check_required_dependencies](../../functions/089/MADAR-FN-089-004.md)، [propagate_cancellation](../../functions/089/MADAR-FN-089-007.md)
قوانین: [DCR-002](../../rules/089/DCR-002.md)، [DCR-010](../../rules/089/DCR-010.md)
[معماری](../../architecture/MADAR-ARCH-089.md) | [ساختار](../../project_structure/089/structure.md)
# MADAR-FML-100-005 — Incremental cost
C_inc=C_detect+C_graph+C_reuse+C_affected+C_validate; C_full=C_rebuild+C_validate_full
All costs same calibrated unit; separate CPU/GPU/latency; O(1) aggregation of estimates; example 100×15ms full=1500ms,20×15+30=330ms incremental,78% hypothetical savings.
[ALG-006](../../algorithms/100/MADAR-ALG-100-006.md)
[Tests](../../testing/100/acceptance.md)
[معماری](../../architecture/MADAR-ARCH-100.md) | [ساختار](../../project_structure/100/structure.md)
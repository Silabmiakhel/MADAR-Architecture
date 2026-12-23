# MADAR-FML-101-012 — Kahan summation
y_i=x_i−c_(i−1); t_i=s_(i−1)+y_i; c_i=(t_i−s_(i−1))−y_i; s_i=t_i; s_0=c_0=0
O(n), O(1) auxiliary; reduces rounding error, not exact.
[ALG-005](../../algorithms/101/MADAR-ALG-101-005.md)
[Sources](../../technologies/101/README.md) | [Tests](../../testing/101/acceptance.md)
[Architecture](../../architecture/MADAR-ARCH-101.md) | [Structure](../../project_structure/101/structure.md)
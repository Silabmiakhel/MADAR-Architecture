# MADAR-ARCH-100 — Adaptive Scientific Dependency & Incremental Reasoning (ASDIR)
Approved; implementation pending; structured reconstruction, not verbatim.
Extend 036/073/084/096, no new reasoning engine. Prior validated state→changed input→scientific change detection→preserve eligible units/recompute affected→scientific validation→updated response. SRU-001..012 concept,definition,premise,evidence,condition,exception,rule,inference,view,conflict,conditional conclusion,final conclusion. Use Claim/Argument DNA and existing graph; no hidden reasoning. Example graph source→definition/evidence→premise/inference/restriction→conclusion; condition→applicability→inference; exception→evidence/restriction. Illustrative only.
## Algorithms
- [Semantic Change Detection](../algorithms/100/MADAR-ALG-100-001.md)
- [Dependency Impact Propagation](../algorithms/100/MADAR-ALG-100-002.md)
- [Dependency Fingerprint Validation](../algorithms/100/MADAR-ALG-100-003.md)
- [Selective Scientific Recalculation](../algorithms/100/MADAR-ALG-100-004.md)
- [Early Cutoff & Change Pruning](../algorithms/100/MADAR-ALG-100-005.md)
- [Adaptive Recalculation Strategy](../algorithms/100/MADAR-ALG-100-006.md)
- [Scientific State Compaction](../algorithms/100/MADAR-ALG-100-007.md)
## Formulas
- [Affected dependencies](../formulas/100/MADAR-FML-100-001.md)
- [Reuse candidates](../formulas/100/MADAR-FML-100-002.md)
- [Fingerprint](../formulas/100/MADAR-FML-100-003.md)
- [Early cutoff](../formulas/100/MADAR-FML-100-004.md)
- [Incremental cost](../formulas/100/MADAR-FML-100-005.md)
- [Strategy](../formulas/100/MADAR-FML-100-006.md)
- [Retention benefit](../formulas/100/MADAR-FML-100-007.md)
## Functions
- [load_reasoning_state](../functions/100/MADAR-FN-100-001.md)
- [resolve_current_requirements](../functions/100/MADAR-FN-100-002.md)
- [detect_scientific_changes](../functions/100/MADAR-FN-100-003.md)
- [classify_input_change](../functions/100/MADAR-FN-100-004.md)
- [resolve_changed_dependencies](../functions/100/MADAR-FN-100-005.md)
- [collect_affected_units](../functions/100/MADAR-FN-100-006.md)
- [resolve_reusable_units](../functions/100/MADAR-FN-100-007.md)
- [compute_dependency_fingerprint](../functions/100/MADAR-FN-100-008.md)
- [validate_reasoning_unit](../functions/100/MADAR-FN-100-009.md)
- [estimate_recalculation_cost](../functions/100/MADAR-FN-100-010.md)
- [select_recalculation_strategy](../functions/100/MADAR-FN-100-011.md)
- [recalculate_affected_units](../functions/100/MADAR-FN-100-012.md)
- [evaluate_output_equivalence](../functions/100/MADAR-FN-100-013.md)
- [apply_early_cutoff](../functions/100/MADAR-FN-100-014.md)
- [merge_validated_results](../functions/100/MADAR-FN-100-015.md)
- [validate_reasoning_consistency](../functions/100/MADAR-FN-100-016.md)
- [estimate_retention_benefit](../functions/100/MADAR-FN-100-017.md)
- [compact_reasoning_state](../functions/100/MADAR-FN-100-018.md)
- [record_recalculation_metrics](../functions/100/MADAR-FN-100-019.md)
- [register_reasoning_experience](../functions/100/MADAR-FN-100-020.md)
## Rules
- [IRR-001](../rules/100/IRR-001.md): نتایج معتبر بدون ضرورت مجدداً محاسبه نشوند.
- [IRR-002](../rules/100/IRR-002.md): تغییرات علمی مؤثر شناسایی شوند.
- [IRR-003](../rules/100/IRR-003.md): وابستگی‌های ضروری ثبت شوند.
- [IRR-004](../rules/100/IRR-004.md): نتایج متأثر پیش از استفاده بررسی شوند.
- [IRR-005](../rules/100/IRR-005.md): اعتبار قبلی معادل اعتبار دائمی نباشد.
- [IRR-006](../rules/100/IRR-006.md): شرایط علمی محافظت شوند.
- [IRR-007](../rules/100/IRR-007.md): استثناهای علمی محافظت شوند.
- [IRR-008](../rules/100/IRR-008.md): شواهد مخالف حذف نشوند.
- [IRR-009](../rules/100/IRR-009.md): اختلافات معتبر حفظ شوند.
- [IRR-010](../rules/100/IRR-010.md): صلاحیت دسترسی مجدداً بررسی شود.
- [IRR-011](../rules/100/IRR-011.md): حافظه خصوصی کاربران از یکدیگر جدا باشد.
- [IRR-012](../rules/100/IRR-012.md): Fingerprint جایگزین اعتبارسنجی علمی نشود.
- [IRR-013](../rules/100/IRR-013.md): وابستگی نامعلوم معتبر فرض نشود.
- [IRR-014](../rules/100/IRR-014.md): تغییرات غیرمؤثر فقط با معیار معتبر متوقف شوند.
- [IRR-015](../rules/100/IRR-015.md): مسیر بازسازی کامل موجود باشد.
- [IRR-016](../rules/100/IRR-016.md): نتایج نسخه‌های ناسازگار ترکیب نشوند.
- [IRR-017](../rules/100/IRR-017.md): چرخه استدلالی نامعتبر پذیرفته نشود.
- [IRR-018](../rules/100/IRR-018.md): گیت‌های علمی اجباری حذف نشوند.
- [IRR-019](../rules/100/IRR-019.md): گیت‌های امنیتی حذف نشوند.
- [IRR-020](../rules/100/IRR-020.md): موتور استدلال موازی ایجاد نشود.
- [IRR-021](../rules/100/IRR-021.md): Cache مستقل غیرضروری ایجاد نشود.
- [IRR-022](../rules/100/IRR-022.md): حجم وضعیت استدلال محدود باشد.
- [IRR-023](../rules/100/IRR-023.md): نگهداری اطلاعات تابع سیاست حریم خصوصی باشد.
- [IRR-024](../rules/100/IRR-024.md): تجربه نامعتبر وارد آموزش معاون نشود.
- [IRR-025](../rules/100/IRR-025.md): چهار زبان رسمی ارزیابی شوند.
- [IRR-026](../rules/100/IRR-026.md): سربار محاسبات افزایشی اندازه‌گیری شود.
- [IRR-027](../rules/100/IRR-027.md): فعال‌سازی تابع Benchmark باشد.
- [IRR-028](../rules/100/IRR-028.md): کیفیت علمی بر کاهش هزینه مقدم باشد.
## Documents
[Structure](../project_structure/100/structure.md) | [Contracts](../contracts/100/reasoning_state.md) | [Storage](../database/100/storage.md) | [Technology](../technologies/100/README.md) | [Website](../website/100/controls.md) | [Tests](../testing/100/acceptance.md) | [Implementation](../implementation/100/stages.md)
Complexity hash lookup average O(1), structural diff O(n), graph O(V+E), affected subgraph O(Va+Ea), hash O(b), topological O(V+E), auxiliary O(V), retention scoring O(n). Model/semantic validation separate. Deputy L1 premises,L2 dependencies,L3 changed conditions,L4 invalidated outputs,L5 targeted correction,L6 preserve valid,L7 independent rebuild; 027 counterfactual,080 supervision,098 regression.
Compatibility 015,018,019,020,021,022,024,027,036,038,042,045,046,055,056,057,060,062,068,073,074,080,081,082,084,086,087,089,093,094,096,097,098,099. Directly reviewed 073/084/093/094/096/099; 036 missing at expected path. Priority very high, low-medium initial complexity, no measured benchmark.
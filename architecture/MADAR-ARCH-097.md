# MADAR-ARCH-097 — Unified Architectural Dependency & Ownership Governance (UADOG)
تأییدشده؛ اجرا نشده؛ بازسازی ساختاریافته نه رونویسی لفظ‌به‌لفظ.
Single Ownership: one canonical capability owner, multiple consumers; no forced central service/thread. OWN-001 module,002 data,003 function,004 contract,005 policy,006 technology,007 configuration. Applications/orchestration/domain/infrastructure/foundation conceptual layers; dependency inversion, foundation no high-level dependencies, contracts no business logic, Django no Rust duplication, models no direct architecture writes.
Proposed owners: retrieval madar-retrieval, ingestion madar-ingestion, context madar-context, reasoning madar-reasoning, response madar-response, tasks madar-scheduler, models madar-inference, memory madar-memory, skills madar-skills, learning madar-learning, contracts madar-contracts, existing security/governance/observability. Align with 031.
Traceability: architecture→rules/algorithms/functions/technologies/contracts/requirements→source/config/database/tests/website/metrics.
## الگوریتم‌ها
- [Architectural Dependency Graph Validation](../algorithms/097/MADAR-ALG-097-001.md)
- [Canonical Capability Ownership Resolution](../algorithms/097/MADAR-ALG-097-002.md)
- [Strongly Connected Component Detection](../algorithms/097/MADAR-ALG-097-003.md)
- [Architectural Change Impact Analysis](../algorithms/097/MADAR-ALG-097-004.md)
- [Architectural Fitness Functions](../algorithms/097/MADAR-ALG-097-005.md)
- [Architecture Drift Detection](../algorithms/097/MADAR-ALG-097-006.md)
- [Incremental Architecture Verification](../algorithms/097/MADAR-ALG-097-007.md)
## توابع
- [load_architecture_registry](../functions/097/MADAR-FN-097-001.md)
- [extract_dependency_graph](../functions/097/MADAR-FN-097-002.md)
- [resolve_module_owner](../functions/097/MADAR-FN-097-003.md)
- [resolve_capability_owner](../functions/097/MADAR-FN-097-004.md)
- [resolve_data_owner](../functions/097/MADAR-FN-097-005.md)
- [validate_dependency_direction](../functions/097/MADAR-FN-097-006.md)
- [detect_dependency_cycles](../functions/097/MADAR-FN-097-007.md)
- [find_duplicate_candidates](../functions/097/MADAR-FN-097-008.md)
- [validate_contract_ownership](../functions/097/MADAR-FN-097-009.md)
- [validate_policy_ownership](../functions/097/MADAR-FN-097-010.md)
- [identify_changed_components](../functions/097/MADAR-FN-097-011.md)
- [collect_affected_components](../functions/097/MADAR-FN-097-012.md)
- [select_architecture_tests](../functions/097/MADAR-FN-097-013.md)
- [run_fitness_functions](../functions/097/MADAR-FN-097-014.md)
- [detect_architecture_drift](../functions/097/MADAR-FN-097-015.md)
- [validate_document_references](../functions/097/MADAR-FN-097-016.md)
- [validate_release_conformance](../functions/097/MADAR-FN-097-017.md)
- [generate_architecture_report](../functions/097/MADAR-FN-097-018.md)
- [register_approved_exception](../functions/097/MADAR-FN-097-019.md)
- [record_architecture_metrics](../functions/097/MADAR-FN-097-020.md)
## قوانین
- [AOR-001](../rules/097/AOR-001.md): هر قابلیت مالک اصلی مشخص داشته باشد.
- [AOR-002](../rules/097/AOR-002.md): هر داده مالک معتبر مشخص داشته باشد.
- [AOR-003](../rules/097/AOR-003.md): توابع معادل بدون ضرورت تکرار نشوند.
- [AOR-004](../rules/097/AOR-004.md): قراردادهای مشترک در محل اصلی تعریف شوند.
- [AOR-005](../rules/097/AOR-005.md): قوانین دارای شناسه و مالک مشخص باشند.
- [AOR-006](../rules/097/AOR-006.md): وابستگی غیرمجاز پذیرفته نشود.
- [AOR-007](../rules/097/AOR-007.md): چرخه وابستگی غیرمجاز مسدود شود.
- [AOR-008](../rules/097/AOR-008.md): دسترسی به داده تابع قرارداد مالک باشد.
- [AOR-009](../rules/097/AOR-009.md): Foundation به موتورهای سطح بالا وابسته نباشد.
- [AOR-010](../rules/097/AOR-010.md): Django منطق اجرایی Rust را تکرار نکند.
- [AOR-011](../rules/097/AOR-011.md): مدل‌ها مجاز به تغییر مستقیم معماری نباشند.
- [AOR-012](../rules/097/AOR-012.md): تغییر ساختاری دارای گزارش تأثیر باشد.
- [AOR-013](../rules/097/AOR-013.md): اسناد و کدها قابل ردیابی باشند.
- [AOR-014](../rules/097/AOR-014.md): تغییر قرارداد دارای بررسی سازگاری باشد.
- [AOR-015](../rules/097/AOR-015.md): انتشار ناسازگار مسدود شود.
- [AOR-016](../rules/097/AOR-016.md): استثناها مستند، محدود و نسخه‌دار باشند.
- [AOR-017](../rules/097/AOR-017.md): بررسی ساختار در مسیر پاسخگویی تکرار نشود.
- [AOR-018](../rules/097/AOR-018.md): Registry موازی ایجاد نشود.
- [AOR-019](../rules/097/AOR-019.md): قابلیت پیاده‌سازی‌نشده از تخلف متمایز شود.
- [AOR-020](../rules/097/AOR-020.md): گیت‌های علمی و امنیتی محافظت شوند.
- [AOR-021](../rules/097/AOR-021.md): بررسی افزایشی جایگزین کامل بررسی اجباری نشود.
- [AOR-022](../rules/097/AOR-022.md): تکنالوژی جدید تابع TECH-001 باشد.
- [AOR-023](../rules/097/AOR-023.md): تغییرات معماری قابل نظارت و بازگشت باشند.
- [AOR-024](../rules/097/AOR-024.md): ادغام قابلیت‌ها بدون بررسی رفتار انجام نشود.
- [AOR-025](../rules/097/AOR-025.md): تنظیمات ویب‌سایت با قراردادهای Rust هماهنگ باشند.
- [AOR-026](../rules/097/AOR-026.md): هزینه بررسی معماری اندازه‌گیری شود.
## اسناد
[ساختار](../project_structure/097/structure.md) | [قرارداد](../contracts/097/ownership.md) | [ذخیره](../database/097/storage.md) | [تکنالوژی](../technologies/097/README.md) | [ویب‌سایت](../website/097/controls.md) | [آزمون](../testing/097/acceptance.md) | [مراحل](../implementation/097/stages.md)
## پیچیدگی
Hash lookup average O(1), allowed edges O(E) with prepared map, SCC/reverse traversal O(V+E), refs O(R) indexed, graph memory O(V+E). File parsing/tests separate. Indirect efficiency/maintenance, not token speed guarantee.
## معاون
Recognize qualified capabilities; reuse/compose before proposing new; 024/051/052/055/096. Proposal only, no direct ownership/code/policy changes.
## سازگاری
018,024,028,030,031,038,042,043,049,051,055,059,061,062,067,068,073,084,086,093,096,TECH-001,GOV-001. 031 structure,061 interfaces,067 policy,093 execution demand,097 conformance. 061/093/096 previously fetched; 031/067 missing expected path; full audit pending. No new model/GPU/DB/permanent service.
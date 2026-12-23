# MADAR-ARCH-091 — Adaptive Knowledge Index Routing & Search Space Pruning (AKIR)
تأییدشده؛ اولویت بسیار بالا؛ اجرا نشده. بازسازی ساختاریافته، نه رونویسی لفظ‌به‌لفظ.
هدف: محدودسازی قابل بازگشت فضای جستجو، حفظ شواهد ضروری و ارتباط میان‌رشته‌ای. Request → Cognitive Atlas → Primary/Related/Other Domains → Evidence Coverage → Complete or Expand. Atlas 020 مرجع واحد.
K0 Fast A&Q/FK؛ K1 مفهوم؛ K2 موضوعات مرتبط؛ K3 رشته اصلی؛ K4 چندرشته‌ای؛ K5 جستجوی گسترده مجاز. Planner مسیر مناسب را انتخاب می‌کند؛ عبور همه سطوح الزامی نیست.
## الگوریتم‌ها
- [ALG-091-001 — Hierarchical Knowledge Routing](../algorithms/091/MADAR-ALG-091-001.md)
- [ALG-091-002 — Adaptive Search Scope Expansion](../algorithms/091/MADAR-ALG-091-002.md)
- [ALG-091-003 — Safe Search Space Pruning](../algorithms/091/MADAR-ALG-091-003.md)
- [ALG-091-004 — Marginal Retrieval Benefit Estimation](../algorithms/091/MADAR-ALG-091-004.md)
## توابع
- [resolve_knowledge_domains](../functions/091/MADAR-FN-091-001.md)
- [load_domain_relationships](../functions/091/MADAR-FN-091-002.md)
- [identify_required_domains](../functions/091/MADAR-FN-091-003.md)
- [score_domain_relevance](../functions/091/MADAR-FN-091-004.md)
- [select_initial_scope](../functions/091/MADAR-FN-091-005.md)
- [build_index_filter](../functions/091/MADAR-FN-091-006.md)
- [intersect_candidate_sets](../functions/091/MADAR-FN-091-007.md)
- [rank_candidate_domains](../functions/091/MADAR-FN-091-008.md)
- [evaluate_retrieval_coverage](../functions/091/MADAR-FN-091-009.md)
- [identify_unsearched_domains](../functions/091/MADAR-FN-091-010.md)
- [estimate_marginal_benefit](../functions/091/MADAR-FN-091-011.md)
- [expand_search_scope](../functions/091/MADAR-FN-091-012.md)
- [merge_retrieved_evidence](../functions/091/MADAR-FN-091-013.md)
- [validate_search_scope](../functions/091/MADAR-FN-091-014.md)
- [fallback_to_broad_search](../functions/091/MADAR-FN-091-015.md)
- [record_routing_metrics](../functions/091/MADAR-FN-091-016.md)
- [register_routing_experience](../functions/091/MADAR-FN-091-017.md)
## قوانین
- [KRR-001](../rules/091/KRR-001.md): جستجو براساس نیازمندی علمی انجام شود.
- [KRR-002](../rules/091/KRR-002.md): حوزه‌های ضروری حذف نشوند.
- [KRR-003](../rules/091/KRR-003.md): ارتباطات میان‌رشته‌ای محافظت شوند.
- [KRR-004](../rules/091/KRR-004.md): محدودسازی احتمالی قابل بازگشت باشد.
- [KRR-005](../rules/091/KRR-005.md): کمبود شواهد موجب بررسی توسعه جستجو شود.
- [KRR-006](../rules/091/KRR-006.md): نمایه‌های ناسازگار استفاده نشوند.
- [KRR-007](../rules/091/KRR-007.md): صلاحیت دسترسی به منابع بررسی شود.
- [KRR-008](../rules/091/KRR-008.md): موتور جستجوی موازی ایجاد نشود.
- [KRR-009](../rules/091/KRR-009.md): Cognitive Atlas مرجع ارتباطات باشد.
- [KRR-010](../rules/091/KRR-010.md): موفقیت تاریخی جایگزین اعتبار علمی نشود.
- [KRR-011](../rules/091/KRR-011.md): مسیر پشتیبان گسترده موجود باشد.
- [KRR-012](../rules/091/KRR-012.md): توسعه جستجو محدود و قابل نظارت باشد.
- [KRR-013](../rules/091/KRR-013.md): هزینه جستجو اندازه‌گیری شود.
- [KRR-014](../rules/091/KRR-014.md): شواهد تکراری ادغام شوند.
- [KRR-015](../rules/091/KRR-015.md): چهار زبان رسمی ارزیابی شوند.
- [KRR-016](../rules/091/KRR-016.md): تجربه نامعتبر وارد آموزش نشود.
- [KRR-017](../rules/091/KRR-017.md): کیفیت بازیابی بر سرعت مقدم باشد.
- [KRR-018](../rules/091/KRR-018.md): الگوریتم جدید بدون Benchmark فعال نشود.
- [KRR-019](../rules/091/KRR-019.md): نبود نتیجه در محدوده کوچک معادل نبود دانش نباشد.
- [KRR-020](../rules/091/KRR-020.md): جستجوی گسترده نیز تابع صلاحیت و Resource Governor باشد.
## اسناد
[ساختار](../project_structure/091/structure.md) | [قرارداد](../contracts/091/routing.md) | [تکنالوژی](../technologies/091/README.md) | [ویب‌سایت](../website/091/controls.md) | [آزمون](../testing/091/acceptance.md) | [مراحل](../implementation/091/stages.md)
## پیچیدگی
HashMap average O(1), domain scoring O(n), top-k heap O(n log k) space O(k), graph traversal O(V+E), bitset O(w); Roaring depends on containers. Backend costs separate.
## آموزش معاون
Domain Recognition, Cross-Domain Navigation, Successful Retrieval Route, Incorrect Domain Selection, Missing Evidence, Efficient Search Expansion, Retrieval Cost Awareness, Multilingual Navigation. Existing 024/077.
## کارایی
فرض 5M chunks، initial scope 10%، fallback 15%: effective logical scope 23.5% assuming no repeated work, reduction 76.5%; not guaranteed latency reduction; ANN already avoids exhaustive scan. No new model/engine/DB; complexity low-medium; components A, combination D.
## سازگاری
001,014,015,019,020,021,022,024,038,039,042,044,057,059,062,063,073,077,079,083,085,086,087,090. 085 scoring; 091 search scope. Full audit and benchmark pending.
اصل: شناخت محل دانش، توسعه جستجو هنگام نیاز، و کفایت علمی شواهد.
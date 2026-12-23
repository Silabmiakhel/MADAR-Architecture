# MADAR-ARCH-095 — Adaptive Knowledge Granularity & Hierarchical Evidence Composition (AKGC)
تأییدشده؛ اجرا نشده؛ بازسازی ساختاریافته نه رونویسی لفظ‌به‌لفظ.
هدف: انتخاب کم‌هزینه‌ترین مقدار کافی دانش، حفظ عمق علمی و کاهش توکن. Original Book→Chapter→Section→Passage→Claim. G0 Atomic Claim, G1 Sentence, G2 Semantic Passage, G3 Section, G4 Chapter, G5 Composite Evidence (multi-source). No six independent indexes. Expand from smallest sufficient eligible span; mandatory dependencies override budget.
## الگوریتم‌ها
- [Adaptive Granularity Selection](../algorithms/095/MADAR-ALG-095-001.md)
- [Parent-Child Evidence Retrieval](../algorithms/095/MADAR-ALG-095-002.md)
- [Evidence Span Coalescing](../algorithms/095/MADAR-ALG-095-003.md)
- [Semantic Boundary Preservation](../algorithms/095/MADAR-ALG-095-004.md)
- [Hierarchical Evidence Composition](../algorithms/095/MADAR-ALG-095-005.md)
- [Incremental Hierarchy Maintenance](../algorithms/095/MADAR-ALG-095-006.md)
## توابع
- [resolve_evidence_granularity](../functions/095/MADAR-FN-095-001.md): تعیین سطح دانش
- [load_hierarchy_metadata](../functions/095/MADAR-FN-095-002.md): ساختار سلسله‌مراتبی
- [resolve_parent_reference](../functions/095/MADAR-FN-095-003.md): یافتن والد
- [resolve_child_references](../functions/095/MADAR-FN-095-004.md): یافتن فرزندان
- [evaluate_semantic_boundary](../functions/095/MADAR-FN-095-005.md): بررسی مرز معنایی
- [expand_evidence_span](../functions/095/MADAR-FN-095-006.md): توسعه محدوده
- [collect_required_spans](../functions/095/MADAR-FN-095-007.md): محدوده‌های ضروری
- [merge_evidence_spans](../functions/095/MADAR-FN-095-008.md): ادغام محدوده‌ها
- [estimate_granularity_cost](../functions/095/MADAR-FN-095-009.md): تخمین هزینه
- [calculate_context_tokens](../functions/095/MADAR-FN-095-010.md): محاسبه توکن
- [compose_hierarchical_evidence](../functions/095/MADAR-FN-095-011.md): ترکیب شواهد
- [validate_evidence_boundaries](../functions/095/MADAR-FN-095-012.md): اعتبار مرزها
- [validate_hierarchy_integrity](../functions/095/MADAR-FN-095-013.md): صحت سلسله‌مراتب
- [identify_affected_spans](../functions/095/MADAR-FN-095-014.md): محدوده‌های متأثر
- [update_hierarchy_metadata](../functions/095/MADAR-FN-095-015.md): به‌روزرسانی
- [record_granularity_metrics](../functions/095/MADAR-FN-095-016.md): نظارت
- [register_granularity_experience](../functions/095/MADAR-FN-095-017.md): آموزش معاون
## قوانین
- [EGR-001](../rules/095/EGR-001.md): سطح دانش متناسب با نیاز علمی انتخاب شود.
- [EGR-002](../rules/095/EGR-002.md): متن اصلی منابع تغییر نکند.
- [EGR-003](../rules/095/EGR-003.md): شرایط علمی حذف نشوند.
- [EGR-004](../rules/095/EGR-004.md): استثناها محافظت شوند.
- [EGR-005](../rules/095/EGR-005.md): انتساب علمی حفظ شود.
- [EGR-006](../rules/095/EGR-006.md): محدوده‌های متن معتبر باشند.
- [EGR-007](../rules/095/EGR-007.md): روابط والد و فرزند نسخه‌دار باشند.
- [EGR-008](../rules/095/EGR-008.md): متن بدون ضرورت تکرار نشود.
- [EGR-009](../rules/095/EGR-009.md): محدوده‌های ناسازگار ادغام نشوند.
- [EGR-010](../rules/095/EGR-010.md): صلاحیت دسترسی در توسعه محدوده بررسی شود.
- [EGR-011](../rules/095/EGR-011.md): توسعه محدوده محدود و قابل نظارت باشد.
- [EGR-012](../rules/095/EGR-012.md): کاهش توکن موجب افت علمی نشود.
- [EGR-013](../rules/095/EGR-013.md): شواهد ضروری تابع Evidence Lock باشند.
- [EGR-014](../rules/095/EGR-014.md): موتور بازیابی مستقل ایجاد نشود.
- [EGR-015](../rules/095/EGR-015.md): نمایه اضافی بدون Benchmark ایجاد نشود.
- [EGR-016](../rules/095/EGR-016.md): تغییرات به‌صورت افزایشی اعمال شوند.
- [EGR-017](../rules/095/EGR-017.md): اختلافات علمی معتبر حفظ شوند.
- [EGR-018](../rules/095/EGR-018.md): چهار زبان رسمی آزمایش شوند.
- [EGR-019](../rules/095/EGR-019.md): هزینه واقعی توکن اندازه‌گیری شود.
- [EGR-020](../rules/095/EGR-020.md): تجربه معتبر وارد آموزش معاون شود.
- [EGR-021](../rules/095/EGR-021.md): گیت‌های علمی و امنیتی اجباری باشند.
- [EGR-022](../rules/095/EGR-022.md): ناکافی بودن شواهد صریحاً اعلام شود.
## اسناد
[ساختار](../project_structure/095/structure.md) | [قرارداد](../contracts/095/granularity.md) | [ذخیره](../database/095/storage.md) | [تکنالوژی](../technologies/095/README.md) | [ویب‌سایت](../website/095/controls.md) | [آزمون](../testing/095/acceptance.md) | [مراحل](../implementation/095/stages.md)
## پیچیدگی و مثال
Hash lookup average O(1), parent traversal O(h), sort O(n log n), sorted merge O(n), dependency traversal O(V+E), merge space O(n). Backend/tokenization/validation separate. Hypothetical 20×500=10000 tokens vs 20×(0.75×180+0.25×800)=6700, 33% reduction assuming equal coverage; excludes overhead/cache. Not measured.
## معاون
Curriculum: atomic claims, semantic boundaries, necessary context, conditions/exceptions, complementary evidence, cheapest sufficient evidence. Reward only if quality preserved; 024/026/080.
## سازگاری
001,014,019,020,021,022,024,035,038,039,042,044,057,060,063,073,081,083,084,085,086,090,091,093,094. 091 search scope; 085 ranking; 095 span size; 083 evidence set; 035 compression; 094 consistency. Shared pipeline, no new engine/DB/model. 001/020/044/083/091 reviewed previously; 035 missing expected path; full audit pending. Low-medium initial complexity; high priority.
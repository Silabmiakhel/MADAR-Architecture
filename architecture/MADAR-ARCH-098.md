# MADAR-ARCH-098 — Adaptive Scientific Intelligence Regression Prevention (ASIRP)
تأییدشده؛ اجرا نشده؛ بازسازی ساختاریافته نه رونویسی لفظ‌به‌لفظ.
Change→impact→mandatory+targeted tests→paired evaluation→qualified 042 release or blocked/targeted correction. Extend existing evaluation, no new engine. 042 atomic release,053 retention,056 diagnosis,062 benchmark,097 structural conformance,098 change-aware regression.
SCP-001..020: intent understanding, user goal, context, retrieval, evidence selection, source validity, reasoning, conditions, exceptions, valid disagreements, citations, completeness, interaction, deputy independence, skills, four languages, security, reliability, resource efficiency, scientific rules. Map 051/062. P0 mandatory science/security, P1 foundational strict, P2 specialist approved margins, P3 ancillary proportionate, P4 experimental; no exception to mandatory gates.
Example baseline/candidate: 91/96,90/97,85/93,96/77,98/98,88/95,85/94; means 90.4/92.9, block due to conditions. Hypothetical test selection 10000 total,500 mandatory,15% remaining=1925,80.75% fewer, at 2s/test 4.49 aggregate hours saved; excludes overhead, parallelism and periodic full tests.
## الگوریتم‌ها
- [Change-Aware Regression Test Selection](../algorithms/098/MADAR-ALG-098-001.md)
- [Paired Scientific Evaluation](../algorithms/098/MADAR-ALG-098-002.md)
- [Risk-Based Regression Test Prioritization](../algorithms/098/MADAR-ALG-098-003.md)
- [Progressive Regression Evaluation](../algorithms/098/MADAR-ALG-098-004.md)
- [Regression Counterexample Preservation](../algorithms/098/MADAR-ALG-098-005.md)
- [Statistical Release Qualification](../algorithms/098/MADAR-ALG-098-006.md)
- [Runtime Regression Monitoring](../algorithms/098/MADAR-ALG-098-007.md)
## توابع
- [compare_release_manifests](../functions/098/MADAR-FN-098-001.md)
- [identify_affected_capabilities](../functions/098/MADAR-FN-098-002.md)
- [load_protected_capabilities](../functions/098/MADAR-FN-098-003.md)
- [collect_mandatory_tests](../functions/098/MADAR-FN-098-004.md)
- [select_regression_tests](../functions/098/MADAR-FN-098-005.md)
- [prioritize_regression_tests](../functions/098/MADAR-FN-098-006.md)
- [deduplicate_test_cases](../functions/098/MADAR-FN-098-007.md)
- [resolve_baseline_results](../functions/098/MADAR-FN-098-008.md)
- [validate_baseline_compatibility](../functions/098/MADAR-FN-098-009.md)
- [evaluate_paired_results](../functions/098/MADAR-FN-098-010.md)
- [estimate_metric_uncertainty](../functions/098/MADAR-FN-098-011.md)
- [detect_capability_regression](../functions/098/MADAR-FN-098-012.md)
- [evaluate_protection_policy](../functions/098/MADAR-FN-098-013.md)
- [register_counterexample](../functions/098/MADAR-FN-098-014.md)
- [validate_test_independence](../functions/098/MADAR-FN-098-015.md)
- [qualify_candidate_release](../functions/098/MADAR-FN-098-016.md)
- [monitor_release_regression](../functions/098/MADAR-FN-098-017.md)
- [request_targeted_correction](../functions/098/MADAR-FN-098-018.md)
- [generate_regression_report](../functions/098/MADAR-FN-098-019.md)
- [register_regression_experience](../functions/098/MADAR-FN-098-020.md)
## قوانین
- [RPR-001](../rules/098/RPR-001.md): قابلیت‌های معتبر قبلی محافظت شوند.
- [RPR-002](../rules/098/RPR-002.md): میانگین کیفیت نقض معیار حیاتی را پنهان نکند.
- [RPR-003](../rules/098/RPR-003.md): هر تغییر دارای محدوده تأثیر مشخص باشد.
- [RPR-004](../rules/098/RPR-004.md): آزمون‌های اجباری حذف نشوند.
- [RPR-005](../rules/098/RPR-005.md): آزمون‌های مرتبط در اولویت باشند.
- [RPR-006](../rules/098/RPR-006.md): ارزیابی کامل دوره‌ای حفظ شود.
- [RPR-007](../rules/098/RPR-007.md): نسخه‌ها در شرایط قابل مقایسه ارزیابی شوند.
- [RPR-008](../rules/098/RPR-008.md): نتیجه نامعلوم معادل تأیید نباشد.
- [RPR-009](../rules/098/RPR-009.md): معیار پذیرش پیش از آزمایش تعیین شود.
- [RPR-010](../rules/098/RPR-010.md): مجموعه آزمون مستقل محافظت شود.
- [RPR-011](../rules/098/RPR-011.md): داده آموزشی با آزمون مستقل مخلوط نشود.
- [RPR-012](../rules/098/RPR-012.md): خطای معتبر به آزمون پیشگیرانه تبدیل شود.
- [RPR-013](../rules/098/RPR-013.md): آزمون‌های تکراری مدیریت شوند.
- [RPR-014](../rules/098/RPR-014.md): موارد علمی منحصربه‌فرد حذف نشوند.
- [RPR-015](../rules/098/RPR-015.md): تغییر منابع معتبر موجب اصلاح معیارهای منسوخ شود.
- [RPR-016](../rules/098/RPR-016.md): نسخه دارای پسرفت غیرمجاز منتشر نشود.
- [RPR-017](../rules/098/RPR-017.md): چهار زبان رسمی مستقلاً ارزیابی شوند.
- [RPR-018](../rules/098/RPR-018.md): هزینه ارزیابی تحت Resource Governor باشد.
- [RPR-019](../rules/098/RPR-019.md): آزمایش سنگین وارد مسیر عادی پاسخگویی نشود.
- [RPR-020](../rules/098/RPR-020.md): موتور ارزیابی مستقل ایجاد نشود.
- [RPR-021](../rules/098/RPR-021.md): بازگشت نسخه تابع اعتبار فعلی باشد.
- [RPR-022](../rules/098/RPR-022.md): تمام تصمیمات انتشار قابل ردیابی باشند.
- [RPR-023](../rules/098/RPR-023.md): تجربه نامعتبر وارد آموزش معاون نشود.
- [RPR-024](../rules/098/RPR-024.md): مدل ارزیاب تنها مرجع اعتبار علمی نباشد.
- [RPR-025](../rules/098/RPR-025.md): تغییر مدل ارزیاب موجب بررسی سازگاری نتایج شود.
- [RPR-026](../rules/098/RPR-026.md): بهبود سرعت با کاهش اعتبار علمی پذیرفته نشود.
## اسناد
[ساختار](../project_structure/098/structure.md) | [قرارداد](../contracts/098/regression.md) | [ذخیره](../database/098/storage.md) | [تکنالوژی](../technologies/098/README.md) | [ویب‌سایت](../website/098/controls.md) | [آزمون](../testing/098/acceptance.md) | [مراحل](../implementation/098/stages.md)
Complexity hash average O(1), dependency O(V+E), dedup average O(n), priority O(n log n), paired O(n), bootstrap O(Bn) linear statistic, memory O(n); model costs separate.
Deputy learns recurring error, retention, transfer limits, regression detection, targeted correction; cannot edit independent tests or self-qualify.
Compatibility 019,021,024,025,026,027,029,038,042,049,051,052,053,054,056,057,058,062,073,074,076,080,082,084,086,096,097. 042/053/056/062/097 previously reviewed; full audit and benchmark pending.
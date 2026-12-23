# MADAR-ARCH-094 — Adaptive Semantic Evidence Consistency & Contradiction Resolution (ASEC)
تأییدشده؛ اجرا نشده؛ بازسازی ساختاریافته نه رونویسی لفظ‌به‌لفظ.
هدف: تفکیک تناقض واقعی، اختلاف معتبر و تفاوت شرایط/زمان/مفهوم/انتساب. Evidence → Claim Normalization → Existing Evidence & Reasoning Engine → Classification → Scientific Validation. CR-001..012: supports, complements, equivalent, different conditions, time, definition, scientific view, exception, attribution, contradiction, unresolved, insufficient evidence.
## الگوریتم‌ها
- [Semantic Claim Candidate Blocking](../algorithms/094/MADAR-ALG-094-001.md)
- [Contextual Claim Compatibility](../algorithms/094/MADAR-ALG-094-002.md)
- [Adaptive Semantic Consistency Verification](../algorithms/094/MADAR-ALG-094-003.md)
- [Evidence Conflict Graph](../algorithms/094/MADAR-ALG-094-004.md)
- [Scientific Conflict Resolution](../algorithms/094/MADAR-ALG-094-005.md)
- [Incremental Consistency Maintenance](../algorithms/094/MADAR-ALG-094-006.md)
## توابع
- [normalize_claim](../functions/094/MADAR-FN-094-001.md)
- [resolve_claim_concepts](../functions/094/MADAR-FN-094-002.md)
- [retrieve_conflict_candidates](../functions/094/MADAR-FN-094-003.md)
- [compare_claim_subjects](../functions/094/MADAR-FN-094-004.md)
- [compare_conditions](../functions/094/MADAR-FN-094-005.md)
- [compare_exceptions](../functions/094/MADAR-FN-094-006.md)
- [compare_temporal_scope](../functions/094/MADAR-FN-094-007.md)
- [compare_scientific_views](../functions/094/MADAR-FN-094-008.md)
- [evaluate_semantic_relation](../functions/094/MADAR-FN-094-009.md)
- [classify_conflict](../functions/094/MADAR-FN-094-010.md)
- [resolve_conflict](../functions/094/MADAR-FN-094-011.md)
- [preserve_valid_disagreement](../functions/094/MADAR-FN-094-012.md)
- [register_evidence_relation](../functions/094/MADAR-FN-094-013.md)
- [identify_affected_claims](../functions/094/MADAR-FN-094-014.md)
- [invalidate_conflict_certificate](../functions/094/MADAR-FN-094-015.md)
- [schedule_revalidation](../functions/094/MADAR-FN-094-016.md)
- [validate_conflict_resolution](../functions/094/MADAR-FN-094-017.md)
- [record_consistency_metrics](../functions/094/MADAR-FN-094-018.md)
- [register_conflict_experience](../functions/094/MADAR-FN-094-019.md)
## قوانین
- [SCR-001](../rules/094/SCR-001.md): شباهت معنایی معادل یکسانی علمی نباشد.
- [SCR-002](../rules/094/SCR-002.md): شرایط ادعاها مقایسه شوند.
- [SCR-003](../rules/094/SCR-003.md): استثناها محافظت شوند.
- [SCR-004](../rules/094/SCR-004.md): اختلاف علمی معتبر حذف نشود.
- [SCR-005](../rules/094/SCR-005.md): تعارض واقعی از تفاوت شرایط متمایز شود.
- [SCR-006](../rules/094/SCR-006.md): انتساب علمی حفظ شود.
- [SCR-007](../rules/094/SCR-007.md): زمان اعتبار ادعا بررسی شود.
- [SCR-008](../rules/094/SCR-008.md): NLI به‌تنهایی مرجع حقیقت نباشد.
- [SCR-009](../rules/094/SCR-009.md): تعارض حل‌نشده پنهان نشود.
- [SCR-010](../rules/094/SCR-010.md): منابع اصلی تغییر نکنند.
- [SCR-011](../rules/094/SCR-011.md): اعتبار منابع تابع معماری 039 باشد.
- [SCR-012](../rules/094/SCR-012.md): Knowledge Firewall حفظ شود.
- [SCR-013](../rules/094/SCR-013.md): مقایسه‌ها به‌صورت تطبیقی محدود شوند.
- [SCR-014](../rules/094/SCR-014.md): تعارض‌های مهم از بررسی حذف نشوند.
- [SCR-015](../rules/094/SCR-015.md): Evidence Graph مستقل ایجاد نشود.
- [SCR-016](../rules/094/SCR-016.md): تغییرات به‌صورت افزایشی بررسی شوند.
- [SCR-017](../rules/094/SCR-017.md): اعتبارسنجی قبلی ناسازگار ابطال شود.
- [SCR-018](../rules/094/SCR-018.md): چهار زبان رسمی ارزیابی شوند.
- [SCR-019](../rules/094/SCR-019.md): تجربه نامعتبر وارد آموزش نشود.
- [SCR-020](../rules/094/SCR-020.md): معاون مجاز به تغییر منابع اصلی نباشد.
- [SCR-021](../rules/094/SCR-021.md): کیفیت علمی بر سرعت مقدم باشد.
- [SCR-022](../rules/094/SCR-022.md): تمام تصمیمات قابل نظارت باشند.
- [SCR-023](../rules/094/SCR-023.md): الگوریتم جدید بدون Benchmark فعال نشود.
- [SCR-024](../rules/094/SCR-024.md): مدار مجبور به حل قطعی تمام تعارض‌ها نباشد.
## اسناد
[ساختار](../project_structure/094/structure.md) | [قرارداد](../contracts/094/consistency.md) | [تکنالوژی](../technologies/094/README.md) | [ویب‌سایت](../website/094/controls.md) | [آزمون](../testing/094/acceptance.md) | [مراحل](../implementation/094/stages.md)
## پیچیدگی
O(n²) exhaustive, O(nk) bounded comparisons excluding candidate retrieval, O(d) vector comparison, O(V+E) dependency traversal, O(c) simple structured conditions. 10000 claims: 49,995,000 exhaustive pairs vs at most 200,000 directed candidates for k=20; not measured latency or recall.
## معاون
Curriculum L1 equivalent claims, L2 concept differences, L3 conditions/exceptions, L4 disagreement vs contradiction, L5 multi-source conflicts, L6 complex novel issues. Use 079/080; valid disagreements not negatives.
## سازگاری
019,020,021,022,024,035,036,037,039,042,044,056,057,062,063,073,079,080,081,082,083,084,085,086,091,092,093. Extend 036, no independent engine/DB/model required. Low-medium initial complexity; high scientific priority. Full audit pending.
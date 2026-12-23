# MADAR-ARCH-090 — Adaptive Evidence-Guided Generation Budgeting (AEGGB)
تأییدشده؛ اولویت بسیار بالا؛ اجرا نشده. بازسازی ساختاریافته نه رونویسی لفظ‌به‌لفظ.
هدف: حذف تولید غیرضروری بدون کاهش کیفیت علمی. Request Requirements → Evidence Coverage → Response Planning → Generation Budget → Model Execution → Scientific Completion Check → Validated Response یا bounded targeted completion.
G0 پاسخ آماده بدون استنتاج؛ G1 تعریف 64–256؛ G2 توضیح 256–512؛ G3 شرایط 512–1024؛ G4 تحلیل 1024–2048؛ G5 تحقیق 2048+؛ اعداد آزمایشی نه سقف علمی.
## Blueprint
RB-001: تعریف مسئله
RB-002: پاسخ مستقیم
RB-003: شواهد علمی
RB-004: شرایط
RB-005: استثناها
RB-006: استدلال معتبر
RB-007: دیدگاه‌های متفاوت
RB-008: توضیحات تکمیلی
RB-009: مثال ضروری
RB-010: نتیجه‌گیری
RB-011: محدودیت دانش
RB-012: ارجاعات علمی
قالب Rust برای سوال ساده، بدون فراخوانی اضافه استاد.
## الگوریتم‌ها
- [ALG-090-001 — Evidence-Guided Budget Estimation](../algorithms/090/MADAR-ALG-090-001.md)
- [ALG-090-002 — Empirical Generation Budget Learning](../algorithms/090/MADAR-ALG-090-002.md)
- [ALG-090-003 — Scientific Completion Detection](../algorithms/090/MADAR-ALG-090-003.md)
- [ALG-090-004 — Bounded Targeted Generation Extension](../algorithms/090/MADAR-ALG-090-004.md)
## توابع
- [classify_generation_requirements](../functions/090/MADAR-FN-090-001.md)
- [build_response_blueprint](../functions/090/MADAR-FN-090-002.md)
- [estimate_component_budget](../functions/090/MADAR-FN-090-003.md)
- [estimate_generation_budget](../functions/090/MADAR-FN-090-004.md)
- [load_budget_profile](../functions/090/MADAR-FN-090-005.md)
- [update_budget_profile](../functions/090/MADAR-FN-090-006.md)
- [validate_token_budget](../functions/090/MADAR-FN-090-007.md)
- [reserve_generation_resources](../functions/090/MADAR-FN-090-008.md)
- [detect_incomplete_generation](../functions/090/MADAR-FN-090-009.md)
- [check_response_coverage](../functions/090/MADAR-FN-090-010.md)
- [identify_missing_components](../functions/090/MADAR-FN-090-011.md)
- [estimate_extension_budget](../functions/090/MADAR-FN-090-012.md)
- [request_targeted_extension](../functions/090/MADAR-FN-090-013.md)
- [validate_extended_response](../functions/090/MADAR-FN-090-014.md)
- [record_generation_metrics](../functions/090/MADAR-FN-090-015.md)
- [register_budget_experience](../functions/090/MADAR-FN-090-016.md)
## قوانین
- [GBR-001](../rules/090/GBR-001.md): بودجه براساس نیاز واقعی سوال تعیین شود.
- [GBR-002](../rules/090/GBR-002.md): کاهش بودجه موجب حذف شواهد ضروری نشود.
- [GBR-003](../rules/090/GBR-003.md): پاسخ ساده نیازمند برنامه‌ریزی سنگین نباشد.
- [GBR-004](../rules/090/GBR-004.md): بودجه با Tokenizer مدل هماهنگ باشد.
- [GBR-005](../rules/090/GBR-005.md): شرایط و استثناهای ضروری محافظت شوند.
- [GBR-006](../rules/090/GBR-006.md): پایان تولید معادل تکمیل علمی نباشد.
- [GBR-007](../rules/090/GBR-007.md): تکمیل هدفمند بر تولید مجدد غیرضروری مقدم باشد.
- [GBR-008](../rules/090/GBR-008.md): تعداد دفعات تکمیل محدود باشد.
- [GBR-009](../rules/090/GBR-009.md): پاسخ ناقص به‌عنوان پاسخ کامل تحویل نشود.
- [GBR-010](../rules/090/GBR-010.md): پروفایل بودجه با نسخه مدل مرتبط باشد.
- [GBR-011](../rules/090/GBR-011.md): تجربه آموزشی از پاسخ معتبر استخراج شود.
- [GBR-012](../rules/090/GBR-012.md): چهار زبان رسمی مستقلاً ارزیابی شوند.
- [GBR-013](../rules/090/GBR-013.md): بودجه تابع Resource Governor باشد.
- [GBR-014](../rules/090/GBR-014.md): کیفیت علمی بر صرفه‌جویی مقدم باشد.
- [GBR-015](../rules/090/GBR-015.md): استفاده مجدد از KV Cache تابع سازگاری باشد.
- [GBR-016](../rules/090/GBR-016.md): تصمیمات بودجه‌بندی قابل نظارت باشند.
- [GBR-017](../rules/090/GBR-017.md): الگوریتم پیشرفته بدون Benchmark فعال نشود.
- [GBR-018](../rules/090/GBR-018.md): محدودیت منابع موجب ادعای علمی نامعتبر نشود.
## اسناد
[ساختار](../project_structure/090/structure.md) | [قرارداد](../contracts/090/generation.md) | [تکنالوژی](../technologies/090/README.md) | [ویب‌سایت](../website/090/controls.md) | [آزمون](../testing/090/acceptance.md) | [مراحل](../implementation/090/stages.md)
## آموزش معاون
Efficient Explanation, Budget Estimation, Scientific Completeness, Redundancy Detection, Missing Conditions, Targeted Completion, Multilingual Efficiency, Evidence Preservation. کیفیت قبل از پاداش کارایی.
## کارایی
مثال فرضی 10000 درخواست، 800→500 توکن، 50 tok/s: کاهش 37.5% و 16.67 ساعت تجمعی نظری؛ هزینه prefill، batching، verification و extension لحاظ نشده. بدون مدل/موتور/DB جدید؛ پیچیدگی کم تا متوسط؛ اجزای A، ترکیب D.
## سازگاری
012,013,016,023,024,032,033,034,035,038,042,045,048,057,059,062,078,081,082,083,086,087,089. 035 ورودی؛ 090 خروجی. ممیزی کامل و benchmark باقی است.
اصل: کمترین محاسبات ضروری برای کامل‌ترین پاسخ موردنیاز.
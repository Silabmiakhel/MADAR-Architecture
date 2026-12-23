# MADAR-ARCH-087 — Evidence-Aware Ambiguity Resolution (EAAR)
وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار. اولویت بالا.
این سند بازسازی ساختاریافته پیشنهاد گفتگو است، نه رونویسی لفظ‌به‌لفظ.
## هدف و مبنا
تشخیص و رفع ابهام علمی پیش از پردازش پرهزینه؛ توسعه مستقیم 022،045،086. حتی پاسخ مستند برای مسئله اشتباه نامعتبر است. هیچ موتور مستقل جدیدی ایجاد نشود.
## جریان
User Request → Intent & Context Resolution → Material Ambiguity Detection → مستقیم / رفع با زمینه / پاسخ مشروط / سوال تکمیلی ضروری → ARCH-086 Execution Planner. کمبود شواهد از ابهام کاربر متمایز باشد.
## طبقه‌بندی
- AMB-001: هدف کاربر
- AMB-002: مفهوم علمی
- AMB-003: مرجع جمله یا ضمیر
- AMB-004: شرایط مسئله
- AMB-005: استثناهای علمی
- AMB-006: زمان و مکان
- AMB-007: نوع فعالیت
- AMB-008: دیدگاه علمی موردنظر
- AMB-009: محدوده سوال
- AMB-010: اصطلاحات چندمعنایی
- AMB-011: ارتباط با مکالمات قبلی
- AMB-012: اطلاعات ضروری نامشخص
## سطوح
A0 مستقیم؛ A1 زمینه مکالمه؛ A2 قواعد و Cognitive Atlas؛ A3 تحلیل محدود معاون؛ A4 پاسخ مشروط؛ A5 توضیح تکمیلی. ارزان‌ترین سطح کافی، نه اجرای همه.
## الگوریتم و توابع
[ALG-087-001](../algorithms/087/MADAR-ALG-087-001.md)
- [resolve_intent](../functions/087/MADAR-FN-087-001.md)
- [load_required_conditions](../functions/087/MADAR-FN-087-002.md)
- [match_known_conditions](../functions/087/MADAR-FN-087-003.md)
- [detect_missing_conditions](../functions/087/MADAR-FN-087-004.md)
- [detect_material_ambiguity](../functions/087/MADAR-FN-087-005.md)
- [evaluate_condition_conflicts](../functions/087/MADAR-FN-087-006.md)
- [estimate_information_value](../functions/087/MADAR-FN-087-007.md)
- [select_clarification](../functions/087/MADAR-FN-087-008.md)
- [build_conditional_requirements](../functions/087/MADAR-FN-087-009.md)
- [resolve_request_requirements](../functions/087/MADAR-FN-087-010.md)
- [record_resolution_outcome](../functions/087/MADAR-FN-087-011.md)
Value of Information: V=R_before−E[R_after]−C؛ مثال فرضی 70−15−10=45؛ hard gate علمی مقدم. نمونه صرفه‌جویی فرضی 10000 درخواست، 15% مبهم، 60% قابل جلوگیری، 1500ms هزینه، 2ms سربار: 900 پردازش و 1330 ثانیه هزینه تجمعی نظری؛ نه latency واقعی، هزینه تعامل و بررسی پیچیده لحاظ نشده.
## قرارداد داده
ConditionState: Known, Unknown, Conflicting, NotApplicable. ResolutionDecision: Direct, ResolveFromContext, ConditionalAnswer, ClarificationRequired, InsufficientEvidence. Unknown با NotApplicable متفاوت است.
Ambiguity DNA توسعه Request Requirements/Issue DNA: resolution_id, request_id, snapshot_id, intent_id, known_condition_ids, unknown_condition_ids, material_condition_ids, conflicting_condition_ids, evidence_requirement_ids, resolution_mode, clarification_count, policy_version, execution_cost_us, validation_status, learning_allowed. بدون دیتابیس موازی.
## قوانین مستقل
- [AMR-001](../rules/087/AMR-001.md): سوال مشخص نیازمند توضیح اضافی نیست.
- [AMR-002](../rules/087/AMR-002.md): شرایط نامشخص نباید اختراع شوند.
- [AMR-003](../rules/087/AMR-003.md): ابهام غیرمؤثر نباید موجب پردازش اضافی شود.
- [AMR-004](../rules/087/AMR-004.md): شرایط تعیین‌کننده علمی باید بررسی شوند.
- [AMR-005](../rules/087/AMR-005.md): پاسخ مشروط نیازمند شواهد معتبر است.
- [AMR-006](../rules/087/AMR-006.md): اطلاعات نامشخص معادل اطلاعات منفی نیست.
- [AMR-007](../rules/087/AMR-007.md): زمینه مکالمه باید مجاز و مرتبط باشد.
- [AMR-008](../rules/087/AMR-008.md): کمبود دانش با ابهام سوال اشتباه نشود.
- [AMR-009](../rules/087/AMR-009.md): فراخوانی استاد فقط در صورت ضرورت باشد.
- [AMR-010](../rules/087/AMR-010.md): تصمیمات رفع ابهام قابل ردیابی باشند.
- [AMR-011](../rules/087/AMR-011.md): کیفیت علمی بر کاهش هزینه مقدم باشد.
- [AMR-012](../rules/087/AMR-012.md): تجربیات آموزشی مستقلاً اعتبارسنجی شوند.
- [AMR-013](../rules/087/AMR-013.md): سربار معماری با Benchmark کنترل شود.
- [AMR-014](../rules/087/AMR-014.md): توضیح جدید کاربر شرایط قبلی را در صورت لزوم اصلاح کند.
## آموزش معاون
Correct Intent Resolution, Material Condition Detection, Unnecessary Clarification, Incorrect Assumption, Conditional Answering, Context Resolution, Efficient Resolution, Scientific Misinterpretation. اعتبارسنجی با 056،058،079،080.
## ساختار و تکنالوژی و کنترل
[ساختار پوشه‌ها](../project_structure/087/structure.md) | [تکنالوژی‌ها و منابع](../technologies/087/README.md) | [کنترل ویب‌سایت](../website/087/controls.md) | [آزمون‌ها](../testing/087/acceptance.md)
## سازگاری
001,012,019,020,021,022,024,038,042,044,045,051,056,057,059,062,068,079,080,081,082,083,084,086. توسعه dialogue موجود؛ سیاست علمی محفوظ، Rust-first. ممیزی کامل وابستگی‌ها TBD.
## مراحل
- IMP-087-001: توسعه قرارداد شرایط
- IMP-087-002: جدول شرایط ضروری
- IMP-087-003: تشخیص ابهام مؤثر
- IMP-087-004: اتصال به 086
- IMP-087-005: پاسخ مشروط
- IMP-087-006: تنظیمات و نظارت ویب‌سایت
- IMP-087-007: Benchmark و ارزیابی
- IMP-087-008: آموزش معاون
- IMP-087-009: الگوریتم‌های پیشرفته مشروط
## ارزیابی
پیچیدگی اولیه کم؛ پشتوانه نظری A/B، ترکیب مدار D؛ هیچ نتیجه benchmark واقعی یا بررسی آنلاین منابع موجود نیست. بدون مدل، موتور، سرویس و DB جدید. اصل بنیادی: حل مسئله درست پیش از مصرف قدرت محاسباتی، بدون سوال و عملیات غیرضروری.

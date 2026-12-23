# MADAR-ARCH-089 — Demand-Aware Execution & Cooperative Cancellation (DECC)
تأییدشده؛ اولویت بسیار بالا؛ اجرا نشده. بازسازی ساختاریافته، نه رونویسی لفظ‌به‌لفظ.
هدف: آزادسازی CPU/GPU/RAM/VRAM از وظایف بی‌هدف، بدون آسیب به پردازش مشترک یا حافظه پایدار. توسعه Scheduler/Shared Intelligence/Task Lifecycle.
جریان: Active Execution Registry → Demand & Dependency Evaluation → Continue/Detach/Checkpoint/Cancel → Resource Governor پس از تأیید توقف واقعی.
قطع ارتباط به تنهایی لغو نیست، خصوصاً Telegram. لغو یک مصرف‌کننده نباید کار مشترک را متوقف کند. آخرین مصرف‌کننده تنها در صورت نبود وابستگی و هدف مستقل موجب بررسی توقف می‌شود.
## انواع
CAN-001: لغو صریح کاربر
CAN-002: جایگزینی درخواست قبلی
CAN-003: پایان مهلت پردازش
CAN-004: پایان اعتبار وظیفه
CAN-005: نبود مصرف‌کننده نتیجه
CAN-006: دریافت نتیجه معتبر از مسیر دیگر
CAN-007: توقف کنترل‌شده توسط ادمین
CAN-008: ضرورت امنیتی
CAN-009: توقف موقت برای آزادسازی منابع
CAN-010: توقف ناشی از خرابی وابستگی
## نقاط امن
بازیابی میان مراحل؛ embedding میان batch؛ generation در صورت پشتیبانی backend؛ validation میان واحدها؛ CPU میان واحد کار؛ آموزش در checkpoint؛ کتاب پایان قطعه/batch؛ DB commit/rollback؛ ارسال خارجی طبق 088. توقف اجباری thread/process روش عادی نیست.
## الگوریتم‌ها
- [ALG-089-001 — Demand-Aware Task Evaluation](../algorithms/089/MADAR-ALG-089-001.md)
- [ALG-089-002 — Dependency-Aware Cancellation Propagation](../algorithms/089/MADAR-ALG-089-002.md)
- [ALG-089-003 — Cooperative Cancellation & Resource Release](../algorithms/089/MADAR-ALG-089-003.md)
- [ALG-089-004 — Cost-Aware Task Continuation](../algorithms/089/MADAR-ALG-089-004.md)
## توابع
- [register_task_subscriber](../functions/089/MADAR-FN-089-001.md)
- [detach_task_subscriber](../functions/089/MADAR-FN-089-002.md)
- [evaluate_task_demand](../functions/089/MADAR-FN-089-003.md)
- [check_required_dependencies](../functions/089/MADAR-FN-089-004.md)
- [validate_cancellation_request](../functions/089/MADAR-FN-089-005.md)
- [select_cancellation_strategy](../functions/089/MADAR-FN-089-006.md)
- [propagate_cancellation](../functions/089/MADAR-FN-089-007.md)
- [request_cooperative_stop](../functions/089/MADAR-FN-089-008.md)
- [check_safe_cancellation_point](../functions/089/MADAR-FN-089-009.md)
- [estimate_continuation_cost](../functions/089/MADAR-FN-089-010.md)
- [estimate_cancellation_cost](../functions/089/MADAR-FN-089-011.md)
- [persist_required_checkpoint](../functions/089/MADAR-FN-089-012.md)
- [cancel_backend_execution](../functions/089/MADAR-FN-089-013.md)
- [confirm_execution_termination](../functions/089/MADAR-FN-089-014.md)
- [release_task_resources](../functions/089/MADAR-FN-089-015.md)
- [record_cancellation_outcome](../functions/089/MADAR-FN-089-016.md)
## قوانین
- [DCR-001](../rules/089/DCR-001.md): وظایف غیرضروری منابع را اشغال نکنند.
- [DCR-002](../rules/089/DCR-002.md): وظیفه مشترک دارای مصرف‌کننده معتبر متوقف نشود.
- [DCR-003](../rules/089/DCR-003.md): لغو کاربر فقط بر درخواست‌های مجاز خودش اثر کند.
- [DCR-004](../rules/089/DCR-004.md): قطع ارتباط به‌تنهایی معادل لغو نباشد.
- [DCR-005](../rules/089/DCR-005.md): توقف عادی به‌صورت Cooperative انجام شود.
- [DCR-006](../rules/089/DCR-006.md): اطلاعات پایدار هنگام توقف آسیب نبینند.
- [DCR-007](../rules/089/DCR-007.md): Checkpoint فقط در صورت ضرورت ثبت شود.
- [DCR-008](../rules/089/DCR-008.md): آزادسازی منابع پس از تأیید توقف انجام شود.
- [DCR-009](../rules/089/DCR-009.md): توقف امنیتی بر هزینه پردازش مقدم باشد.
- [DCR-010](../rules/089/DCR-010.md): وابستگی‌های ضروری محافظت شوند.
- [DCR-011](../rules/089/DCR-011.md): توقف و ادامه تابع Resource Governor باشد.
- [DCR-012](../rules/089/DCR-012.md): تمام تصمیمات توقف قابل نظارت باشند.
- [DCR-013](../rules/089/DCR-013.md): بررسی تقاضا Event-Driven باشد.
- [DCR-014](../rules/089/DCR-014.md): تراکنش ناقص باقی نماند.
- [DCR-015](../rules/089/DCR-015.md): لغو وظیفه معادل شکست علمی محسوب نشود.
- [DCR-016](../rules/089/DCR-016.md): ادامه پردازش نیازمند هدف و صلاحیت معتبر باشد.
## اسناد
[ساختار](../project_structure/089/structure.md) | [قرارداد](../contracts/089/cancellation.md) | [تکنالوژی](../technologies/089/README.md) | [ویب‌سایت](../website/089/controls.md) | [آزمون](../testing/089/acceptance.md) | [مراحل](../implementation/089/stages.md)
## کارایی
مثال فرضی 10000 وظیفه، 8% قابل توقف، 4s متوسط، 60% قابل جلوگیری، 1ms سربار: 1910s صرفه‌جویی تجمعی نظری؛ هزینه checkpoint و توقف جدا، افزایش ظرفیت تضمین نشده. بدون مدل/DB/موتور مستقل؛ پیچیدگی کم تا متوسط؛ اجزای A، ترکیب D.
## سازگاری
015,016,028,030,034,038,042,043,050,059,061,062,069,071,072,075,078,086,088. تفاوت 072: صف؛ 089: وظایف فعال. ممیزی کامل و benchmark باقی است.
اصل: قدرت محاسباتی صرف وظیفه دارای هدف معتبر و نیاز واقعی شود.
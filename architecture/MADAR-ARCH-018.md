# MADAR-ARCH-018 — Intelligence Compiler & Reusable Reasoning Architecture
## 01 هویت
وضعیت معماری: proposed؛ جزئیات اجرایی پیشنهادی.
## 02 محتوای مبنا
بازسازی ساختاریافته (نه رونویسی کامل): ذخیره روش حل مسئله نه پاسخ. مثال مقایسه TCP/UDP، Java/C++، RAM/ROM، HTTP/HTTPS. Program #0001 Concept Comparison: شناسایی مفاهیم، بازیابی تعریف، استخراج ویژگی، شباهت/تفاوت، اعتبار منابع، پاسخ نهایی؛ Rust executor و مدل در صورت نیاز. 11 برنامه: Definition, Comparison, Classification, Calculation, Cause & Effect, Timeline, Explanation, Summarization, Contradiction, Evidence, Multi-Topic. مثال RAM/ROM و علت ضرورت: ترکیب Comparison و Cause & Effect، retrieval موازی، synthesis مدل. Rust محاسبه، sort، مقایسه ساختاریافته، آمار، تاریخ، retrieval، قوانین؛ مدل تحلیل، تفسیر، استدلال. PIE در بیکاری الگو→پیشنهاد→آزمون→ارزیابی→تایید→فعال‌سازی. DSL محدود، DAG، عملیات allowlist، ممنوعیت اجرای کد دلخواه مدل. Serde/Tokio/validator/profiler. روش حل مکمل A&Q/FK/SIE/ATE/PIE.
## 03 هدف
Intelligence Compiler & Reusable Reasoning Architecture؛ کاهش هزینه بدون افت کیفیت علمی.
## 04 نیازمندی‌ها (6)
REQ-018-01: تعریف DSL و قرارداد typed
REQ-018-02: validator و DAG executor
REQ-018-03: کتابخانه برنامه‌های اولیه
REQ-018-04: ترکیب برنامه و مدل
REQ-018-05: PIE پیشنهاد و review
REQ-018-06: benchmark و انتشار
## 05 قوانین
اعتبار علمی و امنیت اجباری؛ نسخه‌گذاری؛ بودجه محدود؛ تایید قبل انتشار؛ fallback معتبر.
## 06 مسئولیت
Rust اجرا و هماهنگی؛ مدل تحلیل مستند؛ Django مدیریت؛ ادمین تایید.
## 07 مرزها
بدون سرویس یا دیتابیس تکراری؛ بدون آموزش یا انتشار خودکار تاییدنشده.
## 08 وابستگی
ARCH-001/012/013/014/015/016/017; ADR-001؛ MADAR-RULE-ARCH-001.
## 09 جریان
تعریف DSL و قرارداد typed → validator و DAG executor → کتابخانه برنامه‌های اولیه → ترکیب برنامه و مدل → PIE پیشنهاد و review → benchmark و انتشار
## 10 ساختار
rust_core/crates/intelligence/madar-core/programs/؛ configuration/018/؛ tests/architecture_018/؛ docs/algorithms/.
## 11 قرارداد
MADAR-API-018-001: typed execution request/result؛ MADAR-API-018-002: versioned admin control؛ schema نهایی TBD.
## 12 داده
Program{id,version,typed_inputs,nodes,edges,allowed_ops,budget,capabilities,tests,status}; ExecutionReceipt{program_version,snapshot,node_results,evidence_refs,cost,status}
## 13 الگوریتم‌ها (3)
MADAR-ALG-018-001: Kahn topological sort O(V+E)، رد چرخه و dependency نامعتبر
MADAR-ALG-018-002: اجرای DAG با عملیات allowlist و بودجه محدود؛ parallel مستقل
MADAR-ALG-018-003: qualification برنامه با تست مستقل، مقایسه کیفیت/هزینه و تایید
## 14 توابع (8)
MADAR-FN-018-001: parse_program
MADAR-FN-018-002: validate_program
MADAR-FN-018-003: topological_order
MADAR-FN-018-004: execute_node
MADAR-FN-018-005: execute_program
MADAR-FN-018-006: compose_programs
MADAR-FN-018-007: profile_execution
MADAR-FN-018-008: approve_program
امضاها و خطاهای typed نهایی TBD.
## 15 تکنالوژی
Rust/Serde/Tokio؛ DAG، DSL محدود، validator/profiler؛ Petgraph نامزد؛ نسخه‌ها TBD.
## 16 مراحل (6)
MADAR-IMP-018-001: تعریف DSL و قرارداد typed؛ پیش‌نیاز معماری‌های وابسته؛ خروجی تعریف DSL و قرارداد typed؛ آزمون MADAR-TST-018-001؛ rollback نسخه قبلی یا مسیر معتبر پایه؛ proposed.
MADAR-IMP-018-002: validator و DAG executor؛ پیش‌نیاز IMP-018-001؛ خروجی validator و DAG executor؛ آزمون MADAR-TST-018-002؛ rollback نسخه قبلی یا مسیر معتبر پایه؛ proposed.
MADAR-IMP-018-003: کتابخانه برنامه‌های اولیه؛ پیش‌نیاز IMP-018-002؛ خروجی کتابخانه برنامه‌های اولیه؛ آزمون MADAR-TST-018-003؛ rollback نسخه قبلی یا مسیر معتبر پایه؛ proposed.
MADAR-IMP-018-004: ترکیب برنامه و مدل؛ پیش‌نیاز IMP-018-003؛ خروجی ترکیب برنامه و مدل؛ آزمون MADAR-TST-018-004؛ rollback نسخه قبلی یا مسیر معتبر پایه؛ proposed.
MADAR-IMP-018-005: PIE پیشنهاد و review؛ پیش‌نیاز IMP-018-004؛ خروجی PIE پیشنهاد و review؛ آزمون MADAR-TST-018-005؛ rollback نسخه قبلی یا مسیر معتبر پایه؛ proposed.
MADAR-IMP-018-006: benchmark و انتشار؛ پیش‌نیاز IMP-018-005؛ خروجی benchmark و انتشار؛ آزمون MADAR-TST-018-006؛ rollback نسخه قبلی یا مسیر معتبر پایه؛ proposed.
## 17 ویب‌سایت
Model Resources → Skill Library / Intelligence Programs: registry، graph، tests، approval، rollback؛ Settings بودجه اجرا
## 18 امنیت
RBAC، scope، audit، منع نشت داده و bypass قواعد اجباری.
## 19 عملکرد
عدم اجرای کد دلخواه؛ کنترل overflow/units؛ شواهد معتبر؛ آزمون مستقل و fallback مدل
## 20 آزمون‌ها (6)
MADAR-TST-018-001: آزمون عملکرد، خطا و regression مربوط به تعریف DSL و قرارداد typed.
MADAR-TST-018-002: آزمون عملکرد، خطا و regression مربوط به validator و DAG executor.
MADAR-TST-018-003: آزمون عملکرد، خطا و regression مربوط به کتابخانه برنامه‌های اولیه.
MADAR-TST-018-004: آزمون عملکرد، خطا و regression مربوط به ترکیب برنامه و مدل.
MADAR-TST-018-005: آزمون عملکرد، خطا و regression مربوط به PIE پیشنهاد و review.
MADAR-TST-018-006: آزمون عملکرد، خطا و regression مربوط به benchmark و انتشار.
## 21 پذیرش
عدم اجرای کد دلخواه؛ کنترل overflow/units؛ شواهد معتبر؛ آزمون مستقل و fallback مدل
## 22 سازگاری
استفاده از هسته Rust و قراردادهای موجود؛ بررسی تضاد و هزینه قبل پیاده‌سازی.
## 23 منابع
متن ارسالی؛ منابع بیرونی بررسی نشده‌اند.
## 24 انتشار
آزمون مستقل، approval، انتشار نسخه‌دار و rollback؛ هیچ کد اجرایی تولید نشده.
## 25 تاریخچه
v0.1؛ متن کامل کلمه‌به‌کلمه هنوز آرشیو نشده. جزئیات قرارداد و آزمون کمی TBD.

## تایید نهایی مالک پروژه
تمام معماری‌های ارسالی تایید شده‌اند. وضعیت جاری: Approved؛ وضعیت پیشنهادی تاریخی دیگر معتبر نیست.

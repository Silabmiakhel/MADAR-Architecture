# MADAR-ARCH-019 — Evidence Intelligence & Scientific Verification Architecture
## 01 هویت
Approved به تصریح مالک پروژه؛ جزئیات اجرایی پیشنهادی.
## 02 متن مبنا
بازسازی ساختاریافته، نه رونویسی کلمه‌به‌کلمه: RAG معمولی ممکن است دو منبع موافق، یک شرط، یک منبع قدیمی و یک نظریه متفاوت را بدون تشخیص تناقض ترکیب کند. EIE محیط بررسی علمی چندمرحله‌ای با اصلاح محدود و اعلام عدم قطعیت است. Answer DNA ادعاهای اتمی قابل ردیابی: نمونه TCP اتصال‌گرا (A فصل۳)، تحویل قابل اطمینان (A فصل۴)، کنترل جریان (B فصل۲)، پوشش فرضی ۳/۳؛ ارجاع واقعی متن/صفحه. ادعای فاقد سند حذف/اصلاح/عدم قطعیت. Evidence Graph فراتر از شباهت برداری: Supports, Contradicts, Defines, Causes, Depends On, Part Of, Exception, Supersedes, Derived From. Scientific Council: Researcher جمع‌آوری، Reasoner تحلیل، Critic ضعف و تناقض، Verifier تطبیق منابع؛ یک مدل با نقش‌های جدا یا Rust و NLI سبک، خودارزیابی تضمین نیست. Answer Quality: پشتیبانی 100، ارتباط 98، کامل بودن 92، منطق 96، وضوح 95، ارجاع 100؛ امتیاز نمونه 96.8 نه احتمال صحت؛ شکست معیار ضروری مانع انتشار. Micro-Repair نمونه ۲۰ ادعا، اصلاح ۲ و حفظ ۱۸، بررسی مجدد سازگاری کل. Knowledge Impact Analysis نمونه ۳۵ از ۱۰۰هزار پاسخ وابسته به تغییر کتاب، مشروط به ثبت کامل وابستگی. ATE شدت بررسی را تنظیم می‌کند نه اعتبار علمی.
## 03 هدف
Evidence Intelligence & Scientific Verification Architecture؛ اعتبار علمی مقدم بر سرعت.
## 04 نیازمندی‌ها
REQ-019-1: Answer DNA و provenance
REQ-019-2: گراف شواهد و تناقض
REQ-019-3: اعتبارسنجی و معیارهای کیفیت
REQ-019-4: نقش‌های شورای علمی
REQ-019-5: ترمیم موضعی
REQ-019-6: تحلیل تاثیر و ابطال
REQ-019-7: UI و benchmark
## 05 قوانین
شواهد معتبر، نسخه‌گذاری، حفظ شرایط و اختلاف، عدم تغییر اصل منابع، بودجه محدود و حریم خصوصی.
## 06 مسئولیت
Rust کنترل و اجرا؛ مدل تحلیل مستند؛ Django مدیریت؛ ادمین بررسی.
## 07 مرزها
بدون موتور یا دیتابیس تکراری اجباری؛ گراف و اعتبارسنجی مشترک؛ بدون تضمین صحت مطلق.
## 08 وابستگی
ARCH-001/012–018; ADR-001؛ RULE-ARCH-001.
## 09 جریان
Answer DNA و provenance → گراف شواهد و تناقض → اعتبارسنجی و معیارهای کیفیت → نقش‌های شورای علمی → ترمیم موضعی → تحلیل تاثیر و ابطال → UI و benchmark
## 10 ساختار
rust_core/crates/intelligence/madar-evidence/{claims,graph,verification,quality,repair,impact}/؛ configuration/architecture_019/؛ tests/architecture_019/.
## 11 قرارداد
API-019-001 typed request/result؛ API-019-002 admin inspection/control؛ امضا TBD.
## 12 داده
AnswerDNA{answer_id,claims,evidence_refs,conditions,exceptions,dependencies,snapshot,validation_status}; Claim{id,text,source_span,relation,review}; QualityReport{mandatory_gates,dimensions,version}; RepairReceipt{changed_claims,dependent_claims,result}
## 13 الگوریتم‌ها
MADAR-ALG-019-001: تفکیک ادعا و تطبیق سند با NLI اختیاری؛ نتیجه نامطمئن به بررسی بیشتر
MADAR-ALG-019-002: پیمایش گراف و تشخیص روابط با حفظ اختلاف معتبر
MADAR-ALG-019-003: hard gates پیش از امتیاز کیفیت
MADAR-ALG-019-004: ترمیم محدود ادعا و وابستگان سپس بررسی کل
MADAR-ALG-019-005: نمایه معکوس وابستگی و BFS برای ابطال O(V+E) در زیرگراف متاثر
## 14 توابع
MADAR-FN-019-001: extract_claims
MADAR-FN-019-002: link_evidence
MADAR-FN-019-003: validate_claim
MADAR-FN-019-004: detect_contradictions
MADAR-FN-019-005: evaluate_quality
MADAR-FN-019-006: select_council_roles
MADAR-FN-019-007: repair_claims
MADAR-FN-019-008: validate_response
MADAR-FN-019-009: find_affected_answers
MADAR-FN-019-010: invalidate_dependencies
امضاهای نهایی TBD.
## 15 تکنالوژی
Rust, Petgraph, PostgreSQL, vector index موجود, NLI, reranker, content hashing, Core AI؛ نسخه‌ها و انتخاب نهایی براساس آزمون.
## 16 مراحل
MADAR-IMP-019-001: Answer DNA و provenance؛ پیش‌نیاز وابستگی‌های معماری؛ آزمون TST-019-1؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-019-002: گراف شواهد و تناقض؛ پیش‌نیاز مرحله 1؛ آزمون TST-019-2؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-019-003: اعتبارسنجی و معیارهای کیفیت؛ پیش‌نیاز مرحله 2؛ آزمون TST-019-3؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-019-004: نقش‌های شورای علمی؛ پیش‌نیاز مرحله 3؛ آزمون TST-019-4؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-019-005: ترمیم موضعی؛ پیش‌نیاز مرحله 4؛ آزمون TST-019-5؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-019-006: تحلیل تاثیر و ابطال؛ پیش‌نیاز مرحله 5؛ آزمون TST-019-6؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-019-007: UI و benchmark؛ پیش‌نیاز مرحله 6؛ آزمون TST-019-7؛ rollback به نسخه معتبر قبلی.
## 17 ویب‌سایت
Message → Response Diagnostics؛ Model Resources → Evidence Graph؛ Settings → Scientific Verification؛ کنترل بودجه و مشاهده ادعا/منبع/ترمیم/ابطال؛ معیارهای ضروری محافظت‌شده
## 18 امنیت
RBAC، scope، audit، جلوگیری از نشت و تغییر غیرمجاز، منع bypass علمی.
## 19 عملکرد
مقایسه baseline با معماری جدید؛ P95، هزینه توکن، صحت شواهد، تناقض، پوشش، خطای رد/پذیرش؛ آزمون فارسی دری و سایر زبان‌های پروژه.
## 20 آزمون‌ها
TST-019-1: آزمون مثبت، منفی و regression برای Answer DNA و provenance.
TST-019-2: آزمون مثبت، منفی و regression برای گراف شواهد و تناقض.
TST-019-3: آزمون مثبت، منفی و regression برای اعتبارسنجی و معیارهای کیفیت.
TST-019-4: آزمون مثبت، منفی و regression برای نقش‌های شورای علمی.
TST-019-5: آزمون مثبت، منفی و regression برای ترمیم موضعی.
TST-019-6: آزمون مثبت، منفی و regression برای تحلیل تاثیر و ابطال.
TST-019-7: آزمون مثبت، منفی و regression برای UI و benchmark.
## 21 پذیرش
عدم افت علمی، کنترل نسخه و دسترسی، آزمون مستقل؛ آستانه‌های کمی TBD.
## 22 سازگاری
EKG بر تمام مسیرها حاکم؛ استفاده مجدد از EIE/CKA و scheduler موجود؛ تضاد احتمالی پیش از اجرا بررسی شود.
## 23 منابع
متن ارسالی مالک؛ منابع بیرونی هنوز بررسی نشده‌اند.
## 24 انتشار
آزمون، review، نسخه‌گذاری، rollback امن؛ کد اجرایی ساخته نشده.
## 25 تاریخچه
v0.1؛ Approved؛ متن کامل مستقل هنوز آرشیو نشده است.

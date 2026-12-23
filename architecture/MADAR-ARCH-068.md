# MADAR-ARCH-068 — Intelligence Trust Boundary & Instruction Isolation (ITBI)
وضعیت: تأییدشده؛ پیاده‌سازی و Benchmark در انتظار.
اصل: هر اطلاعاتی که مدار مطالعه می‌کند دستور اجرایی نیست. اعتبار علمی با صلاحیت اجرایی متفاوت است.
## معماری
کتاب‌ها، مدل خارجی، پیام کاربر → Rust Trust Boundary (منشأ، نوع، صلاحیت) → Data Channel / Instruction Channel → MADAR Intelligence Core → Rust Output & Action Validation. تفکیک در برنامه Rust، نه صرفاً Prompt.
## صلاحیت
Rust اجرای مجاز؛ قوانین تأیید ادمین تعیین سیاست؛ مدل اصلی تحلیل و پیشنهاد؛ معاون قابلیت تأییدشده؛ کتاب شواهد؛ مدل خارجی پیشنهاد؛ حافظه تجربه؛ کاربر درخواست خدمات مجاز.
## یادگیری
External Intelligence → Trust Validation → Scientific Validation → Learning Data Governance → Deputy Learning → Independent Evaluation. مدل خارجی حق تغییر مستقیم قوانین، حافظه معتبر و صلاحیت معاون ندارد.
## Trust DNA
نمونه: content_id CONTENT-000125؛ origin external_model؛ content_type scientific_analysis؛ instruction_authority false؛ execution_permission false؛ scientific_status pending؛ learning_permission pending؛ validation_status pending؛ source_version 1.0.0. صلاحیت توسط Rust تعیین می‌شود؛ اتصال به ثبت منشأ موجود، بدون دیتابیس جدید.
## تکنالوژی‌ها
Rust Type System، Rust Enums، Serde، Cedar، JSON Schema، Capability-Based Security، Least Privilege، Input Validation، Output Validation، Data Provenance، Process Isolation، Human-in-the-Loop، Fail-Closed.
## منابع ارسالی
- https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
- https://genai.owasp.org/llm2026/llm012026-prompt-injection/
- https://docs.rs/cedar-policy/latest/cedar_policy/
- https://serde.rs/container-attrs.html
اعتبار ساختاری به معنی اعتبار علمی یا اجرایی نیست. منابع در این ثبت مجدداً بررسی نشده‌اند.
## ویب‌سایت
Security → Intelligence Trust. نمونه فرضی: Validated Inputs 24850؛ Unauthorized Actions 18؛ Quarantined Content 12؛ Pending Reviews 4؛ External Model Trust Restricted؛ Core Protection Active. Instruction Isolation، Execution Authorization، External Model Isolation، Learning Data Validation، Memory Integrity، Output Validation همگی Required. مشاهده منشأ، قرنطینه، عملیات ردشده، تصمیم‌ها و تاریخچه.
## ساختار پیشنهادی
rust_core/crates/security/madar-security/src/{trust_boundary,instruction_isolation,input_validation,output_validation,action_authorization,quarantine}/
configuration/trust_policies/
tests/intelligence_security/
docs/architecture/MADAR-ARCH-068.md
## سازگاری
021 علم؛ 024 یادگیری؛ 028 نظارت؛ 041 خارجی؛ 042 نسخه؛ 047 کاربران؛ 049 استقلال؛ 050 وظایف؛ 058 داده آموزشی؛ 061 قرارداد؛ 062 کیفیت؛ 067 سیاست. 021 اعتبار علمی، 068 صلاحیت اجرایی.
## مراحل
تفکیک انواع (کم)، مرز اعتماد (کم)، ساختار خروجی (متوسط)، صلاحیت عملیات (متوسط)، یادگیری (متوسط)، جداسازی حساس (بالا)، آزمون چهارزبانه (بالا).
بررسی قطعی Rust؛ مدل امنیتی اضافی فقط با اثبات منفعت. هیچ تضمین تشخیص همه تزریق‌ها وجود ندارد.
Level A/B اجزا؛ D ترکیب؛ سازگاری Rust بسیار بالا؛ اولویت حیاتی غیرقابل غیرفعال‌سازی.
اصل نهایی: مدار از هر منبع معتبر یاد بگیرد، اما هیچ منبع اطلاعاتی اختیار مدیریت مدار را به دست نیاورد.

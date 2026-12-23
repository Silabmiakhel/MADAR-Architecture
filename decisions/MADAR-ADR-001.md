# MADAR-ADR-001 — Rust-First Core with Independent Django Control Plane
## 01 هویت
Architecture v0.2.0؛ بند پنجم انتقال؛ وضعیت متن مبنا: پیشنهادی.
## 02 متن مبنا (بازسازی ساختاریافته؛ نه رونویسی کامل)
تغییر Django-Centric به Rust-Centric؛ توقف Django نباید بات و پاسخگویی را متوقف کند. Control Plane: حساب‌ها، UI، تنظیمات، منابع، بررسی پاسخ و قوانین. Data Plane: ارتباط کاربران، درخواست‌ها، قوانین، بازیابی، مدل و منابع سرور.
## 03 هدف
کاهش سربار، استقلال عملیاتی، قابلیت نگهداری و توسعه.
## 04 نیازمندی‌ها (۶)
REQ-ADR001-01 استقلال Rust؛ 02 Django مدیریتی؛ 03 API داخلی؛ 04 مالکیت مستقل جداول؛ 05 Cargo workspace؛ 06 انتخاب runtime براساس benchmark.
## 05 اصول
Rust-first نه Rust-only؛ عدم الزام سرویس مستقل برای هر crate؛ امنیت و سرعت وابسته به پیاده‌سازی. Memory safety، نبود GC، native compilation، async، multithreading، سربار حافظه پایین، عملکرد قابل پیش‌بینی، strong types و zero-cost abstractions از مزایای مورد انتظارند نه تضمین عملکرد.
## 06 مسئولیت‌ها
Rust: Telegram Engine، API Engine، Request Scheduler، Policy Engine، Security Engine، Text Processor، Knowledge Ingestion، Embedding Orchestrator، Retrieval Engine، Fast A&Q Engine، Adaptive Controller، Innovation Engine، Context Builder، Inference Client، Response Engine، Logging Engine، Audit Engine، Cache Engine، Resource Monitor، Backup Engine.
Django: Authentication، Accounts، Permissions، Templates، Forms، Administration، Reports، Dashboard، Admin API Client.
## 07 مرزها
Django خارج مسیر Telegram؛ تعریف سیاست و تنظیمات از UI، اجرای آن در Rust. Django مالک حساب‌های مدیریتی؛ Rust مالک داده عملیاتی، دانش، قوانین و گفتگو. جایگزینی پیشنهاد PyO3 با Internal API.
## 08 وابستگی
ARCH-001، ARCH-012، ARCH-013، ARCH-PLATFORM-001، RULE-ARCH-001.
## 09 جریان
Telegram → madar-server → policy/retrieval/inference/validation → Telegram؛ Django → internal API → Rust. Worker برای کارهای سنگین پس‌زمینه.
## 10 ساختار
Madar/django_admin/؛ rust_core/Cargo.toml؛ rust_core/crates/{madar-core,madar-api,madar-telegram,madar-security,madar-policy,madar-scheduler,madar-adaptive,madar-innovation,madar-knowledge,madar-text,madar-embedding,madar-retrieval,madar-fast-aq,madar-context,madar-inference,madar-response,madar-storage,madar-cache,madar-logging,madar-audit,madar-monitoring,madar-backup}/؛ rust_core/bin/{madar-server,madar-worker}/؛ models/، knowledge/، storage/، backups/، docs/، tests/.
۲۲ crate نامزد، نه ۲۲ سرویس. پنج پردازش اولیه: madar-server، madar-worker، madar-admin، model-server، postgresql؛ سرویس embedding/vector در صورت نیاز.
## 11 قرارداد
API-ADR001-01 internal admin API؛ احراز هویت، نسخه، مجوز، typed errors؛ پورت نهایی TBD.
## 12 داده
مالکیت جدول‌ها جدا؛ قرارداد تغییرات؛ DB پایدار PostgreSQL.
## 13 الگوریتم
ALG-ADR001-01 Amdahl: S=1/((1-p)+p/s). p=0.30، s=5، S≈1.32 و کاهش زمان 24%. محاسبه نظری نه benchmark.
## 14 توابع پیشنهادی
FN-ADR001-01 dispatch_request؛ 02 apply_policy؛ 03 invoke_model؛ 04 execute_admin_command؛ 05 run_background_task. امضاهای نهایی TBD.
## 15 تکنالوژی‌ها (۱۳ ردیف)
Tokio async؛ Axum API؛ Teloxide Telegram؛ SQLx DB؛ Serde JSON؛ Rayon CPU parallelism؛ Tantivy BM25؛ Moka cache؛ Tracing events؛ Reqwest HTTP؛ Tokenizers؛ Candle/ONNX Runtime مدل سبک؛ Rustls TLS. Tantivy می‌تواند نیاز سرویس مستقل جستجوی متنی را کاهش دهد. vLLM/SGLang/llama.cpp نامزد runtime مدل بزرگ؛ انتخاب براساس آزمون.
## 16 مراحل (۵)
IMP-ADR001-001 workspace و مرز crateها؛ TST-01؛ rollback scaffold.
IMP-ADR001-002 API و مالکیت DB؛ پیش‌نیاز 001؛ TST-02؛ rollback قرارداد سازگار.
IMP-ADR001-003 server/worker و Telegram مستقل؛ پیش‌نیاز 002؛ TST-03؛ rollback release.
IMP-ADR001-004 Django admin client؛ پیش‌نیاز 002؛ TST-04؛ rollback UI.
IMP-ADR001-005 benchmark runtime و مسیر کامل؛ پیش‌نیاز 003,004؛ TST-05؛ بازگشت runtime قبلی. همه پیشنهادی.
## 17 UI
Settings اتصال مدل و سلامت؛ Model Rules مدیریت سیاست؛ Model Resources مدیریت دانش؛ Bot Panel اتصال و تنظیمات؛ گزارش منابع و پاسخ‌ها.
## 18 امنیت
احراز هویت API، RBAC، TLS در صورت نیاز، مالکیت DB، جلوگیری از ثبت اسرار.
## 19 عملکرد
اندازه‌گیری latency/throughput/RAM/VRAM؛ قانون Amdahl؛ کاهش سربار با modular monolith.
## 20 آزمون‌ها (۵)
TST-ADR001-01 workspace؛ 02 contract/DB ownership؛ 03 توقف Django و ادامه بات؛ 04 admin authorization؛ 05 benchmark runtime/end-to-end.
## 21 پذیرش
استقلال عملیاتی، مرز مالکیت، عدم افت کیفیت علمی، عملکرد اندازه‌گیری‌شده.
## 22 ریسک
پیچیدگی توسعه چندزبانه، هزینه نگهداری، وابستگی runtime؛ بدون تضمین افزایش چندبرابری.
## 23 منابع
متن ارسالی کاربر Pasted text(1).txt؛ منابع بیرونی بررسی نشده‌اند.
## 24 انتشار
نمونه‌سازی، آزمون، انتشار نسخه‌دار، rollback؛ هیچ کد اجرا نشده.
## 25 تاریخچه
نسخه 0.1 مستند ساختاریافته؛ متن اصلی کامل هنوز در GitHub آرشیو نشده است. ۶ نیازمندی، ۵ مرحله، ۱ الگوریتم، ۵ تابع پیشنهادی، ۵ آزمون.

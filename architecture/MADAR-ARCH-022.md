# MADAR-ARCH-022 — Contextual Jurisprudence & Conditional Knowledge Architecture
Status: Approved (owner instruction)

## مبنا (بازسازی ساختاریافته، نه متن کامل اصلی)
شناخت ماهیت مسئله پیش از پاسخ؛ خرید، استخراج و معاش ارز دیجیتال سه فعالیت متفاوت‌اند. Issue DNA: موضوع، نوع مسئله، فعالیت، ماهیت دارایی، شرایط، حوزه فقهی، دانش پشتیبان، وضعیت شواهد. Reality/Principles/Context هر سه مستند. Conditional Knowledge Tree از منابع با بررسی متخصص. Jurisprudence Spectrum: نص، اجماع گزارش‌شده، دیدگاه منتسب، اختلاف، استنباط، مسائل جدید، ناکافی. Critical Context Detection شرایط ضروری/بی‌اثر/نامشخص/تغییردهنده مسیر؛ سوال تکمیلی دقیق یا پاسخ مشروط. Fast A&Q حتی با شباهت فرضی 98% در صورت تفاوت شرط رد شود. حفظ اختلاف و منع حکم قطعی بی‌سند.
## تکنالوژی‌های پیشنهادی
Rust, Decision Graph, Knowledge Graph, Constraint Engine, Ontology, Semantic Search, EIE, CKA
## توابع پیشنهادی (امضا و پیاده‌سازی TBD)
MADAR-FN-022-001: extract_issue
MADAR-FN-022-002: classify_activity
MADAR-FN-022-003: detect_critical_conditions
MADAR-FN-022-004: evaluate_constraints
MADAR-FN-022-005: match_conditions
MADAR-FN-022-006: select_jurisprudence_route
MADAR-FN-022-007: validate_attribution
## ساختار پیشنهادی
rust_core/crates/intelligence/madar-jurisprudence/{issue,conditions,spectrum,matching}
## کنترل ویب‌سایت
Model Resources → Cognitive Atlas → Conditional Knowledge؛ Message → Response Diagnostics
## وابستگی‌ها
ARCH-021, ARCH-020, ARCH-019, ARCH-018, ARCH-012
## پیاده‌سازی و آزمون
قرارداد typed و نسخه‌دار، اجرای محدود، آزمون مستقل مثبت/منفی/regression، benchmark کیفیت و P95 و منابع، بررسی امنیت و EKG، تایید و rollback. جزئیات و آستانه‌ها نیازمند طراحی و آزمون هستند. هیچ کد اجرایی ساخته نشده است.

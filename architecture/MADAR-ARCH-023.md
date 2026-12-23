# MADAR-ARCH-023 — Cognitive Prefix & Computational Memory Architecture
Status: Approved (owner instruction)

## مبنا (بازسازی ساختاریافته، نه متن کامل اصلی)
KV reuse فقط برای پیشوند توکنی یکسان و backend سازگار. مثال 2000 قوانین+3000 اصول+4000 دانش+100 سوال=9100 توکن. P1 global، P2 domain، P3 topic، P4 session، Q سوال؛ پیشوند پیوسته، نه اتصال دلخواه KV مستقل. مثال 100 درخواست 10000 توکن با 80% اشتراک: 1000000 در برابر 208000، کاهش نظری prefill 79.2% نه سرعت کل. PIE آماده‌سازی در بیکاری. VRAM/RAM/NVMe فقط در صورت پشتیبانی و سود واقعی. ابطال با تغییر منبع/قانون/مدل/ساختار؛ جداسازی session؛ EKG اجباری. Rust سیاست‌گذاری نه بازسازی GPU cache.
## تکنالوژی‌های پیشنهادی
APC, RadixAttention, PagedAttention, Continuous Batching, vLLM/SGLang, Rust, hashing, eviction
## توابع پیشنهادی (امضا و پیاده‌سازی TBD)
MADAR-FN-023-001: build_prefix
MADAR-FN-023-002: compute_prefix_key
MADAR-FN-023-003: check_scope
MADAR-FN-023-004: estimate_cache_benefit
MADAR-FN-023-005: schedule_warmup
MADAR-FN-023-006: invalidate_prefix
MADAR-FN-023-007: collect_cache_metrics
## ساختار پیشنهادی
rust_core/crates/processing/madar-inference/prefix/{identity,policy,warmup,invalidation,metrics}
## کنترل ویب‌سایت
Settings → Intelligence Center → Prefix Cache؛ hit rate، VRAM، بودجه، rollback
## وابستگی‌ها
ARCH-017, ARCH-015, ARCH-021
## پیاده‌سازی و آزمون
قرارداد typed و نسخه‌دار، اجرای محدود، آزمون مستقل مثبت/منفی/regression، benchmark کیفیت و P95 و منابع، بررسی امنیت و EKG، تایید و rollback. جزئیات و آستانه‌ها نیازمند طراحی و آزمون هستند. هیچ کد اجرایی ساخته نشده است.

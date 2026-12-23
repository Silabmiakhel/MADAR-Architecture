# MADAR-ARCH-026 — Reinforcement & Behavioral Optimization Engine
Status: Approved (owner instruction)

## مبنا (بازسازی ساختاریافته، نه متن کامل اصلی)
پاداش عددی نه احساس. وزن پیشنهادی: پاسخ معتبر +100، مسیر بهتر +30، شرایط درست +25، مهارت +20، تشخیص ناکافی +30، اصلاح +25، پردازش اضافی -10، مسیر نامناسب -20، شرط نادیده -80، ادعای بی‌سند -150، جعل -200، حریم خصوصی -300. تخلف بنیادی hard reject مستقل از مجموع. چرخه experience→verification→reward→MEM→learning→independent testing→evolution. قواعد عادی قابل تنظیم، بنیادی محافظت‌شده. رضایت کاربر/خودارزیابی کافی نیست؛ منع تقویت خطا، اولویت علم، آزمون مستقل، EKG. LRN-001 تا 014 مستقل.
## تکنالوژی‌های پیشنهادی
Rust, contextual bandits, RL, versioned reward policy
## توابع پیشنهادی (امضا و پیاده‌سازی TBD)
MADAR-FN-026-001: evaluate_hard_gates
MADAR-FN-026-002: compute_reward
MADAR-FN-026-003: record_reward
MADAR-FN-026-004: update_routing_policy
MADAR-FN-026-005: validate_reward_policy
MADAR-FN-026-006: approve_policy
## ساختار پیشنهادی
rust_core/crates/learning/madar-reward/{policy,gates,scoring,audit}
## کنترل ویب‌سایت
Learning Center → Reward & Penalty Rules؛ Model Rules → Learning Rules
## وابستگی‌ها
ARCH-024, ARCH-025, ARCH-021
## پیاده‌سازی و آزمون
قرارداد typed و نسخه‌دار، اجرای محدود، آزمون مستقل مثبت/منفی/regression، benchmark کیفیت و P95 و منابع، بررسی امنیت و EKG، تایید و rollback. جزئیات و آستانه‌ها نیازمند طراحی و آزمون هستند. هیچ کد اجرایی ساخته نشده است.

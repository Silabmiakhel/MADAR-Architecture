# MADAR-ARCH-027 — Autonomous Intelligence Laboratory & Self-Directed Learning
Status: Approved (owner instruction)

## مبنا (بازسازی ساختاریافته، نه متن کامل اصلی)
Madar Academy پنج نقش Question Designer/Teacher/Student/Examiner/Critic، نه الزام پنج مدل. فعالیت بیکاری و توقف تحت بار. پوشش منابع کم‌استفاده، مثال 300 کتاب و 30 پرتکرار؛ درصد فرضی عبادات92 معاملات86 اصول72 اقتصاد61 تربیه45 جدید28. Counterfactual تغییر قرارداد/پرداخت/مالکیت/مسئولیت/استثنا با پاسخ مرجع معتبر. Weakness Map. Tournament A 2.4s/96%، B .8s/96%، C .3s/65% مردود، D 1.2s/94% فرضی. چرخه ضعف→منابع→تمرین→معاون→آزمون→پاداش→اصلاح→بازآزمون→مهارت. داده مصنوعی نیازمند اعتبار مستقل، جداسازی امتحان نهایی. LRN-015 تا023.
## تکنالوژی‌های پیشنهادی
Rust, synthetic data, counterfactual, adversarial testing, active learning, curriculum, coverage, regression
## توابع پیشنهادی (امضا و پیاده‌سازی TBD)
MADAR-FN-027-001: select_weakness
MADAR-FN-027-002: generate_exercise
MADAR-FN-027-003: vary_conditions
MADAR-FN-027-004: validate_reference
MADAR-FN-027-005: run_exam
MADAR-FN-027-006: compare_methods
MADAR-FN-027-007: schedule_training
MADAR-FN-027-008: qualify_skill
## ساختار پیشنهادی
rust_core/crates/learning/madar-academy/{curriculum,exercises,exams,tournament,coverage}
## کنترل ویب‌سایت
Model Resources → Madar Academy؛ پوشش، نقاط ضعف، امتحان، مسابقه، توقف/ادامه
## وابستگی‌ها
ARCH-024, ARCH-025, ARCH-026, ARCH-022, ARCH-021
## پیاده‌سازی و آزمون
قرارداد typed و نسخه‌دار، اجرای محدود، آزمون مستقل مثبت/منفی/regression، benchmark کیفیت و P95 و منابع، بررسی امنیت و EKG، تایید و rollback. جزئیات و آستانه‌ها نیازمند طراحی و آزمون هستند. هیچ کد اجرایی ساخته نشده است.

# MADAR-ARCH-053 — Intelligence Retention & Anti-Forgetting (IRAF)
تأییدشده؛ اولویت حیاتی؛ Level B پژوهشی، Level D ترکیب مدار.
## هدف
رشد جدید بدون از دست دادن توانایی معتبر گذشته؛ مقابله با catastrophic forgetting بدون تضمین حذف کامل آن.
## سطوح
L1 Experience Retention، L2 Skill Retention، L3 Capability Retention، L4 Intelligence Retention. حافظه و موتور موجود، بدون چهار DB.
## Replay
نمونه سیاست 60% قابلیت جدید، 20% مرور گذشته، 20% اصلاح ضعف (50% بودجه باقی‌مانده). تنظیم بر اساس آزمون و منابع. نمودار مفهومی آموزش با/بدون حفاظت، داده فرضی.
## Regression Gate
نمونه قبلی/جدید: دری 94/96، retrieval 96/98، reasoning 78/86، منابع 98/98، شرایط فقهی 92/74، تعامل 85/91. Release Blocked به دلیل پسرفت حیاتی؛ میانگین پیشرفت جبران نمی‌کند.
## Capability Protection Policy
P0 اعتبار علمی و امنیت: تمام معیارهای اجباری؛ P1 بنیادی: حفاظت بسیار بالا؛ P2 تخصصی: محدوده مصوب؛ P3 جانبی: متناسب؛ P4 آزمایشی: اصلاح/جایگزینی. مستقل از اولویت Scheduler.
## تکنالوژی
Continual Learning، Experience Replay، Prioritized Experience Replay، Elastic Weight Consolidation، Learning without Forgetting، Generative Replay، Knowledge Consolidation، Parameter Isolation، Adapter Isolation، Stability-Plasticity Balance، Regression Testing، Backward Transfer Evaluation، Forgetting Measurement، Checkpointing. شناسنامه مشترک.
## منابع ارسالی
EWC 2017 https://pmc.ncbi.nlm.nih.gov/articles/PMC5380101/
Experience Replay 2019 https://proceedings.neurips.cc/paper/2019/hash/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Abstract.html
Brain-Inspired Replay 2020 https://www.nature.com/articles/s41467-020-17866-2
پشتوانه روش نه تضمین عملکرد؛ بررسی مستقل در این ثبت نشده.
## ویب‌سایت
Model Resources → Deputy Intelligence Center → Retention. نمونه فرضی Protected 1248, Stable 1236, Regressions 12, Replay Experiences 84520, Recovery Tasks 8, Protected Versions 24. Experience Replay Active، Skill Retention Active، Weight Consolidation Optional، Regression Detection Required، Scientific Protection Gate Required، Version Recovery Active. تاریخچه فراموشی، علت، بازیابی، سیاست مرور، نتایج.
## ساختار
```
MADAR/
  rust_core/crates/learning/madar-learning/src/
    retention/
    replay/
    consolidation/
    regression/
    capability_protection/
  learning/datasets/replay/
  learning/training/continual_learning/
  configuration/retention_policies/
  tests/intelligence_retention/
  docs/architecture/MADAR-ARCH-053.md
```
## سازگاری
024 سرمایه، 025 نسل، 026 پاداش، 027 تمرین، 029 lab، 038 منابع، 042 انتشار، 049 استقلال، 051 regression، 052 تعمیم، GOV-001 نظارت. موتور یادگیری موجود.
## مراحل و الگوریتم
1 حفاظت مهارت ساختارمند (کم)، 2 آزمون گذشته (کم/متوسط)، 3 replay هوشمند (متوسط)، 4 آموزش replay (GPU)، 5 EWC (آزمایشی). سه مرحله نخست از ابتدا؛ وزن هنگام آموزش واقعی. ALG-053-001: baseline → انتخاب replay معتبر و متوازن → آموزش نامزد → آزمون مستقل قدیم/جدید → gate هر قابلیت → رد/اصلاح یا انتشار اتمیک. توابع select_replay, measure_forgetting, evaluate_regression, enforce_protection, restore_version. دانش نامعتبر و مهارت منسوخ اصلاح/غیرفعال. بدون کود اجرایی.
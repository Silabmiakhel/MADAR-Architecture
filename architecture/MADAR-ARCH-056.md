# MADAR-ARCH-056 — Adaptive Intelligence Error Diagnosis (AIED)
تأییدشده؛ حیاتی؛ Level A اصول شکست، B ارزیابی RAG، D ترکیب مدار.
## هدف و طبقه‌بندی
اصلاح ریشه‌ای و هدفمند، نه آموزش مجدد تمام معاون.
ERR-001 intent، 002 retrieval، 003 context، 004 capability/router، 005 reasoning، 006 response completeness، 007 citation، 008 firewall، 009 retention، 010 generalization، 011 model router، 012 learning recurrence. چند علت ممکن؛ انتساب فقط با شواهد.
## Error DNA
error_id ERR-000125, task_id TASK-000840, error_type missing_context, affected_capability contextual_reasoning, root_cause condition_not_detected, diagnosis_status confirmed, severity high, correction_method targeted_learning, training_required true, regression_test_required true, status pending_retest. Error Memory موجود و پیوند تجربه/مهارت/قابلیت/آموزش.
## الگوریتم و توابع پیشنهادی
ALG-056-001: Error Detection → Evidence Collection → Root Cause Analysis → Targeted Correction → Deputy Learning → Independent Retesting → Experience Registration → Recurrence Prevention. فرضیه علت، آزمایش کنترل‌شده و ablation، عدم قطعیت ثبت شود؛ نمونه contextual reasoning آموزش شرایط و استثنا. classify_error, collect_evidence, localize_fault, test_cause, plan_correction, retest, record_prevention. نقشه ضعف intent/context/retrieval/reasoning/completeness/citation/skill به 054.
## تکنالوژی
Root Cause Analysis، Fault Localization، Error Taxonomy، Failure Clustering، Counterfactual Evaluation، Ablation Testing، RAG Evaluation، Error-Driven Learning، Hard Example Mining، Corrective and Preventive Action، Regression Testing، Distributed Tracing.
## منابع ارسالی
https://sre.google/workbook/postmortem-culture/
https://aclanthology.org/2024.eacl-demo.16/
https://arxiv.org/abs/2311.09476
Google SRE postmortem، RAGAS EACL 2024، ARES؛ تشخیص خودکار همه علل تضمین نشده؛ بررسی زنده نشده.
## ویب‌سایت
Model Resources → Deputy Intelligence Center → Error Analysis. نمونه فرضی recorded 4820، diagnosed 4126، corrected 3940، recurring 124، training 86، pending 694. Missing Scientific Condition Training، Incorrect Source Selection Corrected، Intent Misclassification Retesting، Repeated Citation Error Investigating. اصل خطا، پاسخ، شواهد، مسئول احتمالی، علت، اصلاح، آموزش و آزمون.
## ساختار
rust_core/crates/intelligence/madar-evaluation/src/{error_classification,root_cause,fault_localization,error_clustering}/
rust_core/crates/learning/madar-learning/src/targeted_correction/
memory/error/
learning/datasets/error_correction/
configuration/error_policies/
tests/error_diagnosis/
docs/architecture/MADAR-ARCH-056.md
## سازگاری
019 اعتبار، 024 یادگیری، 026 پاداش، 027 Academy، 037 مراحل قابل ارزیابی، 043 خرابی عملیاتی، 051 ضعف، 052 انتقال، 053 فراموشی، 054 اولویت، 055 مهارت. 056 کیفیت هوشمندی نه خرابی عملیاتی 043؛ ثبت مشترک.
## مراحل
طبقه‌بندی و اتصال قابلیت کم؛ clustering متوسط؛ تشخیص کنترل‌شده متوسط/بالا؛ برنامه اصلاح و سنجش تکرار متوسط. Rust قطعی ابتدا، مدل برای پیچیده؛ benchmark ندارد. هر اشتباه معتبر تجربه، فرصت آموزش و پیشگیری. بدون کود اجرایی.
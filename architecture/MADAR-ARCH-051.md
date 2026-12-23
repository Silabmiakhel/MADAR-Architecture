# MADAR-ARCH-051 — Intelligence Capability Registry & Competency Mapping (ICRC)
تأییدشده؛ اولویت بسیار بالا؛ خود Registry بدون GPU اضافی.
## هدف
شناخت توانایی اثبات‌شده و انتخاب ارزان‌ترین مسیر واجد صلاحیت؛ جلوگیری از استفاده بی‌دلیل استاد.
## Competency Map
نمونه فرضی Master/Deputy: دری 94/82، retrieval 90/97، intent 92/85، reasoning 95/45، فقه 91/38، منابع 86/96، پاسخ جامع 93/64، ارجاعات 85/95، دسته‌بندی 91/98.
## Capability DNA
Capability ID, Capability Name, Description, Owner, Skill Dependencies, Scientific Domain, Supported Languages, Competency Level, Evaluation Score, Success Rate, Failure Conditions, Execution Cost, Average Latency, Acquisition Date, Last Evaluation, Previous Versions, Fallback Model, Approval Status.
قابلیت ممکن است ترکیب چند مهارت باشد؛ ترکیب باید مستقل آزموده شود.
## چرخه
0 Unknown، 1 Learning، 2 Assisted، 3 Testing، 4 Qualified، 5 Independent، 6 Advanced. پسرفت باعث محدودیت صلاحیت و آموزش مجدد.
## الگوریتم
ALG-051-001: Incoming Task → Capability Identification → Competency Registry → Resource Governor → Executor Selection (Rust Algorithm/Deputy/Specialized Model/Master) → Scientific Validation. بررسی حوزه، زبان، نسخه، شرایط شکست، وابستگی و تأیید؛ انتخاب کم‌هزینه‌ترین مسیر واجد شرایط، fallback معتبر. توابع identify_capabilities, resolve_dependencies, qualify_capability, select_executor, revoke_qualification, compose_skills.
## تکنالوژی
Capability Registry، Competency Mapping، Capability-Based Routing، Skill Composition، Hierarchical Task Networks، Confidence Calibration، Selective Prediction، Competency Benchmarking، Capability Regression Testing، Automated Curriculum Learning، Skill Dependency Graph، Capability Lifecycle Management. اتصال به شناسنامه‌های موجود.
## ویب‌سایت
Model Resources → Deputy Intelligence Center → Capabilities. نمونه فرضی CAP-001 Knowledge Retrieval Independent 96/100؛ CAP-002 Persian Understanding Qualified 85؛ CAP-003 Scientific Reasoning Learning 45؛ CAP-004 Evidence Verification Independent 94؛ CAP-005 Complex Jurisprudence Assisted 38. تاریخ کسب، استاد، آموزش، هزینه، آزمون، نسخه، ضعف، وابستگی.
## ساختار
```
MADAR/
  rust_core/crates/intelligence/madar-skills/src/
    capabilities/
    competency/
    composition/
    dependencies/
    lifecycle/
    regression/
  rust_core/crates/orchestration/madar-router/src/capability_routing/
  intelligence/capabilities/
  configuration/competency_policies/
  tests/capabilities/
  docs/architecture/MADAR-ARCH-051.md
```
## منبع
NIST AI RMF Measure https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf#page=33 . پشتوانه ارزیابی، نه اثبات معماری؛ بررسی مستقل در این ثبت نشده.
## سازگاری
024 رشد، 025 نسل، 026 پاداش، 027 ضعف، 030 انتقال، 033 cascade، 038 هزینه، 049 مدل‌ها، 050 پیشرفت، GOV-001 تاریخچه. Skill Library نگهداری، Registry صلاحیت، Router انتخاب. بدون موتور آموزشی یا Scheduler جدید. آزمون ترکیب، regression، fallback و scope؛ بدون کود اجرایی.
# MADAR-ARCH-049 — Model-Agnostic Intelligence Architecture (MAIA)
وضعیت: تأییدشده؛ v0.2 اصلاحیه فعال.
## اصل
MADAR ≠ AI Model. MADAR = Knowledge + Experience + Skills + Architecture + Replaceable Models.
مدل قابل تعویض، هسته دائمی. Gemma صرفاً مثال.
## مهاجرت
حفظ پایگاه دانش، کتاب‌ها، FK، Atlas، Experience Memory، قواعد علمی، الگوریتم Rust، کاربران، صلاحیت، دیتاست، پاداش، ویب‌سایت و بات؛ تاریخچه طبق محرمانگی؛ A&Q و مهارت ساختارمند با آزمون سازگاری. وزن‌ها وابسته به مدل؛ LoRA نیازمند بررسی؛ KV ناسازگار بازسازی؛ embedding index هنگام تغییر مدل embedding بازسازی. مهارت صرفاً وزنی الزاماً منتقل نمی‌شود.
## Universal Model Gateway
Madar Intelligence Engine → Universal Model Interface → Model Capability Registry → Model Adapter → Inference Runtime → AI Model. Adapter جدید فقط در صورت نیاز.
## Model DNA
Model ID, Model Family, Model Version, Parameters, Architecture, Tokenizer, Context Window, Supported Languages, Reasoning Capability, Quantization, Hardware Requirements, Inference Backend, Training Compatibility, License, Benchmark Results, Model Role, Status.
## نقش‌ها
Master (استدلال پیچیده)، Deputy (مهارت آموخته)، Embedding (بردارسازی)، Reranking (رتبه شواهد)، Verification (کمک اعتبارسنجی)، Speculative (تسریع توکن)، Classification (طبقه‌بندی). تعویض مستقل با آزمون وابستگی.
## انتقال
Existing Model → Intelligence Genome → Compatibility Analysis → Knowledge & Skill Adaptation → Independent Evaluation → New Model. استفاده از 025 نه موتور موازی.
## Model Management
نمونه Model A Master Production Active؛ B Candidate Testing؛ C Archived. Replacement Checklist: Interface Compatibility, Scientific Accuracy, Persian-Dari Understanding, Memory Compatibility, Skill Evaluation, Hardware Capacity, Security Validation, Rollback Readiness. تأیید ادمین پس از آزمون.
## تکنالوژی‌ها
Model-Agnostic Architecture (استقلال)، Adapter Pattern (سازگاری)، Dependency Inversion (عدم وابستگی مستقیم)، Ports and Adapters (جداسازی)، Model Registry (چرخه حیات)، Model Abstraction Layer (رابط)، Capability Discovery (قابلیت)، Contract Testing (رابط)، Model Versioning (نسخه)، Knowledge Distillation (مهارت)، Model Migration (جایگزینی)، Champion–Challenger (مقایسه)، Blue-Green Deployment (آماده‌سازی)، Shadow Testing (بدون تغییر پاسخ)، Automatic Rollback (بازگشت)، ONNX (قالب سازگار)، GGUF (ذخیره و اجرا)، Safetensors (وزن). طبق RULE-TECH-001.
## منابع ارسالی
https://mlflow.org/docs/latest/ml/model-registry/
https://onnx.ai/
https://huggingface.co/docs/peft/index
https://docs.vllm.ai/
https://github.com/ggml-org/llama.cpp
https://alistair.cockburn.us/hexagonal-architecture/
بررسی زنده نشده؛ سازگاری هنگام انتخاب.
## ساختار
```
MADAR/
  models/{registry,master,deputy,embedding,reranking,verification,speculative,classification}/
  rust_core/crates/processing/madar-inference/src/
    interface/
    adapters/
    capabilities/
    compatibility/
    migration/
    backends/
    lifecycle/
  configuration/models/
  tests/model_compatibility/
  docs/architecture/MADAR-ARCH-049.md
```
## سازگاری
021 دانش مستقل، 024 تجربه، 025 انتقال، 029 آزمایش، 030 پردازشگر، 031 ساختار، 033 cascade، 038 ظرفیت، 042 اتمیک، 043 بازیابی، 048 دیتاست. توسعه inference موجود.
# v0.2 — Autonomous Intelligence Core & Model Federation
مدار مالک وضعیت، دانش، حافظه، تجربه، وظیفه، زمان، منابع، آموزش، انتخاب مدل، الگوریتم قطعی، اعتبارسنجی نهایی، تکامل و صلاحیت است. مدل تحلیل معنایی، استدلال پیچیده، پیشنهاد و تولید پاسخ علمی و کمک اعتبارسنجی؛ برنامه پیشنهادی مدل فقط با پذیرش و اجرای کنترل‌شده مدار.
## فعالیت مستقل
در بیکاری و طبق سیاست ادمین: شناسایی ضعف، تمرین معاون، کیفیت تعامل، سازمان‌دهی دانش، آزمون سرعت، ایجاد و ارزیابی مهارت، ادامه وظایف، استفاده از تجربه. موتورهای موجود.
## Intelligence Task Contract
نمونه داده:
```json
{"task_id":"TASK-000125","task_type":"scientific_analysis","assigned_model":"master","objective":"Analyze supplied evidence","knowledge_scope":"approved_sources","resource_budget":{"max_tokens":4096},"allowed_operations":["analyze","compare","synthesize"],"required_validation":true,"direct_database_access":false}
```
مدار نتیجه را پذیرش، اصلاح، رد یا بررسی بیشتر می‌کند.
## نسل‌ها
G1 Master؛ G2 Master+Deputy؛ G3 افزوده Language+Verifier؛ G4 افزوده Reasoning+Embedding+External AI. مثال، نه الزام؛ منفعت اندازه‌گیری شود. استاد معمولاً ثابت.
## تکنالوژی‌های v0.2
Agent Orchestration (هماهنگی)، Cognitive Architecture (سازمان قابلیت)، Model Federation (چند مدل)، Blackboard Architecture (تبادل ساختارمند)، Actor Model (پردازشگر مستقل)، Event-Driven Architecture (رویداد)، Durable Execution (ادامه)، Persistent State Machine (وضعیت)، Goal-Oriented Planning (اهداف مصوب)، Task Decomposition (تقسیم)، Capability-Based Routing (انتخاب)، Contract-Based Design (حدود)، Human-in-the-Loop (نظارت)، Neuro-Symbolic AI (مدل و قواعد).
منابع: https://soar.eecs.umich.edu/ ; https://docs.temporal.io/ ; https://tokio.rs/ ; https://arxiv.org/abs/2308.08155 ; https://arxiv.org/abs/2210.03629 . بررسی زنده نشده.
## قطع مدل
استاد قطع: معاون واجد شرایط؛ معاون قطع: استاد؛ تخصصی قطع: جایگزین معتبر؛ بیرونی قطع: محلی؛ تمام محلی قطع: مدیریت، نظارت، بازیابی و Fast A&Q معتبر؛ هیچ مدل مناسب: صف یا اعلام محدودیت. استدلال زبانی پیچیده نیازمند مدل.
## ساختار هسته
```
MADAR/
  rust_core/crates/
    orchestration/{madar-core,madar-scheduler,madar-router,madar-adaptive}/
    intelligence/
    knowledge/
    memory/
    learning/
    governance/
    processing/madar-inference/
  models/
  knowledge/
  memory/
  learning/
  intelligence/
  laboratory/
  configuration/
  django_admin/
```
همان هسته قبلی.
## Settings → Autonomy Control
MADAR Intelligence Core نمونه فرضی G-04، 7 مدل، 128 وظیفه، 1,420 مهارت، 84,520 تجربه، Level 3. Core Activity: User Response Processing Active; Knowledge Organization Active; Deputy Training Paused; Response Quality Learning Active; Intelligence Laboratory Standby; External Model Federation Active.
## قوانین
CORE-001 مالکیت وضعیت مدار؛ 002 مدل منابع تفکر و اجرا؛ 003 دانش و حافظه مستقل از وزن؛ 004 مدل بدون صلاحیت مدیریتی مستقیم؛ 005 افزودن بدون تخریب؛ 006 ادامه وظیفه؛ 007 اهداف و سیاست ادمین؛ 008 تجربه معتبر؛ 009 اعتبار علمی؛ 010 نظارت و کنترل.
## سازگاری v0.2
024/025 تجربه و تکامل، 027 آموزش، 028 نظارت، 030 تقسیم، 038 منابع، 040/041 بیرونی، 042/043 پایداری، 045/048 تعامل، 049 استقلال. هیچ موتور قبلی حذف نمی‌شود.
استقلال عملیاتی و معماری، نه آگاهی یا حیات زیستی.
## قرارداد پیشنهادی
ALG-049-001: ثبت DNA → آزمون قرارداد و قابلیت → بررسی وابستگی/مجوز/منابع → shadow و آزمون مستقل → تأیید → انتشار اتمیک → نظارت/rollback. توابع register_model, discover_capabilities, validate_contract, route_task, validate_result, migrate_model, rollback_model. بدون کود اجرایی.
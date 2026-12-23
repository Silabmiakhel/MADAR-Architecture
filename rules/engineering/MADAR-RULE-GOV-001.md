# MADAR-RULE-GOV-001 — Total Intelligence Visibility & Governance (TIVG)
تأییدشده، اجباری برای گذشته و آینده.
## Intelligence Center
نمونه فرضی Operational, G-04, Deputy Level 3, Books 2450, Experiences 845200, Skills 12480, Models 8, Processes 124, Pending Developments 36, Completed Tasks 48620, Technologies 186, Memory 18.4 GB, Active Users 8420.
## Deputy Intelligence Center
Overview, Current Activities, Learning History, Experience Memory, Acquired Skills, New Capabilities, Previous Capabilities, Weakness Map, Teachers & Models, Reward & Penalty, Training Datasets, Evaluation Results, Evolution History, Development Plans.
View Records, Search & Filter, Version History, Diagnostics, Export Report, Manage Policies.
## حافظه‌ها
Knowledge (منابع)، Experience (موفق/ناموفق)، Episodic (رویداد)، Procedural (روش)، Skill (مهارت)، Navigation (مسیر)، Correction (اصلاح)، Error (خطا و علت)، Performance (بهینه‌سازی)، Evaluation (آزمون)، Argument (استدلال و شواهد)، Operational (وظایف)، Conversational (محدوده مجاز)، Intelligence Genome (سرمایه انتقالی). شناسنامه، تاریخچه، ظرفیت، منشأ، نگهداری و اعتبار. حافظه خصوصی محلی بدون مجوز قابل مشاهده نیست.
## Timeline
نمونه فرضی 08:00 Knowledge Updated 12 منابع؛ 08:25 Deputy Learning Completed 240 تمرین؛ 09:10 New Skill Acquired مقایسه؛ 09:45 Weakness Detected دری؛ 10:20 Training Started؛ 11:30 Evaluation Passed؛ 12:15 Capability Upgrade؛ 13:00 Intelligence Snapshot. هر رویداد به وظیفه، مدل، منبع، نسخه، آزمون، تصمیم مرتبط.
## Growth Comparison
نمونه فرضی گذشته/فعلی: intent 52/89، retrieval 43/94، reasoning 35/78، response 48/92، Dari 60/96، independent skills 15/74، efficiency 32/85. مقایسه روز/ماه/سال/نسل از آزمون استاندارد.
## Sidebar
Message, Model Rules, Model Resources, Users, User Messages & Replies, Bot Panel, Security, Settings.
Model Resources: Knowledge Base, Fast A&Q, Fast Knowledge, Cognitive Atlas, Memory Center, Deputy Intelligence Center, Skill Library, Learning Center, Madar Academy, Experiment Laboratory, Evolution Center.
## الزامات اجباری هر قابلیت
شناسنامه مستقل، تعریف و مرز، جایگاه پروژه، مستند تکنالوژی، وضعیت ویب‌سایت، فعالیت جاری، تاریخچه، مصرف منابع، خطا، کنترل مدیریتی، نسخه‌ها، آزمون عملکرد، تغییرات، سازگاری.
## تکنالوژی
OpenTelemetry (رویداد/metric/trace)، Prometheus (شاخص)، Structured Logging، Event Sourcing (بازسازی وضعیت معتبر)، Distributed Tracing، Data Lineage، Model Registry، Experiment Tracking، Version Diffing، SSE/WebSocket، RBAC، Audit Trail.
منابع: https://opentelemetry.io/docs/ ; https://prometheus.io/docs/ ; https://mlflow.org/docs/latest/ml/tracking/ . بررسی زنده نشده.
## مرز و اجرا
توسعه 028 و RULE-TECH-001؛ بدون نظارت موازی. رویداد ساختارمند، async، pagination، aggregate، retention logs. عدم نمایش اسرار، اطلاعات خصوصی یا فرایند فکری پنهان؛ نمایش شواهد و عملیات قابل بررسی. توابع پیشنهادی emit_activity, query_timeline, compare_versions, authorize_admin_action, aggregate_metrics. آزمون RBAC، حذف اسرار، بار نظارت، پیوند lineage. مسیر موجود governance/observability و Django control plane؛ بدون کود اجرایی.
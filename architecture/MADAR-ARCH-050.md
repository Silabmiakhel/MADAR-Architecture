# MADAR-ARCH-050 — Intelligence Task Lifecycle & Persistent Execution (ITL)
وضعیت: تأییدشده؛ اولویت بسیار بالا؛ Level A (اجزای مهندسی)، Level D (ترکیب مدار).
## هدف
ادامه وظایف ناتمام پس از خاموشی، قطع مدل یا توقف از آخرین checkpoint معتبر. Operational Memory در حافظه موجود، نه DB مستقل؛ Knowledge برای دانش، Experience برای تجربه، Skill برای مهارت، Conversational برای مکالمه، Operational برای وضعیت وظیفه.
## Task DNA
task_id TASK-000125; owner deputy_core; task_type skill_learning; status paused; priority background; progress 64; completed_steps 640; total_steps 1000; checkpoint_id CP-0640; knowledge_version V12; model_version M03; retry_count 0; resume_allowed true. نمونه فرضی مطالعه 1000 بخش، 640 تکمیل، ادامه 40 بخش بعدی.
## چرخه و الگوریتم
ALG-050-001: ایجاد → صف → lease اتمیک → اجرا → checkpoint معتبر → pause/recovery/retry → اعتبارسنجی → تکمیل؛ لغو کنترل‌شده یا DLQ در شکست نهایی. پیش از اجرا بررسی هم‌ارزی ورودی، شرایط، نسخه، صلاحیت و نتیجه معتبر؛ مکمل ARCH-015، استفاده مجدد پایدار. توابع پیشنهادی create_task, claim_task, renew_lease, save_checkpoint, resume_task, validate_result, complete_task, cancel_task, find_equivalent_result. lease منقضی بازیابی شود؛ ثبت اثر و checkpoint هماهنگ؛ fencing برای جلوگیری از ثبت پردازشگر قدیمی. اثر بیرونی دقیقاً یک‌بار تضمین نمی‌شود.
## تکنالوژی‌ها
Durable Execution (پایداری)، Persistent State Machine (وضعیت)، Checkpointing (بازیابی)، Workflow Orchestration (هماهنگی)، Task Dependency Graph (وابستگی)، Idempotency (اثر تکراری)، Task Leasing (واگذاری)، Heartbeat Monitoring (سلامت)، Retry Policy (تلاش)، Exponential Backoff (فاصله)، Dead Letter Queue (شکست)، Event History (تاریخچه)، Transactional Outbox (هماهنگی تغییر و رویداد)، Compensating Transactions (جبران)، Cooperative Cancellation (توقف)، Content-Addressable Storage (شناسه محتوا). شناسنامه مشترک بدون تکرار.
## منابع ارسالی
https://docs.temporal.io/durable-execution
https://docs.temporal.io/ai
https://www.postgresql.org/docs/current/sql-select.html
Rust/Tokio/SQLx/PostgreSQL و SKIP LOCKED ابتدا؛ Temporal اختیاری آینده. منابع در این ثبت مستقلاً بررسی نشده‌اند.
## ویب‌سایت
Settings → Autonomy Control → Task Management → Intelligence Task Center. نمونه فرضی Total 2480, Running 24, Queued 185, Paused 12, Completed 2250, Failed 9. Deputy Training 64%, Knowledge Organization 82%, Response Quality Learning 45%, Skill Evaluation 91%, Experience Consolidation 38%. مشاهده، توقف، ادامه، لغو، اولویت، خطا، منابع، checkpoint.
## ساختار
```
MADAR/
  rust_core/crates/orchestration/madar-scheduler/src/
    task_lifecycle/
    durable_execution/
    checkpoints/
    dependencies/
    recovery/
    retry/
    idempotency/
  memory/operational/
  storage/task_checkpoints/
  configuration/task_policies/
  tests/durable_execution/
  docs/architecture/MADAR-ARCH-050.md
```
## سازگاری
015 reuse؛ 024 معاون؛ 025 تکامل؛ 028 کنترل؛ 029 آزمایشگاه؛ 030 توزیع؛ 038 منابع؛ 040 قطع دستگاه؛ 042 نسخه؛ 043 خرابی؛ 049 استقلال. 043 خرابی سیستم، 050 پیشرفت وظیفه؛ Scheduler و ذخیره مشترک.
## اجرا و آزمون
GPU/آموزش/خدمات بیرونی اضافی لازم نیست؛ هزینه ذخیره تابع تعداد وظایف. آزمون قطع سرور، lease منقضی، تکرار، ناسازگاری نسخه، لغو و بازیابی. برخی کارها از checkpoint تکرار می‌شوند؛ ارسال خارجی ممکن است تکرار شود. بدون کود اجرایی.
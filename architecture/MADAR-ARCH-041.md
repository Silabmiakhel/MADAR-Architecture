# MADAR-ARCH-041 — External Intelligence & API Orchestration (EIAO)
وضعیت: تأیید معماری؛ پیاده‌سازی و آزمایش نشده.
اولویت: حیاتی برای استقلال و امنیت؛ استفاده بیرونی اختیاری.

## الزام مشترک ARCH-040/041
Local-First, External-Optional. مدار باید از منابع بیرونی استفاده کند، اما به آن‌ها وابسته نباشد. سرور اصلی حتی با قطع همه دستگاه‌ها وظایف اصلی را انجام دهد؛ سرعت ممکن است کاهش یابد. وظیفه ناتمام پس از انقضای مهلت به صف بازگردد و توسط سرور یا دستگاه مجاز تکمیل شود. نتایج تأییدشده در سرور مرکزی ذخیره شوند.

## ۱. ساختار ترکیبی
سرور اصلی: پردازش مستقل، بنیادی.
سخت‌افزار بیرونی: افزایش ظرفیت، اختیاری.
API بیرونی: افزایش ظرفیت و قابلیت، اختیاری. نه منبع مستقل دانش و نه جایگزین دائمی مدل اصلی.

## ۲. ارائه‌دهندگان قابل بررسی
| ارائه‌دهنده | کاربرد احتمالی |
|---|---|
| [Gemini](https://ai.google.dev/) | تحلیل و طبقه‌بندی متن |
| [Groq](https://console.groq.com/) | پردازش سریع مدل زبانی |
| [OpenRouter](https://openrouter.ai/) | مدل‌های مختلف |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | مدل‌های سبک |
| [Cohere](https://cohere.com/) | Embedding و Reranking |
| [NVIDIA NIM](https://build.nvidia.com/) | آزمایش مدل‌ها |

سهمیه رایگان یا آزمایشی، شرایط استفاده، دسترسی منطقه‌ای و محرمانگی متفاوت است. سهمیه و دسترسی افغانستان بررسی نشده؛ هیچ خدمت رایگان دائمی تضمین نیست. برخی خدمات ممکن است داده را برای بهبود محصولات استفاده کنند؛ سیاست واقعی باید بررسی شود.

## ۳. سیاست وظایف
| فعالیت | سیاست |
|---|---|
| طبقه‌بندی متن عمومی | مجاز |
| استخراج مفاهیم | پس از بررسی |
| تولید داده آزمایشی | مجاز |
| شناسایی مطالب تکراری | مجاز |
| استخراج روابط علمی | اعتبارسنجی |
| فشرده‌سازی متن | اعتبارسنجی |
| طراحی تمرین معاون | اعتبارسنجی |
| تحلیل استدلال علمی | صرفاً پیشنهاد |
| نتیجه نهایی فقهی | تحت کنترل مدار |
| اطلاعات خصوصی کاربران | ممنوع |
| حافظه محرمانه مدار | ممنوع |

## ۴. API Intelligence Broker
مدیر واحد خدمات بیرونی بر اساس سرعت، سهمیه رایگان باقی‌مانده، کیفیت، محرمانگی، نوع وظیفه و اتصال. نمونه فرضی ۱۰۰۰ وظیفه مستقل: Local Server 400، External Computers 250، API A 200، B 100، C 50. وظایف ناتمام به صف مرکزی بازگردند.

## ۵. استقلال
نمونه شبیه‌سازی فرضی ظرفیت ۲۴۰٪ با منابع بیرونی؛ قطع هر دو نوع منبع هسته را متوقف نمی‌کند. قطع اینترنت تلگرام را از دسترس خارج می‌کند، ولی مدل، دانش، پردازش محلی و ویب‌سایت محلی می‌توانند فعال بمانند.

## ۶. مدیریت ویب‌سایت
Settings → External Resources → External Hardware / External APIs / Resource Policies.
نمونه فرضی: Gemini Active 65% quota، Groq Active 35%، OpenRouter Active 85%، Cloudflare Quota Exhausted 100%، Cohere Disabled 0%.
ادمین: کلید اتصال، مدل، سهمیه، سقف هزینه، اولویت، وظایف مجاز، محرمانگی، On/Off. هزینه پیش‌فرض صفر؛ مصرف پولی بدون اجازه ممنوع.

## ۷. Technology Registry
هر مورد سند مستقل MADAR-TECH بدون تکرار:
| تکنالوژی | کاربرد |
|---|---|
| API Gateway | مدیریت ارتباطات |
| Provider Abstraction | استقلال از ارائه‌دهنده |
| API Orchestration | هماهنگی خدمات |
| Intelligent API Routing | انتخاب API |
| Quota-Aware Scheduling | زمان‌بندی سهمیه |
| Automatic Failover | انتقال هنگام اختلال |
| Graceful Degradation | ادامه با ظرفیت کمتر |
| Circuit Breaker | توقف موقت ارتباط ناموفق |
| Exponential Backoff | تلاش مجدد |
| Dead Letter Queue | وظایف ناموفق |
| Durable Task Queue | دوام وظایف |
| Data Loss Prevention | جلوگیری از افشا |
| Secret Management | محافظت کلید |
| Schema Validation | بررسی ساختار نتیجه |
| Provider Benchmarking | ارزیابی مستقل |
| Offline-First Architecture | استقلال از خدمات آنلاین |

## ۸. ساختار پروژه (طرح، نه کود عملیاتی)
```plaintext
MADAR/
├── rust_core/
│   └── crates/
│       ├── communication/
│       │   └── madar-external-api/
│       │       └── src/
│       │           ├── providers/
│       │           ├── adapters/
│       │           ├── quota/
│       │           ├── failover/
│       │           ├── privacy/
│       │           └── validation/
│       └── orchestration/
│           └── madar-scheduler/
│               └── src/
│                   └── external_routing/
├── configuration/
│   └── external_apis/
├── tests/
│   └── external_resources/
│       ├── connectivity/
│       ├── privacy/
│       ├── failover/
│       └── offline_operation/
└── docs/
    └── architecture/
        └── MADAR-ARCH-041.md
```

## ۹. Architecture Compatibility
Knowledge Firewall: خروجی API فقط با شواهد داخلی تأیید می‌شود.
Resource Governor: مرجع تمام ظرفیت بیرونی.
Processing Fabric: پردازشگر اختیاری.
Model Cascade: انتخاب براساس صلاحیت.
Experiential Learning: یادگیری از نتایج تأییدشده و مجاز.
Intelligence Governance: کنترل ادمین.
Structural Integrity: بدون موتور تکراری.
Distributed Intelligence: زیرساخت مشترک منابع بیرونی.
هیچ API حق تغییر مستقیم دانش، قواعد، حافظه معتبر یا صلاحیت ندارد.

## ۱۰. MADAR-PRINCIPLE — Independent Core, Expandable Resources
تمام منابع متصل: ظرفیت بیشتر. قطع سخت‌افزار، API یا اتمام سهمیه: ادامه محلی. قطع اینترنت: ادامه پردازش محلی. قطع تمام منابع بیرونی: استقلال هسته محلی.

## تکمیل مهندسی پیشنهادی (جدا از متن ارسالی)
اولویت حیاتی: استقلال، حریم خصوصی، امنیت، اعتبارسنجی، هزینه صفر. اولویت بسیار بالا: صف پایدار، failover، سهمیه و کنترل ادمین. اتصال هر ارائه‌دهنده اختیاری.
ALG-041-001: دریافت وظیفه و نسخه؛ بررسی مجوز و حساسیت داده؛ بررسی صلاحیت و شرایط استفاده ارائه‌دهنده؛ برآورد هزینه/سهمیه/زمان؛ رزرو اتمی؛ انتخاب محلی یا بیرونی؛ اجرای محدود به مهلت؛ بررسی schema و شواهد داخلی؛ ثبت نتیجه معتبر؛ آزادسازی مجوز؛ در شکست بازصف یا fallback محلی با شناسه idempotency. تلاش مجدد محدود با backoff و jitter؛ عدم تضمین exactly-once در API بیرونی.
قرارداد توابع پیشنهادی (بدون کود): classify_task, check_data_policy, select_provider, reserve_quota, dispatch_task, validate_result, reconcile_usage, requeue_expired, fallback_local, record_audit.
Provider DNA: شناسه، مدل، صلاحیت، سهمیه، هزینه، وضعیت، نسخه سیاست، محدودیت داده، تأخیر، نرخ شکست، مرجع کلید محرمانه. Task DNA موجود توسعه یابد؛ دیتابیس تکراری ایجاد نشود.
Rust: Tokio، Reqwest، Serde، SQLx، Rustls و Tracing نامزد؛ Django فقط کنترل ادمین. کلیدها در secret store، نه Git یا log.
آزمایش پذیرش: قطع تمام APIها و دستگاه‌ها؛ اتمام سهمیه؛ قطع میان وظیفه؛ پاسخ نامعتبر؛ جلوگیری از ارسال داده خصوصی؛ هزینه صفر؛ عدم ثبت تکراری نتیجه؛ مقایسه کیفیت و P95 با مسیر محلی. هیچ عدد فرضی معیار واقعی نیست.
مستندات تکنالوژی مستقل هنوز نیازمند ثبت و تطبیق شناسه‌ها با فهرست جامع است. متن این سند بازساخت ساختارمند محتوای ارسالی است، نه نسخه لفظ‌به‌لفظ.

# **MADAR-ARCH-078**

وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار. متن تاریخی زیر حفظ شده است.

## **Hardware-Aware Inference Admission & Token-Level Resource Accounting — HIATRA**

**معماری پذیرش هوشمند درخواست‌ها براساس ظرفیت واقعی حافظه مدل و هزینه پردازش توکن‌ها.**

یکی از بزرگ‌ترین مشکلات سرورهای هوش مصنوعی این است که تعداد کاربران معیار دقیقی برای تعیین فشار سیستم نیست.

ممکن است ۱۰۰ کاربر سوالات کوتاه بپرسند و سرور به‌راحتی پاسخ بدهد، اما تعداد بسیار کمتری از کاربران با سوالات پیچیده و Context طولانی باعث اشغال حافظه GPU و توقف پردازش شوند.

پیشنهاد من این است که مدار قبل از ارسال هر درخواست به مدل، هزینه تقریبی حافظه و پردازش آن را محاسبه کند و براساس ظرفیت واقعی سخت‌افزار تصمیم بگیرد.

این پیشنهاد یک توسعه اجرایی مشخص برای معماری‌های 034، 038 و 066 است، نه یک موتور مدیریت منابع جدید.

## **۱. مشکل واقعی در سرورهای هوش مصنوعی**

حافظه GPU فقط برای نگهداری وزن‌های مدل استفاده نمی‌شود.

### **GPU Memory Architecture**

نمونه فرضی یک GPU با ظرفیت ۲۴ GiB

8 GB

3 GB

11 GB

2 GB

Model Weights

**8 GiB**

Runtime & Temporary Buffers

**3 GiB**

KV Cache

**11 GiB**

Safety Reserve

**2 GiB**

تقسیم‌بندی فرضی؛ مقادیر واقعی باید از موتور اجرایی و سخت‌افزار استخراج شوند.

با افزایش طول سوالات، منابع علمی ارسالی به مدل و پاسخ‌های تولیدشده، حافظه KV Cache نیز می‌تواند افزایش یابد.

مستندات رسمی [vLLM](https://docs.vllm.ai/en/stable/configuration/optimization/?utm_source=chatgpt.com) تأیید می‌کنند که کمبود فضای KV Cache می‌تواند موجب توقف موقت درخواست‌ها و محاسبه مجدد آن‌ها شود؛ عملیاتی که تأخیر پاسخ‌دهی را افزایش می‌دهد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.vllm.ai\&sz=32)

vLLM



بنابراین مدار نباید تنها براساس فیصدی مصرف GPU تصمیم بگیرد.

## **۲. محاسبه واقعی هزینه حافظه هر توکن**

برای یک Transformer متعارف با ساختار Full Attention، حافظه تقریبی KV Cache هر توکن از فرمول زیر محاسبه می‌شود:

\\[ M\_{token}=2\times L\times H\_{kv}\times D\times B \\]

| پارامتر | مفهوم                    |
| ------- | ------------------------ |
| L       | تعداد لایه‌های Attention |
| Hkv     | تعداد KV Heads           |
| D       | ابعاد هر Head            |
| B       | تعداد بایت هر مقدار KV   |
| 2       | حافظه Key و Value        |

برای یک مدل فرضی دارای ۳۲ لایه، ۸ KV Head، ابعاد Head برابر ۱۲۸ و دقت FP16:

\\[ 2\times32\times8\times128\times2 \\]

\\[ =131072\ Bytes=128\ KiB \\]

در چنین مدلی، هر توکن تقریباً ۱۲۸ کیلوبایت حافظه KV نیاز دارد.

| مجموع توکن‌های درخواست | حافظه تقریبی KV |
| ---------------------- | --------------- |
| 512                    | 64 MiB          |
| 1,024                  | 128 MiB         |
| 2,048                  | 256 MiB         |
| 4,096                  | 512 MiB         |
| 8,192                  | 1 GiB           |
| 16,384                 | 2 GiB           |

این فرمول برای تمام معماری‌های مدل یکسان نیست. مدل‌های دارای Sliding Window، Hybrid Attention و معماری‌های متفاوت باید پروفایل حافظه اختصاصی داشته باشند.

## **۳. شبیه‌ساز ظرفیت واقعی سرور**

### **Inference Capacity Calculator**

GPU VRAM

8 GB16 GB24 GB48 GB80 GB

حجم وزن‌های مدل

**8 GiB**

Runtime و حافظه احتیاطی

**5 GiB**

Attention Layers

**32**

KV Heads

**8**

KV Cache Precision

8-bit16-bit32-bit

Input Tokens

**2,048**

Maximum Output Tokens

**1,024**

Available KV Memory

# **11.00 GiB**

Memory per Token

# **128 KiB**

Memory per Request

# **384 MiB**

ظرفیت نظری درخواست همزمان

# **29**

Head Dimension برابر ۱۲۸ فرض شده است. محاسبه صرفاً ظرفیت نظری حافظه را نشان می‌دهد، نه سرعت یا ظرفیت تضمین‌شده سرور. سربار بلوک‌ها، Prefix Sharing و محدودیت محاسباتی لحاظ نشده‌اند.

## **۴. الگوریتم عملی پذیرش درخواست**

مدار باید پیش از اجرای مدل، درخواست را از مراحل زیر عبور دهد.

**Request Classification**

تشخیص نوع و پیچیدگی سوال

**Model Selection**

انتخاب مدل واجد شرایط علمی

**Exact Tokenization**

محاسبه تعداد واقعی توکن‌های ورودی

**Resource Estimation**

تخمین حافظه، Prefill و Decode

**Admission Control**

بررسی ظرفیت و رزرو منابع

**Resource Availability Decision**

ظرفیت کافی

**Admit Request**

اجرای درخواست

ظرفیت ناکافی

**Queue / Qualified Fallback**

انتظار یا مسیر معتبر جایگزین

### **الگوریتم MADAR-ALG-078-001**

```
1. Select a scientifically qualified model.
2. Tokenize the complete model input.
3. Determine the required output budget.
4. Validate the model context limit.
5. Estimate KV cache requirements.
6. Estimate prefill and decode costs.
7. Check backend capacity and telemetry.
8. Check user quota and request priority.
9. Atomically acquire a resource lease.
10. Submit the request to the backend.
11. Monitor actual resource consumption.
12. Reconcile estimated and actual costs.
13. Release resources after completion.
```

مرحله نهم اهمیت ویژه دارد. اگر چندین درخواست همزمان ظرفیت آزاد را بررسی کنند، ممکن است همه تصور کنند حافظه کافی وجود دارد. رزرو منابع باید به‌صورت اتمیک انجام شود تا این مشکل ایجاد نشود.

## **۵. تفکیک هزینه Prefill و Decode**

این دو مرحله نباید با یک معیار مشترک محاسبه شوند.

| ویژگی         | Prefill         | Decode                   |
| ------------- | --------------- | ------------------------ |
| وظیفه         | پردازش ورودی    | تولید پاسخ               |
| عامل مهم      | طول Context     | طول پاسخ و Context موجود |
| گلوگاه متداول | قدرت محاسباتی   | پهنای باند حافظه         |
| معیار         | Input Tokens/s  | Output Tokens/s          |
| بهینه‌سازی    | Chunked Prefill | Continuous Batching      |

در vLLM، قابلیت Chunked Prefill برای تقسیم ورودی‌های بزرگ و ترکیب آن‌ها با عملیات Decode استفاده می‌شود. تنظیم بودجه توکن‌های هر Batch نیز بر تأخیر و ظرفیت پردازش تأثیر می‌گذارد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.vllm.ai\&sz=32)

vLLM



### **تصمیم مهندسی مدار**

مدار باید برای هر درخواست حداقل سه بودجه مستقل در Resource Governor داشته باشد:

- KV Memory Budget
- Prefill Compute Budget
- Decode Compute Budget

در نتیجه، حتی اگر حافظه کافی وجود داشته باشد اما ظرفیت محاسباتی اشباع شده باشد، مدار می‌تواند پذیرش درخواست‌های جدید را محدود کند.

## **۶. سیستم تطبیقی کنترل ظرفیت**

پیشنهاد می‌کنم از یک کنترل‌کننده سبک و قطعی Rust استفاده کنیم که به فراخوانی مدل هوش مصنوعی نیاز نداشته باشد.

| وضعیت                      | اقدام                                |
| -------------------------- | ------------------------------------ |
| حافظه کافی و تأخیر پایین   | افزایش تدریجی ظرفیت                  |
| افزایش تأخیر پاسخ          | کاهش ظرفیت پذیرش                     |
| افزایش Preemption          | کاهش درخواست‌های همزمان              |
| افزایش زمان انتظار         | بررسی گلوگاه و مسیر جایگزین          |
| نزدیک شدن به محدودیت حافظه | توقف پذیرش درخواست سنگین             |
| خطای OOM                   | توقف پذیرش، بازیابی و بازتنظیم بودجه |

الگوریتم پیشنهادی برای نسخه اولیه **AIMD — Additive Increase, Multiplicative Decrease** است.

برای مثال، در شرایط پایدار ظرفیت به‌آرامی افزایش پیدا کند، اما هنگام ازدحام به‌صورت محسوس کاهش یابد.

مقادیر افزایش، کاهش و فاصله زمانی تنظیم باید از Benchmark استخراج شوند. استفاده از Hysteresis نیز برای جلوگیری از تغییرات مکرر و ناپایداری کنترل‌کننده ضروری است.

## **۷. Fair Scheduling**

اگر کاربران دارای سوالات کوتاه و طولانی باشند، نباید یک کاربر با Context بسیار بزرگ تمام ظرفیت مدل را اشغال کند.

پیشنهاد استفاده از **Deficit Round Robin** در صف پذیرش Rust است.

برخلاف صف ساده FIFO، هزینه تقریبی درخواست در زمان تخصیص نوبت در نظر گرفته می‌شود. همچنین باید از انتظار نامحدود سوالات سنگین با مکانیزم Aging جلوگیری شود.

محدودیت‌های علمی معماری 016 و صلاحیت کاربران معماری 047 همچنان پابرجا خواهند بود.

## **۸. کالیبراسیون هزینه واقعی مدل**

مدار باید برای هر مدل و سخت‌افزار یک Performance Profile بسازد.

| Input Tokens | Output Tokens | Concurrency |
| ------------ | ------------- | ----------- |
| 512          | 256           | 1           |
| 1,024        | 512           | 2           |
| 2,048        | 512           | 4           |
| 4,096        | 1,024         | 8           |
| 8,192        | 1,024         | 16          |

این جدول تنها نمونه اولیه نقاط آزمایش است.

برای هر ترکیب، مدار موارد زیر را اندازه‌گیری می‌کند: مصرف حافظه، زمان اولین توکن، سرعت تولید توکن، زمان تکمیل پاسخ، Preemption و خطاهای حافظه.

نتایج به‌صورت یک پروفایل نسخه‌بندی‌شده ثبت می‌شوند تا تصمیمات بعدی براساس عملکرد اندازه‌گیری‌شده باشند، نه صرفاً فرمول نظری.

## **۹. تکنالوژی‌های اجرایی**

| تکنالوژی                              | کاربرد                       | اولویت       |
| ------------------------------------- | ---------------------------- | ------------ |
| Hugging Face Tokenizers               | شمارش دقیق توکن‌ها در Rust   | حیاتی        |
| Tokio Semaphore                       | محدودسازی همزمانی            | حیاتی        |
| Rust Atomics / Mutex                  | رزرو هماهنگ منابع            | حیاتی        |
| nvml-wrapper                          | دریافت اطلاعات GPUهای NVIDIA | بالا         |
| Prometheus                            | دریافت شاخص‌های Backend      | حیاتی        |
| Reqwest                               | ارتباط با موتور مدل          | بالا         |
| SQLx                                  | ثبت پروفایل عملکرد           | بالا         |
| Deficit Round Robin                   | عدالت در صف پذیرش            | بالا         |
| AIMD                                  | کنترل تطبیقی ظرفیت           | آزمایشی      |
| Exponentially Weighted Moving Average | تخمین روند مصرف منابع        | بالا         |
| PagedAttention                        | مدیریت بلوک‌های KV           | معماری موجود |
| Chunked Prefill                       | کنترل ورودی‌های طولانی       | معماری موجود |
| KV Cache Quantization                 | کاهش مصرف حافظه              | مشروط        |
| KV Cache Offloading                   | انتقال بخشی از حافظه به RAM  | مشروط        |

مستندات [Hugging Face Cache Strategies](https://huggingface.co/docs/transformers/kv_cache?utm_source=chatgpt.com) نشان می‌دهند که Offloading می‌تواند مصرف حافظه GPU را کاهش دهد، اما انتقال اطلاعات میان CPU و GPU ممکن است سرعت تولید پاسخ را کاهش دهد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face



بنابراین Offloading نباید بدون آزمایش به‌عنوان تنظیم پیش‌فرض فعال شود.

## **۱۰. Resource Cost DNA**

```
{
  "request_id": "REQ-000125",
  "model_id": "MASTER-001",
  "runtime_profile_id": "PROFILE-001",
  "input_tokens": 2048,
  "max_output_tokens": 1024,
  "estimated_kv_bytes": 402653184,
  "estimated_prefill_ms": null,
  "estimated_decode_ms": null,
  "resource_lease_id": null,
  "actual_input_tokens": null,
  "actual_output_tokens": null,
  "actual_latency_ms": null,
  "priority": "user_request",
  "admission_status": "pending"
}
```

این ساختار به Resource Lease و Task DNA موجود متصل خواهد شد.

## **۱۱. تقسیم دقیق مسئولیت Rust و موتور مدل**

این بخش از نظر پیاده‌سازی بسیار مهم است.

| مسئولیت Rust                 | مسئولیت Inference Backend |
| ---------------------------- | ------------------------- |
| انتخاب مدل                   | اجرای محاسبات مدل         |
| تعیین اولویت                 | تخصیص داخلی بلوک‌های KV   |
| محاسبه بودجه درخواست         | Continuous Batching       |
| پذیرش درخواست                | اجرای GPU Kernels         |
| مدیریت سهم کاربران           | Prefill و Decode          |
| نظارت بر عملکرد              | مدیریت داخلی حافظه مدل    |
| تصمیم‌گیری برای مسیر جایگزین | گزارش شاخص‌های اجرایی     |

**Rust نباید مدیریت داخلی KV Cache موتور vLLM یا SGLang را دوباره پیاده‌سازی کند.**

این کار باعث پیچیدگی، ناسازگاری و احتمال کاهش عملکرد می‌شود. Rust مسئول پذیرش و هماهنگی است؛ موتور تخصصی مدل مسئول اجرای واقعی محاسبات GPU خواهد بود.

## **۱۲. ساختار پروژه**

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── orchestration/
│       │   └── madar-scheduler/
│       │       └── src/
│       │           ├── admission/
│       │           │   ├── token_budget.rs
│       │           │   ├── cost_estimator.rs
│       │           │   ├── capacity_controller.rs
│       │           │   ├── fair_queue.rs
│       │           │   └── reservation.rs
│       │           └── resource_leases/
│       └── processing/
│           └── madar-inference/
│               └── src/
│                   ├── memory/
│                   │   └── kv_estimation.rs
│                   ├── profiling/
│                   └── telemetry/
├── configuration/
│   └── admission_policies/
├── tests/
│   └── inference_admission/
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-078.md
    └── algorithms/
        └── MADAR-ALG-078-001.md
```

## **۱۳. مدیریت در ویب‌سایت**

## **Inference Admission Control Center**

Settings → Resource Governance → Inference Admission

KV Cache Utilization

# **—**

Active Requests

# **—**

Reserved Tokens

# **—**

Available Token Budget

# **—**

Prefill Throughput

# **—**

Decode Throughput

# **—**

P95 Latency

# **—**

Preemption Count

# **—**

OOM Events

# **—**

Queue Waiting Time

# **—**

Estimation Error

# **—**

Admission Rate

# **—**

**Admission Policies**

Adaptive Concurrency

Configurable

Token-Based Accounting

Required

Fair Scheduling

Configurable

Memory Reservation

Required

Scientific Quality Gate

Protected

Automatic Profiling

Configurable

نمونه طراحی پنل مدیریت؛ هنوز پیاده‌سازی نشده است.

## **۱۴. آزمایش عملی و اثبات کارایی**

سه روش باید روی سخت‌افزار یکسان و مجموعه سوالات یکسان مقایسه شوند.

| روش         | نحوه پذیرش                                    |
| ----------- | --------------------------------------------- |
| Baseline A  | Scheduler داخلی Backend بدون کنترل اضافی مدار |
| Baseline B  | محدودیت ثابت تعداد درخواست‌ها                 |
| Candidate C | پذیرش تطبیقی براساس توکن و منابع              |

آزمایش باید سوالات کوتاه، متوسط، طولانی، ترکیبی و فشار ناگهانی را در چهار زبان رسمی مدار شامل شود.

معیارهای اصلی:

| معیار               | شرط پذیرش پیشنهادی                          |
| ------------------- | ------------------------------------------- |
| Goodput             | افزایش پاسخ‌های معتبر در محدوده زمانی مطلوب |
| P95 Latency         | رعایت SLO تعیین‌شده                         |
| OOM                 | عدم وقوع در محدوده بار آزمایش‌شده           |
| Preemption          | کاهش نسبت به Baseline                       |
| Fairness            | عدم انتظار نامحدود کاربران                  |
| Scientific Accuracy | عدم کاهش اعتبار علمی                        |
| Estimation Accuracy | خطای قابل قبول تخمین منابع                  |
| Controller Overhead | کمتر بودن هزینه کنترل از منفعت آن           |

اگر Scheduler داخلی Backend به‌تنهایی عملکرد بهتری داشته باشد، مدار نباید کنترل‌کننده اضافی را تحمیل کند.

## **۱۵. Architecture Compatibility**

| معماری                         | نحوه همکاری              |
| ------------------------------ | ------------------------ |
| ARCH-016 Adaptive Thinking     | تعیین نیاز محاسباتی سوال |
| ARCH-023 Cognitive Prefix      | استفاده از Prefix Cache  |
| ARCH-033 Model Cascade         | انتخاب مدل واجد شرایط    |
| ARCH-034 Inference Management  | مدیریت اجرای مدل         |
| ARCH-035 Context Compression   | کاهش توکن بدون حذف شواهد |
| ARCH-038 Resource Governor     | تخصیص و رزرو منابع       |
| ARCH-047 User Management       | سهم و صلاحیت کاربران     |
| ARCH-049 Model-Agnostic Core   | استقلال از موتور مدل     |
| ARCH-062 Quality Assurance     | آزمایش کارایی            |
| ARCH-064 Hardware Intelligence | پروفایل سخت‌افزار        |
| ARCH-065 Numerical Precision   | محاسبه هزینه دقت عددی    |
| ARCH-066 Model Residency       | بررسی حضور مدل در حافظه  |
| ARCH-071 Workload Isolation    | حفاظت منابع Production   |
| ARCH-075 Pipeline Execution    | هماهنگی مراحل پردازش     |

**بررسی تکرار:** این پیشنهاد از نظر مفهومی با معماری‌های 034 و 038 همپوشانی مستقیم دارد. به همین دلیل آن را به‌عنوان مشخصات اجرایی تخصصی Admission Control پیشنهاد می‌کنم، نه یک موتور مستقل.

## **۱۶. ارزیابی نهایی پیشنهاد**

| ویژگی                 | ارزیابی                               |
| --------------------- | ------------------------------------- |
| شماره سند             | MADAR-ARCH-078                        |
| پشتوانه مهندسی        | A برای تکنالوژی‌های موجود             |
| ترکیب اختصاصی مدار    | D                                     |
| سازگاری با Rust       | بسیار بالا                            |
| نیاز به مدل اضافی     | ندارد                                 |
| نیاز به دیتابیس مستقل | ندارد                                 |
| هزینه اجرایی          | نیازمند اندازه‌گیری                   |
| منابع رسمی            | vLLM و Hugging Face، بررسی آنلاین شده |
| اولویت                | حیاتی                                 |
| وضعیت                 | در انتظار تأیید                       |

**محدودیت فعلی:** هنوز سخت‌افزار نهایی، مدل اصلی و Backend مدار مشخص نشده‌اند؛ بنابراین نمی‌توان تعداد واقعی کاربران همزمان یا میزان افزایش سرعت را تضمین کرد.

این پیشنهاد مستقیماً یکی از اهداف بنیادی مدار را دنبال می‌کند: پاسخ‌دهی به بیشترین تعداد کاربران با کمترین منابع ممکن، بدون قربانی کردن اعتبار علمی پاسخ‌ها.
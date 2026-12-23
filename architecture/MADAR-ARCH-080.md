وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار.

# **MADAR-ARCH-080**

## **Evidence-Conditioned Knowledge Distillation & Selective Teacher Supervision — ECKD**

**معماری انتقال هدفمند هوشمندی استاد به معاون، همراه با نظارت علمی انتخابی.**

این پیشنهاد به یکی از بنیادی‌ترین مشکلات توسعه معاون مربوط می‌شود.

اگر معاون برای یادگیری هر مسئله مجبور باشد از مدل اصلی سوال کند و مدل اصلی برای هر مسئله یک پاسخ طولانی تولید نماید، هزینه آموزش بسیار بالا خواهد رفت.

از طرف دیگر، اگر معاون صرفاً پاسخ‌های مدل اصلی را تقلید کند، ممکن است اشتباهات استاد را نیز یاد بگیرد و پیشرفت آن محدود به توانایی‌های استاد باقی بماند.

پیشنهاد من این است که مدار یک سیستم آموزشی مبتنی بر **انتقال مهارت، شواهد علمی، اصلاح هدفمند و استفاده انتخابی از استاد** داشته باشد.

در این معماری، معاون ابتدا تلاش می‌کند مسئله را خودش حل کند. استاد فقط در بخش‌هایی وارد می‌شود که معاون واقعاً به آموزش یا اصلاح نیاز دارد.

## **۱. تفاوت آموزش سنتی و آموزش انتخابی معاون**

**Traditional Distillation**

Training Question

Master Model

Complete Answer

Deputy Training

معاون عمدتاً از پاسخ‌های تولیدشده استاد یاد می‌گیرد.

**MADAR Selective Distillation**

Training Question

Deputy Attempt

Evidence Verification

Targeted Correction

Deputy Improvement

معاون ابتدا تلاش می‌کند و سپس متناسب با ضعف خود آموزش می‌بیند.

در روش مدار، استاد تنها تولیدکننده جواب نیست؛ بلکه یکی از منابع آموزشی معاون برای اصلاح ضعف‌های مشخص خواهد بود.

## **۲. پشتوانه علمی و عملی**

این پیشنهاد براساس تکنالوژی‌هایی است که دارای تحقیقات علمی و پیاده‌سازی واقعی هستند.

### **Knowledge Distillation — KD**

تحقیق سال ۲۰۱۵ جفری هینتون، اوریول وینیالس و جف دین، انتقال قابلیت‌های مدل‌های بزرگ یا مجموعه‌ای از مدل‌ها به مدل کوچک‌تر را بررسی کرده است. این تحقیق همچنین کاربرد موفق روش Distillation در یک سیستم تجاری تشخیص گفتار را گزارش می‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



منبع: [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531?utm_source=chatgpt.com)

### **Generalized Knowledge Distillation — GKD**

در این روش، مدل دانش‌آموز تنها با پاسخ‌های از قبل تولیدشده استاد آموزش نمی‌بیند؛ بلکه پاسخ‌های تولیدشده خودش نیز با استفاده از بازخورد استاد به داده آموزشی تبدیل می‌شوند.

این روش برای کاهش تفاوت میان شرایط آموزش و شرایط اجرای واقعی مدل طراحی شده و در وظایفی مانند ترجمه، خلاصه‌سازی و استدلال حسابی مورد آزمایش قرار گرفته است.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face



منبع: [Hugging Face — GKD Trainer](https://huggingface.co/docs/trl/gkd_trainer?utm_source=chatgpt.com)

### **On-Policy Distillation**

در این تکنالوژی، مدل دانش‌آموز پاسخ تولید می‌کند و استاد توزیع احتمالات توکن‌های آن را ارزیابی می‌نماید. پیاده‌سازی‌های موجود در TRL امکان استفاده از موتور تولید vLLM و محاسبه بخش‌بندی‌شده تابع هزینه را نیز فراهم می‌کنند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face



منبع: [Hugging Face — Distillation Trainer](https://huggingface.co/docs/trl/main/distillation_trainer?utm_source=chatgpt.com)

**نتیجه مهندسی:** لازم نیست الگوریتم‌های بنیادی Distillation را از ابتدا اختراع کنیم. مدار می‌تواند از پیاده‌سازی‌های موجود استفاده کند و سیستم اختصاصی انتخاب استاد، اعتبارسنجی علمی و مدیریت یادگیری را در Rust توسعه دهد.

## **۳. ساختار آموزشی پنج‌مرحله‌ای**

## **1**

**Independent Attempt**

معاون بدون دریافت جواب استاد مسئله را حل می‌کند.

## **2**

**Scientific Verification**

شواهد، شرایط، منابع و نتیجه بررسی می‌شوند.

## **3**

**Weakness Localization**

بخش دقیق ضعف معاون شناسایی می‌شود.

## **4**

**Selective Teacher Intervention**

استاد تنها آموزش موردنیاز را فراهم می‌کند.

## **5**

**Independent Retesting**

معاون با مسائل جدید و مشابه آزمایش می‌شود.

## **۴. سطوح مداخله استاد**

تمام اشتباهات معاون به یک اندازه نیازمند پردازش مدل اصلی نیستند.

| سطح | نوع مداخله                     | هزینه نسبی |
| --- | ------------------------------ | ---------- |
| S0  | بدون مداخله استاد              | بسیار کم   |
| S1  | اصلاح با قوانین قطعی Rust      | بسیار کم   |
| S2  | معرفی منبع یا مفهوم فراموش‌شده | کم         |
| S3  | اصلاح یک ادعا یا مرحله مشخص    | متوسط      |
| S4  | ارائه پاسخ علمی کامل استاد     | بالا       |
| S5  | بررسی چند استاد و متخصص علمی   | بسیار بالا |

برای مثال، اگر معاون منبع صحیح را پیدا کرده اما شماره صفحه را اشتباه نوشته باشد، نیازی نیست استاد تمام پاسخ را دوباره تولید کند.

Rust می‌تواند شماره صفحه را از Metadata معتبر بررسی و اصلاح کند.

اما اگر معاون در شناخت ماهیت مسئله و استدلال علمی دچار اشتباه شده باشد، مداخله عمیق‌تر استاد ضروری خواهد بود.

## **۵. انتقال مهارت به‌جای حفظ جواب**

پیشنهاد می‌کنم Distillation در مدار به هشت بخش تقسیم شود.

| شناسه  | نوع انتقال                | قابلیت موردنظر                  |
| ------ | ------------------------- | ------------------------------- |
| KD-001 | Intent Distillation       | درک هدف کاربر                   |
| KD-002 | Retrieval Distillation    | انتخاب منابع مناسب              |
| KD-003 | Evidence Distillation     | تشخیص شواهد معتبر               |
| KD-004 | Reasoning Distillation    | یادگیری روش‌های علمی قابل بررسی |
| KD-005 | Context Distillation      | درک شرایط و استثناها            |
| KD-006 | Response Distillation     | تولید پاسخ کامل و روان          |
| KD-007 | Uncertainty Distillation  | تشخیص ناکافی بودن اطلاعات       |
| KD-008 | Verification Distillation | تشخیص و اصلاح اشتباهات          |

هر بخش باید دارای مجموعه داده، معیار ارزیابی و تاریخچه آموزشی مشخص باشد.

منظور از انتقال استدلال، انتقال روش‌ها، مقدمات علمی، شواهد و مراحل قابل بررسی است؛ نه استخراج افکار پنهان مدل استاد.

## **۶. الگوریتم ریاضی آموزش**

در Distillation کلاسیک، علاوه بر پاسخ صحیح، توزیع احتمالات مدل استاد نیز می‌تواند برای آموزش استفاده شود.

\\[ L\_{total}=\alpha L\_{verified}+(1-\alpha)L\_{KD} \\]

که در آن:

- \\(L\_{verified}\\): هزینه آموزش براساس پاسخ‌های علمی تأییدشده.
- \\(L\_{KD}\\): هزینه تفاوت میان توزیع احتمالات استاد و معاون.
- \\(\alpha\\): وزن نسبی دو روش آموزشی.

برای مدل‌های دارای واژگان سازگار، یکی از صورت‌های متداول هزینه Distillation عبارت است از:

\\[ L\_{KD}=T^2D\_{KL}(p_T\parallel p_S) \\]

در اینجا \\(T\\) دمای آموزشی، \\(p_T\\) توزیع استاد و \\(p_S\\) توزیع معاون است.

**تصمیم مهم:** اگر پاسخ استاد از نظر علمی تأیید نشده باشد، نباید صرفاً به دلیل احتمال بالای توکن‌های آن وارد آموزش شود. همچنین تطبیق مستقیم احتمالات توکن میان مدل‌های دارای Tokenizer متفاوت نیازمند روش‌های سازگار ویژه است.

## **۷. Selective Teacher Supervision Algorithm**

### **MADAR-ALG-080-001**

```
1. Select an approved training task.
2. Load the relevant knowledge snapshot.
3. Identify the target capability.
4. Generate an independent deputy attempt.
5. Verify claims against approved evidence.
6. Locate the specific failure.
7. Estimate the required supervision level.
8. Select the cheapest qualified teacher.
9. Request targeted correction if necessary.
10. Independently validate the correction.
11. Register the approved training sample.
12. Train an isolated candidate deputy.
13. Evaluate unseen scientific problems.
14. Test previous capabilities.
15. Compare quality and resource efficiency.
16. Approve or reject the candidate.
17. Register the evolution history.
```

اگر معاون در مرحله پنجم موفق شود، ممکن است اصلاً نیازی به فراخوانی استاد نباشد.

البته بخشی از نمونه‌های موفق نیز باید به‌صورت مستقل و تصادفی بررسی شوند تا ضعف سیستم اعتبارسنجی باعث ثبت موفقیت‌های کاذب نشود.

## **۸. شبیه‌ساز هزینه استفاده از استاد**

### **Teacher Supervision Cost Simulator**

تعداد مسائل آموزشی

**10,000**

موفقیت مستقل معاون

**60%**

موارد قابل اصلاح هدفمند

**70%**

توکن پاسخ کامل استاد

**1000**

توکن اصلاح هدفمند

**200**

توکن‌های تولیدی استاد در روش معمولی

# **10,000,000**

توکن‌های تولیدی استاد در روش انتخابی

# **1,760,000**

وظایف مستقل معاون

# **6,000**

اصلاحات هدفمند استاد

# **2,800**

پاسخ‌های کامل استاد

# **1,200**

کاهش نظری توکن تولیدی استاد

# **82.4%**

این محاسبه فرضی است و هزینه پردازش معاون، ورودی استاد، اعتبارسنجی، آموزش وزن‌ها و ارزیابی تصادفی را شامل نمی‌شود. کاهش توکن استاد الزاماً به همان میزان کاهش هزینه کل آموزش نیست.

## **۹. Multi-Teacher Capability Distillation**

مطابق معماری 049، مدار می‌تواند چندین مدل داشته باشد و مدل اصلی تنها استاد معاون نباشد.

| نوع استاد                 | مسئولیت آموزشی                 |
| ------------------------- | ------------------------------ |
| Master Model              | تحلیل و استدلال پیچیده         |
| Language Specialist       | زبان دری، پشتو، عربی و انگلیسی |
| Retrieval Specialist      | بازیابی دانش                   |
| Evidence Specialist       | بررسی شواهد                    |
| Mathematical Specialist   | محاسبات و منطق                 |
| External AI Teacher       | قابلیت‌های مجاز تکمیلی         |
| Human Scientific Reviewer | اعتبارسنجی تخصصی               |
| Rust Rule Engine          | قواعد قطعی و قابل آزمایش       |

انتخاب استاد باید براساس Capability Registry انجام شود.

ممکن است یک مدل در زبان عربی عملکرد بهتری داشته باشد و مدل دیگری در درک زبان دری. مدار باید بتواند از قابلیت تخصصی هرکدام استفاده کند، بدون اینکه تمام وظایف را به بزرگ‌ترین مدل واگذار نماید.

هیچ‌کدام از این استادها اجازه ندارند مستقیماً اطلاعات تأییدنشده را وارد دانش معتبر مدار کنند.

## **۱۰. سه روش اجرایی متناسب با منابع سخت‌افزاری**

| روش                      | شرایط استفاده                                     |
| ------------------------ | ------------------------------------------------- |
| Text-Based Distillation  | استاد فقط پاسخ متنی ارائه می‌کند                  |
| Logit-Based Distillation | دسترسی مجاز به احتمالات توکن‌های سازگار وجود دارد |
| On-Policy Distillation   | منابع کافی برای تولید و آموزش تطبیقی وجود دارد    |

### **پیشنهاد برای نسخه ابتدایی مدار**

ابتدا Text-Based Distillation همراه با SFT و نمونه‌های اصلاح‌شده معماری 079 اجرا شود.

این روش ساده‌تر است و الزاماً نیاز ندارد استاد و معاون به‌صورت همزمان در حافظه GPU حضور داشته باشند.

در مراحل بعدی، در صورت وجود سخت‌افزار مناسب و مدل‌های سازگار، Logit-Based و On-Policy Distillation آزمایش شوند.

این تصمیم از تحمیل هزینه سنگین آموزشی در ابتدای پروژه جلوگیری می‌کند.

## **۱۱. جلوگیری از تقلید اشتباهات استاد**

مدار باید چهار مرجع مستقل را از یکدیگر تفکیک کند.

**Teacher Output**

پیشنهاد آموزشی استاد

**Deputy Output**

تلاش مستقل معاون

**Knowledge Base**

مرجع علمی معتبر

**Independent Evaluation**

آزمایش مستقل

**Scientific Validation Gate**

تصمیم براساس شواهد، نه مقام استاد

**Approved Learning Experience**

اگر معاون پاسخ صحیح ارائه کند و استاد پاسخ اشتباه، مدار باید بتواند براساس شواهد معتبر، پاسخ معاون را تأیید کند.

این قابلیت برای هدف بلندمدت معماری 025، یعنی امکان پیشی گرفتن معاون از استاد در قابلیت‌های مشخص، اهمیت بنیادی دارد.

## **۱۲. Distillation Experience DNA**

```
{
  "distillation_id": "KD-000125",
  "task_id": "TASK-000281",
  "capability_id": "CAP-00125",
  "teacher_model_id": "MASTER-001",
  "deputy_version": "DEPUTY-V12",
  "knowledge_snapshot_id": "KB-V28",
  "student_attempt_id": "ATTEMPT-001",
  "failure_type": "missing_exception",
  "supervision_level": "S3",
  "distillation_method": "text_based",
  "evidence_ids": [],
  "correction_id": null,
  "teacher_input_tokens": null,
  "teacher_output_tokens": null,
  "scientific_validation": "pending",
  "training_allowed": false,
  "evaluation_references": [],
  "status": "pending"
}
```

این شناسنامه به Experience Memory، Learning Data Registry، Model Registry و Capability Registry موجود متصل خواهد شد.

هیچ حافظه موازی و مستقلی ایجاد نمی‌شود.

## **۱۳. تکنالوژی‌های پیشنهادی**

| تکنالوژی                           | کاربرد                   | بلوغ            |
| ---------------------------------- | ------------------------ | --------------- |
| Knowledge Distillation             | انتقال قابلیت مدل        | A/B             |
| Sequence-Level Distillation        | آموزش براساس پاسخ        | A/B             |
| Generalized Knowledge Distillation | یادگیری از خروجی معاون   | B               |
| On-Policy Distillation             | آموزش براساس عملکرد فعلی | B               |
| Soft Target Learning               | انتقال احتمالات          | A/B             |
| KL Divergence                      | محاسبه تفاوت توزیع‌ها    | A               |
| Jensen-Shannon Divergence          | تابع هزینه جایگزین       | A/B             |
| Selective Supervision              | کاهش مداخله غیرضروری     | D در ترکیب مدار |
| Multi-Teacher Distillation         | استفاده از چند استاد     | B               |
| Error-Driven Distillation          | آموزش براساس ضعف         | B/D             |
| Capability Distillation            | انتقال قابلیت‌های تخصصی  | D در طراحی مدار |
| Experience Replay                  | جلوگیری از فراموشی       | معماری موجود    |
| LoRA / QLoRA                       | کاهش هزینه آموزش         | معماری موجود    |

## **۱۴. تقسیم مسئولیت Rust و Python**

| بخش                    | تکنالوژی                  | مسئولیت                 |
| ---------------------- | ------------------------- | ----------------------- |
| Training Orchestration | Rust + Tokio              | مدیریت چرخه آموزش       |
| Teacher Selection      | Rust                      | انتخاب استاد واجد شرایط |
| Evidence Validation    | Rust + مدل‌های معتبر      | بررسی علمی              |
| Resource Management    | Rust                      | تخصیص منابع             |
| Dataset Management     | Rust + SQLx               | مدیریت داده آموزشی      |
| Tokenization           | Rust Tokenizers           | آماده‌سازی اطلاعات      |
| Weight Training        | PyTorch                   | آموزش وزن‌ها            |
| Distillation Training  | Hugging Face TRL          | اجرای الگوریتم آموزشی   |
| Adapter Training       | PEFT                      | آموزش Adapter           |
| Model Serving          | vLLM / Backend واجد شرایط | اجرای مدل               |
| Model Registration     | Rust                      | ثبت نسخه و صلاحیت       |

کتابخانه‌های TRL برای Distillation دارای بخش‌های آزمایشی نیز هستند و رابط‌های آن‌ها ممکن است تغییر کنند. بنابراین باید نسخه مورد استفاده ثابت شده و پشت Model Adapter مدار قرار گیرد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://huggingface.co\&sz=32)

Hugging Face



## **۱۵. ساختار پروژه**

مطابق ساختار مادر پروژه، این معماری داخل سیستم آموزشی موجود توسعه داده می‌شود.

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── learning/
│       │   └── madar-learning/
│       │       └── src/
│       │           └── distillation/
│       │               ├── mod.rs
│       │               ├── teacher_selection.rs
│       │               ├── supervision.rs
│       │               ├── student_attempt.rs
│       │               ├── correction.rs
│       │               ├── sample_validation.rs
│       │               ├── training_control.rs
│       │               └── metrics.rs
│       └── intelligence/
│           └── madar-evaluation/
│               └── src/
│                   └── distillation_evaluation/
├── learning/
│   ├── datasets/
│   │   └── distillation/
│   └── training/
│       └── distillation/
│           ├── text_based/
│           ├── logit_based/
│           └── on_policy/
├── configuration/
│   └── distillation_policies/
├── tests/
│   └── distillation/
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-080.md
    └── algorithms/
        └── MADAR-ALG-080-001.md
```

تمام تکنالوژی‌ها باید در Technology Registry موجود ثبت شوند. مواردی که قبلاً شناسه MADAR-TECH دریافت کرده‌اند، نباید مجدداً به‌عنوان تکنالوژی مستقل ثبت شوند.

## **۱۶. مدیریت در ویب‌سایت**

## **Deputy Intelligence — Distillation Center**

Model Resources → Deputy Intelligence Center → Distillation

Independent Success Rate

# **—**

Teacher Intervention Rate

# **—**

Approved Corrections

# **—**

Teacher Token Consumption

# **—**

Scientific Accuracy

# **—**

Qualified Capabilities

# **—**

Training Efficiency

# **—**

Retention Accuracy

# **—**

Active Teachers

# **—**

Rejected Samples

# **—**

**Training Management**

Teacher Registry

Supervision Policies

Distillation Methods

Independent Attempts

Targeted Corrections

Scientific Review

Training Datasets

Capability Transfer

Model Comparison

Evolution History

**Mandatory Policies**

Scientific Validation

Protected

Knowledge Firewall

Protected

Independent Evaluation

Protected

Anti-Forgetting

Protected

Data Governance

Protected

طرح مفهومی پنل؛ اعداد واقعی پس از پیاده‌سازی نمایش داده خواهند شد.

ادمین می‌تواند استادها، روش آموزشی، بودجه منابع، سطح مداخله، برنامه‌های آموزشی و نسخه‌های آزمایشی را مدیریت کند؛ اما اجازه غیرفعال کردن قوانین اجباری علمی و امنیتی را ندارد.

## **۱۷. Architecture Compatibility**

| معماری قبلی                        | نحوه همکاری                              |
| ---------------------------------- | ---------------------------------------- |
| ARCH-019 Evidence Intelligence     | اعتبارسنجی آموزش                         |
| ARCH-021 Knowledge Firewall        | جلوگیری از یادگیری ادعاهای فاقد پشتوانه  |
| ARCH-024 Deputy Intelligence       | توسعه معاون                              |
| ARCH-025 Generational Evolution    | پیشرفت فراتر از استاد در قابلیت‌های مشخص |
| ARCH-026 Reward & Penalty          | اصلاح رفتار                              |
| ARCH-027 Madar Academy             | تولید تمرین آموزشی                       |
| ARCH-029 Parallel Laboratory       | آموزش نسخه آزمایشی                       |
| ARCH-033 Model Cascade             | انتخاب استاد واجد شرایط                  |
| ARCH-038 Resource Governor         | مدیریت منابع آموزش                       |
| ARCH-041 External Intelligence     | استفاده مجاز از استادهای خارجی           |
| ARCH-042 Atomic Evolution          | انتشار نسخه تأییدشده                     |
| ARCH-048 Preference Learning       | بهبود پاسخ‌دهی                           |
| ARCH-049 Model-Agnostic Core       | استقلال از مدل استاد                     |
| ARCH-051 Capability Registry       | ثبت قابلیت منتقل‌شده                     |
| ARCH-052 Generalization            | انتقال روش به مسائل جدید                 |
| ARCH-053 Anti-Forgetting           | حفظ قابلیت‌های گذشته                     |
| ARCH-054 Growth Planning           | انتخاب موضوع آموزش                       |
| ARCH-056 Error Diagnosis           | تشخیص محل نیاز به استاد                  |
| ARCH-057 Multilingual Intelligence | آموزش چهار زبان                          |
| ARCH-058 Data Governance           | مدیریت داده معتبر                        |
| ARCH-062 Quality Assurance         | اثبات پیشرفت                             |
| ARCH-066 Model Residency           | مدیریت حضور مدل‌ها در حافظه              |
| ARCH-074 Reproducibility           | بازسازی شرایط آموزش                      |
| ARCH-076 Knowledge Mastery         | اندازه‌گیری تسلط                         |
| ARCH-079 Contrastive Learning      | آموزش تشخیص تفاوت‌های علمی               |

### **بررسی تکرار و تضاد**

Knowledge Distillation قبلاً در معماری‌های 024، 026 و 041 تأیید شده بود. بنابراین معماری 080 جایگزین آن‌ها نیست؛ بلکه مشخصات اجرایی عمیق‌تر همان تکنالوژی را تعریف می‌کند.

| معماری | مسئولیت مشخص                           |
| ------ | -------------------------------------- |
| 024    | ساختار دائمی معاون                     |
| 026    | قوانین یادگیری                         |
| 054    | انتخاب موضوع یادگیری                   |
| 056    | تشخیص علت ضعف                          |
| 079    | آموزش تفکیک نمونه‌های مشابه            |
| 080    | انتقال هدفمند قابلیت از استاد به معاون |

موتور آموزشی، حافظه، Scheduler و سیستم ارزیابی جدید و موازی ایجاد نمی‌شود.

## **۱۸. برنامه اثبات کارایی**

پیشنهاد می‌کنم پنج نسخه آموزشی با مدل اولیه، داده‌های آزمایشی و بودجه محاسباتی قابل مقایسه ارزیابی شوند.

| نسخه | روش آموزشی                            |
| ---- | ------------------------------------- |
| A    | معاون بدون آموزش اختصاصی              |
| B    | SFT با پاسخ کامل استاد                |
| C    | SFT با اصلاحات هدفمند                 |
| D    | ترکیب آموزش تقابلی و اصلاح هدفمند     |
| E    | On-Policy Distillation همراه با شواهد |

### **معیارهای پذیرش**

| معیار                        | هدف                          |
| ---------------------------- | ---------------------------- |
| Scientific Accuracy          | افزایش دقت علمی              |
| Evidence Grounding           | حفظ اعتبار منابع             |
| Teacher Dependency           | کاهش وابستگی به استاد        |
| Capability Gain per GPU Hour | افزایش یادگیری به ازای هزینه |
| Independent Success Rate     | افزایش موفقیت مستقل          |
| Generalization               | موفقیت در مسائل جدید         |
| Retention                    | حفظ قابلیت‌های قبلی          |
| Multilingual Quality         | حفظ کیفیت چهار زبان          |
| Production Latency           | کاهش هزینه پاسخ‌دهی          |
| Training Cost                | کاهش هزینه کل آموزش          |

پیشنهاد می‌کنم معیار جدید زیر نیز در ARCH-062 ثبت شود:

### **Verified Intelligence Gain per Compute Unit**

\\[ Efficiency=\frac{\Delta Qualified\ Capability\ Score}{Training\ GPU\ Hours} \\]

این معیار میزان پیشرفت قابلیت‌های تأییدشده را نسبت به منابع آموزشی مصرف‌شده اندازه‌گیری می‌کند. امتیاز قابلیت باید از آزمایش مستقل به دست آید و کاهش اعتبار علمی نمی‌تواند با افزایش سرعت جبران شود.

## **۱۹. ارزیابی نهایی پیشنهاد**

| ویژگی                  | ارزیابی                       |
| ---------------------- | ----------------------------- |
| شماره سند              | MADAR-ARCH-080                |
| اهمیت بنیادی           | بسیار بالا                    |
| افزایش کیفیت پاسخ      | پتانسیل بالا                  |
| توسعه معاون            | پتانسیل بسیار بالا            |
| کاهش وابستگی به استاد  | هدف اصلی                      |
| افزایش سرعت Production | مشروط به موفقیت معاون         |
| پشتوانه علمی           | Level A/B                     |
| ترکیب اختصاصی مدار     | Level D                       |
| منابع علمی             | در این پاسخ آنلاین بررسی شدند |
| سازگاری با Rust        | بالا                          |
| اولویت اجرایی          | حیاتی                         |
| وضعیت                  | در انتظار تأیید               |

**محدودیت‌ها:** مدل اصلی، مدل آموزشی معاون و سخت‌افزار نهایی هنوز انتخاب نشده‌اند. در نتیجه روش دقیق Distillation، هزینه آموزش و میزان پیشرفت قابل تضمین نیست. ساختار فایل‌ها نیز پیشنهادی است و باید پیش از پیاده‌سازی با اسناد کامل معماری مادر تطبیق داده شود.

این معماری می‌تواند یکی از ستون‌های اصلی توسعه معاون باشد؛ زیرا هدف آن تنها کوچک‌سازی مدل نیست، بلکه افزایش قابلیت‌های مستقل معاون با مصرف هدفمند منابع آموزشی است.

**معاون باید به‌تدریج از یادگیری تمام پاسخ‌ها به یادگیری روش حل مسائل، از تقلید استاد به تشخیص مستقل و از وابستگی دائمی به استاد به استقلال علمیِ آزمایش‌شده حرکت کند.**
وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار.

# **MADAR-ARCH-082**

## **Calibrated Selective Verification & Risk-Based Execution — CSVR**

**معماری اعتبارسنجی علمی تطبیقی براساس ریسک اشتباه و اطمینان کالیبره‌شده.**

اکنون مدار دارای معماری‌های متعددی برای بررسی علمی پاسخ‌ها است؛ اما اگر تمام این بررسی‌ها برای هر سوال اجرا شوند، ممکن است خود سیستم اعتبارسنجی به بزرگ‌ترین عامل کندی مدار تبدیل شود.

از طرف دیگر، اگر برای افزایش سرعت بررسی‌های علمی را حذف کنیم، اعتبار مدار به خطر خواهد افتاد.

راه‌حل پیشنهادی من این است که مدار یاد بگیرد **کدام ادعا به چه نوع بررسی، چه مقدار پردازش و چه سطحی از نظارت علمی نیاز دارد.**

در این معماری هیچ ادعای علمی بدون اعتبارسنجی منتشر نمی‌شود؛ اما هزینه اعتبارسنجی متناسب با ماهیت ادعا و ریسک اشتباه آن تعیین خواهد شد.

## **۱. تفکیک انواع ادعاهای علمی**

تمام ادعاها به یک اندازه پیچیده نیستند.

| نوع ادعا                 | روش بررسی مناسب            |
| ------------------------ | -------------------------- |
| نقل مستقیم از کتاب       | تطبیق متن و منبع           |
| نام نویسنده و شماره صفحه | بررسی Metadata توسط Rust   |
| محاسبه عددی              | اجرای الگوریتم قطعی        |
| تعریف علمی               | بررسی ارتباط تعریف و شواهد |
| توضیح یک مفهوم           | بررسی معنایی               |
| مقایسه دیدگاه‌ها         | بررسی منابع هر دیدگاه      |
| استنتاج علمی             | بررسی مقدمات و نتیجه       |
| مسئله فقهی جدید          | بررسی عمیق شرایط و شواهد   |

برای بررسی شماره صفحه یک کتاب، نباید مدل دارای میلیاردها پارامتر را فراخوانی کنیم؛ درحالی‌که بررسی یک استنتاج علمی پیچیده ممکن است به قابلیت‌های مدل اصلی نیاز داشته باشد.

## **۲. معماری اجرایی اعتبارسنجی**

**Response IR — ARCH-081**

پاسخ ساختاریافته همراه با شناسه ادعاها و شواهد

**Mandatory Validation Gate**

ساختار، امنیت، منابع، نسخه و صلاحیت دسترسی

**Risk & Verification Router**

انتخاب ارزان‌ترین روش واجد شرایط اعتبارسنجی

**V1 — Deterministic**

الگوریتم‌های Rust

**V2 — Lightweight**

مدل تخصصی سبک

**V3 — Deputy**

بررسی علمی معاون

**V4 — Master**

بررسی عمیق مدل اصلی

**Final Scientific Gate**

تأیید، اصلاح، بررسی عمیق‌تر یا اعلام ناکافی بودن شواهد

مدار برای هر ادعا از سطح مناسب شروع می‌کند. اگر نتیجه بررسی کافی نباشد، به سطح بالاتر مراجعه خواهد کرد.

## **۳. پشتوانه علمی واقعی**

### **Selective Classification**

تحقیق Geifman و El-Yaniv در سال ۲۰۱۷ نشان می‌دهد که سیستم‌های یادگیری ماشین می‌توانند با خودداری از تصمیم‌گیری در موارد نامطمئن، میان میزان پوشش وظایف و میزان خطا تعادل برقرار کنند. این روش روی مجموعه‌داده‌های CIFAR و ImageNet آزمایش شده است.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://papers.neurips.cc\&sz=32)

papers.neurips.cc



منبع: [Selective Classification for Deep Neural Networks](https://papers.nips.cc/paper/2017/hash/4a8423d5e91fda00bb7e46540e2b0cf1-Abstract.html?utm_source=chatgpt.com)

### **Conformal Risk Control**

این تحقیق روش‌هایی برای کنترل آماری ریسک مدل‌ها براساس داده‌های کالیبراسیون و توابع هزینه مشخص ارائه می‌کند. کاربردهای آن در پردازش زبان طبیعی و بینایی ماشین نیز بررسی شده‌اند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



منبع: [Conformal Risk Control](https://arxiv.org/abs/2208.02814?utm_source=chatgpt.com)

### **Learn Then Test**

این تحقیق چارچوبی برای تنظیم و آزمایش مدل‌های پیش‌بینی با معیارهای آماری مشخص ارائه می‌کند، بدون اینکه الزاماً نیاز به آموزش مجدد وزن‌های مدل باشد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



منبع: [Learn Then Test: Calibrating Predictive Algorithms to Achieve Risk Control](https://arxiv.org/abs/2110.01052?utm_source=chatgpt.com)

این سه منبع در همین پاسخ از طریق جستجوی آنلاین بررسی شدند.

البته تضمین‌های آماری این تحقیقات تحت شرایط مشخص برقرار هستند و نمی‌توان آن‌ها را مستقیماً به صحت تمام پاسخ‌های علمی و فقهی مدار تعمیم داد.

## **۴. Risk Feature Extraction**

مدار نباید برای تعیین ریسک یک پاسخ صرفاً از مدل بپرسد که چقدر به پاسخ خودش اطمینان دارد.

ریسک باید براساس شاخص‌های قابل بررسی محاسبه شود.

| شاخص                     | کاربرد                    |
| ------------------------ | ------------------------- |
| Evidence Coverage        | میزان پوشش شواهد ضروری    |
| Source Integrity         | اعتبار و نسخه منابع       |
| Condition Coverage       | پوشش شرایط مسئله          |
| Contradiction Status     | وجود شواهد متعارض         |
| Retrieval Agreement      | سازگاری نتایج بازیابی     |
| Capability Qualification | صلاحیت آزمایش‌شده معاون   |
| Historical Error Rate    | میزان اشتباهات قبلی       |
| Language Competency      | تسلط در زبان مورد استفاده |
| Novelty Detection        | جدید بودن نوع مسئله       |
| Distribution Shift       | تفاوت با مسائل آزمایش‌شده |
| Claim Dependency         | تأثیر ادعا بر نتیجه نهایی |
| Scientific Consequence   | اهمیت پیامد اشتباه        |

این شاخص‌ها از معماری‌های موجود استخراج می‌شوند. نیازی به ساخت یک مدل بزرگ دیگر برای محاسبه ریسک نیست.

## **۵. Hard Gates در مقابل Risk Score**

این تفکیک از نظر علمی بسیار مهم است.

**Hard Gates**

قوانین غیرقابل عبور

منبع نامعتبر

شواهد ضروری مفقود

نسخه منسوخ

عدم صلاحیت دسترسی

تضاد علمی حل‌نشده

**Risk Score**

انتخاب عمق بررسی

پیچیدگی ادعا

سابقه عملکرد

نوع استدلال

تازگی مسئله

صلاحیت اعتبارسنج

امتیاز بالای اطمینان نمی‌تواند نقض قوانین اجباری را جبران کند.

## **۶. Confidence Calibration**

فرض کنیم معاون در ۱۰۰۰ مسئله اعلام کرده است که ۹۰ درصد به پاسخ‌های خود اطمینان دارد؛ اما تنها ۷۰۰ پاسخ واقعاً صحیح بوده‌اند.

در این حالت اطمینان معاون کالیبره نیست.

### **Confidence Calibration**

Ideal

Before Calibration

After Calibration

نمودار فرضی برای نمایش مفهوم کالیبراسیون، نه عملکرد واقعی معاون.

مدار باید تخمین اطمینان را براساس نتایج مستقل گذشته اصلاح کند.

روش پیشنهادی برای شروع، استفاده از جدول‌های آماری ساده و سپس Logistic Calibration یا Isotonic Regression در صورت اثبات ضرورت است.

## **۷. Risk-Coverage Optimization**

هدف تنها کاهش اشتباهات نیست؛ زیرا سیستمی که به هیچ سوالی پاسخ ندهد نیز اشتباه کمی خواهد داشت.

مدار باید همزمان سه معیار را بهینه کند:

\\[ Coverage=\frac{N\_{accepted}}{N\_{total}} \\]

\\[ Risk=\frac{N\_{incorrect}}{N\_{accepted}} \\]

\\[ Cost=\frac{Total\ Compute}{N\_{total}} \\]

هدف، افزایش پوشش پاسخ‌های معتبر و کاهش هزینه محاسباتی، در محدوده ریسک پذیرفته‌شده است.

### **Risk-Coverage Curve**

BaselineCandidate

0%4%8%12%16%2040608090100

داده‌های فرضی. منحنی پایین‌تر نشان‌دهنده ریسک کمتر در میزان پوشش یکسان است.

## **۸. شبیه‌ساز هزینه اعتبارسنجی**

### **Verification Cost Simulator**

تعداد ادعاهای علمی

**1,000**

موارد قابل بررسی قطعی با Rust

**45%**

سهم مدل سبک از موارد باقی‌مانده

**35%**

سهم معاون از موارد باقی‌مانده

**15%**

Rust

**45.0%**

Lightweight Verifier

**19.3%**

Deputy

**5.4%**

Master

**30.4%**

هزینه فرضی بررسی تمام ادعاها با استاد

# **100,000 units**

هزینه فرضی اعتبارسنجی تطبیقی

# **32,873 units**

کاهش نظری هزینه

# **67.1%**

واحدهای هزینه ۱، ۵، ۲۰ و ۱۰۰ فرضی هستند. هزینه مسیریابی، بررسی‌های مشترک، خطاهای اعتبارسنج و ارجاع مجدد لحاظ نشده‌اند. این شبیه‌سازی اثبات افزایش سرعت نیست.

## **۹. جلوگیری از تکرار اعتبارسنجی**

یکی از بهینه‌سازی‌های مهم این معماری، استفاده مجدد از نتایج معتبر بررسی‌های قبلی است.

اگر یک ادعای علمی با همان متن، همان شرایط، همان منابع و همان نسخه دانش قبلاً بررسی شده باشد، مدار می‌تواند نتیجه بررسی قبلی را در محدوده مجاز استفاده کند.

کلید پیشنهادی:

```
VerificationKey =
    ClaimHash
  + EvidenceHash
  + ConditionHash
  + KnowledgeVersion
  + VerificationPolicyVersion
  + ValidatorVersion
  + SecurityScope
```

این قابلیت باید از Cache و Dependency Tracking موجود استفاده کند.

اگر حتی یکی از شرایط مؤثر تغییر کند، نتیجه قبلی نباید بدون بررسی مجدد پذیرفته شود.

## **۱۰. الگوریتم اجرایی**

### **MADAR-ALG-082-001**

```
1. Load the validated response structure.
2. Resolve the active intelligence snapshot.
3. Execute mandatory validation gates.
4. Identify claim type and dependencies.
5. Check reusable verification results.
6. Extract measurable risk features.
7. Resolve the qualified verification policy.
8. Select the cheapest eligible verifier.
9. Execute scientific verification.
10. Evaluate verification sufficiency.
11. Escalate unresolved claims if required.
12. Revalidate affected dependencies.
13. Approve, repair or abstain.
14. Register verification metrics.
15. Register eligible learning experiences.
```

اگر مدار به دلیل کمبود منابع نتواند بررسی ضروری را انجام دهد، درخواست باید منتظر بماند یا پاسخ محدود و معتبر دریافت کند. کمبود منابع مجوز کاهش اعتبار علمی نیست.

## **۱۱. تأثیر بر آموزش معاون**

معاون باید علاوه بر پاسخ‌دهی، توانایی تشخیص حدود صلاحیت خودش را نیز توسعه دهد.

| تجربه                  | هدف آموزشی                |
| ---------------------- | ------------------------- |
| Correct Acceptance     | پذیرش صحیح ادعای معتبر    |
| Correct Rejection      | رد صحیح ادعای نامعتبر     |
| False Acceptance       | اصلاح پذیرش اشتباه        |
| False Rejection        | جلوگیری از رد شواهد معتبر |
| Correct Escalation     | مراجعه ضروری به استاد     |
| Unnecessary Escalation | کاهش وابستگی غیرضروری     |
| Correct Abstention     | تشخیص ناکافی بودن شواهد   |
| Overconfidence         | اصلاح اطمینان بیش از حد   |

معاون نباید صرفاً برای کاهش مراجعه به استاد پاداش دریافت کند؛ زیرا ممکن است برای دریافت پاداش، اشتباهات خود را نادیده بگیرد.

پاداش استقلال تنها پس از تأیید علمی و آزمایش مستقل قابل ثبت است.

## **۱۲. Verification Decision DNA**

```
{
  "verification_id": "VER-000125",
  "claim_id": "C4",
  "snapshot_id": "SNAPSHOT-028",
  "capability_id": "CAP-00125",
  "claim_type": "conditional_inference",
  "risk_profile_id": "RISK-001",
  "calibration_version": "CAL-V3",
  "mandatory_gates_passed": true,
  "estimated_error_probability": null,
  "verification_level": "V3",
  "validator_version": "DEPUTY-V12",
  "evidence_ids": [],
  "dependency_ids": [],
  "verification_result": "pending",
  "escalation_required": null,
  "elapsed_ms": null,
  "audit_status": "pending"
}
```

این شناسنامه به Answer DNA و Evaluation Registry موجود متصل می‌شود. دیتابیس مستقلی برای آن ایجاد نخواهد شد.

## **۱۳. تکنالوژی‌ها و الگوریتم‌ها**

| تکنالوژی                      | مسئولیت                     | اولویت   |
| ----------------------------- | --------------------------- | -------- |
| Selective Classification      | تصمیم‌گیری یا ارجاع         | حیاتی    |
| Confidence Calibration        | اصلاح تخمین اطمینان         | حیاتی    |
| Risk-Coverage Analysis        | ارزیابی سیاست بررسی         | حیاتی    |
| Logistic Calibration          | کالیبراسیون سبک             | بالا     |
| Isotonic Regression           | کالیبراسیون غیرخطی          | مشروط    |
| Conformal Risk Control        | کنترل آماری ریسک            | تحقیقاتی |
| Out-of-Distribution Detection | تشخیص مسائل ناآشنا          | بالا     |
| Verification Memoization      | استفاده مجدد از بررسی معتبر | بالا     |
| Stratified Random Auditing    | بررسی مستقل نمونه‌ها        | حیاتی    |
| Brier Score                   | اندازه‌گیری کیفیت احتمالات  | بالا     |
| Drift Detection               | تشخیص تغییر عملکرد          | بالا     |
| Sequential Testing            | بررسی مرحله‌ای آماری        | مشروط    |

تمام این تکنالوژی‌ها مطابق MADAR-RULE-TECH-001 در Technology Registry موجود ثبت یا به شناسه قبلی متصل می‌شوند.

### **کتابخانه‌های Rust**

| کتابخانه   | کاربرد                      |
| ---------- | --------------------------- |
| `statrs`   | محاسبات آماری               |
| `ndarray`  | پردازش شاخص‌ها در صورت نیاز |
| `Moka`     | Cache نتایج معتبر           |
| `Petgraph` | وابستگی ادعاها              |
| `Serde`    | قراردادهای اطلاعات          |
| `SQLx`     | تاریخچه اعتبارسنجی          |
| `Tokio`    | هماهنگی وظایف               |
| `Tracing`  | نظارت اجرایی                |
| `Proptest` | آزمایش قوانین و حالات مرزی  |

نسخه ابتدایی می‌تواند تنها با ساختارهای استاندارد Rust، قواعد قطعی و آمار ساده پیاده‌سازی شود.

## **۱۴. ساختار پروژه و کدها**

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── foundation/
│       │   └── madar-contracts/
│       │       └── src/types/
│       │           └── verification.rs
│       ├── intelligence/
│       │   ├── madar-evidence/
│       │   │   └── src/
│       │   │       └── verification/
│       │   │           ├── mod.rs
│       │   │           ├── risk_features.rs
│       │   │           ├── routing.rs
│       │   │           ├── sufficiency.rs
│       │   │           └── escalation.rs
│       │   └── madar-evaluation/
│       │       └── src/
│       │           └── calibration/
│       │               ├── risk_coverage.rs
│       │               ├── calibration.rs
│       │               ├── auditing.rs
│       │               └── drift.rs
│       └── learning/
│           └── madar-learning/
│               └── src/
│                   └── distillation/
│                       └── supervision.rs
├── configuration/
│   └── verification_policies/
├── tests/
│   └── selective_verification/
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-082.md
    └── algorithms/
        └── MADAR-ALG-082-001.md
```

فایل `supervision.rs` همان فایل معماری 080 است و تنها توسعه داده می‌شود.

نام و مسیر دقیق crate مربوط به Evidence باید با Architecture Registry نهایی تطبیق داده شود تا ماژول تکراری ایجاد نشود.

### **قرارداد نوع‌دار تصمیم اعتبارسنجی**

```
pub enum VerificationDecision {
    Verified(VerificationReceipt),
    Escalate(VerificationLevel),
    Repair(ClaimId),
    InsufficientEvidence,
}
```

این قرارداد باعث می‌شود وضعیت «نیازمند بررسی بیشتر» با وضعیت «تأییدشده» اشتباه گرفته نشود.

## **۱۵. ساختار قوانین**

| شناسه پیشنهادی | قانون                                          |
| -------------- | ---------------------------------------------- |
| VER-001        | اعتبارسنجی علمی اجباری است.                    |
| VER-002        | اطمینان مدل به‌تنهایی کافی نیست.               |
| VER-003        | اعتبارسنج باید صلاحیت آزمایش‌شده داشته باشد.   |
| VER-004        | ادعای نامطمئن باید بررسی عمیق‌تر شود.          |
| VER-005        | تغییر نسخه موجب بازبینی نتایج وابسته شود.      |
| VER-006        | کاهش منابع نباید اعتبار علمی را کاهش دهد.      |
| VER-007        | نمونه‌های پذیرفته‌شده باید مستقلاً ممیزی شوند. |
| VER-008        | کالیبراسیون باید نسخه‌بندی شود.                |
| VER-009        | تغییر عملکرد موجب بازبینی سیاست شود.           |
| VER-010        | استقلال معاون تنها با نتایج معتبر تأیید شود.   |

این قوانین به Policy Engine موجود اضافه می‌شوند و موتور قوانین مستقلی ایجاد نخواهد شد.

## **۱۶. مدیریت و نظارت در ویب‌سایت**

## **Scientific Verification Monitor**

Settings → Intelligence Center → Scientific Verification

Verified Claims

# **—**

False Acceptance Rate

# **—**

Verification Coverage

# **—**

Calibration Error

# **—**

Master Escalations

# **—**

Deputy Verifications

# **—**

Rust Verifications

# **—**

Verification Cache Hits

# **—**

Average Verification Time

# **—**

Scientific Risk

# **—**

Independent Audits

# **—**

Detected Drift

# **—**

**Verification Policy Management**

Mandatory Scientific Gates

Protected

Verifier Qualification

Required

Calibration Profiles

Manage

Escalation Policies

Manage

Random Audit Rate

Configure

Risk-Coverage Reports

View

Verification History

View

نمونه طراحی پنل موجود مدار؛ بدون اضافه کردن گزینه جدید به Sidebar.

جزئیات بررسی هر پاسخ نیز در Message → Response Diagnostics نمایش داده می‌شود.

## **۱۷. Architecture Compatibility**

| معماری                             | نحوه همکاری            |
| ---------------------------------- | ---------------------- |
| ARCH-016 Adaptive Thinking         | تعیین عمق پردازش       |
| ARCH-019 Evidence Intelligence     | اعتبارسنجی علمی اصلی   |
| ARCH-021 Knowledge Firewall        | قوانین غیرقابل عبور    |
| ARCH-022 Contextual Jurisprudence  | تشخیص شرایط            |
| ARCH-024 Deputy Intelligence       | توسعه قابلیت بررسی     |
| ARCH-026 Reward & Penalty          | آموزش رفتار معتبر      |
| ARCH-033 Model Cascade             | انتخاب اعتبارسنج       |
| ARCH-036 Truth Maintenance         | وابستگی ادعاها         |
| ARCH-037 Process Reward            | ارزیابی عملیات علمی    |
| ARCH-038 Resource Governor         | مدیریت هزینه           |
| ARCH-042 Atomic Evolution          | ثبات نسخه‌ها           |
| ARCH-051 Capability Registry       | صلاحیت اعتبارسنج       |
| ARCH-056 Error Diagnosis           | شناسایی اشتباهات       |
| ARCH-057 Multilingual Intelligence | کالیبراسیون چهار زبان  |
| ARCH-058 Data Governance           | استقلال داده آزمایش    |
| ARCH-062 Quality Assurance         | اثبات کارایی           |
| ARCH-067 Policy Compilation        | اجرای قوانین           |
| ARCH-074 Reproducibility           | بازسازی تصمیمات        |
| ARCH-076 Knowledge Mastery         | میزان تسلط             |
| ARCH-078 Resource Accounting       | محاسبه هزینه بررسی     |
| ARCH-079 Contrastive Learning      | آموزش تشخیص اشتباه     |
| ARCH-080 Selective Distillation    | کاهش وابستگی به استاد  |
| ARCH-081 Structured Response       | قرارداد ادعاها و شواهد |

### **جلوگیری از تکرار معماری**

| معماری | مسئولیت مشخص                                    |
| ------ | ----------------------------------------------- |
| 019    | آیا ادعای علمی معتبر است؟                       |
| 033    | کدام مدل واجد شرایط است؟                        |
| 081    | پاسخ چگونه ساختاربندی می‌شود؟                   |
| 082    | برای اثبات اعتبار ادعا چه میزان بررسی لازم است؟ |

معماری 082 یک سیاست اجرایی در سیستم Evidence Intelligence موجود است؛ نه یک موتور مستقل هوش مصنوعی.

## **۱۸. برنامه پیاده‌سازی تدریجی**

| مرحله   | فعالیت                           | پیچیدگی       |
| ------- | -------------------------------- | ------------- |
| Phase 1 | تفکیک بررسی‌های قطعی و معنایی    | کم            |
| Phase 2 | ثبت هزینه و نتایج اعتبارسنجی     | کم            |
| Phase 3 | استفاده مجدد از بررسی‌های معتبر  | کم تا متوسط   |
| Phase 4 | کالیبراسیون آماری و ارجاع تطبیقی | متوسط         |
| Phase 5 | آموزش معاون به‌عنوان اعتبارسنج   | متوسط تا بالا |
| Phase 6 | آزمایش Conformal Risk Control    | تحقیقاتی      |

پیشنهاد می‌کنم مراحل اول تا سوم قبل از توسعه الگوریتم‌های آماری پیچیده اجرا شوند؛ زیرا ممکن است بخش قابل توجهی از منفعت عملی با همان روش‌های ساده به دست آید.

## **۱۹. معیارهای اثبات کارایی**

سه نسخه باید با یکدیگر مقایسه شوند: اعتبارسنجی کامل توسط مدل اصلی، اعتبارسنجی مرحله‌ای با قواعد ثابت و اعتبارسنجی تطبیقی کالیبره‌شده.

| معیار                   | شرط پذیرش                       |
| ----------------------- | ------------------------------- |
| False Acceptance Rate   | عدم افزایش اشتباهات پذیرفته‌شده |
| Scientific Completeness | حفظ پوشش علمی                   |
| Verification Cost       | کاهش هزینه کل                   |
| P95 Latency             | کاهش یا حفظ تأخیر               |
| Master Calls            | کاهش فراخوانی غیرضروری          |
| Deputy Independence     | افزایش صلاحیت مستقل             |
| Calibration Error       | کاهش خطای تخمین                 |
| Language Consistency    | حفظ کیفیت چهار زبان             |
| Cache Integrity         | عدم استفاده از بررسی منسوخ      |
| Stability               | عدم افزایش خرابی                |
| Code Maintainability    | عدم پیچیدگی ناموجه              |

اگر روش تطبیقی نتواند نسبت به قواعد ساده منفعت معناداری ایجاد کند، نباید وارد Production شود.

## **۲۰. ارزیابی نهایی**

### **MADAR-ARCH-082**

افزایش کیفیت علمی

پتانسیل افزایش سرعت

آموزش معاون

کاهش مصرف منابع

ساختارمندی

قابلیت نظارت

سادگی نسخه ابتدایی

سازگاری با Rust

ارزیابی مهندسی پیشنهادی، نه نتایج آزمایش واقعی.

پشتوانه تحقیقاتی

**Level B**

ترکیب اختصاصی مدار

**Level D**

موتور مستقل جدید

**نیاز ندارد**

دیتابیس جدید

**نیاز ندارد**

اولویت

**حیاتی**

وضعیت

در انتظار تأیید

محدودیت فعلی این است که هنوز Benchmark اختصاصی مدار، داده‌های کالیبراسیون و مدل‌های نهایی در اختیار نداریم. همچنین پیش از کدنویسی باید تمام مسیرها و قراردادهای پیشنهادی با متن کامل اسناد معماری مادر تطبیق داده شوند؛ ثبت در حافظه جایگزین مستندسازی کامل و نسخه‌بندی‌شده پروژه نیست.

**اصل بنیادی این معماری: مدار نباید برای بررسی مسائل ساده از منابع پیچیده استفاده کند و نباید مسائل پیچیده را با بررسی ساده تأیید کند. هوشمندی واقعی در انتخاب دقیق میزان پردازش موردنیاز، همراه با حفظ اعتبار علمی است.**
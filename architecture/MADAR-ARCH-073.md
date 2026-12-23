# **MADAR-ARCH-073**

وضعیت رسمی: تأییدشده توسط کاربر؛ پیاده‌سازی در انتظار.

## **Intelligence Incremental Computation & Derived State — IICDS**

معماری محاسبات افزایشی و به‌روزرسانی هدفمند اطلاعات مشتق‌شده.

مدار به‌صورت مداوم دانش، تجربیات، قابلیت‌ها، آمار عملکرد و اطلاعات مدیریتی خود را توسعه خواهد داد.

فرض کنیم مدار دارای یک میلیون تجربه ثبت‌شده است و یک تجربه جدید به حافظه اضافه می‌شود. برای محاسبه میزان موفقیت معاون، نباید مجبور باشیم تمام یک میلیون تجربه را دوباره بررسی کنیم.

پیشنهاد من این است که **مدار بتواند نتیجه محاسبات قبلی خود را نگهداری کند و هنگام تغییر اطلاعات، فقط بخش‌هایی از نتیجه را که تحت تأثیر قرار گرفته‌اند به‌روزرسانی نماید.**

این پیشنهاد به‌خصوص برای فعالیت دائمی معاون و نمایش اطلاعات زنده در ویب‌سایت اهمیت دارد.

## **۱. تفاوت محاسبات کامل و افزایشی**

**Full Recalculation**

**1,000,000 Records**

1 New Record

**Recalculate 1,000,001 Records**

محاسبه مجدد تمام اطلاعات

**Incremental Computation**

**Previous Result**

**1 New Record**

**Apply Delta**

محاسبه تغییر جدید

**Updated Result**

نتیجه به‌روزشده بدون محاسبه کامل

مثال مفهومی برای محاسباتی که قابلیت به‌روزرسانی افزایشی دارند.

## **۲. مثال عملی برای معاون مدار**

فرض کنیم معاون دارای اطلاعات عملکرد زیر است:

### **Deputy Intelligence Statistics**

Completed Tasks

# **1,000,000**

Successful Tasks

# **950,000**

Failed Tasks

# **50,000**

Success Rate

# **95%**

تعداد وظایف جدید

**10,000**

درصد موفقیت وظایف جدید

**98%**

نتیجه به‌روزشده معاون

# **95.030%**

تعداد کل وظایف: 1,010,000اعداد فرضی هستند. میزان موفقیت به‌تنهایی معیار هوشمندی یا اعتبار علمی معاون نیست.

در این مثال تنها تعداد وظایف جدید و تعداد موفقیت‌های جدید به نتایج قبلی اضافه می‌شوند.

## **۳. کاربرد در بخش‌های مختلف مدار**

| بخش                   | محاسبات افزایشی                 |
| --------------------- | ------------------------------- |
| Knowledge Base        | آمار منابع و تغییرات            |
| Cognitive Atlas       | به‌روزرسانی روابط متأثر         |
| Fast A&Q              | تعداد استفاده و ارزیابی پاسخ‌ها |
| Deputy Intelligence   | آمار قابلیت‌ها و عملکرد         |
| Experience Memory     | آمار تجربیات جدید               |
| Learning Center       | پیشرفت برنامه‌های آموزشی        |
| Reward & Penalty      | محاسبه امتیازات معتبر           |
| Capability Registry   | وضعیت ارزیابی قابلیت‌ها         |
| Resource Governor     | آمار مصرف منابع                 |
| Users                 | آمار استفاده کاربران            |
| Architecture Registry | وضعیت نیازمندی‌ها               |
| System Health         | شاخص‌های عملکرد سیستم           |

## **۴. Derived State Architecture**

مدار باید میان اطلاعات اصلی و اطلاعات مشتق‌شده تفاوت قائل شود.

**Authoritative Data**

اطلاعات اصلی و معتبر مدار

**Change Detection**

تشخیص تغییرات ثبت‌شده

**Dependency Tracking**

شناسایی نتایج تحت تأثیر

**Incremental Computation**

محاسبه تغییرات ضروری

Statistics

Dashboards

Derived Views

اطلاعات مشتق‌شده نباید جایگزین اطلاعات اصلی شوند. اگر نتیجه مشتق‌شده خراب شود، مدار باید بتواند آن را از اطلاعات معتبر اصلی بازسازی کند.

## **۵. تکنالوژی‌های پیشنهادی**

| تکنالوژی                     | مسئولیت                         | ارتباط با Rust |
| ---------------------------- | ------------------------------- | -------------- |
| Incremental Computation      | محاسبه تغییرات                  | مستقیم         |
| Differential Dataflow        | پردازش تغییرات افزایشی          | بومی Rust      |
| Timely Dataflow              | مدیریت جریان محاسبات            | بومی Rust      |
| Salsa                        | محاسبات افزایشی وابسته به ورودی | بومی Rust      |
| Materialized Views           | نگهداری نتایج محاسبات           | PostgreSQL     |
| Incremental View Maintenance | به‌روزرسانی نتایج مشتق‌شده      | ترکیبی         |
| Change Data Capture          | تشخیص تغییرات اطلاعات           | ترکیبی         |
| Delta Processing             | پردازش تفاوت نسخه‌ها            | مستقیم         |
| Dependency Tracking          | تشخیص نتایج متأثر               | مستقیم         |
| Event-Driven Computation     | محاسبه براساس رویداد            | مستقیم         |
| Transactional Outbox         | ثبت مطمئن تغییرات               | معماری موجود   |
| SQLx                         | ارتباط با دیتابیس               | بومی Rust      |
| Petgraph                     | تحلیل وابستگی‌ها                | بومی Rust      |

## **۶. پشتوانه علمی و تجربه عملی**

[**Differential Dataflow**](https://github.com/TimelyDataflow/differential-dataflow?utm_source=chatgpt.com)

یک چارچوب مبتنی بر Rust برای محاسبات افزایشی روی مجموعه‌های اطلاعاتی متغیر است. این تکنالوژی برای پردازش تغییرات و محاسبات وابسته به داده طراحی شده است.

[**Salsa — Incremental Computation**](https://salsa-rs.github.io/salsa/?utm_source=chatgpt.com)

چارچوب محاسبات افزایشی Rust که برای مدیریت وابستگی میان ورودی‌ها و نتایج محاسباتی طراحی شده است. این خانواده تکنالوژی در پروژه rust-analyzer نیز سابقه استفاده دارد.

[**Materialize**](https://materialize.com/docs/?utm_source=chatgpt.com)

نمونه یک سیستم واقعی پردازش اطلاعات است که از محاسبات افزایشی برای به‌روز نگهداشتن نتایج Queryها استفاده می‌کند.

[**PostgreSQL Materialized Views**](https://www.postgresql.org/docs/current/rules-materializedviews.html?utm_source=chatgpt.com)

امکان ذخیره نتایج محاسبات برای استفاده مجدد را فراهم می‌کند. البته Materialized View استاندارد PostgreSQL به‌صورت خودکار محاسبات افزایشی انجام نمی‌دهد.

این منابع شناخته‌شده هستند، اما در این پاسخ بررسی آنلاین مجدد نشده‌اند. استفاده از Differential Dataflow یا Salsa نیز باید با Benchmark اختصاصی مدار توجیه شود.

## **۷. Derived State DNA**

```
{
  "derived_state_id": "DS-000125",
  "state_type": "capability_statistics",
  "source_id": "CAPABILITY-001",
  "source_version": 15,
  "last_processed_event": 98521,
  "update_mode": "incremental",
  "dependency_ids": [
    "CAPABILITY-001",
    "EVALUATION-REGISTRY"
  ],
  "consistency_status": "valid",
  "rebuild_allowed": true,
  "status": "active"
}
```

هر نتیجه مشتق‌شده باید دارای منشأ، نسخه، وابستگی‌ها و امکان بازسازی باشد.

## **۸. روش‌های محاسباتی**

| حالت                     | نحوه عملکرد                            |
| ------------------------ | -------------------------------------- |
| Full Computation         | محاسبه کامل اولیه                      |
| Incremental Update       | اعمال تغییرات جدید                     |
| Delta Reversal           | اصلاح اثر اطلاعات حذف‌شده یا تصحیح‌شده |
| Partial Rebuild          | بازسازی بخش متأثر                      |
| Full Rebuild             | بازسازی کامل در صورت ضرورت             |
| Consistency Verification | مقایسه نتیجه افزایشی با نتیجه مرجع     |

تمام محاسبات قابلیت به‌روزرسانی ساده افزایشی ندارند. برای مثال، اصلاح یک ارزیابی علمی ممکن است نیازمند بررسی دوباره چندین قابلیت وابسته باشد.

## **۹. مدیریت در ویب‌سایت**

## **Incremental Computation Monitor**

Settings → Intelligence Center → Execution Optimization → Incremental Computation

Derived States

# **—**

Incremental Updates

# **—**

Full Recalculations

# **—**

Pending Changes

# **—**

Consistency Errors

# **—**

Saved Compute Time

# **—**

**Computation Policies**

Incremental Updates

Configurable

Dependency Tracking

Required

Source Version Validation

Protected

Automatic Rebuild

Configurable

Consistency Verification

Required

Scientific Integrity

Protected

نمونه مفهومی پنل مدیریت.

## **۱۰. ساختار پروژه**

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── persistence/
│       │   └── madar-storage/
│       │       └── src/
│       │           └── derived_state/
│       │               ├── projections/
│       │               ├── delta_processing/
│       │               ├── consistency/
│       │               ├── rebuilding/
│       │               └── checkpoints/
│       └── orchestration/
│           └── madar-scheduler/
│               └── src/
│                   └── execution_planning/
│                       └── incremental/
├── configuration/
│   └── incremental_policies/
├── tests/
│   └── incremental_computation/
└── docs/
    └── architecture/
        └── MADAR-ARCH-073.md
```

## **۱۱. Architecture Compatibility**

| معماری قبلی                     | نحوه همکاری               |
| ------------------------------- | ------------------------- |
| ARCH-019 Evidence Intelligence  | تشخیص شواهد متأثر         |
| ARCH-020 Cognitive Atlas        | به‌روزرسانی روابط         |
| ARCH-028 Governance             | نمایش اطلاعات مدیریتی     |
| ARCH-036 Truth Maintenance      | بازبینی استدلال‌های متأثر |
| ARCH-042 Atomic Evolution       | سازگاری نسخه‌ها           |
| ARCH-050 Persistent Execution   | ثبت پیشرفت محاسبات        |
| ARCH-051 Capability Registry    | آمار قابلیت‌ها            |
| ARCH-059 Execution Optimization | کاهش محاسبات تکراری       |
| ARCH-060 Memory Lifecycle       | نگهداری نتایج             |
| ARCH-062 Quality Assurance      | مقایسه نتایج              |
| ARCH-063 Incremental Indexing   | به‌روزرسانی ایندکس‌ها     |
| ARCH-069 Batch Processing       | پردازش گروهی تغییرات      |
| ARCH-072 Backlog Compaction     | حذف وظایف منسوخ           |

### **بررسی تکرار و تضاد**

محاسبات افزایشی قبلاً در معماری‌های 036، 042 و 063 مطرح شده‌اند. بنابراین پیشنهاد 073 یک استاندارد مشترک برای مدیریت نتایج محاسباتی مشتق‌شده است.

| معماری | مسئولیت مشخص                   |
| ------ | ------------------------------ |
| 036    | اعتبار استدلال‌ها              |
| 042    | انتشار نسخه‌های سازگار         |
| 063    | به‌روزرسانی ایندکس دانش        |
| 069    | گروه‌بندی عملیات               |
| 072    | حذف وظایف غیرضروری             |
| 073    | به‌روزرسانی نتایج محاسبات قبلی |

سیستم وابستگی‌ها و ثبت تغییرات موجود باید مجدداً استفاده شود؛ ایجاد چندین سیستم موازی برای این مسئولیت مجاز نیست.

## **۱۲. معیارهای پذیرش**

| معیار                  | شرط پذیرش                               |
| ---------------------- | --------------------------------------- |
| Computational Accuracy | تطابق با نتیجه محاسبه کامل              |
| CPU Usage              | کاهش مصرف غیرضروری                      |
| Update Latency         | رعایت زمان به‌روزرسانی                  |
| Dependency Integrity   | شناسایی تمام تغییرات مؤثر               |
| Event Replay           | جلوگیری از محاسبه تکراری رویداد         |
| Crash Recovery         | ادامه از وضعیت معتبر                    |
| Rebuild                | امکان بازسازی از اطلاعات اصلی           |
| Scientific Integrity   | عدم استفاده از نتایج منسوخ در پاسخ علمی |

## **۱۳. مراحل پیاده‌سازی عملی**

ابتدا محاسبات ساده مانند تعداد وظایف، آمار موفقیت، مصرف منابع و پیشرفت آموزش با Rust و PostgreSQL پیاده‌سازی شوند.

سپس محاسبات پیچیده‌تر مبتنی بر وابستگی اضافه شوند. استفاده از Differential Dataflow یا سایر چارچوب‌های پیشرفته تنها در صورت اثبات منفعت عملی صورت گیرد.

**شماره سند:** MADAR-ARCH-073

**پشتوانه مهندسی اجزا:** Level A/B

**ترکیب اختصاصی مدار:** Level D

**سازگاری با Rust:** بسیار بالا

**بررسی آنلاین منابع:** نیازمند تکمیل

**Benchmark اختصاصی مدار:** انجام نشده

**اولویت:** بالا

**وضعیت:** در انتظار تأیید.

اصل پیشنهادی:

**مدار نباید با دریافت هر اطلاعات جدید، تمام اطلاعات گذشته خود را دوباره محاسبه کند؛ بلکه باید نتایج معتبر گذشته را حفظ کرده و تنها تغییرات ضروری را پردازش نماید.**

وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار.

# **MADAR-ARCH-084**

## **Dependency-Aware Scientific Validation Certificates — DASVC**

**معماری گواهی اعتبار علمی وابسته به منابع، برای جلوگیری از تکرار بررسی‌های علمی و انتقال تجربه معتبر به معاون.**

### **۱. مشکل بنیادی**

مدار تاکنون دارای Fast A&Q، Fast Knowledge، Cognitive Atlas، حافظه تجربیات، اعتبارسنجی علمی و سیستم آموزش معاون است.

اما یک مشکل مهم همچنان وجود دارد: ممکن است یک ادعای علمی در هزاران پاسخ متفاوت استفاده شود و مدار هر بار برای بررسی اعتبار آن، عملیات مشابهی را تکرار کند.

حتی اگر سوالات کاربران متفاوت باشند، ممکن است بخش‌هایی از شواهد، مقدمات علمی و استنتاج‌های موردنیاز آن‌ها مشترک باشند.

پیشنهاد من این است که مدار بتواند برای **واحدهای علمی مشخص و تأییدشده، گواهی اعتبار قابل استفاده مجدد** ایجاد کند.

این گواهی تنها در شرایطی معتبر خواهد بود که منابع، شرایط علمی، وابستگی‌ها، قوانین و صلاحیت اعتبارسنج همچنان معتبر باشند.

هدف، حذف اعتبارسنجی نیست؛ هدف، جلوگیری از تکرار اعتبارسنجی‌ای است که قبلاً به‌صورت معتبر انجام شده است.

## **۲. تفاوت با Cache معمولی**

| سیستم                  | اطلاعات قابل استفاده مجدد                                     |
| ---------------------- | ------------------------------------------------------------- |
| Fast A&Q               | پاسخ کامل تأییدشده                                            |
| Fast Knowledge         | بسته دانش آماده                                               |
| Shared Intelligence    | عملیات و نتایج مشترک                                          |
| Verification Cache     | نتیجه بررسی یک ادعا                                           |
| Scientific Certificate | نتیجه بررسی همراه با شرایط اعتبار، وابستگی‌ها و تاریخچه تأیید |

معماری 084 در حقیقت توسعه عمیق‌تر Verification Cache معماری 082 است و نباید به یک سیستم Cache مستقل تبدیل شود.

## **۳. پشتوانه عملی در مهندسی نرم‌افزار**

یکی از نمونه‌های موفق استفاده از این اصل، سیستم Skyframe در ابزار Bazel است.

در معماری Skyframe، وابستگی‌های هر عملیات ثبت می‌شوند. هنگامی که یکی از ورودی‌ها تغییر کند، سیستم می‌تواند عملیات وابسته را شناسایی کند و فقط بخش‌های متأثر را دوباره محاسبه نماید.

این روش تحت عنوان Incremental Evaluation و Dependency Invalidation شناخته می‌شود.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://bazel.build\&sz=32)

Bazel Documentation



منبع رسمی: [Bazel — Skyframe Architecture](https://bazel.build/reference/skyframe?utm_source=chatgpt.com)

پیشنهاد مدار استفاده از همین اصل مهندسی برای اعتبارسنجی علمی است. البته موفقیت آن در سیستم کامپایل نرم‌افزار، تضمین‌کننده صحت علمی کاربرد آن در مدار نیست.

## **۴. ساختار وابستگی علمی**

### **Scientific Dependency Graph**

چندین پاسخ متفاوت می‌توانند از واحدهای علمی مشترک استفاده کنند. تغییر Source B مستلزم بازبینی هر دو گواهی وابسته خواهد بود.

این ساختار از گراف علمی مشترک معماری‌های 019، 020 و 036 استفاده می‌کند.

## **۵. سطوح گواهی علمی**

| سطح | نوع گواهی                    |
| --- | ---------------------------- |
| C0  | صحت مشخصات منبع              |
| C1  | صحت نقل مستقیم               |
| C2  | اعتبار یک تعریف علمی         |
| C3  | اعتبار یک ادعای مشروط        |
| C4  | اعتبار یک استنتاج مشخص       |
| C5  | اعتبار مجموعه ادعاهای وابسته |

گواهی C5 به معنای معتبر بودن خودکار تمام پاسخ‌هایی نیست که از آن استفاده می‌کنند. تناسب با سوال جدید و کامل بودن پاسخ همچنان باید بررسی شود.

## **۶. شبیه‌سازی تغییر منابع**

### **Dependency Invalidation Simulator**

یکی از منابع را تغییر بده تا تأثیر آن بر گواهی‌ها و پاسخ‌ها مشخص شود.

بدون تغییر

تغییر Source A

تغییر Source B

تغییر Source C

**Certificate C1**

بدون تغییر

**Certificate C2**

بدون تغییر

**Answer 1**

بدون تغییر

**Answer 2**

بدون تغییر

**Answer 3**

بدون تغییر

گواهی‌های نیازمند بازبینی

# **0 / 2**

پاسخ‌های متأثر

# **0 / 3**

## **۷. Scientific Certificate DNA**

ساختار پیشنهادی گواهی:

```
{
  "certificate_id": "CERT-000125",
  "certificate_type": "conditional_claim",
  "claim_id": "CLAIM-00125",
  "claim_hash": null,
  "evidence_ids": [],
  "condition_ids": [],
  "exception_ids": [],
  "dependency_ids": [],
  "coverage_scope_id": "SCOPE-001",
  "dependency_fingerprint": null,
  "policy_version": "POL-V12",
  "validator_version": "VAL-V8",
  "capability_id": "CAP-001",
  "security_scope": "public_knowledge",
  "issued_at": null,
  "review_due_at": null,
  "validation_receipt_id": null,
  "status": "pending"
}
```

این ساختار نباید متن کامل کتاب‌ها یا ادعاها را دوباره ذخیره کند. شناسه‌ها به اطلاعات موجود اشاره خواهند کرد.

همچنین گواهی یک سند داخلی اعتبارسنجی است، نه اثبات ریاضی حقیقت یا تضمین قطعی صحت علمی.

## **۸. الگوریتم‌های بنیادی پیشنهادی**

| الگوریتم         | مسئولیت                        | پیچیدگی               |
| ---------------- | ------------------------------ | --------------------- |
| Hash Lookup      | یافتن گواهی در RAM             | میانگین O(1)          |
| B-Tree Lookup    | یافتن گواهی در دیتابیس         | O(log n)              |
| BFS              | یافتن وابستگی‌های متأثر        | O(V+E)                |
| Topological Sort | ترتیب بازبینی وابستگی‌ها       | O(V+E)                |
| Content Hashing  | تشخیص تغییر محتوا              | O(n)                  |
| Tarjan SCC       | تشخیص وابستگی‌های دوری         | O(V+E)                |
| Singleflight     | جلوگیری از بررسی همزمان تکراری | وابسته به پیاده‌سازی  |
| Batch Lookup     | کاهش فراخوانی دیتابیس          | وابسته به حجم و Index |

در این جدول V تعداد گره‌ها و E تعداد روابط گراف است.

### **انتخاب اجرایی**

برای نسخه ابتدایی، ترکیب Hash Lookup، B-Tree Index و BFS کافی خواهد بود. الگوریتم‌های پیچیده‌تر تنها در صورت نیاز واقعی فعال می‌شوند.

## **۹. MADAR-ALG-084-001 — Certificate Resolution**

الگوریتم اصلی استفاده از گواهی:

```
INPUT:
    Claim
    Scientific Conditions
    Evidence References
    Active Snapshot
    Verification Policy
    Security Scope

PROCESS:
    1. Execute mandatory validation gates.
    2. Resolve canonical claim identity.
    3. Build certificate lookup key.
    4. Search existing certificate cache.
    5. Search persistent storage on cache miss.
    6. Validate certificate status.
    7. Validate dependency fingerprints.
    8. Validate scientific conditions.
    9. Validate policy compatibility.
   10. Validate current authorization.
   11. Check knowledge coverage changes.
   12. Check verifier qualification.
   13. Reuse certificate if eligible.
   14. Otherwise execute ARCH-082.
   15. Register approved verification result.
   16. Validate overall answer completeness.

OUTPUT:
    Reusable Certificate
    Required Verification
    Insufficient Evidence
```

شباهت معنایی تنها برای یافتن گواهی احتمالی قابل استفاده است؛ نه برای تأیید اعتبار آن.

## **۱۰. MADAR-ALG-084-002 — Dependency Invalidation**

هنگامی که یک منبع، قانون یا شرط علمی تغییر کند، مدار باید تمام گواهی‌های متأثر را شناسایی کند.

پیشنهاد من استفاده از Reverse Dependency Index همراه با BFS است.

```
use std::collections::{
    HashMap,
    HashSet,
    VecDeque,
};

pub type NodeId = u64;

pub fn affected_nodes(
    changed: &[NodeId],
    reverse_index: &HashMap<NodeId, Vec<NodeId>>,
) -> HashSet<NodeId> {
    let mut visited = HashSet::new();
    let mut queue = VecDeque::new();

    for &node in changed {
        if visited.insert(node) {
            queue.push_back(node);
        }
    }

    while let Some(node) = queue.pop_front() {
        if let Some(dependents) =
            reverse_index.get(&node)
        {
            for &dependent in dependents {
                if visited.insert(dependent) {
                    queue.push_back(dependent);
                }
            }
        }
    }

    visited
}
```

### **مشخصات تابع**

| ویژگی                    | مشخصات                           |
| ------------------------ | -------------------------------- |
| ورودی                    | شناسه‌های تغییرکرده و گراف معکوس |
| خروجی                    | مجموعه گره‌های متأثر             |
| پیچیدگی زمانی            | O(V+E) در بخش قابل دسترسی        |
| حافظه اضافی              | O(V)                             |
| Recursion                | ندارد                            |
| وابستگی خارجی            | ندارد                            |
| جلوگیری از حلقه بی‌نهایت | HashSet                          |

این تابع نمونه الگوریتم خالص است. در Production باید از گراف موجود، محدودیت حافظه، پردازش دسته‌ای و چرخه وظایف پایدار ARCH-050 استفاده کند.

## **۱۱. ساختار توابع اصلی Rust**

```
pub enum CertificateDecision {
    Reusable(CertificateId),
    RequiresVerification(InvalidationReason),
    NotFound,
    InsufficientEvidence,
}
```

توابع پیشنهادی:

| تابع                        | مسئولیت                  |
| --------------------------- | ------------------------ |
| `build_certificate_key()`   | ساخت کلید استاندارد      |
| `find_certificate()`        | یافتن گواهی              |
| `validate_dependencies()`   | بررسی نسخه وابستگی‌ها    |
| `validate_conditions()`     | بررسی شرایط علمی         |
| `validate_coverage_scope()` | بررسی تغییرات دانش مرتبط |
| `resolve_certificate()`     | تصمیم نهایی استفاده مجدد |
| `issue_certificate()`       | ثبت نتیجه معتبر بررسی    |
| `affected_nodes()`          | یافتن بخش‌های متأثر      |
| `invalidate_certificates()` | نامعتبرسازی گواهی‌ها     |
| `schedule_revalidation()`   | برنامه‌ریزی بازبینی      |
| `audit_certificate()`       | بررسی مستقل              |
| `collect_metrics()`         | ثبت کارایی               |

### **استاندارد ساختار توابع**

توابع محاسباتی تا حد ممکن Pure Function باشند. عملیات دیتابیس و شبکه از محاسبات علمی جدا شوند. خطاها با `Result` مدیریت شوند و قراردادهای مشترک از `madar-contracts` دریافت گردند.

این طراحی آزمایش، نگهداری و تغییر الگوریتم‌ها را ساده‌تر می‌سازد.

## **۱۲. جلوگیری از استفاده گواهی منسوخ**

یکی از خطرناک‌ترین مشکلات این معماری، فاصله زمانی میان تغییر دانش و نامعتبرسازی گواهی است.

برای جلوگیری از این مشکل، مدار باید از Atomic Intelligence Snapshot معماری 042 استفاده کند.

**Active Snapshot V1**

دانش و گواهی‌های نسخه اول

**Prepare Snapshot V2**

تغییر منابع و شناسایی وابستگی‌ها

**Invalidate Affected Certificates**

ثبت وضعیت نامعتبر گواهی‌های متأثر

**Atomic Release V2**

فعال‌سازی نسخه جدید پس از بررسی سازگاری

نامعتبرسازی منطقی باید پیش از انتشار نسخه جدید انجام شود. بازبینی علمی می‌تواند بعداً در صف وظایف اجرا شود.

اگر گواهی معتبر در نسخه جدید وجود نداشته باشد، مدار به اعتبارسنجی عادی معماری 082 مراجعه می‌کند.

### **نکته علمی بسیار مهم**

اضافه شدن یک کتاب جدید نیز ممکن است اعتبار یک نتیجه قبلی را تحت تأثیر قرار دهد، حتی اگر هیچ‌یک از منابع قدیمی تغییر نکرده باشند.

بنابراین علاوه بر وابستگی مستقیم منابع، باید نسخه محدوده علمی مرتبط یا `Coverage Scope Version` نیز بررسی شود. در صورت نامشخص بودن تأثیر منبع جدید، گواهی نیازمند بازبینی خواهد بود.

## **۱۳. شبیه‌ساز تأثیر بر سرعت**

### **Scientific Certificate Performance Simulator**

تعداد بررسی‌های علمی

**10,000**

گواهی‌های معتبر قابل استفاده

**65%**

هزینه بررسی کامل

**100 ms**

هزینه یافتن و بررسی گواهی

**1 ms**

ممیزی مجدد گواهی‌ها

**5%**

هزینه تجمعی بدون استفاده مجدد

# **1,000 seconds**

هزینه تجمعی با گواهی علمی

# **392.5 seconds**

کاهش نظری هزینه بررسی

# **60.75%**

محاسبه فرضی هزینه تجمعی عملیات؛ نه زمان واقعی پاسخ‌دهی همزمان. هزینه ایجاد گواهی، نامعتبرسازی و نگهداری دیتابیس در آن لحاظ نشده است.

## **۱۴. تأثیر بر آموزش معاون**

گواهی‌های علمی می‌توانند به واحدهای آموزشی قابل استفاده مجدد تبدیل شوند.

معاون به‌جای حفظ هزاران پاسخ کامل، می‌تواند روابط میان مفاهیم، ادعاها، شرایط، استثناها و شواهد معتبر را مطالعه کند.

**Verified Knowledge**

دانش علمی معتبر

**Certified Claims**

ادعاهای بررسی‌شده

**Validated Procedures**

روش‌های علمی آزمایش‌شده

**Independent Skills**

مهارت‌های مستقل معاون

**Composite Capabilities**

ترکیب قابلیت‌های واجد شرایط

این فرایند از معماری‌های 051، 052، 055، 079 و 080 استفاده می‌کند.

نامعتبر شدن یک گواهی باید موجب بازبینی داده‌های آموزشی و قابلیت‌های وابسته شود. البته تغییر وضعیت گواهی به‌تنهایی اطلاعات یادگرفته‌شده در وزن مدل را حذف نمی‌کند؛ برای آن ممکن است اصلاح آموزشی و آزمایش مجدد ضروری باشد.

## **۱۵. ساختار تکنالوژی‌ها**

| تکنالوژی                      | مسئولیت                  | اولویت       |
| ----------------------------- | ------------------------ | ------------ |
| Dependency Tracking           | ثبت وابستگی‌ها           | حیاتی        |
| Reverse Dependency Index      | یافتن تأثیر تغییرات      | حیاتی        |
| Incremental Validation        | بررسی بخش‌های متأثر      | حیاتی        |
| Content-Addressed Identity    | هویت مبتنی بر محتوا      | بالا         |
| Memoization                   | استفاده مجدد از بررسی    | بالا         |
| BFS                           | پیمایش وابستگی‌ها        | حیاتی        |
| Topological Sorting           | ترتیب بازبینی            | بالا         |
| Strongly Connected Components | تشخیص حلقه‌ها            | مشروط        |
| Atomic Snapshot               | ثبات نسخه                | معماری موجود |
| Singleflight                  | جلوگیری از پردازش تکراری | معماری موجود |
| Transactional Outbox          | ثبت پایدار تغییرات       | معماری موجود |

### **کتابخانه‌های Rust**

| کتابخانه           | مسئولیت                     |
| ------------------ | --------------------------- |
| `std::collections` | الگوریتم‌های پایه           |
| `blake3` یا `sha2` | Fingerprinting              |
| `petgraph`         | گراف و الگوریتم‌های وابستگی |
| `moka`             | Cache محدود RAM             |
| `sqlx`             | ذخیره‌سازی PostgreSQL       |
| `serde`            | قراردادهای اطلاعات          |
| `tokio`            | هماهنگی عملیات              |
| `tracing`          | نظارت                       |
| `criterion`        | Benchmark                   |
| `proptest`         | آزمایش ویژگی‌های الگوریتم   |

در نسخه ابتدایی استفاده از کتابخانه استاندارد Rust و وابستگی‌های قبلاً موجود اولویت دارد.

## **۱۶. ساختار دیتابیس**

پیشنهاد می‌کنم ساختار Verification Receipt معماری 082 توسعه داده شود.

| جدول منطقی                | مسئولیت             |
| ------------------------- | ------------------- |
| `verification_receipts`   | نتیجه بررسی علمی    |
| `scientific_certificates` | شرایط استفاده مجدد  |
| `knowledge_dependencies`  | روابط وابستگی موجود |
| `certificate_audits`      | تاریخچه ممیزی       |

Indexهای پیشنهادی:

```
CREATE INDEX idx_dependency_reverse
ON knowledge_dependencies (dependency_id);

CREATE INDEX idx_certificate_claim
ON scientific_certificates (claim_id);

CREATE UNIQUE INDEX idx_certificate_key
ON scientific_certificates (certificate_key);
```

این SQL طرح اولیه است و قبل از Migration باید با Schema واقعی پروژه تطبیق داده شود.

دیتابیس جدیدی ایجاد نخواهد شد. همچنین اگر جدول Verification Receipt بتواند تمام اطلاعات لازم را نگهداری کند، ایجاد جدول مستقل گواهی ضروری نخواهد بود.

## **۱۷. ساختار پوشه‌ها و کدها**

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
│       │   │   └── src/verification/
│       │   │       └── certificates/
│       │   │           ├── mod.rs
│       │   │           ├── identity.rs
│       │   │           ├── resolution.rs
│       │   │           ├── eligibility.rs
│       │   │           ├── issuance.rs
│       │   │           ├── invalidation.rs
│       │   │           └── auditing.rs
│       │   ├── madar-reasoning/
│       │   │   └── src/dependencies/
│       │   │       └── impact_analysis.rs
│       │   └── madar-evaluation/
│       │       └── src/
│       │           └── certificate_evaluation/
│       └── persistence/
│           └── madar-storage/
│               └── src/
│                   └── verification_repository/
├── configuration/
│   └── verification_policies/
│       └── certificates.toml
├── tests/
│   └── scientific_certificates/
│       ├── eligibility.rs
│       ├── invalidation.rs
│       ├── concurrency.rs
│       └── scientific_regression.rs
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-084.md
    └── algorithms/
        ├── MADAR-ALG-084-001.md
        └── MADAR-ALG-084-002.md
```

### **حدود مسئولیت ماژول‌ها**

| ماژول      | مسئولیت                      |
| ---------- | ---------------------------- |
| Contracts  | انواع و قراردادها            |
| Evidence   | صدور و بررسی گواهی           |
| Reasoning  | تحلیل وابستگی علمی           |
| Storage    | ذخیره و بازیابی              |
| Evaluation | اثبات صحت و کارایی           |
| Scheduler  | برنامه‌ریزی بازبینی          |
| Django     | نمایش، تنظیمات و کنترل ادمین |

هیچ ماژولی نباید مسئولیت ماژول دیگر را مجدداً پیاده‌سازی کند.

## **۱۸. ساختار قوانین**

| شناسه    | قانون                                     |
| -------- | ----------------------------------------- |
| CERT-001 | گواهی فقط پس از اعتبارسنجی علمی صادر شود. |
| CERT-002 | مدل اجازه صدور مستقیم گواهی ندارد.        |
| CERT-003 | تمام وابستگی‌های مؤثر ثبت شوند.           |
| CERT-004 | تغییر شرایط موجب بازبینی اعتبار شود.      |
| CERT-005 | گواهی منسوخ قابل استفاده نباشد.           |
| CERT-006 | شباهت معنایی به‌تنهایی کافی نیست.         |
| CERT-007 | صلاحیت دسترسی در هر استفاده بررسی شود.    |
| CERT-008 | گواهی جایگزین بررسی کامل بودن پاسخ نشود.  |
| CERT-009 | ممیزی مستقل اجباری باشد.                  |
| CERT-010 | وابستگی‌های دوری موجب تأیید خودکار نشوند. |
| CERT-011 | تغییرات گواهی قابل ردیابی باشند.          |
| CERT-012 | نامعتبرسازی با Snapshot هماهنگ باشد.      |
| CERT-013 | داده آموزشی وابسته بازبینی شود.           |
| CERT-014 | منفعت عملکرد با Benchmark اثبات شود.      |

تمام قوانین در Policy Engine موجود ثبت می‌شوند.

## **۱۹. تنظیمات و کنترل در ویب‌سایت**

## **Scientific Certificate Management**

MADAR Administration

Settings → Intelligence Center → Scientific Verification → Certificates

Active Certificates

# **—**

Invalidated Certificates

# **—**

Pending Revalidation

# **—**

Certificate Hit Rate

# **—**

Saved Verification Time

# **—**

Scientific Audit Accuracy

# **—**

Dependency Changes

# **—**

Storage Consumption

# **—**

**Configuration**

Certificate Reuse

Configurable

RAM Cache Budget

Configure

Audit Frequency

Configure

Revalidation Priority

Manage

Eligible Claim Types

Manage

Dependency Integrity

Protected

Scientific Validation

Protected

**Administration**

Certificate Registry

Dependency Inspector

Invalidation History

Scientific Audit

Revalidation Queue

Learning Impact

Performance Reports

طرح مفهومی پنل مدیریت؛ هنوز پیاده‌سازی نشده است.

### **صلاحیت‌های ادمین**

ادمین می‌تواند استفاده مجدد از گواهی‌ها را متوقف کند، گواهی مشخصی را نامعتبر سازد، بازبینی درخواست کند، بودجه حافظه را تنظیم کند و تاریخچه تغییرات را مشاهده نماید.

اما نمی‌تواند یک گواهی نامعتبر را بدون اجرای فرایند علمی به وضعیت معتبر تبدیل کند.

تمام تغییرات از Control API موجود Rust عبور کرده و در Audit Log ثبت خواهند شد.

## **۲۰. Architecture Compatibility**

| معماری قبلی                       | ارتباط مستقیم            |
| --------------------------------- | ------------------------ |
| ARCH-012 Fast A&Q                 | بازبینی پاسخ‌های وابسته  |
| ARCH-014 Fast Knowledge           | استفاده از ادعاهای معتبر |
| ARCH-015 Shared Intelligence      | استفاده مجدد از بررسی    |
| ARCH-019 Evidence Intelligence    | صدور نتیجه اعتبارسنجی    |
| ARCH-020 Cognitive Atlas          | گراف دانش                |
| ARCH-021 Knowledge Firewall       | حفظ محدودیت علمی         |
| ARCH-022 Contextual Jurisprudence | بررسی شرایط              |
| ARCH-024 Deputy Intelligence      | یادگیری معاون            |
| ARCH-036 Truth Maintenance        | تحلیل وابستگی            |
| ARCH-038 Resource Governor        | مدیریت منابع             |
| ARCH-042 Atomic Evolution         | ثبات نسخه                |
| ARCH-050 Task Lifecycle           | وظایف بازبینی            |
| ARCH-051 Capability Registry      | صلاحیت اعتبارسنج         |
| ARCH-053 Anti-Forgetting          | حفظ قابلیت‌های معتبر     |
| ARCH-055 Skill Consolidation      | تبدیل تجربه به مهارت     |
| ARCH-058 Data Governance          | اعتبار داده آموزشی       |
| ARCH-060 Memory Lifecycle         | مدیریت حافظه گواهی       |
| ARCH-061 Interface Governance     | قراردادهای مشترک         |
| ARCH-062 Quality Assurance        | آزمایش عملکرد            |
| ARCH-067 Policy Compilation       | اجرای قوانین             |
| ARCH-068 Trust Boundary           | جلوگیری از صدور غیرمجاز  |
| ARCH-073 Incremental Computation  | محاسبات افزایشی          |
| ARCH-074 Reproducibility          | بازسازی اعتبارسنجی       |
| ARCH-079 Contrastive Learning     | تشخیص تفاوت شرایط        |
| ARCH-080 Selective Distillation   | انتقال تجربه معتبر       |
| ARCH-081 Structured Response      | شناسه ادعاها             |
| ARCH-082 Selective Verification   | سیستم اصلی بررسی         |
| ARCH-083 Evidence Optimization    | انتخاب شواهد کافی        |

### **ارتباط با قوانین مادر**

| قانون               | نحوه رعایت                 |
| ------------------- | -------------------------- |
| MADAR-RULE-ENG-001  | سادگی و منفعت اثبات‌شده    |
| MADAR-RULE-TECH-001 | ثبت تکنالوژی‌ها و تنظیمات  |
| MADAR-RULE-ARCH-001 | مستندسازی کامل و سازگاری   |
| MADAR-RULE-MEM-001  | حافظه ساختاریافته و پایدار |
| MADAR-RULE-GOV-001  | نظارت و کنترل کامل         |
| MADAR-ADR-003       | اولویت Rust                |

**بررسی تکرار:** معماری 084 نباید سیستم جدیدی برای گراف، حافظه، اعتبارسنجی یا مدیریت نسخه ایجاد کند. این معماری صرفاً قرارداد استفاده مجدد از نتایج علمی موجود را دقیق‌تر می‌سازد.

## **۲۱. مراحل پیاده‌سازی**

| مرحله   | فعالیت                           | پیچیدگی |
| ------- | -------------------------------- | ------- |
| Phase 1 | توسعه Verification Receipt       | کم      |
| Phase 2 | Exact Certificate Lookup         | کم      |
| Phase 3 | ثبت وابستگی و BFS                | متوسط   |
| Phase 4 | نامعتبرسازی اتمی                 | متوسط   |
| Phase 5 | ممیزی و اندازه‌گیری کارایی       | متوسط   |
| Phase 6 | اتصال به آموزش معاون             | متوسط   |
| Phase 7 | بهینه‌سازی پیشرفته در صورت ضرورت | مشروط   |

پیشنهاد می‌کنم ابتدا سه مرحله اول اجرا شوند. اگر منفعت کافی ایجاد نکردند، توسعه بخش‌های پیشرفته متوقف شود.

## **۲۲. آزمایش‌های اجباری**

| شناسه        | آزمایش                             |
| ------------ | ---------------------------------- |
| CERT-TST-001 | استفاده مجدد در شرایط کاملاً یکسان |
| CERT-TST-002 | تغییر شرط علمی                     |
| CERT-TST-003 | تغییر نسخه منبع                    |
| CERT-TST-004 | اضافه شدن شواهد جدید               |
| CERT-TST-005 | نامعتبرسازی وابستگی چندمرحله‌ای    |
| CERT-TST-006 | وابستگی دوری                       |
| CERT-TST-007 | درخواست‌های همزمان                 |
| CERT-TST-008 | تغییر صلاحیت دسترسی                |
| CERT-TST-009 | خرابی هنگام تغییر Snapshot         |
| CERT-TST-010 | تأثیر بر آموزش معاون               |
| CERT-TST-011 | مصرف RAM و دیتابیس                 |
| CERT-TST-012 | مقایسه با اعتبارسنجی کامل          |

شرط پذیرش نهایی، حفظ کیفیت علمی در کنار کاهش خالص هزینه اعتبارسنجی است.

## **۲۳. ارزیابی نهایی معماری**

| ویژگی                    | ارزیابی مهندسی  |
| ------------------------ | --------------- |
| افزایش کیفیت پاسخ        | پتانسیل بالا    |
| افزایش سرعت              | پتانسیل بالا    |
| توسعه معاون              | پتانسیل بالا    |
| کاهش عملیات تکراری       | هدف بنیادی      |
| ساختارمندی               | بالا            |
| قابلیت نظارت             | بالا            |
| نیاز به مدل جدید         | ندارد           |
| نیاز به سرویس جدید       | ندارد           |
| نیاز به دیتابیس مستقل    | ندارد           |
| پیچیدگی نسخه ابتدایی     | کم تا متوسط     |
| پشتوانه مهندسی           | Level A         |
| کاربرد اختصاصی علمی مدار | Level D         |
| اولویت                   | بالا            |
| وضعیت                    | در انتظار تأیید |

مستندات رسمی Skyframe بررسی شدند؛ اما الگوریتم‌ها و نمونه کد پیشنهادی مدار هنوز در پروژه اجرا و Benchmark نشده‌اند. مسیر فایل‌ها، نام جداول و قراردادهای پیشنهادی نیز باید با اسناد کامل مادر تطبیق داده شوند. معماری 083 در حافظه ثبت شده است، ولی هنوز اسناد کامل نسخه‌بندی‌شده پروژه ایجاد نشده‌اند.

**اصل بنیادی معماری 084 این است که مدار هر عملیات علمی معتبر را به یک دارایی قابل استفاده مجدد تبدیل کند؛ دارایی‌ای که هم در پاسخ‌دهی، هم در آموزش معاون و هم در توسعه آینده هوشمندی مدار ارزش داشته باشد.**
وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار.

# **MADAR-ARCH-085**

## **Adaptive Multi-Vector Late Interaction Retrieval — AMLIR**

**معماری بازیابی دقیق دانش براساس تعامل چندبرداری اجزای سوال و متن علمی.**

### **۱. مشکل بنیادی بازیابی دانش**

در بسیاری از سیستم‌های RAG، یک قطعه متن علمی دارای چند صد کلمه به یک بردار تبدیل می‌شود. سوال کاربر نیز به یک بردار تبدیل شده و شباهت میان آن‌ها محاسبه می‌شود.

این روش سریع است؛ اما ممکن است جزئیات تعیین‌کننده سوال در نمایش برداری کلی کم‌رنگ شوند.

این مشکل در دانش فقهی، زبان عربی، دری و پشتو اهمیت بیشتری دارد؛ زیرا گاهی یک شرط، استثنا یا تفاوت کوچک در مفهوم، نتیجه علمی پاسخ را تغییر می‌دهد.

پیشنهاد من استفاده تطبیقی از تکنالوژی **Late Interaction** است؛ به‌گونه‌ای که مدار علاوه بر شباهت کلی متن، ارتباط میان اجزای سوال و اجزای متن علمی را نیز بررسی کند.

این تکنالوژی قرار نیست جایگزین سیستم Hybrid Retrieval موجود شود؛ بلکه به‌عنوان یک مرحله اختیاری و دقیق‌تر در همان سیستم اجرا خواهد شد.

## **۲. تفاوت Single-Vector و Multi-Vector**

### **Single-Vector Retrieval**

یک بردار برای سوال و یک بردار برای قطعه دانش.

### **Multi-Vector Late Interaction**

هر بردار سوال با بردارهای متن مقایسه می‌شود و بهترین تطبیق‌ها در امتیاز نهایی مشارکت می‌کنند.

## **۳. پشتوانه علمی و کاربرد عملی**

| تکنالوژی            | مسئولیت                                     |
| ------------------- | ------------------------------------------- |
| ColBERT             | بازیابی براساس تعامل بردارهای توکن          |
| ColBERTv2           | بهبود کارایی ذخیره‌سازی و بازیابی چندبرداری |
| PLAID               | کاهش هزینه جستجوی Late Interaction          |
| BGE-M3              | بازیابی Dense، Sparse و Multi-Vector        |
| Qdrant Multi-Vector | ذخیره و مقایسه چندبرداری                    |

منابع اصلی برای بررسی و مستندسازی تکنالوژی‌ها:

- [ColBERT — تحقیق سال ۲۰۲۰](https://arxiv.org/abs/2004.12832?utm_source=chatgpt.com)
- [ColBERTv2 — تحقیق سال ۲۰۲۱](https://arxiv.org/abs/2112.01488?utm_source=chatgpt.com)
- [PLAID — تحقیق سال ۲۰۲۲](https://arxiv.org/abs/2205.09707?utm_source=chatgpt.com)
- [BGE-M3 — تحقیق سال ۲۰۲۴](https://arxiv.org/abs/2402.03216?utm_source=chatgpt.com)
- [Qdrant — مستندات Multi-Vector](https://qdrant.tech/documentation/concepts/vectors/?utm_source=chatgpt.com#multivectors)

این منابع شناخته‌شده هستند، اما در این پاسخ بررسی آنلاین مجدد نشده‌اند. کارایی آن‌ها برای چهار زبان رسمی مدار نیز باید مستقلاً آزمایش شود.

## **۴. الگوریتم بنیادی MaxSim**

### **MADAR-ALG-085-001**

اگر سوال دارای \\(m\\) بردار و قطعه دانش دارای \\(n\\) بردار باشد، امتیاز Late Interaction به‌صورت زیر محاسبه می‌شود:

\\[ Score(Q,D)=\sum\_{i=1}^{m} \max\_{1\leq j\leq n}(q_i^\top d_j) \\]

برای هر بردار سوال، بهترین تطبیق آن در میان بردارهای متن پیدا شده و امتیازهای حاصل جمع می‌شوند.

### **شبیه‌ساز MaxSim**

### **Token-Level MaxSim**

تطبیق مفهوم اصلی

**0.91**

تطبیق شرط علمی

**0.82**

تطبیق استثنا

**0.35**

Concept

0.91

Condition

0.82

Exception

0.35

مجموع MaxSim فرضی

# **2.08 / 3**

مثال ساده‌شده آموزشی با سه بردار و امتیازهای فرضی. شباهت برداری به معنای اثبات علمی یا پوشش قطعی شرایط نیست.

## **۵. جلوگیری از تحمیل هزینه به تمام درخواست‌ها**

یکی از مهم‌ترین محدودیت‌های Multi-Vector Retrieval مصرف حافظه و هزینه مقایسه بردارها است.

بنابراین پیشنهاد نمی‌کنم تمام دانش مدار از ابتدا با این روش جستجو شود.

**Stage 0 — Fast A&Q**

پاسخ‌های معتبر آماده

**Stage 1 — Hybrid Retrieval**

BM25 + Dense Vector Search

**Stage 2 — Candidate Filtering**

محدودسازی منابع کاندیدا

**Stage 3 — Late Interaction**

رتبه‌بندی چندبرداری در صورت ضرورت

**Stage 4 — Scientific Reranking**

بررسی دقیق منابع منتخب در صورت نیاز

**Stage 5 — Evidence Selection**

انتخاب مجموعه مکمل طبق ARCH-083

### **حالت‌های اجرایی**

| حالت | تکنالوژی                  | کاربرد                      |
| ---- | ------------------------- | --------------------------- |
| M0   | Fast A&Q / FK             | دانش آماده                  |
| M1   | Hybrid Retrieval          | سوالات معمولی               |
| M2   | Hybrid + Late Interaction | سوالات دارای ابهام و جزئیات |
| M3   | M2 + Cross-Encoder        | مسائل نیازمند بررسی دقیق‌تر |

Late Interaction و Cross-Encoder نباید بدون ضرورت همیشه پشت سر یکدیگر اجرا شوند. گاهی یکی از آن‌ها برای رتبه‌بندی کافی خواهد بود.

## **۶. هزینه واقعی ذخیره‌سازی**

این بخش برای مدار بسیار مهم است؛ زیرا تعداد کتاب‌های دانش ممکن است در آینده بسیار زیاد شود.

### **Multi-Vector Storage Calculator**

تعداد قطعات دانش100,000

متوسط بردار هر قطعه

**128**

ابعاد هر بردار

641282561024

دقت ذخیره‌سازی

FP32

FP16

INT8

Single-Vector — 1024 dimensions, FP32

# **0.41 GB**

Multi-Vector — Raw Storage

# **3.28 GB**

نسبت حجم ذخیره‌سازی: 8.0 برابرحجم خام نظری، بدون Index، Metadata، فشرده‌سازی و سربار دیتابیس. ابعاد و دقت واقعی باید توسط مدل و Backend پشتیبانی شوند.

به همین دلیل Multi-Vector Index باید ابتدا برای بخش‌های علمی پرکاربرد و دارای ارزش بالا ایجاد شود؛ نه الزاماً تمام کتاب‌ها.

## **۷. ساختار تابع اصلی Rust**

نمونه مرجع ساده برای محاسبه MaxSim:

```
#[derive(Debug)]
pub enum MaxSimError {
    EmptyInput,
    InvalidDimension,
    InvalidValue,
}

pub fn maxsim(
    query: &[f32],
    document: &[f32],
    dim: usize,
) -> Result<f32, MaxSimError> {
    if dim == 0
        || query.len() % dim != 0
        || document.len() % dim != 0
    {
        return Err(MaxSimError::InvalidDimension);
    }

    if query.is_empty() || document.is_empty() {
        return Err(MaxSimError::EmptyInput);
    }

    if query.iter()
        .chain(document.iter())
        .any(|v| !v.is_finite())
    {
        return Err(MaxSimError::InvalidValue);
    }

    let mut total = 0.0_f32;

    for q in query.chunks_exact(dim) {
        let mut best = f32::NEG_INFINITY;

        for d in document.chunks_exact(dim) {
            let score: f32 = q.iter()
                .zip(d.iter())
                .map(|(a, b)| a * b)
                .sum();

            best = best.max(score);
        }

        total += best;
    }

    if !total.is_finite() {
        return Err(MaxSimError::InvalidValue);
    }

    Ok(total)
}
```

### **مشخصات تابع**

| ویژگی             | مشخصات               |
| ----------------- | -------------------- |
| ورودی             | بردارهای سوال و متن  |
| خروجی             | امتیاز MaxSim یا خطا |
| پیچیدگی زمانی     | O(m × n × d)         |
| حافظه اضافی       | O(1)                 |
| تخصیص حافظه داخلی | ندارد                |
| Recursion         | ندارد                |
| Unsafe Rust       | ندارد                |
| وابستگی خارجی     | ندارد                |

در اینجا \\(m\\) تعداد بردارهای سوال، \\(n\\) تعداد بردارهای متن و \\(d\\) ابعاد بردار است.

این تابع نسخه مرجع برای آزمایش صحت الگوریتم است. نسخه Production باید از Backend بهینه‌شده یا SIMD استفاده کند، مشروط به اینکه منفعت آن اثبات شود.

## **۸. انتخاب بهترین الگوریتم محاسباتی**

| الگوریتم              | کاربرد                  | تصمیم پیشنهادی    |
| --------------------- | ----------------------- | ----------------- |
| Scalar MaxSim         | آزمایش صحت              | نسخه مرجع         |
| SIMD Dot Product      | تسریع CPU               | اولویت بهینه‌سازی |
| Matrix Multiplication | محاسبه دسته‌ای          | مشروط به حجم      |
| Blocked MaxSim        | کاهش حافظه موقت         | بالا              |
| Quantized MaxSim      | کاهش حافظه              | مشروط به کیفیت    |
| PLAID-style Retrieval | جستجوی چندبرداری وسیع   | مرحله پیشرفته     |
| Partial Top-K Heap    | انتخاب بهترین کاندیداها | بالا              |

برای انتخاب بهترین \\(k\\) نتیجه از میان \\(N\\) کاندیدا می‌توان از Min-Heap محدود استفاده کرد:

\\[ Time=O(N\log k) \\]

\\[ Memory=O(k) \\]

این روش زمانی مناسب است که تنها تعداد کمی از نتایج لازم باشند. برای مجموعه‌های کوچک، مرتب‌سازی ساده ممکن است سریع‌تر باشد.

## **۹. ساختار توابع و قراردادها**

```
pub enum RetrievalMode {
    Direct,
    Hybrid,
    LateInteraction,
    Advanced,
}

pub struct MultiVectorView<'a> {
    pub values: &'a [f32],
    pub dimensions: usize,
}

pub trait LateInteractionScorer {
    fn score(
        &self,
        query: MultiVectorView<'_>,
        document: MultiVectorView<'_>,
    ) -> Result<f32, MaxSimError>;
}
```

این Trait اجازه می‌دهد نسخه Scalar، SIMD یا Backend بهینه‌شده بدون تغییر قرارداد اصلی Retrieval جایگزین شود.

| تابع                        | مسئولیت                   |
| --------------------------- | ------------------------- |
| `select_retrieval_mode()`   | انتخاب حالت مناسب         |
| `encode_query_vectors()`    | تولید بردارهای سوال       |
| `load_document_vectors()`   | دریافت بردارهای منابع     |
| `validate_vector_layout()`  | بررسی ساختار بردار        |
| `maxsim()`                  | محاسبه مرجع               |
| `maxsim_batch()`            | محاسبه دسته‌ای            |
| `rank_candidates()`         | رتبه‌بندی                 |
| `select_top_k()`            | انتخاب بهترین نتایج       |
| `check_evidence_coverage()` | فراخوانی بررسی پوشش موجود |
| `estimate_retrieval_cost()` | تخمین هزینه پردازش        |
| `collect_metrics()`         | ثبت کارایی                |

محاسبات خالص از عملیات دیتابیس، شبکه و اجرای مدل Embedding جدا خواهند بود.

## **۱۰. MADAR-ALG-085-002 — Adaptive Late Interaction**

```
INPUT:
    Query
    Retrieval Candidates
    Scientific Requirements
    Resource Budget
    Active Snapshot

PROCESS:
    1. Resolve retrieval policy.
    2. Execute existing hybrid retrieval.
    3. Evaluate evidence coverage.
    4. Check ambiguity and retrieval risk.
    5. Estimate late-interaction cost.
    6. Select the cheapest eligible mode.
    7. Encode query token vectors if required.
    8. Load compatible candidate vectors.
    9. Validate embedding versions.
   10. Compute MaxSim scores.
   11. Select top-ranked candidates.
   12. Check scientific coverage again.
   13. Escalate retrieval if necessary.
   14. Execute ARCH-083 evidence selection.
   15. Register execution metrics.
   16. Register eligible learning experiences.

OUTPUT:
    Ranked Evidence Candidates
    Coverage Status
    Retrieval Diagnostics
```

تمام مراحل باید تحت محدودیت زمانی و منابع معماری 038 و 078 اجرا شوند.

## **۱۱. آموزش معاون با استفاده از Multi-Vector**

معاون می‌تواند از تفاوت میان رتبه‌بندی معمولی و رتبه‌بندی چندبرداری یاد بگیرد.

| تجربه آموزشی              | هدف                         |
| ------------------------- | --------------------------- |
| Dense Retrieval Failure   | تشخیص ضعف بازیابی کلی       |
| Token-Level Match         | شناخت اجزای مهم سوال        |
| Condition Mismatch        | تشخیص تفاوت شرایط           |
| Exception Discovery       | شناخت استثناهای مرتبط       |
| Cross-Language Matching   | بازیابی دانش میان چهار زبان |
| False Semantic Match      | تشخیص شباهت گمراه‌کننده     |
| Efficient Retrieval Route | انتخاب ارزان‌ترین مسیر کافی |

این داده‌ها پس از اعتبارسنجی علمی وارد معماری‌های 079 و 080 خواهند شد.

هدف بلندمدت این است که معاون بتواند بسیاری از موارد نیازمند بازیابی پیچیده را با مسیرهای ساده‌تر و دقیق‌تر حل کند.

## **۱۲. Multi-Vector Retrieval DNA**

```
{
  "retrieval_id": "RET-000125",
  "snapshot_id": "SNAPSHOT-028",
  "retrieval_mode": "M2",
  "embedding_model_id": "EMB-001",
  "embedding_version": "V3",
  "query_vector_count": null,
  "vector_dimensions": null,
  "candidate_count": null,
  "selected_evidence_ids": [],
  "scoring_algorithm": "maxsim",
  "scoring_backend": "scalar_reference",
  "index_version": "IDX-V3",
  "precision": "fp32",
  "execution_elapsed_us": null,
  "coverage_validation": "pending",
  "learning_allowed": false
}
```

این ساختار توسعه Retrieval DNA موجود است و نباید به یک سیستم ثبت اطلاعات موازی تبدیل شود.

## **۱۳. ساختار تکنالوژی‌ها و کتابخانه‌ها**

| تکنالوژی               | ابزار پیشنهادی           | اولویت  |
| ---------------------- | ------------------------ | ------- |
| Multi-Vector Embedding | BGE-M3 یا مدل واجد شرایط | آزمایشی |
| Late Interaction       | ColBERT-style            | بالا    |
| Vector Storage         | Qdrant موجود             | بالا    |
| MaxSim                 | Rust / Backend           | حیاتی   |
| SIMD                   | `std::arch`              | مشروط   |
| Parallel Scoring       | `rayon`                  | مشروط   |
| Top-K Selection        | `BinaryHeap`             | بالا    |
| Matrix Operations      | `ndarray`                | مشروط   |
| Embedding Inference    | `ort` / Backend موجود    | بالا    |
| Quantization           | Backend موجود            | مشروط   |
| Benchmark              | `criterion`              | حیاتی   |
| Property Testing       | `proptest`               | حیاتی   |
| Observability          | `tracing`                | حیاتی   |

هیچ‌یک از کتابخانه‌های اختیاری نباید قبل از اثبات ضرورت وارد Dependencyهای اصلی پروژه شوند.

## **۱۴. ساختار پوشه‌ها**

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── foundation/
│       │   └── madar-contracts/
│       │       └── src/types/
│       │           └── retrieval.rs
│       ├── knowledge/
│       │   └── madar-retrieval/
│       │       └── src/
│       │           └── late_interaction/
│       │               ├── mod.rs
│       │               ├── routing.rs
│       │               ├── scoring.rs
│       │               ├── scalar.rs
│       │               ├── ranking.rs
│       │               ├── budgeting.rs
│       │               └── metrics.rs
│       ├── processing/
│       │   └── madar-inference/
│       │       └── src/adapters/
│       │           └── embedding.rs
│       └── intelligence/
│           └── madar-evaluation/
│               └── src/
│                   └── retrieval_evaluation/
├── configuration/
│   └── retrieval_policies/
│       └── late_interaction.toml
├── tests/
│   └── late_interaction/
│       ├── scoring.rs
│       ├── ranking.rs
│       ├── compatibility.rs
│       └── multilingual.rs
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-085.md
    └── algorithms/
        ├── MADAR-ALG-085-001.md
        └── MADAR-ALG-085-002.md
```

نسخه‌های SIMD، Quantized و سایر روش‌های پیشرفته تنها پس از پذیرش Benchmark به پوشه `late_interaction` اضافه خواهند شد.

## **۱۵. ساختار قوانین**

| شناسه   | قانون                                                           |
| ------- | --------------------------------------------------------------- |
| LIR-001 | Multi-Vector نباید برای تمام درخواست‌ها اجباری باشد.            |
| LIR-002 | منابع باید متعلق به Knowledge Base مجاز باشند.                  |
| LIR-003 | نسخه بردار سوال و متن باید سازگار باشد.                         |
| LIR-004 | شباهت برداری معادل اعتبار علمی نیست.                            |
| LIR-005 | هزینه محاسباتی باید محدود باشد.                                 |
| LIR-006 | شرایط و استثناهای علمی باید حفظ شوند.                           |
| LIR-007 | الگوریتم پیشرفته نیازمند Benchmark است.                         |
| LIR-008 | تغییر مدل Embedding نیازمند مدیریت نسخه Index است.              |
| LIR-009 | Quantization نباید کیفیت علمی را کاهش دهد.                      |
| LIR-010 | تمام تصمیمات بازیابی قابل نظارت باشند.                          |
| LIR-011 | داده آموزشی نیازمند تأیید مستقل است.                            |
| LIR-012 | خرابی مرحله اختیاری باید مسیر بازیابی معتبر جایگزین داشته باشد. |
| LIR-013 | صلاحیت دسترسی به منابع در تمام مراحل رعایت شود.                 |

این قوانین در Scientific Rules و Operational Rules موجود ثبت خواهند شد.

## **۱۶. تنظیمات و کنترل در ویب‌سایت**

## **MADAR — Advanced Retrieval Management**

Settings → Intelligence Center → Execution Optimization → Retrieval

**Late Interaction Configuration**

Late Interaction

Optional

Retrieval Mode

Adaptive

Embedding Model

Model Registry

Candidate Limit

Configure

Top-K Results

Configure

Vector Precision

Manage

Index Storage Budget

Configure

Execution Time Budget

Configure

Scientific Validation

Protected

Knowledge Firewall

Protected

**Performance Monitor**

Retrieval Recall

# **—**

Ranking Accuracy

# **—**

MaxSim Latency

# **—**

Index Size

# **—**

Memory Consumption

# **—**

Candidate Count

# **—**

Retrieval Escalations

# **—**

Context Token Savings

# **—**

Deputy Retrieval Accuracy

# **—**

Valid Responses per Second

# **—**

طرح مفهومی پنل مدیریت مدار؛ هنوز پیاده‌سازی نشده است.

### **امکانات مدیریتی**

ادمین باید بتواند Late Interaction را فعال یا غیرفعال کند، مدل Embedding واجد شرایط انتخاب نماید، بودجه ذخیره‌سازی تعیین کند، ایجاد Index را شروع یا متوقف سازد، عملکرد الگوریتم‌ها را مقایسه کند و نسخه قبلی تنظیمات را بازیابی نماید.

تمام عملیات از Control API موجود Rust عبور می‌کنند. Django مستقیماً مسئول اجرای الگوریتم بازیابی نخواهد بود.

## **۱۷. ارتباط با معماری‌ها و قوانین قبلی**

| معماری                             | نحوه همکاری                 |
| ---------------------------------- | --------------------------- |
| ARCH-001 RAG                       | سیستم بازیابی مادر          |
| ARCH-014 Fast Knowledge            | استفاده از دانش آماده       |
| ARCH-019 Evidence Intelligence     | اعتبار علمی منابع           |
| ARCH-020 Cognitive Atlas           | شناخت مفاهیم                |
| ARCH-021 Knowledge Firewall        | محدودیت دانش                |
| ARCH-022 Contextual Jurisprudence  | شرایط و استثناها            |
| ARCH-035 Context Compression       | کاهش حجم Context            |
| ARCH-038 Resource Governor         | مدیریت منابع                |
| ARCH-042 Atomic Evolution          | نسخه‌بندی Index             |
| ARCH-044 Adaptive Retrieval        | تعیین مسیر بازیابی          |
| ARCH-049 Model-Agnostic Core       | استقلال مدل Embedding       |
| ARCH-051 Capability Registry       | صلاحیت مدل بازیابی          |
| ARCH-057 Multilingual Intelligence | چهار زبان                   |
| ARCH-062 Quality Assurance         | اثبات کیفیت                 |
| ARCH-063 Incremental Indexing      | مدیریت تغییر Index          |
| ARCH-064 Hardware Acceleration     | SIMD و GPU                  |
| ARCH-065 Numerical Precision       | فشرده‌سازی بردار            |
| ARCH-067 Policy Compilation        | اجرای قوانین                |
| ARCH-069 Workload Batching         | محاسبات دسته‌ای             |
| ARCH-070 Data Movement             | جلوگیری از Copy غیرضروری    |
| ARCH-077 Knowledge Navigation      | مسیر بازیابی                |
| ARCH-078 Resource Accounting       | تخمین هزینه                 |
| ARCH-079 Contrastive Learning      | آموزش بازیابی دقیق          |
| ARCH-080 Selective Distillation    | انتقال مهارت به معاون       |
| ARCH-083 Evidence Selection        | انتخاب مجموعه نهایی         |
| ARCH-084 Scientific Certificates   | استفاده مجدد از بررسی معتبر |

### **ارتباط با قوانین مادر**

| قانون         | نحوه رعایت                     |
| ------------- | ------------------------------ |
| RULE-ENG-001  | انتخاب ساده‌ترین الگوریتم کافی |
| RULE-TECH-001 | ثبت تکنالوژی و وابستگی         |
| RULE-ARCH-001 | مستندسازی کامل                 |
| RULE-MEM-001  | ثبت تجربیات معتبر              |
| RULE-GOV-001  | نظارت و کنترل ادمین            |
| ADR-003       | Rust-first                     |

معماری 085 تنها مسئول افزایش دقت رتبه‌بندی منابع است. مسئولیت اعتبارسنجی علمی، انتخاب مجموعه شواهد و تولید پاسخ در معماری‌های قبلی باقی می‌ماند.

## **۱۸. برنامه پیاده‌سازی عملی**

| مرحله   | فعالیت                                  |
| ------- | --------------------------------------- |
| Phase 1 | Benchmark سیستم Hybrid موجود            |
| Phase 2 | آزمایش MaxSim روی مجموعه دانش کوچک      |
| Phase 3 | مقایسه Late Interaction و Cross-Encoder |
| Phase 4 | ایجاد Multi-Vector Index محدود          |
| Phase 5 | فعال‌سازی مسیریابی تطبیقی               |
| Phase 6 | آموزش معاون                             |
| Phase 7 | توسعه Index در صورت اثبات منفعت         |

### **نسخه‌های مورد مقایسه**

| نسخه | روش                               |
| ---- | --------------------------------- |
| A    | BM25 + Dense                      |
| B    | Hybrid + Cross-Encoder            |
| C    | Hybrid + Late Interaction         |
| D    | Adaptive Retrieval                |
| E    | Adaptive + Quantized Multi-Vector |

نسخه دارای بهترین تعادل میان کیفیت، سرعت، حافظه و ثبات انتخاب خواهد شد.

## **۱۹. آزمایش‌های اجباری**

| شناسه       | آزمایش                      |
| ----------- | --------------------------- |
| LIR-TST-001 | صحت ریاضی MaxSim            |
| LIR-TST-002 | بردارهای خالی               |
| LIR-TST-003 | ابعاد ناسازگار              |
| LIR-TST-004 | مقادیر نامعتبر عددی         |
| LIR-TST-005 | برابری تقریبی Scalar و SIMD |
| LIR-TST-006 | سازگاری نسخه Embedding      |
| LIR-TST-007 | بازیابی دری                 |
| LIR-TST-008 | بازیابی عربی                |
| LIR-TST-009 | بازیابی پشتو                |
| LIR-TST-010 | بازیابی انگلیسی             |
| LIR-TST-011 | تشخیص شرایط و استثناها      |
| LIR-TST-012 | محدودیت RAM و VRAM          |
| LIR-TST-013 | خرابی Index                 |
| LIR-TST-014 | درخواست‌های همزمان          |
| LIR-TST-015 | مقایسه کیفیت نهایی پاسخ     |

## **۲۰. ارزیابی نهایی**

| ویژگی                | ارزیابی مهندسی           |
| -------------------- | ------------------------ |
| شماره معماری         | MADAR-ARCH-085           |
| افزایش دقت بازیابی   | پتانسیل بالا             |
| کیفیت پاسخ علمی      | پتانسیل بالا             |
| توسعه معاون          | پتانسیل بالا             |
| افزایش سرعت          | مشروط به مسیریابی تطبیقی |
| مصرف حافظه           | نیازمند کنترل جدی        |
| پیچیدگی اولیه        | کم تا متوسط              |
| نیاز به سرویس مستقل  | ندارد                    |
| نیاز به دیتابیس جدید | ندارد                    |
| سازگاری با Rust      | بالا                     |
| پشتوانه علمی         | Level A/B                |
| ترکیب اختصاصی مدار   | Level D                  |
| وضعیت                | در انتظار تأیید          |

معماری 084 همراه با جزئیات و توابع آن در حافظه ثبت شده است. کد MaxSim پیشنهادی هنوز کامپایل و Benchmark نشده و ساختار فایل‌ها باید با اسناد نهایی مادر تطبیق داده شود. اسناد کامل نسخه‌بندی‌شده نیز هنوز ایجاد نشده‌اند.

**اصل بنیادی معماری 085: مدار نباید تنها متن‌های شبیه به سوال را پیدا کند؛ بلکه باید بتواند جزئیات علمی تعیین‌کننده سوال را در میان منابع دانش تشخیص دهد، با کمترین هزینه محاسباتی ممکن.**
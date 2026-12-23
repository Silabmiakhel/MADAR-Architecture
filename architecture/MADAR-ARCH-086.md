وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار.

# **MADAR-ARCH-086**

## **Adaptive Quality-Constrained Execution Planning — AQCEP**

**معماری برنامه‌ریزی اجرایی مبتنی بر هزینه، صلاحیت و کیفیت علمی.**

هدف این معماری آن است که مدار پیش از آغاز پردازش یک سوال، بتواند از میان مسیرهای اجرایی موجود، مناسب‌ترین مسیر را انتخاب کند؛ بدون اینکه برای تصمیم‌گیری خودش نیازمند اجرای یک مدل بزرگ دیگر باشد.

این پیشنهاد توسعه مستقیم معماری 059 است و از Scheduler، Capability Registry، Resource Governor و سیستم ارزیابی موجود استفاده می‌کند.

## **۱. مشکل بنیادی**

اکنون مدار تکنالوژی‌های متعددی برای پاسخ‌دهی دارد:

- Fast A&Q و Fast Knowledge
- Hybrid Retrieval و Multi-Vector Retrieval
- معاون، استاد و مدل‌های تخصصی
- مهارت‌های کامپایل‌شده Rust
- گواهی‌های علمی قابل استفاده مجدد
- بهینه‌سازی شواهد و فشرده‌سازی Context
- اعتبارسنجی تطبیقی و پردازش موازی

اما داشتن این قابلیت‌ها به‌تنهایی کافی نیست. اگر مدار نتواند ترکیب مناسب آن‌ها را انتخاب کند، ممکن است افزایش تعداد قابلیت‌ها باعث افزایش تأخیر، مصرف حافظه و پیچیدگی اجرایی شود.

پیشنهاد من این است که مدار از اصول **Cost-Based Query Optimization** استفاده کند؛ همان اصل مهندسی که سیستم‌های دیتابیس برای انتخاب مسیر مناسب اجرای Query به کار می‌برند.

## **۲. پشتوانه علمی و مهندسی**

| تکنالوژی                   | کاربرد در مدار                     |
| -------------------------- | ---------------------------------- |
| Cost-Based Optimization    | انتخاب مسیر براساس هزینه تخمینی    |
| Dynamic Programming        | ترکیب مراحل اجرایی سازگار          |
| Pareto Dominance           | حذف مسیرهای ضعیف‌تر                |
| Critical Path Analysis     | محاسبه مسیر بحرانی پردازش          |
| Adaptive Query Processing  | اصلاح برنامه هنگام اجرا            |
| Exponential Moving Average | به‌روزرسانی تخمین هزینه            |
| Bounded Beam Search        | محدودسازی فضای جستجو در صورت ضرورت |

منابع معتبر برای مستندسازی:

- [PostgreSQL — Query Planning](https://www.postgresql.org/docs/current/runtime-config-query.html?utm_source=chatgpt.com)
- [Apache Calcite — Query Optimizer](https://calcite.apache.org/docs/algebra.html?utm_source=chatgpt.com)
- [Access Path Selection in a Relational Database Management System — Selinger et al., 1979](https://doi.org/10.1145/582095.582099?utm_source=chatgpt.com)

این منابع از اصول شناخته‌شده بهینه‌سازی اجرای عملیات پشتیبانی می‌کنند. کاربرد اختصاصی آن‌ها در معماری هوش مصنوعی مدار نیازمند آزمایش است. منابع در این پاسخ مجدداً به‌صورت آنلاین بررسی نشده‌اند.

## **۳. ساختار اجرایی پیشنهادی**

**User Request**

سوال، شرایط، زبان و هدف کاربر

**Scientific Requirements**

نیازهای علمی و قوانین اجباری

**Execution Plan Registry**

مسیرهای اجرایی از قبل تعریف‌شده

**Capability**

صلاحیت

**Resources**

منابع

**Cost Profile**

هزینه

**Quality-Constrained Optimizer**

انتخاب کم‌هزینه‌ترین مسیر واجد شرایط

**Existing MADAR Scheduler**

اجرای برنامه انتخاب‌شده

**Scientific Validation & Response**

اعتبارسنجی، پاسخ‌دهی و ثبت عملکرد واقعی

هیچ Scheduler یا موتور هوش مصنوعی جدیدی ایجاد نخواهد شد.

## **۴. Execution Plan Templates**

به‌جای اینکه مدار برای هر سوال هزاران ترکیب احتمالی را بررسی کند، باید مجموعه‌ای از مسیرهای اجرایی استاندارد و آزمایش‌شده داشته باشد.

| شناسه  | مسیر اجرایی                                     |
| ------ | ----------------------------------------------- |
| EP-001 | Fast A&Q → Validation                           |
| EP-002 | Fast Knowledge → Deputy → Validation            |
| EP-003 | Hybrid Retrieval → Deputy → Validation          |
| EP-004 | Hybrid Retrieval → Master → Validation          |
| EP-005 | Late Interaction → Evidence Selection → Deputy  |
| EP-006 | Advanced Retrieval → Master → Deep Verification |
| EP-007 | Compiled Rust Skill → Scientific Validation     |
| EP-008 | Multi-Domain Retrieval → Composite Reasoning    |

تمام مسیرها باید به دروازه نهایی اعتبارسنجی علمی متصل باشند؛ حتی اگر در نمایش خلاصه جدول ذکر نشده باشد.

هر مسیر دارای نسخه، پیش‌شرط، قابلیت‌های موردنیاز، بودجه و مسیر جایگزین خواهد بود.

## **۵. انتخاب مسیر براساس کیفیت و هزینه**

اصل مهم این است که کیفیت علمی نباید با سرعت معامله شود.

ابتدا مجموعه مسیرهای واجد شرایط تعیین می‌شود:

\\[ P\_{\mathrm{eligible}}= \\{p\mid G(p)=1,\ Q_L(p)\geq Q\_{\min}\\} \\]

سپس از میان آن‌ها مسیر مناسب انتخاب می‌شود:

\\[ p^\*=\arg\min\_{p\in P\_{\mathrm{eligible}}} C(p) \\]

در این فرمول:

| متغیر           | مفهوم                                      |
| --------------- | ------------------------------------------ |
| \\(G(p)\\)      | رعایت تمام قوانین اجباری                   |
| \\(Q_L(p)\\)    | حد پایین تخمینی کیفیت براساس ارزیابی مستقل |
| \\(Q\_{\min}\\) | حداقل کیفیت موردنیاز                       |
| \\(C(p)\\)      | هزینه تخمینی اجرای مسیر                    |

صلاحیت یک مسیر براساس نتایج Benchmark تعیین می‌شود، نه ادعای مدل درباره توانایی خودش.

## **۶. شبیه‌ساز انتخاب مسیر**

### **Execution Plan Optimizer**

نوع سوال

تکراری

معمولی

پیچیده

حداقل کیفیت فرضی

**95%**

بودجه حافظه آزاد

**8 GB**

**EP-001 — Fast A&Q**

Quality: 99% · Memory: 0.1 GB

30 ms

**EP-002 — Fast Knowledge + Deputy**

Quality: 94% · Memory: 2 GB

350 ms

**EP-003 — Hybrid + Deputy**

Quality: 96% · Memory: 4 GB

750 ms

**EP-004 — Hybrid + Master**

Quality: 98% · Memory: 8 GB

2200 ms

**EP-005 — Late Interaction + Deputy**

Quality: 97% · Memory: 5 GB

1100 ms

**EP-006 — Deep Scientific Processing**

Quality: 99% · Memory: 12 GB

4500 ms

مسیر منتخب

## **EP-003 — Hybrid + Deputy**

# **750 ms**

تمام اعداد فرضی هستند و عملکرد واقعی مدار را نشان نمی‌دهند. صلاحیت Fast A&Q نیز مستلزم تطابق معتبر سوال و شرایط است.

## **۷. ساختار تخمین هزینه**

مدار نباید فقط زمان اجرای مدل را در نظر بگیرد.

| شاخص               | مسئولیت                   |
| ------------------ | ------------------------- |
| Queue Cost         | زمان انتظار در صف         |
| Model Loading Cost | هزینه بارگذاری مدل        |
| Retrieval Cost     | هزینه بازیابی دانش        |
| Prefill Cost       | پردازش توکن‌های ورودی     |
| Decode Cost        | تولید پاسخ                |
| Verification Cost  | اعتبارسنجی علمی           |
| Transfer Cost      | انتقال اطلاعات            |
| Memory Cost        | مصرف RAM و VRAM           |
| Failure Risk       | احتمال نیاز به اجرای مجدد |

برای عملیات متوالی، هزینه زمانی مراحل جمع می‌شود. برای عملیات موازی، باید مسیر بحرانی و محدودیت منابع مشترک محاسبه شوند.

بنابراین جمع ساده زمان تمام عملیات موازی، تخمین مناسبی برای زمان نهایی پاسخ نیست.

## **۸. الگوریتم Critical Path**

فرض کنیم مدار برای پاسخ‌دهی سه عملیات مستقل داشته باشد.

### **Parallel Execution DAG**

اجرای متوالی

# **630 ms**

اجرای موازی نظری

# **590 ms**

مثال فرضی با فرض استقلال عملیات و منابع کافی. رقابت بر سر CPU، GPU و حافظه ممکن است زمان واقعی را افزایش دهد.

### **MADAR-ALG-086-001**

برای محاسبه طول مسیر بحرانی در یک DAG، پیشنهاد می‌کنم از **Kahn's Topological Sort همراه با Dynamic Programming** استفاده شود.

\\[ F(v)=T(v)+\max\_{u\in Pred(v)}F(u) \\]

این الگوریتم برای گراف بدون دور دارای پیچیدگی زمانی \\(O(V+E)\\) است.

## **۹. ساختار تابع Critical Path در Rust**

```
use std::collections::VecDeque;

#[derive(Debug)]
pub enum PlanError {
    InvalidGraph,
    CycleDetected,
    CostOverflow,
}

pub fn critical_path(
    durations: &[u64],
    successors: &[Vec<usize>],
) -> Result<u64, PlanError> {
    let n = durations.len();

    if successors.len() != n {
        return Err(PlanError::InvalidGraph);
    }

    let mut indegree = vec![0usize; n];
    let mut finish = durations.to_vec();
    let mut queue = VecDeque::new();

    for edges in successors {
        for &v in edges {
            if v >= n {
                return Err(PlanError::InvalidGraph);
            }
            indegree[v] += 1;
        }
    }

    for (i, &degree) in indegree.iter().enumerate() {
        if degree == 0 {
            queue.push_back(i);
        }
    }

    let mut visited = 0;

    while let Some(u) = queue.pop_front() {
        visited += 1;

        for &v in &successors[u] {
            let candidate = finish[u]
                .checked_add(durations[v])
                .ok_or(PlanError::CostOverflow)?;

            finish[v] = finish[v].max(candidate);

            indegree[v] -= 1;

            if indegree[v] == 0 {
                queue.push_back(v);
            }
        }
    }

    if visited != n {
        return Err(PlanError::CycleDetected);
    }

    Ok(finish.into_iter().max().unwrap_or(0))
}
```

### **مشخصات تابع**

| ویژگی                | مشخصات                    |
| -------------------- | ------------------------- |
| ورودی                | زمان مراحل و گراف وابستگی |
| خروجی                | طول مسیر بحرانی یا خطا    |
| پیچیدگی زمانی        | O(V+E)                    |
| حافظه اضافی          | O(V)                      |
| Recursion            | ندارد                     |
| Unsafe Rust          | ندارد                     |
| وابستگی خارجی        | ندارد                     |
| تشخیص گراف دوری      | دارد                      |
| مدیریت Overflow زمان | دارد                      |

این تابع تخمین نظری مسیر بحرانی را محاسبه می‌کند؛ Scheduler موجود همچنان مسئول تخصیص واقعی منابع خواهد بود.

## **۱۰. حذف مسیرهای غیرمؤثر با Pareto Dominance**

فرض کنیم چهار مسیر اجرایی دارای مشخصات زیر باشند:

### **Quality–Cost Trade-off**

Pareto FrontierDominated Plan

مثال فرضی: مسیر C از B گران‌تر و کم‌کیفیت‌تر است؛ بنابراین در شرایط قابل مقایسه حذف می‌شود.

### **MADAR-ALG-086-002**

```
pub struct PlanEstimate {
    pub latency_us: u64,
    pub peak_memory_bytes: u64,
    pub compute_cost: u64,
    pub quality_lower_bound_bp: u16,
}

pub fn dominates(
    a: &PlanEstimate,
    b: &PlanEstimate,
) -> bool {
    let no_worse =
        a.latency_us <= b.latency_us
        && a.peak_memory_bytes <= b.peak_memory_bytes
        && a.compute_cost <= b.compute_cost
        && a.quality_lower_bound_bp
            >= b.quality_lower_bound_bp;

    let strictly_better =
        a.latency_us < b.latency_us
        || a.peak_memory_bytes < b.peak_memory_bytes
        || a.compute_cost < b.compute_cost
        || a.quality_lower_bound_bp
            > b.quality_lower_bound_bp;

    no_worse && strictly_better
}
```

این تابع دارای پیچیدگی زمانی و فضایی \\(O(1)\\) است.

برای مجموعه کوچک مسیرها، مقایسه زوجی با پیچیدگی \\(O(P^2)\\) کافی است. بهتر است محاسبه Pareto Frontier عمدتاً هنگام تغییر پروفایل‌ها یا در زمان بیکاری انجام شود، نه برای هر درخواست.

مقایسه فقط میان مسیرهایی مجاز است که برای نوع سوال، زبان، شرایط علمی و محدوده دسترسی یکسان واجد صلاحیت باشند.

## **۱۱. یادگیری هزینه واقعی عملیات**

تخمین هزینه نباید برای همیشه ثابت باقی بماند. سخت‌افزار، حجم درخواست‌ها، مدل‌ها و شرایط اجرایی تغییر می‌کنند.

برای شروع، الگوریتم **EWMA** مناسب است:

\\[ E_t=\alpha X_t+(1-\alpha)E\_{t-1} \\]

### **Adaptive Cost Estimation**

ضریب تطبیق EWMA

**0.2**

زمان واقعیتخمین تطبیقی

نمونه فرضی. EWMA برای تخمین میانگین مناسب است، اما جایگزین اندازه‌گیری P95 و P99 نیست.

### **ساختار تابع**

```
pub fn update_cost_estimate(
    previous: f64,
    observed: f64,
    alpha: f64,
) -> Option<f64> {
    if !previous.is_finite()
        || !observed.is_finite()
        || previous < 0.0
        || observed < 0.0
        || !(0.0..=1.0).contains(&alpha)
    {
        return None;
    }

    let estimate =
        previous + alpha * (observed - previous);

    estimate.is_finite().then_some(estimate)
}
```

پیچیدگی زمانی و حافظه این تابع \\(O(1)\\) است.

برای تخمین صدک‌های تأخیر می‌توان از Histogram موجود در Observability استفاده کرد؛ نیازی به ذخیره تمام نمونه‌ها در RAM نیست.

## **۱۲. برنامه‌ریزی تطبیقی هنگام اجرا**

یکی از قابلیت‌های مهم این معماری، اصلاح برنامه در جریان پردازش است.

برای مثال، اگر مدار مسیر Hybrid Retrieval و معاون را انتخاب کند، اما شواهد به‌دست‌آمده کافی نباشند، نباید تمام عملیات از ابتدا تکرار شوند.

**Initial Execution Plan**

Hybrid Retrieval → Deputy

**Execution Checkpoint**

بررسی شواهد و نتایج واقعی

**Sufficient**

ادامه مسیر موجود

**Insufficient**

اصلاح مراحل باقی‌مانده

**Reuse Valid Intermediate Results**

استفاده مجدد از شواهد و نتایج سازگار

اصلاح برنامه باید محدود باشد و فقط در نقاط مشخص اجرا شود. تغییر مداوم مسیر می‌تواند خودش باعث کندی سیستم شود.

## **۱۳. MADAR-ALG-086-003 — Plan Selection**

```
INPUT:
    Request Requirements
    Active Snapshot
    Qualified Capabilities
    Available Resources
    Registered Execution Plans

PROCESS:
    01. Resolve mandatory policies.
    02. Classify request requirements.
    03. Load compatible plan templates.
    04. Filter unauthorized plans.
    05. Filter unqualified capabilities.
    06. Resolve quality requirements.
    07. Load measured cost profiles.
    08. Estimate critical path latency.
    09. Estimate peak resource usage.
    10. Remove infeasible plans.
    11. Remove dominated plans.
    12. Select lowest-cost eligible plan.
    13. Acquire resource leases.
    14. Execute through existing scheduler.
    15. Evaluate execution checkpoints.
    16. Replan remaining stages if necessary.
    17. Execute mandatory scientific gates.
    18. Deliver validated response.
    19. Record actual execution costs.
    20. Update eligible cost profiles.
    21. Register validated learning experience.

OUTPUT:
    Execution Plan
    Validated Response
    Execution Diagnostics
```

اگر هیچ مسیر واجد شرایط موجود نباشد، نتیجه باید به‌صورت نوع‌دار به Scheduler منتقل شود؛ نه اینکه مدار بدون صلاحیت علمی یک مسیر ضعیف را انتخاب کند.

## **۱۴. ساختار قراردادهای Rust**

```
pub enum PlanDecision {
    Execute(ExecutionPlanId),
    WaitForResources,
    RequiresClarification,
    InsufficientEvidence,
    NoQualifiedPlan,
}

pub trait ExecutionPlanner {
    fn select(
        &self,
        requirements: &RequestRequirements,
        capabilities: &CapabilitySnapshot,
        resources: &ResourceSnapshot,
    ) -> Result<PlanDecision, PlanningError>;
}
```

شناسه‌ها و انواع مشترک از `madar-contracts` دریافت خواهند شد.

### **توابع اصلی**

| تابع                        | مسئولیت                |
| --------------------------- | ---------------------- |
| `load_plan_templates()`     | دریافت مسیرهای ثبت‌شده |
| `validate_plan_graph()`     | بررسی ساختار DAG       |
| `filter_qualified_plans()`  | بررسی صلاحیت           |
| `estimate_plan_cost()`      | تخمین هزینه            |
| `critical_path()`           | محاسبه مسیر بحرانی     |
| `estimate_peak_resources()` | تخمین منابع            |
| `dominates()`               | مقایسه مسیرها          |
| `pareto_frontier()`         | حذف مسیرهای ضعیف       |
| `select_execution_plan()`   | انتخاب نهایی           |
| `should_replan()`           | تشخیص ضرورت تغییر مسیر |
| `replan_remaining()`        | اصلاح مراحل باقی‌مانده |
| `update_cost_estimate()`    | تطبیق تخمین            |
| `record_execution_result()` | ثبت عملکرد             |
| `validate_plan_release()`   | بررسی نسخه جدید        |

## **۱۵. انتخاب الگوریتم مناسب براساس مقیاس**

| الگوریتم            | کاربرد                       | تصمیم      |
| ------------------- | ---------------------------- | ---------- |
| Linear Scan         | انتخاب از میان مسیرهای محدود | پیش‌فرض    |
| HashMap Lookup      | یافتن مسیرهای ثبت‌شده        | پیش‌فرض    |
| Topological Sort    | اعتبار DAG                   | حیاتی      |
| Dynamic Programming | مسیر بحرانی                  | حیاتی      |
| Pareto Filtering    | حذف مسیرهای نامناسب          | بالا       |
| EWMA                | تخمین تطبیقی هزینه           | بالا       |
| Bounded Beam Search | ترکیب مسیرهای پیچیده         | مشروط      |
| Branch and Bound    | جستجوی ترکیب بهینه           | تحقیقاتی   |
| Contextual Bandits  | یادگیری انتخاب مسیر          | آزمایشگاهی |

**پیشنهاد اجرایی:** در نسخه ابتدایی از Linear Scan روی تعداد محدودی مسیر واجد شرایط استفاده شود. استفاده از الگوریتم‌های جستجوی پیچیده یا مدل‌های یادگیری برای انتخاب مسیر تنها زمانی مجاز باشد که روش ساده کافی نباشد.

## **۱۶. Execution Plan DNA**

```
{
  "plan_id": "EP-003",
  "plan_version": 1,
  "snapshot_id": "SNAPSHOT-028",
  "request_type": "scientific_question",
  "supported_languages": [
    "fa-AF", "ar", "ps", "en"
  ],
  "required_capability_ids": [],
  "required_policy_ids": [],
  "execution_stage_ids": [],
  "dependency_edges": [],
  "quality_profile_id": null,
  "cost_profile_id": null,
  "estimated_latency_us": null,
  "estimated_peak_memory_bytes": null,
  "fallback_plan_ids": [],
  "checkpoint_ids": [],
  "maximum_replans": 1,
  "approval_status": "pending"
}
```

مقدار `maximum_replans` یک تنظیم اولیه پیشنهادی است، نه محدودیت نهایی اثبات‌شده.

این DNA توسعه Execution Path DNA معماری 059 خواهد بود. نباید دو Registry جداگانه برای یک مسئولیت ایجاد شود.

## **۱۷. تأثیر بر آموزش معاون**

معاون باید علاوه بر یادگیری دانش، **روش انتخاب مسیر حل مسئله** را نیز یاد بگیرد.

| تجربه آموزشی                | هدف                        |
| --------------------------- | -------------------------- |
| Successful Execution Plan   | شناخت مسیر موفق            |
| Unnecessary Master Call     | کاهش وابستگی به استاد      |
| Insufficient Retrieval      | تشخیص نیاز به دانش بیشتر   |
| Excessive Context           | جلوگیری از پردازش اضافی    |
| Correct Escalation          | شناخت حدود صلاحیت          |
| Resource-Efficient Solution | حل مسئله با هزینه کمتر     |
| Failed Execution Plan       | شناخت مسیر نامناسب         |
| Successful Replanning       | اصلاح مسیر بدون تکرار کامل |

فرایند یادگیری:

**Observed Execution**

ثبت مسیر و نتیجه واقعی

**Scientific Evaluation**

تأیید مستقل کیفیت

**Cost Comparison**

مقایسه با مسیرهای دیگر

**Procedural Memory**

ثبت روش معتبر

**Deputy Training**

آموزش انتخاب مسیر

**Capability Qualification**

آزمایش مستقل صلاحیت

معاون تنها در صورت حفظ کیفیت علمی برای کاهش هزینه پاداش دریافت می‌کند. انتخاب مسیر سریع اما نامعتبر باید به‌عنوان تجربه منفی ثبت شود.

## **۱۸. ساختار تکنالوژی‌ها و کتابخانه‌ها**

| تکنالوژی یا کتابخانه  | مسئولیت                          |
| --------------------- | -------------------------------- |
| Rust Standard Library | انتخاب، مقایسه و محاسبات پایه    |
| `petgraph`            | گراف اجرایی موجود                |
| `tokio`               | هماهنگی عملیات                   |
| `serde`               | قراردادهای اطلاعات               |
| `sqlx`                | ذخیره پروفایل‌های اجرایی         |
| `arc-swap`            | انتشار اتمی تنظیمات در صورت نیاز |
| `moka`                | Cache محدود مسیرها               |
| `tracing`             | ثبت مراحل اجرا                   |
| Prometheus            | شاخص‌های عملکرد                  |
| OpenTelemetry         | مشاهده مسیر کامل درخواست         |
| `criterion`           | Benchmark الگوریتم‌ها            |
| `proptest`            | آزمایش ویژگی‌های الگوریتم        |

تمام این تکنالوژی‌ها باید به Technology Registry موجود متصل شوند. وابستگی‌های تکراری یا غیرضروری نباید اضافه شوند.

## **۱۹. ساختار پوشه‌ها و کدها**

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── foundation/
│       │   └── madar-contracts/
│       │       └── src/types/
│       │           └── execution_plan.rs
│       │
│       ├── orchestration/
│       │   └── madar-scheduler/
│       │       └── src/
│       │           └── execution_planning/
│       │               ├── mod.rs
│       │               ├── registry.rs
│       │               ├── eligibility.rs
│       │               ├── optimizer.rs
│       │               ├── critical_path.rs
│       │               ├── pareto.rs
│       │               ├── checkpoints.rs
│       │               ├── replanning.rs
│       │               └── cost_model/
│       │                   ├── mod.rs
│       │                   ├── estimator.rs
│       │                   ├── profiles.rs
│       │                   └── calibration.rs
│       │
│       └── intelligence/
│           └── madar-evaluation/
│               └── src/
│                   └── execution_evaluation/
│
├── configuration/
│   └── execution_policies/
│       ├── planning.toml
│       └── cost_profiles.toml
│
├── tests/
│   └── execution_planning/
│       ├── eligibility.rs
│       ├── critical_path.rs
│       ├── pareto.rs
│       ├── replanning.rs
│       ├── concurrency.rs
│       └── resource_limits.rs
│
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-086.md
    └── algorithms/
        ├── MADAR-ALG-086-001.md
        ├── MADAR-ALG-086-002.md
        └── MADAR-ALG-086-003.md
```

پوشه `execution_planning` همان ساختار موجود معماری‌های 059 و 075 است و توسعه داده می‌شود. بخش Pipelines قبلی نیز در جای خود باقی می‌ماند.

### **تفکیک مسئولیت کدها**

| ماژول               | مسئولیت              |
| ------------------- | -------------------- |
| Contracts           | قراردادهای نوع‌دار   |
| Optimizer           | انتخاب مسیر          |
| Cost Model          | تخمین هزینه          |
| Capability Registry | صلاحیت علمی و اجرایی |
| Resource Governor   | تخصیص منابع          |
| Scheduler           | اجرای مسیر           |
| Evaluation          | آزمایش کیفیت         |
| Evidence Engine     | اعتبارسنجی علمی      |
| Django              | تنظیمات و نظارت      |

Optimizer نباید مستقیماً مدل اجرا کند، منابع GPU تخصیص دهد یا پاسخ علمی را تأیید نماید.

## **۲۰. ساختار قوانین**

| شناسه   | قانون                                               |
| ------- | --------------------------------------------------- |
| EPO-001 | قوانین علمی بر بهینه‌سازی هزینه مقدم هستند.         |
| EPO-002 | مسیر باید دارای صلاحیت آزمایش‌شده باشد.             |
| EPO-003 | تخمین هزینه باید براساس داده‌های واقعی اصلاح شود.   |
| EPO-004 | برنامه‌ریزی باید محدودیت زمانی داشته باشد.          |
| EPO-005 | مسیر اجرایی دارای وابستگی دوری پذیرفته نشود.        |
| EPO-006 | اصلاح برنامه باید محدود و قابل نظارت باشد.          |
| EPO-007 | نتایج میانی معتبر در صورت سازگاری حفظ شوند.         |
| EPO-008 | تخصیص منابع تنها توسط Resource Governor انجام شود.  |
| EPO-009 | مسیرها و پروفایل‌ها نسخه‌بندی شوند.                 |
| EPO-010 | تغییر مسیر نباید قوانین علمی را حذف کند.            |
| EPO-011 | مسیر ناموفق نباید به‌عنوان تجربه مثبت ثبت شود.      |
| EPO-012 | تغییر سیاست نیازمند آزمایش و تأیید باشد.            |
| EPO-013 | الگوریتم پیچیده تنها با اثبات منفعت فعال شود.       |
| EPO-014 | اطلاعات خصوصی کاربران میان مسیرهای مشترک افشا نشود. |
| EPO-015 | تمام تصمیمات اجرایی قابل ردیابی باشند.              |

این قوانین به Policy Engine موجود معماری 067 اضافه می‌شوند.

## **۲۱. تنظیمات و کنترل کامل در ویب‌سایت**

## **Execution Plan Management**

MADAR Administration

Settings → Intelligence Center → Execution Optimization → Planning

**Planning Configuration**

Adaptive Planning

Configurable

Optimization Algorithm

Manage

Maximum Planning Time

Configure

Maximum Candidate Plans

Configure

Maximum Replans

Configure

Cost Profile Calibration

Manage

Execution Plan Versions

Manage

Scientific Quality Gates

Protected

Capability Qualification

Protected

Resource Governance

Required

**Live Performance Monitor**

Planning Latency

# **—**

Selected Plans

# **—**

Valid Responses/sec

# **—**

Master Calls

# **—**

Deputy Independence

# **—**

Cost Prediction Error

# **—**

Resource Savings

# **—**

Replanning Rate

# **—**

Failed Plans

# **—**

P95 Response Time

# **—**

Scientific Accuracy

# **—**

Active Plan Versions

# **—**

**Management**

Execution Plan Registry

Plan Dependency Inspector

Cost Profile Registry

Algorithm Comparison

Execution History

Plan Approval Center

Rollback History

طرح مفهومی پنل مدیریت؛ هنوز به ویب‌سایت واقعی مدار اضافه نشده است.

### **صلاحیت‌های مدیریتی**

| عملیات                         | صلاحیت              |
| ------------------------------ | ------------------- |
| مشاهده مسیرها و هزینه‌ها       | ناظر                |
| تنظیم بودجه برنامه‌ریزی        | مدیر اجرایی         |
| ایجاد مسیر آزمایشی             | مدیر معماری         |
| شروع و توقف آزمایش             | مدیر آزمایشگاه      |
| تأیید مسیر جدید                | صلاحیت تأیید انتشار |
| Rollback                       | مدیر مجاز           |
| غیرفعال‌سازی اعتبارسنجی اجباری | ممنوع               |

تمام تغییرات از Control API موجود Rust عبور کرده، نسخه‌بندی شده و در Audit Log ثبت خواهند شد.

## **۲۲. نظارت بر ساختار پاسخ‌دهی**

در بخش **Message → Response Diagnostics** ادمین باید بتواند مسیر واقعی تولید هر پاسخ را مشاهده کند.

**Execution Trace**

نمونه فرضی

Request: REQ-00125 · Plan: EP-003

Request Understanding

20 ms

Plan Selection

1 ms

Hybrid Retrieval

85 ms

Evidence Selection

4 ms

Deputy Inference

420 ms

Scientific Verification

35 ms

Response Formatting

5 ms

زمان مجموع فرضی

**570 ms**

Master Calls

**0**

Scientific Gate

Passed

این بخش شامل تصمیمات ساختاریافته، منابع، هزینه‌ها و نتایج اعتبارسنجی است؛ نه افکار داخلی خصوصی مدل.

## **۲۳. ارتباط با معماری‌های قبلی**

| معماری   | ارتباط مستقیم               |
| -------- | --------------------------- |
| ARCH-012 | مسیر پاسخ آماده             |
| ARCH-014 | استفاده از Fast Knowledge   |
| ARCH-015 | اشتراک نتایج اجرایی         |
| ARCH-016 | تعیین عمق تفکر              |
| ARCH-018 | اجرای مهارت‌های کامپایل‌شده |
| ARCH-019 | اعتبار علمی                 |
| ARCH-021 | Knowledge Firewall          |
| ARCH-023 | Prefix Cache                |
| ARCH-024 | آموزش معاون                 |
| ARCH-026 | پاداش و جریمه               |
| ARCH-030 | Processing Fabric           |
| ARCH-033 | انتخاب مدل                  |
| ARCH-034 | بهینه‌سازی Inference        |
| ARCH-038 | مدیریت منابع                |
| ARCH-042 | Snapshot اتمی               |
| ARCH-049 | استقلال از مدل              |
| ARCH-050 | چرخه وظایف                  |
| ARCH-051 | صلاحیت قابلیت‌ها            |
| ARCH-054 | سرمایه‌گذاری آموزشی         |
| ARCH-056 | تشخیص خطا                   |
| ARCH-059 | بهینه‌سازی مسیر اجرایی مادر |
| ARCH-061 | قراردادهای ماژول‌ها         |
| ARCH-062 | Benchmark                   |
| ARCH-067 | اجرای قوانین                |
| ARCH-069 | پردازش دسته‌ای              |
| ARCH-073 | محاسبات افزایشی             |
| ARCH-074 | بازسازی اجرا                |
| ARCH-075 | Pipeline                    |
| ARCH-078 | محاسبه هزینه توکن           |
| ARCH-080 | آموزش انتخابی معاون         |
| ARCH-081 | ساختار پاسخ                 |
| ARCH-082 | اعتبارسنجی تطبیقی           |
| ARCH-083 | انتخاب شواهد                |
| ARCH-084 | گواهی علمی                  |
| ARCH-085 | بازیابی چندبرداری           |

### **جلوگیری از تداخل مسئولیت‌ها**

| معماری | مسئولیت اختصاصی                                     |
| ------ | --------------------------------------------------- |
| 016    | چه مقدار تفکر لازم است؟                             |
| 033    | کدام مدل واجد شرایط است؟                            |
| 038    | چه منابعی قابل تخصیص است؟                           |
| 059    | چگونه مسیر اجرایی بهینه شود؟                        |
| 078    | هزینه منابع چقدر است؟                               |
| 082    | چه نوع اعتبارسنجی لازم است؟                         |
| 086    | کدام ترکیب واجد شرایط، کمترین هزینه اجرایی را دارد؟ |

معماری 086 در سطح پیاده‌سازی زیرمجموعه معماری 059 خواهد بود، نه یک موتور مستقل.

## **۲۴. ارتباط با قوانین مادر**

| قانون               | نحوه رعایت                    |
| ------------------- | ----------------------------- |
| MADAR-RULE-ENG-001  | سادگی و منفعت اثبات‌شده       |
| MADAR-RULE-TECH-001 | ثبت الگوریتم‌ها و تکنالوژی‌ها |
| MADAR-RULE-ARCH-001 | مستندسازی و سازگاری           |
| MADAR-RULE-MEM-001  | حفظ تجربیات اجرایی            |
| MADAR-RULE-GOV-001  | نظارت و کنترل کامل            |
| MADAR-RULE-EXT-001  | رعایت محدودیت منابع خارجی     |
| MADAR-ADR-003       | اولویت Rust                   |

## **۲۵. مراحل پیاده‌سازی عملی**

| مرحله   | فعالیت                     | پیچیدگی |
| ------- | -------------------------- | ------- |
| Phase 1 | تعریف مسیرهای استاندارد    | کم      |
| Phase 2 | ثبت هزینه واقعی مراحل      | کم      |
| Phase 3 | فیلتر صلاحیت و Linear Scan | کم      |
| Phase 4 | محاسبه Critical Path       | کم      |
| Phase 5 | کالیبراسیون EWMA           | کم      |
| Phase 6 | Pareto Optimization        | متوسط   |
| Phase 7 | اصلاح تطبیقی مسیر          | متوسط   |
| Phase 8 | آموزش معاون                | متوسط   |
| Phase 9 | الگوریتم‌های پیشرفته       | مشروط   |

مراحل اول تا پنجم باید پیش از توسعه روش‌های پیچیده‌تر تکمیل و آزمایش شوند.

## **۲۶. آزمایش‌های اجباری**

| شناسه       | آزمایش                            |
| ----------- | --------------------------------- |
| EPO-TST-001 | انتخاب ارزان‌ترین مسیر واجد شرایط |
| EPO-TST-002 | رد مسیر فاقد صلاحیت               |
| EPO-TST-003 | تشخیص وابستگی دوری                |
| EPO-TST-004 | صحت Critical Path                 |
| EPO-TST-005 | صحت Pareto Dominance              |
| EPO-TST-006 | پایداری تخمین هزینه               |
| EPO-TST-007 | تغییر ناگهانی بار سیستم           |
| EPO-TST-008 | محدودیت RAM و VRAM                |
| EPO-TST-009 | اصلاح مسیر بدون تکرار غیرضروری    |
| EPO-TST-010 | درخواست‌های همزمان                |
| EPO-TST-011 | تغییر نسخه مدل                    |
| EPO-TST-012 | Rollback تنظیمات                  |
| EPO-TST-013 | حفظ کیفیت چهار زبان               |
| EPO-TST-014 | عدم افشای اطلاعات خصوصی           |
| EPO-TST-015 | حفظ قوانین علمی                   |
| EPO-TST-016 | مقایسه سربار Optimizer            |

## **۲۷. معیارهای پذیرش نهایی**

چهار نسخه باید با یکدیگر مقایسه شوند:

| نسخه | روش                               |
| ---- | --------------------------------- |
| A    | مسیر اجرایی ثابت                  |
| B    | انتخاب براساس قواعد ساده          |
| C    | انتخاب مبتنی بر هزینه و صلاحیت    |
| D    | انتخاب تطبیقی همراه با Replanning |

معیارهای مقایسه شامل کیفیت علمی، P50/P95/P99، تعداد پاسخ‌های معتبر در ثانیه، مصرف RAM و VRAM، فراخوانی استاد، استقلال معاون، عدالت میان کاربران و سربار خود برنامه‌ریز خواهد بود.

اگر نسخه B عملکرد بهتری نسبت به نسخه D داشته باشد، همان نسخه ساده باید در Production باقی بماند.

## **۲۸. ارزیابی نهایی معماری**

### **MADAR-ARCH-086**

پتانسیل افزایش سرعت

مدیریت منابع محدود

حفظ کیفیت علمی

استقلال معاون

ساختارمندی

قابلیت نظارت

سادگی نسخه ابتدایی

سازگاری با Rust

ارزیابی مهندسی پیشنهادی، نه نتیجه Benchmark واقعی.

| مشخصات              | وضعیت      |
| ------------------- | ---------- |
| موتور مستقل جدید    | نیاز ندارد |
| مدل هوش مصنوعی جدید | نیاز ندارد |
| دیتابیس مستقل       | نیاز ندارد |
| Scheduler جدید      | نیاز ندارد |
| پشتوانه مهندسی      | Level A    |
| ترکیب اختصاصی مدار  | Level D    |
| اولویت              | بالا       |

وضعیت معماری

در انتظار تأیید

معماری 085 در حافظه ثبت شده است. توابع Rust معماری 086 هنوز کامپایل و آزمایش نشده‌اند و مسیرهای پوشه‌ها باید با Registry نهایی پروژه تطبیق داده شوند. اسناد کامل نسخه‌بندی‌شده معماری‌های مدار نیز هنوز ایجاد نشده‌اند.

**اصل بنیادی معماری 086:** هوشمندی مدار تنها در توانایی حل مسائل نیست؛ بلکه در توانایی انتخاب کم‌هزینه‌ترین روش معتبر برای حل هر مسئله، استفاده مؤثر از قابلیت‌های موجود و یادگیری از نتیجه واقعی اجرای آن نیز است.
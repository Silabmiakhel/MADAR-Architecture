وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار.

# **MADAR-ARCH-081**

## **Structured Evidence-Bound Response Generation — SEBRG**

**معماری تولید پاسخ ساختاریافته با اتصال مستقیم هر ادعای علمی به شواهد معتبر.**

در بسیاری از سیستم‌های RAG، ابتدا مدل یک پاسخ آزاد تولید می‌کند و سپس سیستم دیگری تلاش می‌کند صحت آن را بررسی کند.

این روش سه مشکل دارد: احتمال تولید ادعاهای فاقد پشتوانه، هزینه بررسی مجدد تمام پاسخ و دشواری تشخیص محل دقیق اشتباه.

پیشنهاد من این است که مدار از همان ابتدای تولید پاسخ، مدل را ملزم به رعایت یک قرارداد ساختاریافته کند؛ به‌گونه‌ای که ادعاها، شواهد، شرایط، استثناها و نتایج علمی از یکدیگر قابل تفکیک باشند.

در نتیجه Rust می‌تواند بخش بزرگی از بررسی‌های ساختاری و استنادی را بدون فراخوانی مجدد مدل انجام دهد.

## **۱. تغییر بنیادی در مسیر تولید پاسخ**

**روش معمولی RAG**

Question

Knowledge Retrieval

Free-Text Generation

Full Answer Verification

Correction / Regeneration

Final Response

**روش پیشنهادی مدار**

Question

Verified Evidence Packet

Structured Generation

Claim-Level Validation

Targeted Repair

Rust Response Renderer

تفاوت بنیادی این است که در روش پیشنهادی، ساختار علمی پاسخ هنگام تولید شکل می‌گیرد؛ نه اینکه مدار مجبور باشد پس از تولید پاسخ، تمام اجزای علمی آن را مجدداً استخراج کند.

## **۲. Evidence Reference Table**

مدار قبل از ارسال اطلاعات به مدل، یک جدول موقت از شواهد قابل استفاده ایجاد می‌کند.

| Reference | Source ID | Page | نوع اطلاعات      |
| --------- | --------- | ---- | ---------------- |
| E1        | SRC-0012  | 125  | تعریف علمی       |
| E2        | SRC-0048  | 86   | شرایط            |
| E3        | SRC-0081  | 210  | استثنا           |
| E4        | SRC-0125  | 48   | دیدگاه علمی دیگر |
| E5        | SRC-0201  | 92   | شواهد تکمیلی     |

این جدول نمونه است و تمام شناسه‌ها فرضی هستند.

مدل به‌جای تولید نام کتاب، نویسنده، شماره صفحه و مشخصات منبع، تنها شناسه کوتاه شواهد را استفاده می‌کند.

برای مثال:

```
{
  "claim": "Scientific claim",
  "evidence": ["E1", "E2"]
}
```

سپس Rust مشخصات واقعی منابع را از Knowledge Base استخراج می‌کند.

### **مزیت عملی**

مدل دیگر مسئول تولید شماره صفحه، نام نویسنده و مشخصات کتاب نیست. این مسئولیت به بخش قطعی و قابل آزمایش Rust انتقال می‌یابد.

این کار احتمال جعل مشخصات استناد را کاهش می‌دهد؛ اما همچنان باید بررسی شود که محتوای منبع واقعاً ادعای مدل را پشتیبانی می‌کند.

## **۳. Scientific Response Intermediate Representation**

در مهندسی کامپایلرها، معمولاً از یک ساختار میانی یا Intermediate Representation برای انتقال اطلاعات میان مراحل استفاده می‌شود.

پیشنهاد می‌کنم مدار نیز برای پاسخ‌های علمی خود چنین ساختاری داشته باشد:

**MADAR Response IR**

**Model Intelligence**

درک، تحلیل و تولید محتوای علمی

### **Response IR**

Direct Answer

Scientific Claims

Evidence References

Conditions

Exceptions

Scientific Opinions

Uncertainty

Conclusion

**Rust Validation & Rendering**

**Telegram**

**Web**

**API**

یک پاسخ علمی معتبر می‌تواند بدون اجرای مجدد مدل، در قالب‌های مختلف نمایش داده شود.

## **۴. ساختار واقعی اطلاعات پاسخ**

نمونه قرارداد اولیه پاسخ:

```
{
  "schema_version": "1.0",
  "language": "fa-AF",
  "status": "answered",
  "blocks": [
    {
      "id": "C1",
      "type": "claim",
      "text": "Scientific claim",
      "evidence": ["E1", "E2"]
    },
    {
      "id": "C2",
      "type": "condition",
      "text": "Applicable condition",
      "evidence": ["E2"]
    },
    {
      "id": "C3",
      "type": "exception",
      "text": "Applicable exception",
      "evidence": ["E3"]
    }
  ]
}
```

این ساختار باید عمداً کوچک نگه داشته شود.

شناسه درخواست، نسخه مدل، زمان پاسخ، مصرف منابع، وضعیت تأیید و سایر Metadataهایی که Rust از قبل در اختیار دارد، نباید توسط مدل تولید شوند.

در غیر این صورت، توکن‌های اضافی و پیچیدگی غیرضروری ایجاد خواهد شد.

## **۵. پشتوانه علمی و مهندسی**

### **Constrained Decoding**

این تکنالوژی هنگام تولید توکن‌ها، خروجی مدل را به ساختار مشخصی محدود می‌کند.

موتور vLLM در مستندات رسمی خود از JSON Schema، Grammar، Regex و Choice برای تولید خروجی ساختاریافته پشتیبانی می‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.vllm.ai\&sz=32)

vLLM



منبع: [vLLM Structured Outputs](https://docs.vllm.ai/en/stable/features/structured_outputs/?utm_source=chatgpt.com)

### **XGrammar**

تحقیق XGrammar در سال ۲۰۲۴، روش‌هایی برای کاهش هزینه اجرای محدودیت‌های ساختاری هنگام تولید پاسخ مدل ارائه کرده است.

محققان با پیش‌محاسبه بخشی از محدودیت‌ها و همپوشانی پردازش Grammar با اجرای GPU، سربار تولید ساختاریافته را در آزمایش‌های خود کاهش داده‌اند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv



منبع: [XGrammar Research Paper](https://arxiv.org/abs/2411.15100?utm_source=chatgpt.com)

این تکنالوژی‌ها در موتورهای اجرایی موجود قابل استفاده هستند و مدار نیازی به ساخت یک Grammar Engine مستقل ندارد.

**محدودیت مهم:** Constrained Decoding صحت ساختار را کنترل می‌کند، نه صحت علمی محتوا را. یک JSON کاملاً معتبر همچنان ممکن است حاوی استدلال اشتباه باشد.

## **۶. ساختار تطبیقی پاسخ**

یکی از خطرات این معماری، تحمیل یک ساختار سنگین بر تمام پاسخ‌ها است.

بنابراین مدار باید متناسب با نوع درخواست، قرارداد مناسب را انتخاب کند.

| سطح | نوع پاسخ          | ساختار                      |
| --- | ----------------- | --------------------------- |
| R0  | سلام و تعامل ساده | متن کوتاه                   |
| R1  | Fast A&Q          | پاسخ تأییدشده موجود         |
| R2  | تعریف علمی        | ادعا و شواهد                |
| R3  | توضیح علمی        | ادعا، شواهد و شرایط         |
| R4  | مسئله فقهی پیچیده | شرایط، استثناها و دیدگاه‌ها |
| R5  | تحلیل عمیق        | ساختار علمی چندبخشی         |

این سطوح به Adaptive Thinking معماری 016 متصل می‌شوند، اما جایگزین سطوح تفکر آن نیستند.

سوال ساده نباید هزینه ساختار پاسخ یک تحقیق علمی پیچیده را تحمل کند.

## **۷. اعتبارسنجی سه‌مرحله‌ای**

**V1 — Structural Validation**

Rust بررسی می‌کند که ساختار، نوع فیلدها و محدودیت‌ها معتبر باشند.

بدون فراخوانی مدل

**V2 — Reference Validation**

Rust شناسه منابع، نسخه، صلاحیت دسترسی و مشخصات استناد را بررسی می‌کند.

عمدتاً عملیات قطعی

**V3 — Scientific Validation**

بررسی ارتباط واقعی شواهد با ادعاها، شرایط، استثناها و نتیجه علمی.

قواعد علمی، مدل اعتبارسنج و بررسی تخصصی متناسب با مسئله

اگر پاسخ در مرحله اول یا دوم نامعتبر باشد، نیازی نیست بلافاصله یک مدل بزرگ برای بررسی آن فراخوانی شود.

## **۸. اصلاح هدفمند پاسخ**

فرض کنیم مدل پاسخی دارای هشت ادعای علمی تولید کرده است.

### **Claim Validation Inspector**

Claim C1

Validated

Claim C2

Validated

Claim C3

Validated

Claim C4

Evidence insufficient

Claim C5

Validated

Claim C6

Validated

Claim C7

Validated

Claim C8

Validated

**Targeted Repair: C4**

اصلاح ادعای چهارم و بررسی مجدد ادعاهای وابسته و انسجام پاسخ.

نمونه فرضی نحوه تشخیص محل اشتباه.

در روش معمولی ممکن است مدل مجبور شود تمام پاسخ را دوباره تولید کند.

در مدار، ادعای نامعتبر و بخش‌های وابسته به آن مشخص خواهند بود. بنابراین اصلاح می‌تواند محدود به بخش‌های ضروری شود.

اگر اشتباه بر نتیجه کلی تأثیر داشته باشد، اعتبارسنجی گسترده یا تولید مجدد پاسخ همچنان ضروری خواهد بود.

## **۹. شبیه‌ساز کاهش هزینه اصلاح**

### **Response Repair Cost Simulator**

محاسبه فرضی برای ۱۰۰۰ پاسخ

طول متوسط پاسخ

**1500 tokens**

توکن موردنیاز برای اصلاح هدفمند

**200 tokens**

پاسخ‌های نیازمند اصلاح

**20%**

سربار ساختار JSON

**8%**

روش تولید مجدد کامل

# **1,800,000 tokens**

روش اصلاح هدفمند

# **1,660,000 tokens**

کاهش نظری توکن‌های تولیدی

# **7.8%**

این مدل فرض می‌کند هر پاسخ نامعتبر یک بار اصلاح می‌شود. هزینه ورودی، اعتبارسنجی، Grammar و اصلاحات ناموفق لحاظ نشده است.

نکته مهم این شبیه‌ساز آن است که ساختار JSON همیشه موجب افزایش سرعت نمی‌شود. اگر سربار ساختار بیشتر از منفعت اصلاح هدفمند باشد، باید قرارداد پاسخ ساده‌تر شود.

## **۱۰. تأثیر مستقیم بر آموزش معاون**

این معماری برای آموزش معاون نیز ارزش بالایی دارد.

به‌جای اینکه مدار صرفاً به معاون بگوید یک پاسخ اشتباه است، می‌تواند مشخص کند کدام بخش اشتباه بوده است.

| نوع اشتباه         | آموزش هدفمند       |
| ------------------ | ------------------ |
| Claim Error        | اصلاح ادعای علمی   |
| Evidence Error     | انتخاب شواهد مناسب |
| Condition Error    | شناخت شرایط        |
| Exception Error    | شناخت استثناها     |
| Attribution Error  | انتساب صحیح        |
| Conclusion Error   | اصلاح نتیجه‌گیری   |
| Completeness Error | تکمیل پاسخ         |
| Language Error     | بهبود بیان علمی    |

این اطلاعات مستقیماً به معماری‌های 056، 079 و 080 منتقل می‌شوند.

در نتیجه، مدار می‌تواند از اشتباهات واقعی خود نمونه‌های آموزشی دقیق‌تر تولید کند، بدون اینکه برای هر اشتباه مجبور به ساخت یک پاسخ آموزشی کامل باشد.

## **۱۱. الگوریتم اجرایی**

### **MADAR-ALG-081-001**

```
1. Resolve the active intelligence snapshot.
2. Identify the required response schema.
3. Retrieve the necessary scientific evidence.
4. Create a scoped evidence reference table.
5. Generate a structured model response.
6. Parse the response into typed Rust objects.
7. Validate schema and reference integrity.
8. Validate scientific claims and coverage.
9. Identify invalid claims and dependencies.
10. Perform bounded targeted repair if needed.
11. Revalidate affected claims and coherence.
12. Render the approved response.
13. Register evidence and validation metadata.
14. Deliver the response.
15. Register eligible learning experiences.
```

تعداد تلاش‌های اصلاح باید محدود باشد. اگر مدار نتواند پاسخ را معتبر سازد، باید محدودیت علمی خود را بیان کند؛ نه اینکه وارد چرخه نامحدود تولید و اصلاح شود.

## **۱۲. ساختار کد Rust**

پیشنهاد اولیه برای قراردادهای نوع‌دار:

```
pub enum BlockKind {
    Claim,
    Condition,
    Exception,
    Opinion,
    Conclusion,
    Uncertainty,
}

pub struct ResponseBlock {
    pub id: String,
    pub kind: BlockKind,
    pub text: String,
    pub evidence: Vec<EvidenceRef>,
}

pub struct ResponseDraft {
    pub schema_version: String,
    pub language: Language,
    pub blocks: Vec<ResponseBlock>,
}
```

ساختارهای `EvidenceRef` و `Language` باید از قراردادهای مشترک موجود استفاده کنند.

همچنین نوع `ValidatedResponse` باید از `ResponseDraft` جدا باشد و ایجاد آن تنها از مسیر اعتبارسنجی مجاز صورت گیرد.

این طراحی باعث می‌شود بخش ارسال پاسخ نتواند به‌صورت عادی یک Draft تأییدنشده را به کاربر تحویل دهد.

## **۱۳. تکنالوژی‌ها و کتابخانه‌ها**

| تکنالوژی                    | مسئولیت                  | ضرورت        |
| --------------------------- | ------------------------ | ------------ |
| Structured Generation       | تولید ساختاریافته        | حیاتی        |
| Constrained Decoding        | محدودسازی قالب خروجی     | بالا         |
| JSON Schema                 | تعریف قرارداد            | حیاتی        |
| XGrammar                    | اجرای محدودیت در Backend | مشروط        |
| Intermediate Representation | ساختار میانی پاسخ        | حیاتی        |
| Typed State                 | تفکیک Draft و پاسخ معتبر | حیاتی        |
| Referential Integrity       | بررسی شناسه شواهد        | حیاتی        |
| Claim-Level Validation      | اعتبارسنجی ادعاها        | معماری موجود |
| Incremental Validation      | بررسی بخش‌های متأثر      | بالا         |
| Deterministic Rendering     | نمایش قطعی پاسخ          | حیاتی        |

کتابخانه‌های پیشنهادی Rust:

| کتابخانه     | مسئولیت                         |
| ------------ | ------------------------------- |
| `serde`      | تبدیل ساختارهای اطلاعات         |
| `serde_json` | پردازش JSON                     |
| `schemars`   | ایجاد JSON Schema از انواع Rust |
| `jsonschema` | بررسی قرارداد JSON              |
| `thiserror`  | مدیریت خطاهای مشخص              |
| `proptest`   | آزمایش ورودی‌های مختلف          |
| `criterion`  | اندازه‌گیری عملکرد              |
| `tracing`    | نظارت بر مراحل اجرا             |

برای نسخه ابتدایی، استفاده از `serde`، `serde_json` و اعتبارسنجی نوع‌دار Rust کافی است. وابستگی‌های اضافی باید تنها در صورت ضرورت وارد پروژه شوند.

## **۱۴. ساختار پوشه‌ها و فایل‌ها**

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── foundation/
│       │   └── madar-contracts/
│       │       └── src/
│       │           └── types/
│       │               └── response/
│       │                   ├── draft.rs
│       │                   ├── block.rs
│       │                   ├── validated.rs
│       │                   └── schema.rs
│       ├── intelligence/
│       │   └── madar-response/
│       │       └── src/
│       │           ├── synthesis/
│       │           │   └── structured.rs
│       │           ├── validation/
│       │           │   ├── structure.rs
│       │           │   ├── references.rs
│       │           │   └── coverage.rs
│       │           ├── refinement/
│       │           │   └── targeted_repair.rs
│       │           └── rendering/
│       │               ├── plain_text.rs
│       │               ├── telegram.rs
│       │               ├── web.rs
│       │               └── api.rs
│       └── processing/
│           └── madar-inference/
│               └── src/
│                   └── adapters/
│                       └── structured_output.rs
├── configuration/
│   └── response_policies/
├── tests/
│   └── structured_response/
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-081.md
    └── algorithms/
        └── MADAR-ALG-081-001.md
```

این معماری به پوشه مادر جدید، دیتابیس جدید، سرویس مستقل یا موتور علمی موازی نیاز ندارد.

اعتبارسنجی علمی همچنان توسط Evidence Intelligence موجود انجام می‌شود. ماژول Response تنها آن را فراخوانی می‌کند و نباید الگوریتم‌های علمی آن را دوباره پیاده‌سازی کند.

## **۱۵. ساختار قوانین**

قواعد زیر به مجموعه Scientific Rules و Operational Rules موجود اضافه می‌شوند.

| شناسه پیشنهادی | قانون                                               |
| -------------- | --------------------------------------------------- |
| RESP-001       | قرارداد پاسخ باید نسخه‌بندی شود.                    |
| RESP-002       | مدل نباید Metadata معتبر منابع را اختراع کند.       |
| RESP-003       | شناسه شواهد باید متعلق به محدوده مجاز درخواست باشد. |
| RESP-004       | ادعاهای علمی باید اعتبارسنجی شوند.                  |
| RESP-005       | اصلاح ادعا باید وابستگی‌های علمی را بررسی کند.      |
| RESP-006       | قالب نمایش نباید معنای علمی پاسخ را تغییر دهد.      |
| RESP-007       | تلاش‌های اصلاح باید محدود باشند.                    |
| RESP-008       | پاسخ تأییدنشده نباید منتشر شود.                     |
| RESP-009       | ساختار پاسخ باید متناسب با پیچیدگی سوال باشد.       |
| RESP-010       | نسخه جدید قرارداد باید آزمایش سازگاری را بگذراند.   |

قوانین علمی و امنیتی اجباری قابل غیرفعال کردن نیستند. تنظیمات ظاهری و انتخاب قالب اجرایی در محدوده مجاز قابل مدیریت خواهند بود.

## **۱۶. مدیریت و نظارت در ویب‌سایت**

## **MADAR — Response Diagnostics**

Message → Response Diagnostics → Scientific Structure

Schema Validation

# **—**

Evidence Integrity

# **—**

Claim Accuracy

# **—**

Response Completeness

# **—**

Repair Attempts

# **—**

Validation Latency

# **—**

Output Token Overhead

# **—**

Rendering Time

# **—**

**Response Inspector**

Original Question

Selected Evidence

Structured Response

Claim Validation

Conditions & Exceptions

Targeted Corrections

Final Response

Execution Metrics

طرح مفهومی توسعه پنل موجود؛ بدون ایجاد گزینه جدید در Sidebar.

مدیریت قوانین این معماری در Model Rules، تنظیمات نمایش در Bot Panel و تنظیمات اجرایی در Settings باقی خواهند ماند.

## **۱۷. Architecture Compatibility**

| معماری قبلی                          | نحوه همکاری                            |
| ------------------------------------ | -------------------------------------- |
| ARCH-012 Fast A&Q                    | ذخیره و استفاده مجدد از پاسخ معتبر     |
| ARCH-016 Adaptive Thinking           | انتخاب ساختار متناسب                   |
| ARCH-018 Intelligence Compiler       | اجرای روش‌های ساختاریافته              |
| ARCH-019 Evidence Intelligence       | اعتبارسنجی ادعاها                      |
| ARCH-021 Knowledge Firewall          | محدودسازی منابع علمی                   |
| ARCH-022 Contextual Jurisprudence    | شرایط و استثناها                       |
| ARCH-035 Context Compression         | حفظ شواهد ضروری                        |
| ARCH-036 Truth Maintenance           | وابستگی ادعاها                         |
| ARCH-037 Process Reward              | ارزیابی عملیات قابل بررسی              |
| ARCH-042 Atomic Evolution            | ثبات نسخه منابع                        |
| ARCH-045 Conversational Intelligence | کیفیت تعامل                            |
| ARCH-048 Response Optimization       | بهبود بیان پاسخ                        |
| ARCH-049 Model-Agnostic Core         | استقلال از Backend                     |
| ARCH-056 Error Diagnosis             | تشخیص اشتباه مشخص                      |
| ARCH-057 Multilingual Intelligence   | پاسخ چهارزبانه                         |
| ARCH-058 Data Governance             | اعتبار داده آموزشی                     |
| ARCH-061 Interface Governance        | قراردادهای نوع‌دار                     |
| ARCH-062 Quality Assurance           | اثبات منفعت                            |
| ARCH-067 Policy Compilation          | اجرای قواعد پاسخ                       |
| ARCH-068 Trust Boundary              | نامعتبر دانستن خروجی مدل تا زمان بررسی |
| ARCH-074 Reproducibility             | بازسازی پاسخ و اعتبارسنجی              |
| ARCH-075 Pipeline Execution          | هماهنگی مراحل پاسخ                     |
| ARCH-078 Token Accounting            | محاسبه سربار ساختار                    |
| ARCH-079 Contrastive Learning        | استخراج نمونه‌های اشتباه               |
| ARCH-080 Selective Distillation      | آموزش هدفمند معاون                     |

### **بررسی تکرار و تضاد**

معماری 019 قبلاً Answer DNA و اعتبارسنجی ادعاها را تعریف کرده است. بنابراین Response IR باید همان ساختار را تکمیل کند، نه اینکه Answer DNA دیگری بسازد.

معماری 081 مسئول قرارداد تولید و انتقال پاسخ است؛ معماری 019 همچنان مسئول اعتبار علمی آن خواهد بود.

## **۱۸. قانون جلوگیری از پیچیدگی غیرضروری**

با توجه به تأکید جدیدت، پیشنهاد می‌کنم این اصل در **MADAR-RULE-ENG-001** نیز ثبت شود:

| معیار                | شرط پذیرش تکنالوژی            |
| -------------------- | ----------------------------- |
| Necessity            | حل یک مشکل واقعی              |
| Simplicity           | استفاده از ساده‌ترین روش کافی |
| Performance          | منفعت قابل اندازه‌گیری        |
| Stability            | عدم کاهش ثبات                 |
| Maintainability      | قابلیت نگهداری کد             |
| Observability        | قابلیت نظارت                  |
| Compatibility        | عدم تضاد با معماری موجود      |
| Dependency Cost      | توجیه وابستگی‌های جدید        |
| Recoverability       | قابلیت بازیابی                |
| Scientific Integrity | عدم کاهش اعتبار علمی          |

هر تکنالوژی باید ابتدا با ساده‌ترین پیاده‌سازی ممکن آزمایش شود. نسخه پیچیده‌تر تنها زمانی پذیرفته شود که منفعت آن اثبات شده باشد.

## **۱۹. مراحل پیاده‌سازی و آزمایش**

| مرحله   | فعالیت                                    |
| ------- | ----------------------------------------- |
| Phase 1 | تعریف قرارداد کوچک Response IR            |
| Phase 2 | اعتبارسنجی شناسه منابع با Rust            |
| Phase 3 | مقایسه تولید آزاد و Structured Generation |
| Phase 4 | اتصال به Evidence Intelligence موجود      |
| Phase 5 | اصلاح هدفمند ادعاها                       |
| Phase 6 | استفاده از خطاها در آموزش معاون           |

سه روش اجرایی باید مقایسه شوند: پاسخ آزاد با اعتبارسنجی موجود، پاسخ ساختاریافته سبک و پاسخ ساختاریافته کامل.

معیارهای پذیرش عبارت‌اند از دقت استناد، پوشش علمی، کیفیت چهار زبان، هزینه اعتبارسنجی، تعداد فراخوانی‌های مدل، مصرف توکن، P95 Latency و درصد پاسخ‌های نیازمند اصلاح مجدد.

اگر ساختار کامل برای سوالات ساده باعث کاهش سرعت شود، تنها در مسائل پیچیده مورد استفاده قرار خواهد گرفت.

## **۲۰. ارزیابی نهایی**

### **MADAR-ARCH-081**

کیفیت پاسخ علمی

ارزش آموزشی برای معاون

پتانسیل افزایش سرعت

ساختارمندی پروژه

قابلیت نظارت

سازگاری با Rust

سادگی پیاده‌سازی اولیه

ارزیابی مهندسی اولیه، نه نتایج Benchmark.

پشتوانه تکنالوژی

**Level A/B**

ترکیب اختصاصی مدار

**Level D**

موتور مستقل جدید

**نیاز ندارد**

اولویت

**حیاتی**

وضعیت

در انتظار تأیید

مستندات vLLM و تحقیق XGrammar در این پاسخ به‌صورت آنلاین بررسی شدند. هنوز آزمایش اختصاصی مدار انجام نشده و تطبیق نهایی مسیر فایل‌ها با متن کامل اسناد مادر ضروری است. جزئیات تأییدشده قبلی در حافظه ثبت شده‌اند، اما هنوز مجموعه کامل اسناد نسخه‌بندی‌شده پروژه ایجاد نشده است.

اصل بنیادی این پیشنهاد:

**مدل مسئول تفکر و تولید محتوای علمی باشد؛ Rust مسئول ساختار، قراردادها، بررسی قطعی، مدیریت منابع و نمایش پاسخ باشد. هر مسئولیت در مناسب‌ترین بخش پروژه اجرا شود، بدون تکرار عملیات و ایجاد پیچیدگی غیرضروری.**
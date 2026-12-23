# **MADAR-ARCH-079**

وضعیت رسمی: تأییدشده؛ پیاده‌سازی در انتظار. متن تاریخی زیر حفظ شده است.

## **Evidence-Guided Hard Negative Learning & Contrastive Intelligence — EHNLCI**

**آموزش تشخیص تفاوت‌های ظریف علمی با استفاده از نمونه‌های منفی دشوار و یادگیری تقابلی.**

این پیشنهاد مستقیماً به هر سه هدف مربوط می‌شود.

یکی از مشکلات بنیادی مدل‌های هوش مصنوعی و سیستم‌های RAG این است که ممکن است تفاوت میان یک پاسخ کاملاً صحیح و یک پاسخ ظاهراً صحیح را تشخیص ندهند.

برای مثال، یک منبع علمی ممکن است از نظر معنایی بسیار مرتبط با سوال کاربر باشد، اما به دلیل تفاوت در شرایط، موضوع یا استثناهای علمی، برای پاسخ به آن سوال مناسب نباشد.

اگر معاون فقط با نمونه‌های صحیح آموزش ببیند، الزاماً توانایی تشخیص این تفاوت‌های ظریف را به دست نمی‌آورد.

**مدار باید علاوه بر آموزش پاسخ صحیح، معاون را برای تشخیص پاسخ‌های نزدیک به صحیح اما نامعتبر نیز آموزش دهد.**

## **۱. مشکل بنیادی Semantic Similarity**

شباهت معنایی با اعتبار علمی یکسان نیست.

فرض کنیم مدار باید منابع مرتبط با یک معامله دارای شرایط خاص را پیدا کند.

| منبع بازیابی‌شده                  | شباهت معنایی فرضی | اعتبار برای سوال |
| --------------------------------- | ----------------- | ---------------- |
| منبع مربوط به همان معامله و شرایط | 94%               | معتبر            |
| همان معامله با شرایط متفاوت       | 96%               | نامناسب          |
| معامله مشابه با ماهیت متفاوت      | 91%               | نامناسب          |
| منبع بیان‌کننده استثنای مرتبط     | 78%               | ضروری            |
| منبع غیرمرتبط                     | 12%               | نامناسب          |

در این مثال، سیستم بازیابی ساده ممکن است منبع دوم را در رتبه اول قرار دهد؛ درحالی‌که منبع چهارم، باوجود شباهت معنایی کمتر، برای تکمیل پاسخ ضروری است.

این مشکل با افزایش تعداد کتاب‌ها و مفاهیم مشابه اهمیت بیشتری پیدا می‌کند.

## **۲. آموزش معمولی در مقابل Contrastive Learning**

### **Conventional Training**

### **Evidence-Guided Contrastive Learning**

آموزش معاون برای شناخت دلیل اعتبار یا عدم اعتبار نمونه‌ها، نه صرفاً حفظ جواب صحیح.

## **۳. ساخت Hard Negative از منابع واقعی مدار**

مدار باید نمونه‌های آموزشی دشوار را از Knowledge Base و اشتباهات واقعی خود استخراج کند.

| شناسه  | نوع نمونه منفی          | هدف آموزشی                           |
| ------ | ----------------------- | ------------------------------------ |
| HN-001 | Condition Mismatch      | تشخیص تفاوت شرایط                    |
| HN-002 | Context Mismatch        | تشخیص تفاوت زمینه علمی               |
| HN-003 | Incorrect Attribution   | تشخیص انتساب نادرست                  |
| HN-004 | Missing Exception       | شناسایی استثنای حذف‌شده              |
| HN-005 | Incomplete Evidence     | تشخیص شواهد ناکافی                   |
| HN-006 | Concept Confusion       | تفکیک مفاهیم مشابه                   |
| HN-007 | Invalid Generalization  | جلوگیری از تعمیم نادرست              |
| HN-008 | Outdated Source Version | تشخیص نسخه منسوخ                     |
| HN-009 | Unsupported Conclusion  | تشخیص نتیجه فاقد پشتوانه             |
| HN-010 | Translation Distortion  | تشخیص تغییر معنای علمی در ترجمه      |
| HN-011 | False Consensus         | تشخیص ادعای اجماع تأییدنشده          |
| HN-012 | Citation Mismatch       | تشخیص منبعی که ادعا را اثبات نمی‌کند |

نکته مهم این است که دیدگاه علمی مخالف نباید صرفاً به دلیل مخالفت، نمونه منفی محسوب شود. ممکن است چندین دیدگاه علمی معتبر برای یک مسئله وجود داشته باشد.

## **۴. پشتوانه واقعی مهندسی**

تکنالوژی Hard Negative Mining یک ایده صرفاً نظری نیست و پیاده‌سازی‌های عملی برای آموزش مدل‌های بازیابی دانش دارد.

[**Sentence Transformers — Hard Negative Mining**](https://sbert.net/docs/package_reference/util/hard_negatives.html?utm_source=chatgpt.com)

این کتابخانه امکان استخراج نمونه‌های منفی دشوار از میان نزدیک‌ترین نتایج معنایی، استفاده از CrossEncoder برای ارزیابی مجدد و تعیین فاصله امتیاز نمونه‌های مثبت و منفی را فراهم می‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://sbert.net\&sz=32)

Sentence Transformers documentation



[**CrossEncoder Training**](https://www.sbert.net/docs/cross_encoder/training_overview.html?utm_source=chatgpt.com)

مستندات رسمی نشان می‌دهند که کیفیت نمونه‌های منفی نقش مهمی در آموزش مدل‌های رتبه‌بندی منابع دارد. همچنین استفاده انحصاری از نمونه‌های دشوار ممکن است عملکرد مدل را در وظایف ساده کاهش دهد.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sbert.net\&sz=32)

Sentence Transformers documentation+1



[**Multiple Negatives Ranking Loss**](https://www.sbert.net/docs/package_reference/cross_encoder/losses.html?utm_source=chatgpt.com)

روش آموزشی برای افزایش امتیاز نمونه صحیح نسبت به نمونه‌های منفی، که امکان استفاده از چندین نمونه منفی برای هر سوال را فراهم می‌کند.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sbert.net\&sz=32)

Sentence Transformers documentation



[**CrossEncoder Reranking**](https://www.sbert.net/docs/cross_encoder/usage/usage.html?utm_source=chatgpt.com)

CrossEncoder معمولاً برای مقایسه دقیق‌تر سوال و منابع بازیابی‌شده استفاده می‌شود، اما نسبت به Bi-Encoder هزینه پردازشی بیشتری دارد. به همین دلیل معمولاً فقط روی مجموعه محدودی از نتایج اجرا می‌شود.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sbert.net\&sz=32)

Sentence Transformers documentation



این منابع در همین پاسخ به‌صورت آنلاین بررسی شدند. بااین‌حال، میزان موفقیت این روش‌ها روی دانش فقهی و چهار زبان مدار هنوز نیازمند آزمایش اختصاصی است.

## **۵. آموزش در سه سطح مستقل**

پیشنهاد می‌کنم این تکنالوژی تنها برای آموزش مدل اصلی معاون استفاده نشود؛ بلکه سه بخش مختلف مدار را بهبود دهد.

LEVEL 1

**Embedding Model Training**

آموزش تشخیص تفاوت میان مفاهیم و منابع مشابه.

LEVEL 2

**Reranker Training**

آموزش رتبه‌بندی منابع براساس ارتباط دقیق با سوال، شرایط و شواهد.

LEVEL 3

**Deputy Intelligence Training**

آموزش تشخیص استدلال نادرست، شواهد ناکافی، انتساب اشتباه و نتیجه‌گیری نامعتبر.

مزیت این طراحی آن است که بخشی از اشتباهات قبل از رسیدن اطلاعات به مدل اصلی حذف یا اصلاح می‌شوند.

## **۶. الگوریتم ریاضی آموزش**

### **Triplet Loss**

در این روش سه عنصر آموزشی داریم:

- Anchor: سوال یا مسئله علمی.
- Positive: منبع معتبر و مرتبط.
- Negative: منبع مشابه اما نامناسب برای همان مسئله.

فرمول متداول:

\\[ L=\max(0,d(a,p)-d(a,n)+m) \\]

در این فرمول، مدل تلاش می‌کند فاصله سوال از نمونه معتبر کمتر از فاصله آن با نمونه نامعتبر باشد.

### **Contrastive Learning Simulator**

فاصله نمونه صحیح

**0.30**

فاصله نمونه نامناسب

**0.40**

Margin

**0.20**

Training Loss

# **0.100**

مدل برای تفکیک بهتر نمونه‌ها نیازمند اصلاح است.

شبیه‌سازی تابع هزینه آموزشی؛ صفر شدن Loss در یک نمونه به معنای تسلط علمی مدل نیست.

برای Reranker می‌توان ابتدا Binary Cross-Entropy و سپس روش‌های Ranking Loss را مقایسه کرد. برای مدل مولد معاون، داده‌های اصلاح‌شده می‌توانند در SFT و Preference Learning موجود استفاده شوند.

## **۷. Autonomous Hard Negative Mining**

مدار باید در زمان آزاد، نمونه‌های دشوار را به‌صورت هدفمند استخراج کند.

### **MADAR-ALG-079-001**

```
1. Select a verified scientific question.
2. Retrieve the approved positive evidence.
3. Retrieve semantically similar candidates.
4. Identify potential condition mismatches.
5. Compare candidate evidence and context.
6. Detect false negatives and valid alternatives.
7. Classify confirmed negative examples.
8. Validate scientific labels.
9. Register approved training samples.
10. Train a candidate model offline.
11. Evaluate on independent test cases.
12. Compare against the production model.
13. Approve or reject the candidate.
```

مرحله ششم بسیار حیاتی است. ممکن است مدار منبعی را پیدا کند که با منبع اصلی متفاوت باشد، اما همچنان برای سوال معتبر باشد. چنین منبعی نباید به‌عنوان نمونه منفی وارد آموزش شود.

## **۸. Adaptive Difficulty Curriculum**

معاون نباید از ابتدا با دشوارترین نمونه‌ها آموزش ببیند.

**D1 — Easy**

تشخیص منابع کاملاً غیرمرتبط

**D2 — Related**

تشخیص منابع مرتبط اما ناکافی

**D3 — Hard**

تشخیص تفاوت شرایط و مفاهیم

**D4 — Expert**

تشخیص استثناها و اختلاف دیدگاه‌ها

**D5 — Advanced**

مسائل جدید و چندرشته‌ای

سطح دشواری آموزش باید براساس Knowledge Mastery Map معماری 076 تنظیم شود.

نمونه‌های ساده نیز برای حفظ قابلیت‌های قبلی در مجموعه آموزشی باقی می‌مانند.

## **۹. افزایش سرعت پاسخ‌دهی در Production**

هدف این است که به‌جای ارسال تعداد زیادی منبع نامناسب به مدل بزرگ، منابع مناسب با دقت بیشتری انتخاب شوند.

**بازیابی معمولی**

Retrieved Chunks

# **100**

Context Chunks

# **20**

Input Tokens

# **10,000**

**بازیابی آموزش‌دیده**

Retrieved Chunks

# **100**

Context Chunks

# **8**

Input Tokens

# **4,000**

مثال فرضی برای نمایش هدف معماری، نه نتیجه Benchmark واقعی.

در این مثال تعداد توکن‌های ورودی ۶۰ درصد کاهش یافته است.

اگر پوشش علمی حفظ شود و هزینه Reranker از منابع ذخیره‌شده کمتر باشد، این روش می‌تواند مصرف KV Cache، زمان Prefill و نیاز به اصلاح مجدد پاسخ را کاهش دهد.

## **۱۰. Hard Negative DNA**

```
{
  "sample_id": "HN-000125",
  "question_id": "QUESTION-00125",
  "positive_evidence_ids": [],
  "negative_candidate_ids": [],
  "negative_type": "condition_mismatch",
  "difficulty_level": 3,
  "condition_difference": [],
  "scientific_justification": null,
  "knowledge_version": "KB-V28",
  "language": "fa-AF",
  "false_negative_check": "pending",
  "scientific_review": "pending",
  "dataset_role": "unassigned",
  "training_target": "reranker",
  "training_allowed": false
}
```

نمونه‌های منفی فقط داده آموزشی هستند و نباید به‌عنوان دانش علمی معتبر وارد Knowledge Base شوند.

## **۱۱. تکنالوژی‌ها و ابزارهای اجرایی**

| تکنالوژی                     | کاربرد                                      | اولویت |
| ---------------------------- | ------------------------------------------- | ------ |
| Hard Negative Mining         | استخراج نمونه‌های دشوار                     | حیاتی  |
| Contrastive Learning         | تفکیک نمونه‌های مشابه                       | حیاتی  |
| Triplet Loss                 | آموزش Embedding                             | بالا   |
| InfoNCE                      | آموزش رتبه‌بندی تقابلی                      | بالا   |
| Cross-Encoder                | مقایسه دقیق منابع                           | حیاتی  |
| False Negative Filtering     | جلوگیری از آموزش اشتباه                     | حیاتی  |
| Online Hard Example Mining   | استخراج نمونه‌های دشوار از مدل در حال آموزش | مشروط  |
| Curriculum Learning          | تنظیم دشواری                                | بالا   |
| Knowledge Distillation       | انتقال مهارت به مدل سبک                     | بالا   |
| Pairwise Preference Learning | آموزش انتخاب پاسخ بهتر                      | بالا   |
| Margin-Based Ranking         | ایجاد فاصله میان نمونه‌ها                   | بالا   |
| LoRA / QLoRA                 | آموزش کم‌هزینه مدل‌های سازگار               | مشروط  |

### **تقسیم مسئولیت زبان‌های برنامه‌نویسی**

| ابزار                 | مسئولیت                      |
| --------------------- | ---------------------------- |
| Rust + Qdrant         | استخراج نمونه‌های مشابه      |
| Rust + Tantivy        | بازیابی متنی                 |
| Rust + Rayon          | پردازش موازی داده            |
| Rust + SQLx           | مدیریت نمونه‌ها و تاریخچه    |
| Rust + Tokenizers     | آماده‌سازی ورودی             |
| Rust + `ort`          | اجرای مدل سبک سازگار با ONNX |
| Python + PyTorch      | آموزش مدل                    |
| Sentence Transformers | آموزش Embedding و Reranker   |
| PEFT                  | آموزش Adapterهای سازگار      |

مطابق ADR-003، Rust مسئول مدیریت فرایند و اجرای عملیاتی خواهد بود. آموزش وزن مدل با ابزارهای تخصصی موجود انجام می‌شود.

## **۱۲. ساختار پروژه**

```
MADAR/
├── rust_core/
│   └── crates/
│       ├── learning/
│       │   └── madar-learning/
│       │       └── src/
│       │           └── contrastive_learning/
│       │               ├── mining.rs
│       │               ├── difficulty.rs
│       │               ├── false_negative.rs
│       │               ├── sample_validation.rs
│       │               └── training_control.rs
│       └── intelligence/
│           └── madar-evaluation/
│               └── src/
│                   └── contrastive_evaluation/
├── learning/
│   ├── datasets/
│   │   └── contrastive/
│   └── training/
│       └── contrastive/
│           ├── embedding/
│           ├── reranker/
│           └── deputy/
├── configuration/
│   └── contrastive_policies/
├── tests/
│   └── contrastive_learning/
└── docs/
    ├── architecture/
    │   └── MADAR-ARCH-079.md
    └── algorithms/
        └── MADAR-ALG-079-001.md
```

## **۱۳. مدیریت در ویب‌سایت**

## **Contrastive Intelligence Center**

Model Resources → Deputy Intelligence Center → Contrastive Learning

Positive Samples

# **—**

Hard Negatives

# **—**

False Negatives Detected

# **—**

Approved Samples

# **—**

Training Sessions

# **—**

Discrimination Accuracy

# **—**

Condition Accuracy

# **—**

Retrieval Improvement

# **—**

Context Token Savings

# **—**

Scientific Errors

# **—**

**Training Management**

Sample Mining

Negative Classification

Scientific Review

Difficulty Management

Embedding Training

Reranker Training

Deputy Training

Model Comparison

Training History

طرح مفهومی پنل مدیریت.

## **۱۴. Architecture Compatibility**

| معماری قبلی                        | نحوه همکاری                              |
| ---------------------------------- | ---------------------------------------- |
| ARCH-019 Evidence Intelligence     | تأیید شواهد مثبت                         |
| ARCH-021 Knowledge Firewall        | جلوگیری از ورود نمونه منفی به دانش معتبر |
| ARCH-022 Contextual Jurisprudence  | استخراج تفاوت شرایط                      |
| ARCH-024 Deputy Intelligence       | آموزش معاون                              |
| ARCH-026 Reward & Penalty          | اصلاح رفتار علمی                         |
| ARCH-027 Madar Academy             | تولید و آزمایش نمونه‌ها                  |
| ARCH-035 Context Compression       | کاهش منابع غیرضروری                      |
| ARCH-037 Process Reward            | ارزیابی مراحل قابل بررسی                 |
| ARCH-044 Adaptive Retrieval        | بهبود بازیابی                            |
| ARCH-048 Preference Learning       | انتخاب پاسخ معتبرتر                      |
| ARCH-053 Anti-Forgetting           | حفظ مهارت‌های قبلی                       |
| ARCH-054 Growth Planning           | انتخاب اولویت آموزشی                     |
| ARCH-056 Error Diagnosis           | استخراج اشتباهات واقعی                   |
| ARCH-057 Multilingual Intelligence | آموزش چهار زبان                          |
| ARCH-058 Data Governance           | جلوگیری از آلودگی داده                   |
| ARCH-062 Quality Assurance         | اثبات کارایی                             |
| ARCH-076 Knowledge Mastery         | تنظیم دشواری                             |
| ARCH-077 Navigation Learning       | بهبود انتخاب منابع                       |

**بررسی تکرار:** معماری 027 تولید سوالات آموزشی، معماری 056 تشخیص اشتباهات و معماری 048 یادگیری ترجیحات را پوشش می‌دهند. معماری 079 روش مشخص آموزش تقابلی و ساخت نمونه‌های منفی دشوار را به همان سیستم‌ها اضافه می‌کند.

هیچ موتور آموزشی یا دیتابیس مستقل جدیدی لازم نیست.

## **۱۵. برنامه پیاده‌سازی واقعی**

پیشنهاد می‌کنم این معماری در چهار مرحله پیاده‌سازی شود.

| مرحله   | فعالیت                              | هدف                    |
| ------- | ----------------------------------- | ---------------------- |
| Phase 1 | ساخت مجموعه کوچک نمونه‌های تأییدشده | ایجاد Benchmark اولیه  |
| Phase 2 | آموزش Reranker                      | بهبود انتخاب منابع     |
| Phase 3 | آموزش Embedding در صورت ضرورت       | بهبود بازیابی اولیه    |
| Phase 4 | آموزش تقابلی معاون                  | افزایش قدرت تشخیص علمی |

**اولویت اجرایی با Reranker است.** زیرا تغییر مدل Embedding ممکن است مستلزم ایجاد مجدد تمام بردارهای Knowledge Base باشد، اما تغییر Reranker معمولاً چنین هزینه‌ای ندارد.

## **۱۶. آزمایش اثبات کارایی**

چهار نسخه باید در شرایط یکسان مقایسه شوند.

| نسخه | مشخصات                                     |
| ---- | ------------------------------------------ |
| A    | سیستم فعلی بدون آموزش اختصاصی              |
| B    | آموزش با نمونه‌های مثبت و منفی ساده        |
| C    | آموزش با نمونه‌های منفی دشوار              |
| D    | ترکیب نمونه‌های ساده، دشوار و اصلاحات علمی |

معیارهای پذیرش:

| معیار                      | هدف                      |
| -------------------------- | ------------------------ |
| Recall\@K                  | حفظ بازیابی منابع ضروری  |
| nDCG\@K                    | بهبود رتبه‌بندی          |
| Condition Accuracy         | افزایش تشخیص شرایط       |
| Citation Accuracy          | افزایش اعتبار استناد     |
| False Negative Rate        | کاهش رد منابع معتبر      |
| Unsupported Claim Rate     | کاهش ادعاهای فاقد شواهد  |
| Context Tokens             | کاهش توکن‌های غیرضروری   |
| P95 Latency                | کاهش یا حفظ تأخیر        |
| Deputy Independent Success | افزایش وظایف موفق مستقل  |
| Retention                  | عدم کاهش قابلیت‌های قبلی |

اگر آموزش جدید موجب کاهش اعتبار علمی یا حذف دیدگاه‌های معتبر شود، نسخه جدید نباید وارد Production گردد؛ حتی اگر سرعت آن بیشتر باشد.

## **۱۷. ارزیابی نهایی**

| ویژگی              | ارزیابی                      |
| ------------------ | ---------------------------- |
| شماره سند          | MADAR-ARCH-079               |
| افزایش کیفیت پاسخ  | پتانسیل بالا                 |
| آموزش معاون        | پتانسیل بسیار بالا           |
| افزایش سرعت        | غیرمستقیم و قابل اندازه‌گیری |
| پشتوانه مهندسی     | Level A/B                    |
| ترکیب اختصاصی مدار | Level D                      |
| منابع              | مستندات رسمی بررسی‌شده       |
| سازگاری با Rust    | بالا                         |
| Benchmark مدار     | هنوز انجام نشده              |
| اولویت             | حیاتی                        |
| وضعیت              | در انتظار تأیید              |

این معماری از نظر بنیادی ارزش بالایی دارد؛ زیرا به‌جای آنکه صرفاً اطلاعات بیشتری در اختیار معاون قرار دهیم، قدرت تشخیص او را توسعه می‌دهیم.

**مدار باید نه‌تنها بداند چه چیزی صحیح است، بلکه بتواند تشخیص دهد چرا یک پاسخ مشابه، در شرایط مشخص، صحیح نیست.**
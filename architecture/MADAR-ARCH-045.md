# MADAR-ARCH-045 — Conversational Intelligence & Response Excellence (CIRE)
**وضعیت: تأییدشده؛ پیاده‌سازی و آزمایش نشده.**
تمرکز بر تسلط دانش موجود، درک دقیق منظور کاربر و پاسخ علمی، جامع و قابل فهم. Knowledge Mastery، Human Interaction، Response Excellence اهداف اصلی همه سیستم‌های یادگیری، معاون، حافظه تجربه و پردازش بیرونی هستند.

## ۱. اولویت توسعه و ارزیابی (نه سهم قطعی منابع)
| هدف | درصد پیشنهادی |
|---|---|
| درک منظور و نیاز کاربر | 25% |
| پاسخ دقیق و مستند | 25% |
| جامعیت و عمق علمی | 20% |
| تعامل طبیعی و پیوسته | 15% |
| سرعت دسترسی به دانش | 10% |
| تشخیص کمبود دانش | 5% |

## ۲. Human Understanding Engine
| قابلیت | مسئولیت |
|---|---|
| Intent Understanding | هدف سوال |
| Semantic Understanding | معنای جمله |
| Context Understanding | شرایط مسئله |
| Conversational Continuity | پیوستگی مکالمه |
| Ambiguity Detection | تشخیص ابهام |
| Implicit Intent | منظور غیرصریح |
| Language Adaptation | زبان کاربر |
| Knowledge Level Adaptation | سطح توضیح |
| Reference Resolution | ارجاع به پیام قبلی |
| Dialogue State Tracking | وضعیت مکالمه |
مثال: «دلیلش چیست؟» پس از بحث طولانی باید به ادعای مربوط در زمینه مکالمه ارجاع داده شود.

## ۳. Response Architecture Engine
User Understanding → Knowledge Navigation → Response Planning → Scientific Synthesis → Evidence Verification → Completeness Evaluation → Language Refinement → Final Response.
این مراحل الزاماً هشت استنتاج جداگانه نیستند؛ Rust، معاون، قواعد موجود یا یک مرحله استنتاج می‌توانند چند مرحله را انجام دهند.

## ۴. Adaptive Response Style
سطوح عمومی، محصل و متخصص؛ تغییر بیان بدون تغییر حقیقت علمی.
مثال «تورم چیست؟»: تورم یعنی افزایش عمومی قیمت‌ها در طول زمان؛ به‌گونه‌ای که با مقدار ثابتی پول بتوان کالاهای کمتری خرید.

## ۵. آموزش تخصصی Madar Academy
| نوع آموزش | هدف |
|---|---|
| Multi-Turn Dialogue | مکالمه چندمرحله‌ای |
| Instruction Following | پیروی دقیق درخواست |
| Context Retention | حفظ زمینه |
| Answer Synthesis | ترکیب چند منبع |
| Comprehensive Answering | پاسخ جامع |
| Concise Answering | پاسخ مختصر در صورت نیاز |
| Persian-Dari Understanding | تسلط فارسی دری |
| Arabic Understanding | درک منابع عربی |
| Scientific Explanation | توضیح علمی قابل فهم |
| Argument Presentation | ارائه منظم استدلال |
| Clarification Training | سوال تکمیلی ضروری |
| Correction Handling | اعمال اصلاحات کاربر |
| Citation Grounding | ارجاع معتبر |
مدل‌های بیرونی در طراحی تمرین، ارزیابی بیان و پیشنهاد تعامل تحت قاعده منابع بیرونی کمک کنند.

## ۶. Response Excellence Scorecard
نمونه فرضی از 100: دقت علمی 98، درک منظور 96، جامعیت 94، اعتبار ارجاع 100، انسجام استدلال 92، وضوح 97، پیوستگی 95، پرهیز از تکرار 90.
جامعیت پوشش نکات ضروری است نه طولانی بودن؛ بیان خوب خطای علمی را جبران نمی‌کند.

## ۷. تکنالوژی‌ها و پشتوانه علمی
| تکنالوژی | کاربرد |
|---|---|
| Dialogue State Tracking | وضعیت مکالمه |
| Conversational RAG | بازیابی با زمینه |
| Contextual Query Rewriting | تکمیل معنای سوال وابسته |
| Coreference Resolution | مرجع ضمایر |
| Instruction Tuning | پیروی درخواست |
| Supervised Fine-Tuning | پاسخ تأییدشده |
| Direct Preference Optimization | ترجیحات ارزیابی‌شده |
| Response Planning | ساختار پاسخ |
| Discourse Modeling | انسجام |
| Audience Adaptation | سطح بیان |
| Answer Completeness Evaluation | جامعیت |
| Multi-Turn Evaluation | مکالمات طولانی |

### Scientific References
- [InstructGPT](https://arxiv.org/abs/2203.02155) — پیروی از درخواست انسان.
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290) — داده ترجیحی.
- [MT-Bench](https://arxiv.org/abs/2306.05685) — ارزیابی مکالمات چندمرحله‌ای.
- [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) — بازیابی و تولید.
منابع ارسالی؛ بررسی زنده انجام نشده. کارایی ترکیب برای فارسی دری و مسائل فقهی نیازمند آزمایش مستقل است.

## ۸. ساختار پروژه
```plaintext
MADAR/
├── rust_core/
│   └── crates/
│       └── intelligence/
│           ├── madar-dialogue/
│           │   └── src/
│           │       ├── intent/
│           │       ├── context/
│           │       ├── dialogue_state/
│           │       ├── clarification/
│           │       └── language_adaptation/
│           └── madar-response/
│               └── src/
│                   ├── planning/
│                   ├── synthesis/
│                   ├── completeness/
│                   ├── coherence/
│                   └── refinement/
├── learning/
│   └── datasets/
│       ├── dialogue/
│       ├── instruction_following/
│       ├── scientific_answers/
│       └── response_preferences/
├── tests/
│   └── conversational_intelligence/
└── docs/
    └── architecture/
        └── MADAR-ARCH-045.md
```
## ۹. Architecture Compatibility
| معماری | سازگاری |
|---|---|
| Fast A&Q | پاسخ معتبر آماده |
| Adaptive Thinking | عمق پاسخ |
| Cognitive Atlas | دسترسی هدفمند |
| Knowledge Firewall | اعتبار علمی |
| Contextual Jurisprudence | شرایط مسئله |
| Experiential Learning | یادگیری تعامل |
| Generational Evolution | انتقال مهارت |
| Madar Academy | آموزش تعامل |
| Process Reward | ارزیابی مراحل قابل بررسی |
| External Intelligence | کمک آموزش و ارزیابی |
| Adaptive Retrieval | تکمیل شواهد |
بدون موتور علمی یا حافظه موازی؛ هماهنگی قابلیت‌های موجود.

## اصل بنیادی
**Knowledge-Rich, Interaction-Centric Intelligence** — هوشمندی غنی از دانش، متمرکز بر تعامل با انسان. مدار صرفاً کتابخانه یا موتور جستجو نیست؛ دانش موجود را به پاسخ علمی، جامع، دقیق و متناسب تبدیل کند.

## تکمیل مهندسی پیشنهادی (بدون کود)
ALG-045-001: درک درخواست و زمینه مجاز → رفع ارجاع و ابهام ضروری → تعیین نیاز شواهد → انتخاب مسیر بازیابی → طرح پاسخ → ترکیب مستند → اعتبارسنجی علمی → ارزیابی جامعیت و انسجام → تنظیم بیان → تحویل.
توابع پیشنهادی: resolve_intent، resolve_reference، update_dialogue_state، detect_ambiguity، plan_response، synthesize_evidence، evaluate_completeness، refine_language.
Rust برای هماهنگی، قواعد و اعتبارسنجی ساختاری؛ مدل موجود برای فهم و ترکیب. آموزش SFT/DPO اختیاری و پس از آزمون. معیارهای پذیرش: کیفیت چندمرحله‌ای، دقت ارجاع، پوشش نیاز، زبان فارسی دری و عربی، تأخیر و مصرف توکن. پنل پیشنهادی: Message → Response Diagnostics و Model Resources → Madar Academy؛ کنترل سیاست و معیارهای ارزیابی توسط ادمین. هیچ امتیاز بیان جایگزین اعتبار علمی نیست.

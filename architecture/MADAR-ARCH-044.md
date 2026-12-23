# MADAR-ARCH-044 — Adaptive Evidence Retrieval & Knowledge Coverage (AERKC)
**اولویت: بسیار بالا. وضعیت: تأییدشده؛ آزمایش نشده.**
پشتوانه Level B؛ ترکیب اختصاصی Level D.
## هدف
تشخیص اطلاعات پیدا‌شده، کمبود شواهد و مسیر جستجوی تکمیلی؛ افزایش عمق علمی بدون مصرف غیرضروری.
Traditional RAG: Question → Search → Retrieve → Generate.
MADAR: Question → Identify Requirements → Retrieve Evidence → Check Coverage → Search Missing Evidence → Verified Answer.
## Evidence Coverage Matrix
نمونه فرضی حکم ارز دیجیتال: ماهیت فناوری 100%، اقتصاد 90%، قواعد فقهی 85%، دیدگاه فقها 60%، شرایط و استثناها 40%، استدلال مخالف 25%. این درصدها پوشش‌اند نه احتمال صحت. جستجوی هدفمند بخش ناقص.
## سطوح
| سطح | روش | هزینه |
|---|---|---|
| R0 | Fast A&Q | بسیار کم |
| R1 | Fast Knowledge | کم |
| R2 | Hybrid Retrieval | متوسط |
| R3 | Multi-Hop | نسبتاً زیاد |
| R4 | Graph-Based | وابسته به مسئله |
| R5 | Deep Evidence Exploration | زیاد |
Adaptive Thinking و Resource Governor سطح مناسب را تعیین کنند.
## Intelligence Gap Detection
Retrieval Gap: تغییر روش؛ Terminology Gap: مترادف؛ Context Gap: شرایط؛ Evidence Gap: شواهد تکمیلی؛ Contradiction Gap: دیدگاه مخالف؛ Knowledge Gap: ثبت کمبود واقعی؛ Source Gap: گزارش نیاز منبع. دانش قبلی مدل جایگزین منبع داخلی نشود.
## یادگیری
Failed Retrieval → Failure Analysis → Alternative Retrieval → Evidence Verification → Experience Memory → Deputy Training. استفاده از حافظه موجود.
## تکنالوژی‌ها
Adaptive RAG، Self-RAG، IRCoT، Multi-Hop Retrieval، Query Decomposition، Query Reformulation، Query Expansion، Iterative Retrieval، Evidence Sufficiency Estimation، Active Retrieval، Recall@K، nDCG، Retrieval Evaluation، Selective Answering. ثبت مستقل بدون تکرار MADAR-TECH.
## Scientific References
- Adaptive-RAG NAACL 2024: انتخاب روش متناسب پیچیدگی؛ https://aclanthology.org/2024.naacl-long.389/ و https://github.com/starsuzi/Adaptive-RAG
- Self-RAG ICLR 2024: بازیابی و ارزیابی تطبیقی؛ https://arxiv.org/abs/2310.11511 و https://selfrag.github.io/
- IRCoT 2022: بازیابی چندمرحله‌ای؛ https://arxiv.org/abs/2212.10509 و https://github.com/stonybrooknlp/ircot
منابع ارسالی؛ بررسی مستقل در این ثبت انجام نشده. پاسخ علمی بدون شواهد با Knowledge Firewall مغایرت دارد.
## Practical Feasibility
قابلیت بالا؛ سخت‌افزار جدید الزاماً لازم نیست؛ نسخه ابتدایی بدون آموزش مجدد مدل اصلی یا API بیرونی، Rust برای مدیریت بازیابی، مصرف تطبیقی؛ فارسی دری و عربی نیازمند آزمون. Self-RAG کامل با توکن‌های مخصوص ممکن است نیازمند آموزش باشد و از نسخه ابتدایی جداست.
## ساختار
```plaintext
MADAR/
├── rust_core/crates/knowledge/madar-retrieval/src/
│   ├── adaptive/
│   ├── query_decomposition/
│   ├── query_expansion/
│   ├── multi_hop/
│   ├── evidence_coverage/
│   ├── gap_detection/
│   ├── retrieval_planning/
│   └── evaluation/
├── configuration/retrieval/
├── tests/retrieval/
│   ├── recall/
│   ├── multi_hop/
│   ├── evidence_coverage/
│   ├── persian_dari/
│   ├── arabic/
│   └── performance/
└── docs/architecture/MADAR-ARCH-044.md
```
## پنل
Model Resources → Retrieval Intelligence Monitor. نمونه فرضی Recall 94.2%، Average Search Time 85ms، Knowledge Gaps 128، Recovered Searches 1420، Learned Routes 840، Average Search Steps 1.8. توزیع R0/R1/R2/R3/R4/R5: 40/25/20/10/4/1 درصد.
## سازگاری
ARCH-014 دانش آماده؛ 016 عمق؛ 019 اعتبارسنجی؛ 020 مسیر شبکه؛ 021 منع دانش نامعتبر؛ 022 شرایط؛ 024 یادگیری؛ 035 فشرده‌سازی؛ 036 وابستگی؛ 038 بودجه؛ 039 صلاحیت منابع؛ 042 نسخه هماهنگ. توسعه Retrieval موجود، بدون دیتابیس، Scheduler یا اعتبارسنج مستقل.
## آزمون
سوالات تخصصی فارسی دری، عربی و فقهی با شواهد تعیین‌شده متخصصان؛ پوشش شواهد، اطلاعات نامرتبط، دقت ارجاع، توکن، سرعت و جستجوی غیرضروری. افزایش واقعی سرعت و دقت اثبات نشده.
## قرارداد پیشنهادی
ALG-044-001: تعیین نیازها، بازیابی سطح مناسب، ارزیابی پوشش، تشخیص شکاف، جستجوی تکمیلی محدود، اعتبارسنجی، پاسخ یا اعلام کمبود. توابع پیشنهادی identify_requirements، retrieve_evidence، assess_coverage، detect_gap، plan_next_search، verify_evidence. بدون کود عملیاتی.

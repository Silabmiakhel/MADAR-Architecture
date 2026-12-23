# MADAR-ARCH-046 — Adaptive Conversational Memory (ACM)
**وضعیت: تأییدشده؛ پیاده‌سازی نشده. اولویت: بسیار بالا. پشتوانه Level B؛ ترکیب مدار Level D.**
هدف: مکالمات طولانی، عمیق و علمی بدون ارسال تمام تاریخچه یا فراموشی شرایط و استدلال‌های مهم. توسعه حافظه موجود.
## ۱. سطوح
L0 Active Context: سوال فعلی و پیام‌های اخیر؛ L1 Working Memory: موضوع و شرایط جاری؛ L2 Conversation Summary: خلاصه ساختارمند؛ L3 Episodic Memory: موضوعات و رویدادهای مهم گذشته؛ L4 Conversation Archive: تاریخچه اصلی مجاز. سطوح بالا سریع‌تر، پایین ظرفیت بیشتر؛ فقط بخش مرتبط به مدل برسد.
## ۲. Conversation DNA
| فیلد | مسئولیت |
|---|---|
| Conversation ID | شناسه |
| Current Topic | موضوع فعلی |
| Previous Topics | موضوعات قبلی |
| User Intent | هدف |
| Active Questions | سوالات جاری |
| Unresolved Questions | حل‌نشده |
| Discussed Concepts | مفاهیم توضیح داده‌شده |
| Scientific References | منابع |
| Accepted Conditions | شرایط |
| User Corrections | اصلاحات |
| Response Preferences | شیوه پاسخ |
| Context Version | نسخه |
| Message References | ارجاع پیام اصلی |
## ۳. Topic Navigation
بازگشت از اقتصاد به فقه، فناوری و دوباره اقتصاد: بازیابی وضعیت قبلی بدون تکرار توضیحات.
## ۴. شبیه‌سازی
200 پیام × 250 توکن = 50,000؛ بودجه منتخب 4,000؛ کاهش فرضی تاریخچه 92%. هزینه بازیابی، خلاصه‌سازی، منابع و تولید لحاظ نشده.
## ۵. تکنالوژی‌ها
| تکنالوژی | مسئولیت |
|---|---|
| Hierarchical Memory | سطوح |
| Virtual Context Management | زمینه فراتر از ظرفیت مدل |
| Episodic Memory | رویدادهای گذشته |
| Working Memory | وضعیت جاری |
| Session Decomposition | بخش‌بندی موضوعی |
| Topic Segmentation | تغییر موضوع |
| Temporal Retrieval | بازیابی زمانی |
| Memory Consolidation | سازمان‌دهی |
| Memory Retrieval | انتخاب مرتبط |
| Memory Conflict Resolution | تناقض و اصلاح |
| Context Window Management | ظرفیت ورودی |
| Memory Eviction | خروج از حافظه سریع |
| Importance Scoring | اهمیت |
| Selective Forgetting | حذف کنترل‌شده |
| Provenance Tracking | منشأ |
شناسنامه مستقل طبق MADAR-RULE-TECH-001.
## ۶. منابع علمی ارسالی
- MemGPT (2023): حافظه چندسطحی الهام از سیستم‌عامل: https://arxiv.org/abs/2310.08560
- LongMemEval (ICLR 2025): استخراج، استدلال میان مکالمات، زمان، به‌روزرسانی و خودداری هنگام کمبود: https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html ؛ https://github.com/xiaowu0162/longmemeval
- MemOS (2025): نسخه‌بندی، منشأ و چرخه حیات: https://arxiv.org/abs/2507.03724
متن اولیه منابع را بررسی‌شده معرفی می‌کند؛ در عملیات ثبت حاضر بررسی مستقل انجام نشده. ترکیب مدار نیازمند آزمون است.
## ۷. مدیریت
Model Rules → Technology Management → Conversational Memory Management: Adaptive Memory، Topic Segmentation، Conversation Summarization، Temporal Retrieval، Memory Consolidation، Cross-Session Memory (On/Off)؛ User Memory Isolation (Required). بررسی وابستگی، مدت نگهداری، بودجه توکن، شرایط خلاصه‌سازی، ظرفیت و کیفیت بازیابی. کاربر امکان مدیریت و حذف حافظه شخصی داشته باشد.
## ۸. ساختار اولیه
```plaintext
MADAR/
├── rust_core/crates/memory/madar-memory/src/conversational/
│   ├── working_memory/
│   ├── episodic/
│   ├── topic_tracking/
│   ├── summarization/
│   ├── retrieval/
│   ├── consolidation/
│   ├── conflict_resolution/
│   ├── privacy/
│   └── lifecycle/
├── memory/conversational/
├── configuration/conversational_memory/
├── tests/memory/
│   ├── long_conversations/
│   ├── topic_switching/
│   ├── memory_accuracy/
│   ├── user_isolation/
│   └── performance/
└── docs/architecture/MADAR-ARCH-046.md
```
## ۹. قابلیت عملی
بالا، GPU جدید الزاماً لازم نیست، آموزش مدل اصلی در نسخه ابتدایی لازم نیست، بدون API بیرونی، Rust قابل تطبیق، کاهش توکن قابل اندازه‌گیری، فارسی دری نیازمند آزمون. PostgreSQL، بازیابی موجود، RAM و مدل فعلی.
## ۱۰. سازگاری
ARCH-015 جداسازی خصوصی؛ 016 بودجه؛ 020 موضوعات؛ 021 جداسازی دانش؛ 023 پیشوند سازگار؛ 024 یادگیری مجاز؛ 031 ساختار؛ 035 فشرده‌سازی؛ 038 ظرفیت؛ 045 پیوستگی. توسعه حافظه موجود، جداسازی منطقی مکالمه از حافظه علمی و تجربی، بدون موتور موازی.
## ۱۱. قوانین
گفته کاربر حقیقت علمی نیست. عدم اشتراک حافظه بین کاربران. آموزش تابع مجوز و محرمانگی.

# اصلاحیه تأییدشده MADAR-ARCH-046 v0.2 — Client-Side Adaptive Conversational Memory
**Client-First Conversational Memory**: دستگاه کاربر تا حد امکان تاریخچه و زمینه را مدیریت کند؛ سرور بر درک، استدلال و پاسخ علمی تمرکز کند.
## ۱–۲. تقسیم مسئولیت
| فعالیت | محل اجرا |
|---|---|
| نگهداری تاریخچه | دستگاه |
| جستجوی مکالمات | دستگاه |
| دسته‌بندی موضوعات | دستگاه |
| شناسایی پیام مرتبط | دستگاه |
| فشرده‌سازی تاریخچه | دستگاه |
| مدیریت حافظه شخصی | دستگاه |
| ذخیره پاسخ قبلی | دستگاه |
| آماده‌سازی زمینه | دستگاه |
| بازیابی منابع علمی | سرور |
| استدلال علمی | سرور |
| اعتبارسنجی شواهد | سرور |
| پاسخ نهایی | سرور |
## ۳. Context Packet Protocol
نمونه داده (نه کود اجرایی):
```json
{
  "conversation_id": "C-10025",
  "current_topic": "Islamic Economics",
  "user_question": "دلیل این دیدگاه چیست؟",
  "conversation_summary": "...",
  "relevant_previous_messages": [],
  "active_conditions": [],
  "previous_source_ids": [],
  "response_preferences": {},
  "context_version": 12
}
```
بسته ورودی نامعتبر از نظر دانش علمی تا بررسی سرور؛ استفاده برای فهم سوال.
## ۴. محیط‌های کاربر
ویب‌سایت، Android، Windows: قابلیت بالا؛ iOS: بالا با محدودیت سیستم‌عامل؛ Telegram Mini App: قابل تطبیق با محدودیت؛ بات معمولی: بسیار محدود. بات عادی دسترسی مستقیم به حافظه محلی تلگرام یا اجرای الگوریتم اختصاصی روی موبایل ندارد. Madar Mini App اختیاری در آینده؛ حافظه محدود سرور برای بات معمولی.
## ۵. تکنالوژی‌ها
| تکنالوژی | مسئولیت |
|---|---|
| IndexedDB | ذخیره مرورگر |
| SQLite | دیتابیس محلی |
| WebAssembly | اجرای Rust در مرورگر |
| Web Workers | پردازش بدون مسدودسازی UI |
| WebGPU | GPU سازگار |
| ONNX Runtime Web | مدل کوچک مرورگر |
| Local Embeddings | بردارسازی محلی |
| Client-Side RAG | بازیابی تاریخچه |
| Local Full-Text Search | جستجوی متنی |
| Context Offloading | انتقال مدیریت زمینه |
| Local-First Software | اولویت محلی |
| Differential Synchronization | همگام‌سازی تغییر ضروری |
| Telegram Mini Apps | رابط پردازشی تلگرام |
| Rust WASM | استفاده مجدد الگوریتم |
WebGPU و مدل محلی اختیاری؛ دستگاه ضعیف جستجوی متنی و خلاصه ساختارمند.
### منابع رسمی ارسالی
https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API
https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API
https://onnxruntime.ai/docs/tutorials/web/
https://rustwasm.github.io/docs/book/
https://core.telegram.org/bots/webapps
https://sqlite.org/
بررسی زنده و آزمایش ترکیب انجام نشده.
## ۶. شبیه‌سازی
10,000 کاربر، 500 پیام، 90% فقط محلی؛ نمونه ارسالی 5.12 GB کامل و 0.51 GB سرور. میانگین یک کیلوبایت، بدون Index، پشتیبان و Log. اگر Log مرکزی تمام مکالمات را نگه دارد، صرفه‌جویی ذخیره‌سازی حاصل نمی‌شود؛ کاهش ورودی و پردازش تاریخچه همچنان ممکن است. اعداد فرضی و وابسته به تعریف واحد.
## ۷. ساختار اصلاحیه
```plaintext
MADAR/
├── client_sdk/
│   ├── rust/
│   │   ├── memory/
│   │   ├── retrieval/
│   │   ├── compression/
│   │   ├── context_builder/
│   │   └── synchronization/
│   └── wasm/
├── clients/
│   ├── web/
│   ├── telegram_mini_app/
│   ├── android/
│   ├── ios/
│   └── desktop/
├── rust_core/crates/memory/madar-memory/src/conversational/
│   ├── context_packet/
│   ├── client_validation/
│   └── server_fallback/
├── tests/client_memory/
└── docs/architecture/MADAR-ARCH-046.md
```
هسته مشترک Rust تا حد امکان.
## ۸. مدیریت
Technology Management → Client Processing Management: Local Conversation Storage Enabled؛ Client-Side Retrieval Enabled؛ Local Context Compression Enabled؛ WebAssembly Processing Adaptive؛ Local AI Models Optional؛ Cross-Device Synchronization Optional؛ Server Memory Fallback Enabled؛ Context Packet Validation Required. اطلاع کاربر و رعایت باتری، حرارت، حافظه و ظرفیت.
## ۹. سازگاری
ARCH-021 منع جایگزینی دانش؛ 024 تجربه مجاز؛ 035 فشرده‌سازی؛ 038 کاهش فشار؛ 040 پردازش جانبی مجاز؛ 045 کیفیت تعامل؛ 046 اصلاح محل حافظه؛ RULE-TECH-001 کنترل. دستگاه کاربر فقط حافظه خودش را مدیریت می‌کند و الزاماً Worker عمومی نیست.
## قرارداد مهندسی پیشنهادی (بدون کود)
ALG-046-001: تشخیص موضوع → بازیابی محلی مجاز → اولویت‌بندی و فشرده‌سازی با حفظ شرایط و اصلاحات → ساخت بسته محدود → اعتبارسنجی هویت، نسخه، اندازه و ارجاعات سمت سرور → fallback در صورت نیاز → بازیابی علمی و پاسخ → به‌روزرسانی حافظه مجاز.
توابع پیشنهادی track_topic، retrieve_context، consolidate_memory، build_context_packet، validate_context_packet، server_fallback، delete_user_memory.
آزمون جداسازی، حذف، اصلاح، تغییر موضوع، فارسی دری، هزینه و کیفیت. تعارض نگهداری کامل Log مرکزی با ذخیره فقط محلی باید قبل از پیاده‌سازی حل شود. نسخه اولیه برای تاریخچه حفظ شده؛ اصلاحیه v0.2 در محل اجرای حافظه اولویت دارد.

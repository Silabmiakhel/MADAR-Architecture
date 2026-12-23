# MADAR-ARCH-020 — Cognitive Knowledge Atlas & Continuous Knowledge Evolution
## 01 هویت
Approved به تصریح مالک پروژه؛ جزئیات اجرایی پیشنهادی.
## 02 متن مبنا
بازسازی ساختاریافته، نه رونویسی کلمه‌به‌کلمه: اطلس شناختی نقشه دانش و مسیرهای علمی است؛ کتاب‌ها ساختمان، مفاهیم محله، روابط جاده. هفت سطح انعطاف‌پذیر Universe→Domain→Discipline→Topic→Concept→Subconcept→Atomic Knowledge؛ مفهوم می‌تواند چندحوزه‌ای باشد. نمونه علوم کامپیوتر/شبکه/پروتکل انتقال/TCP/کنترل ازدحام/حقایق و شرایط. روابط میان علوم باید مستند باشند. Knowledge Navigation: سوال کاهش سرعت شبکه، مسیر A Bandwidth→Throughput→Bottleneck، B TCP→Congestion→Packet Loss، C Hardware→CPU→Buffer→Network، D Latency→RTT→Window Size→TCP؛ انتخاب بر اساس ارتباط، شواهد، عمق، هزینه، گفتگو؛ کوتاه‌ترین همیشه بهترین نیست. CKOE هشت مرحله مطالعه منابع، استخراج مفاهیم، کشف روابط، یکپارچه‌سازی، بررسی علمی، ساخت مسیرها، بهینه‌سازی، اعتبارسنجی و نسخه‌بندی؛ توقف/ادامه و حفظ اصل کتاب. Conversational Knowledge Navigator: شبکه→TCP→کنترل ازدحام→Slow Start→مقایسه الگوریتم→تحلیل ریاضی؛ موقعیت گفتگو و مفاهیم قبلی، جداسازی کاربران. پوشه knowledge/{originals,processed,chunks,indexes,cognitive_atlas/{domains,concepts,relationships,evidence,navigation,contradictions,knowledge_gaps,snapshots,versions}}؛ DB و index مسیر عملیاتی نه هزاران فایل. UI نمونه فرضی 24 حوزه، 48520 مفهوم، 285400 رابطه، 12840 مسیر، 38 تناقض، 124 شکاف، 78% پیشرفت. اصل تکامل مستمر در بیکاری بدون تغییر وزن مدل. مأموریت تخصصی دین/فقه و زندگی؛ قرآن/حدیث، فقه، اصول فقه، مقاصد؛ اقتصاد، روان‌شناسی، سیاست/جامعه، تربیه، تکنالوژی، طب دانش پشتیبان. نمونه ارز دیجیتال: شناخت ماهیت اقتصادی/فنی، اصول فقه، شرایط و اختلاف علما. عدم معرفی استنباط به عنوان حکم قطعی و عدم جایگزینی متخصص.
## 03 هدف
Cognitive Knowledge Atlas & Continuous Knowledge Evolution؛ اعتبار علمی مقدم بر سرعت.
## 04 نیازمندی‌ها
REQ-020-1: ساختار مفاهیم و روابط مشترک EIE
REQ-020-2: استخراج و entity resolution
REQ-020-3: مسیریابی و پوشش
REQ-020-4: CKOE و checkpoint
REQ-020-5: حافظه موقعیت گفتگو
REQ-020-6: UI و ارزیابی
## 05 قوانین
شواهد معتبر، نسخه‌گذاری، حفظ شرایط و اختلاف، عدم تغییر اصل منابع، بودجه محدود و حریم خصوصی.
## 06 مسئولیت
Rust کنترل و اجرا؛ مدل تحلیل مستند؛ Django مدیریت؛ ادمین بررسی.
## 07 مرزها
بدون موتور یا دیتابیس تکراری اجباری؛ گراف و اعتبارسنجی مشترک؛ بدون تضمین صحت مطلق.
## 08 وابستگی
ARCH-001/014/016/017/019; ADR-001؛ RULE-ARCH-001.
## 09 جریان
ساختار مفاهیم و روابط مشترک EIE → استخراج و entity resolution → مسیریابی و پوشش → CKOE و checkpoint → حافظه موقعیت گفتگو → UI و ارزیابی
## 10 ساختار
rust_core/crates/knowledge/madar-atlas/{concepts,relations,navigation,organization,conversation}/؛ configuration/architecture_020/؛ tests/architecture_020/.
## 11 قرارداد
API-020-001 typed request/result؛ API-020-002 admin inspection/control؛ امضا TBD.
## 12 داده
Concept{id,labels,levels,domains,evidence_refs,version}; Relation{from,to,type,evidence_refs,status}; Route{id,concept_ids,cost,coverage,version}; ConversationPosition{scope,topic,concepts,depth,snapshot}; OrganizationCheckpoint{source,offset,version}
## 13 الگوریتم‌ها
MADAR-ALG-020-001: entity resolution با نام/معنا/شواهد و review؛ عدم ادغام صرف شباهت
MADAR-ALG-020-002: Dijkstra با وزن غیرمنفی یا A* با heuristic معتبر؛ کنترل پوشش و مسیر جایگزین
MADAR-ALG-020-003: incremental graph update و community detection اختیاری؛ انتشار نسخه‌دار
MADAR-ALG-020-004: conversation state محدود به scope و snapshot
## 14 توابع
MADAR-FN-020-001: extract_concepts
MADAR-FN-020-002: resolve_entities
MADAR-FN-020-003: link_concepts
MADAR-FN-020-004: rank_routes
MADAR-FN-020-005: navigate_knowledge
MADAR-FN-020-006: checkpoint_organization
MADAR-FN-020-007: validate_atlas_release
MADAR-FN-020-008: update_conversation_position
MADAR-FN-020-009: detect_knowledge_gaps
امضاهای نهایی TBD.
## 15 تکنالوژی
Rust, Petgraph, PostgreSQL, Qdrant, Tantivy, Dijkstra/A*, community detection, entity resolution, GraphRAG, incremental indexing, Core AI؛ نسخه‌ها و انتخاب نهایی براساس آزمون.
## 16 مراحل
MADAR-IMP-020-001: ساختار مفاهیم و روابط مشترک EIE؛ پیش‌نیاز وابستگی‌های معماری؛ آزمون TST-020-1؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-020-002: استخراج و entity resolution؛ پیش‌نیاز مرحله 1؛ آزمون TST-020-2؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-020-003: مسیریابی و پوشش؛ پیش‌نیاز مرحله 2؛ آزمون TST-020-3؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-020-004: CKOE و checkpoint؛ پیش‌نیاز مرحله 3؛ آزمون TST-020-4؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-020-005: حافظه موقعیت گفتگو؛ پیش‌نیاز مرحله 4؛ آزمون TST-020-5؛ rollback به نسخه معتبر قبلی.
MADAR-IMP-020-006: UI و ارزیابی؛ پیش‌نیاز مرحله 5؛ آزمون TST-020-6؛ rollback به نسخه معتبر قبلی.
## 17 ویب‌سایت
Model Resources → Cognitive Atlas؛ نمایش حوزه/مفهوم/رابطه/مسیر/تناقض/شکاف/پیشرفت؛ pause/resume/review/rollback و بودجه در Settings
## 18 امنیت
RBAC، scope، audit، جلوگیری از نشت و تغییر غیرمجاز، منع bypass علمی.
## 19 عملکرد
مقایسه baseline با معماری جدید؛ P95، هزینه توکن، صحت شواهد، تناقض، پوشش، خطای رد/پذیرش؛ آزمون فارسی دری و سایر زبان‌های پروژه.
## 20 آزمون‌ها
TST-020-1: آزمون مثبت، منفی و regression برای ساختار مفاهیم و روابط مشترک EIE.
TST-020-2: آزمون مثبت، منفی و regression برای استخراج و entity resolution.
TST-020-3: آزمون مثبت، منفی و regression برای مسیریابی و پوشش.
TST-020-4: آزمون مثبت، منفی و regression برای CKOE و checkpoint.
TST-020-5: آزمون مثبت، منفی و regression برای حافظه موقعیت گفتگو.
TST-020-6: آزمون مثبت، منفی و regression برای UI و ارزیابی.
## 21 پذیرش
عدم افت علمی، کنترل نسخه و دسترسی، آزمون مستقل؛ آستانه‌های کمی TBD.
## 22 سازگاری
EKG بر تمام مسیرها حاکم؛ استفاده مجدد از EIE/CKA و scheduler موجود؛ تضاد احتمالی پیش از اجرا بررسی شود.
## 23 منابع
متن ارسالی مالک؛ منابع بیرونی هنوز بررسی نشده‌اند.
## 24 انتشار
آزمون، review، نسخه‌گذاری، rollback امن؛ کد اجرایی ساخته نشده.
## 25 تاریخچه
v0.1؛ Approved؛ متن کامل مستقل هنوز آرشیو نشده است.

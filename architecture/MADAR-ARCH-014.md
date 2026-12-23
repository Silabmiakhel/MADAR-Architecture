# MADAR-ARCH-014 — Multi-Level Knowledge Architecture (Fast Knowledge)
## 01 هویت
بند ششم؛ تاییدشده طبق متن ارسالی؛ جزئیات اجرایی پیشنهادی.
## 02 محتوای مبنا (بازسازی ساختاریافته، نه متن کلمه‌به‌کلمه)
Fast A&Q پاسخ آماده و Fast Knowledge دانش آماده برای استدلال مدل ذخیره می‌کند. سوالات تعریف، کاربرد، مزایا و معایب، مقایسه هوش مصنوعی با انسان و کاربرد آموزشی منابع مشترک دارند. به جای جستجوی تکراری کتاب‌ها، بسته دانش فشرده مستند برای پاسخ جدید استفاده شود.
نمونه Knowledge Packet #00125: Topic TCP Protocol؛ Definition پروتکل انتقال اتصال‌گرا؛ Properties قابلیت اطمینان، ترتیب داده‌ها، کنترل جریان؛ Related Concepts UDP/IP/Congestion Control؛ Applications انتقال فایل، ارتباطات ویب؛ References کتاب/فصل/صفحه؛ Version 1.0.
L1 Fast A&Q کم‌هزینه؛ L2 Fast Knowledge هزینه متوسط و پاسخ جدید؛ L3 Deep Knowledge Base منابع جامع. تشبیه حافظه چندسطحی پردازنده. سیاست 80/20 پابرجا. Fast A&Q پاسخ ثابت و تولید جدید محدود، FK دانش مشترک و تولید جدید گسترده با نیاز به مدل؛ هر دو کاهش جستجو و توکن بالقوه. Worker در بیکاری موضوعات پرتکرار Log را شناسایی، مدل بسته پیشنهاد، ادمین تایید. مثال نظری 10000 درخواست، 50% A&Q، 70% پوشش باقی‌مانده توسط FK: 5000/3500/1500؛ کاهش 85% جستجوی عمیق در فرض عدم نیاز به جستجوی تکمیلی. UI Model Resources: Knowledge Base / Fast A&Q / Fast Knowledge / Indexing؛ مثال Networking 125، OS 84، AI 210، DB 96 بسته (نمونه نه آمار واقعی). بسته‌ها متصل به منبع، بازبینی پس از تغییر، حفظ جزئیات، fallback عمیق، توقف کار پس‌زمینه در ازدحام. چهار نقش: حافظه پاسخ، حافظه مفاهیم، حافظه علمی جامع، مدل مرکز تفکر. الهام از cache معنایی و retrieval سلسله‌مراتبی.
## 03 هدف
کاهش جستجوی تکراری و context با حفظ ابتکار و شواهد.
## 04 نیازمندی‌ها (۶)
REQ-014-01 بسته دانش مستند؛ 02 سه لایه؛ 03 پاسخ جدید؛ 04 تولید پیشنهادی در بیکاری؛ 05 تایید و ابطال نسخه؛ 06 fallback و حفاظت جزئیات.
## 05 قوانین
FK-001 تایید قبل انتشار؛ FK-002 شواهد و شرایط محفوظ؛ FK-003 نسخه و دسترسی؛ FK-004 ناکافی→RAG؛ FK-005 اولویت کاربر.
## 06 مسئولیت
Rust retrieval/worker؛ مدل پیشنهاد و synthesis؛ ادمین تایید.
## 07 مرز
بسته دانش پاسخ ثابت یا منبع مستقل حقیقت نیست؛ بدون آموزش خودکار وزن.
## 08 وابستگی
ARCH-001/012/013، ADR-001.
## 09 جریان
A&Q معتبر → سیاست تطبیقی؛ در غیر آن FK → پوشش شواهد → مدل → اعتبارسنجی؛ ناکافی → Deep KB. Log → topic mining → draft → review → publish.
## 10 پوشه
rust_core/crates/knowledge/fast_knowledge/{packet,retrieval,coverage,invalidation}/؛ rust_core/crates/learning/packet_generation/؛ configuration/fast_knowledge/؛ tests/fast_knowledge/.
## 11 قرارداد
MADAR-API-014-001 retrieve_packet؛ 002 review_packet.
## 12 داده
Packet{id,topic,definition,properties,relations,applications,conditions,exceptions,evidence_refs,kb_version,version,scope,status,reviewer,dependencies}. متن اصلی و ارجاع قابل بازیابی.
## 13 الگوریتم‌ها (۳)
MADAR-ALG-014-001 hierarchical retrieval: تطابق A&Q، FK top-k، کنترل پوشش، fallback؛ 002 idle topic mining: شمارش موضوعات معتبر در پنجره زمانی، اولویت تقاضا و هزینه، بودجه worker؛ 003 dependency invalidation: نمایه معکوس source_id→packet_ids، علامت stale پیش از انتشار نسخه جدید.
## 14 توابع (۶)
MADAR-FN-014-001 retrieve_packet؛ 002 validate_packet_coverage؛ 003 mine_topics؛ 004 build_packet_draft؛ 005 approve_packet؛ 006 invalidate_packets. امضاهای نهایی TBD.
## 15 تکنالوژی
Rust/Tokio/SQLx/PostgreSQL، نمایه مشترک ARCH-001؛ نسخه‌ها TBD.
## 16 مراحل (۵)
MADAR-IMP-014-001 schema و provenance؛ TST-014-001؛ rollback migration سازگار.
MADAR-IMP-014-002 retrieval/coverage؛ پیش‌نیاز 001؛ TST-014-002؛ fallback RAG.
MADAR-IMP-014-003 worker و topic mining؛ پیش‌نیاز 001؛ TST-014-003؛ توقف worker.
MADAR-IMP-014-004 UI review و انتشار؛ پیش‌نیاز 003؛ TST-014-004؛ revoke version.
MADAR-IMP-014-005 invalidation و benchmark؛ پیش‌نیاز 002,004؛ TST-014-005؛ disable FK. همه proposed.
## 17 UI
Model Resources → Fast Knowledge: موضوع، بسته، شواهد، نسخه، review/revoke، آمار؛ Settings بودجه و زمان‌بندی worker.
## 18 امنیت
RBAC، scope، حذف داده خصوصی از mining، audit.
## 19 عملکرد
مثال نظری: N=10000، a=.5، f=.7؛ deep=N(1-a)(1-f)=1500؛ 85% کاهش فرضی. اندازه‌گیری P95، توکن، coverage، کیفیت، هزینه تولید بسته.
## 20 آزمون‌ها (۵)
MADAR-TST-014-001 provenance؛ 002 coverage/fallback؛ 003 worker under load؛ 004 approval/RBAC؛ 005 invalidation/benchmark.
## 21 پذیرش
حفظ کیفیت علمی و شرایط، عدم انتشار بدون تایید، کاهش هزینه اندازه‌گیری‌شده.
## 22 سازگاری
80/20 محفوظ؛ بدون cache مستقل تکراری؛ منابع جدید می‌توانند بسته را منقضی کنند.
## 23 منابع
متن ارسالی؛ منابع علمی بیرونی هنوز بررسی نشده.
## 24 انتشار
نسخه‌دار، آزمایش مستقل، rollback به RAG.
## 25 تاریخچه
v0.1 بازسازی؛ متن اصلی کامل هنوز آرشیو نشده؛ ۶ نیازمندی، ۳ الگوریتم، ۶ تابع، ۵ مرحله، ۵ آزمون.

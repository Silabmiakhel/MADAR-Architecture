# MADAR-ARCH-PLATFORM-001 — معماری بنیادی محیط مدیریتی و بات
## 01. هویت
شناسه تاریخی مرتبط: MADAR-ARCH-001 v0.1.0 (معماری محیط پروژه). برای جلوگیری از برخورد با سند RAG موجود، شناسه مستقل PLATFORM-001 انتخاب شده؛ ترتیب ارسال فعلی بند چهارم. طراحی تکمیلی پیشنهادی، نه کد اجراشده.
## 02. متن اصلی کاربر
خوب برای کنترول بهتر میخواهم اینرا در قالب یک ویب سایت طراحی بکنم که بتوانیم بخش های مختلف را کنترول بکنم.
اسم پروژه مدار
 محیط پروژه بات تلگرام بنام مدار (Madar)
 و محیط ویب لوکال (127.0.0.1)
 
 محیط بات
 برای چت کاربران است یعنی انترفیس که سوالات از انجا از کاربران میاید به سمت سرور مدل ما و مدل بعد از طی مراحل جواب میدهد و در همانجا کاربر پاسخ دریافت میکند. 
 
 محیط لوکال تحت ویب
 برای مدیریت مدل و بات طراحی شده است. این محیط دارای اجزای ذیل میباشد:

１.Sitebar:این محیط دارای یک سایت بار است که برای قرار گرفته گزینه ها در آنجا طراحی شده است. این سایت بار وقتی باز است گزینه ها را با آیکن هایشان در کنار نام شان نمایش میدهد وقتی موس روی صفحه کلک میکند صفحه اتومات بسته میشود و فقط آیکن هایش در کنار صفحه قرار میگیرد. گزینه های سایت بار قرار ذیل است:

a.    Message: یک محیط چت با مدل است برای اینکه مدل را بعد از تغیرات چک و بررسی شود گرفتن ووردی در اینجا و نمایش خروجی ان عین شکل باید میباشد.

b.   Models Roles: شامل قوانین مدل میشود وقتی بالا این گزینه کلک میشود لیست قوانین مدل ظاهر میشود که در آنجا مدل از لحاظ های مختلف کنترول میشود یکی از ان گزینه ها این است که هیچ وقت در ورودی سمبول های غیر از ? قوس ها و نقطه را قبول نکن. بصورت یک ردیف نوشته میباشد و یک گزینه On Off نیز دارا میباشد و مانند این هزاران قانون دیگر که در این صفحه قرار خواهد گرفت. 

c.    Model Rource: این مهم ترین و هسته اصلی بخش ویب سایت است این قسمت برای فعلا دو بخش مهم باید داشته باشد یکی لیست فایل های آموزشی (txt, json) دومی یک صفحه ایکه بتون این لیست را تهیه و ترتیب کرد. مثلا صفحه طوری طراحی شود که در انجا مشخص کنی اگر این سوال امد این جواب داده شود. 

d.   Users Message and Repey: این بخش لیست از مسچ های کاربران قرار میگیرد سوال و جوال سوال و جواب. کاربر چه سوالی پرسیده است و مدل چه جوابی داده است. این بخش باید کنترول شده باشد دارای یک سرچ چند منظوره گزینه های حذف و کاپی مسچ ها وغیر.

e.    Bot panel: این بخش برای تنظیمات و انترفیس بات باید مشخص شود. یک بخش یا تب برای کنترول و طراحی مسچ ها باشد. مثلا اگر نقل قوار را در بات ارسال میکردی چه شکلی نمایش بدهی یا عناوین فونتش چند سایز باشه یا ایا مسچی دکمه داشته باشد یا خیر امسال این طراحی ها. همچنین تنظیمات بات نیز باشد که ویب سایت از طریق کدام API ارتبال برقرار کرده ست ایا ارتباط برقرار است یا غیر. قطع ارتباط و هزاران تنظیمات دیگر بات. 

f.     Security: این بخش امنیت و دسترسی و پالیسی ها ویب سایت است که برای کنترول رفتار بات و یوزر های ان میباشد. 

g.    Settings: بخش تنظیمات ویب سایت را شامل میشود. تنظیمات اتصال به مدل وغیرع موارد را. 


طراحی داخل
 برای ویب سایت از پایتون فریم ورک جنگو استفاده میشود ولی ترجیعا در قسمت هایکه عملیات باید سریع انجام شود بخصوص ارسال و دریافت مسچ ها تطبیق پالسی ها بالای مدل تبدیل متون و منابع به باردر ها از Rust استفاده شود. همچنان از هر تکنالوژی دیگری که امنیت را صدمه نزند ولی باعث سرعت چندین برابر این پروژه شود. 
 
 ساختار فولدر ها
 هر بخش پروژه باید در یک فولدر مخصوص خودش باشد. نمونه بخش های که مجزا باشد قرار ذیل است:

فولدر مدل

فولدر هسته پروژه

فولدر فایل json  و txt که مدل برای اموزش دریافت میکند.
 فولدر تغیرات هر تغیراتی که در دیتابیس ایجاد میشود باید بصورت متنی در یک فایل نوشته و ذهیر شود. 

فولدر فایل های سوالات و جوابات مدل. سوال و جواب کاربران بصورت تکس ذخیره شود برای هر سوال و جوابش یک فایل. 
 فولدر بکاپ از تمام پروژه بیدون خود مدل هر ۲۴ ساعت یکبار بکاپ گرفته شود و در این فولدر قرار بگیرد. 

فولدر اپ ها پروژه 
 فولدر تمپلیت یا شکل ظاهری ویب 
 فولدر بات تلگرام و تمام کد های وابسته به ان.
 وغیره تمام بخش های که نیاز به بخش بندی دارد. 
 
 
 ایقسم یکچیز باید باشد البته این مبندی است

## 03. هدف
مدار: Telegram user interface + local administrative control plane + independent processing core.
## 04. نیازمندی‌ها (۱۲)
REQ-PLATFORM-001 نام مدار؛ 002 بات سوال و جواب؛ 003 مدیریت لوکال 127.0.0.1؛ 004 sidebar باز/بسته؛ 005 تست چت؛ 006 قوانین ردیفی و On/Off؛ 007 منابع TXT/JSON و Fast A&Q؛ 008 Log و جستجو/حذف/کاپی؛ 009 طراحی پیام و اتصال بات؛ 010 امنیت و تنظیمات؛ 011 Django و Rust؛ 012 تفکیک پوشه‌ها، آرشیو تغییرات، فایل هر سوال و جواب و بکاپ ۲۴ ساعته بدون وزن مدل.
## 05. قوانین
RULE-PLATFORM-001: Django control plane، Rust data plane؛ RULE-PLATFORM-002: قواعد علمی/امنیتی اجباری غیرقابل خاموش‌سازی؛ RULE-PLATFORM-003: قوانین اختیاری نسخه‌دار و دارای آزمون؛ RULE-PLATFORM-004: هیچ رمز یا token در Log و فایل متنی؛ RULE-PLATFORM-005: DB مرجع اصلی و فایل‌ها آرشیو مشتق‌شده.
## 06. مسئولیت‌ها
Rust: پیام، اجرای سیاست، بازیابی، orchestration مدل، اعتبارسنجی و آرشیو. Django: رابط مدیریت، حساب‌ها و درخواست‌های مدیریتی مجاز. Telegram: کانال کاربر. مدل: تحلیل و پاسخ مستند.
## 07. مرزها
Django مستقیماً در جداول متعلق به Rust تغییر ایجاد نکند. بات در صورت توقف UI مدیریت بتواند ادامه دهد. Telegram کنترل اندازه دلخواه فونت را در پیام معمولی فراهم نمی‌کند؛ قالب‌های پشتیبانی‌شده مانند bold، quote، code و buttons استفاده شوند. TXT/JSON منابع RAG هستند و لزوماً داده آموزش وزن مدل نیستند.
## 08. وابستگی
ARCH-001 (RAG)، ARCH-012 (Fast A&Q/Log)، ARCH-013 (adaptive enrichment)، MADAR-RULE-ARCH-001.
## 09. جریان
Telegram → Rust ingress → policy → Fast A&Q/RAG → model → validation → response/outbox → Telegram. Django test chat → همان مسیر معتبر. Django admin → authenticated internal API → Rust control commands.
## 10. ساختار پوشه
models/ (وزن‌ها جدا)، rust_core/، knowledge/sources/{txt,json}/، storage/changes/، storage/conversations/، backups/، django_admin/apps/، django_admin/templates/، telegram_bot/، configuration/، tests/، docs/، deployment/. کد اجرایی بات Rust می‌تواند در crate ارتباطی باشد و پوشه telegram_bot تنظیمات و entrypoint را نگه دارد؛ کد تکراری ایجاد نشود.
## 11. قراردادهای پیشنهادی (۴)
MADAR-API-PLATFORM-001 submit_message؛ 002 update_policy؛ 003 bot_status/control؛ 004 review_log_pair. قرارداد نسخه‌دار، احراز هویت، RBAC، request_id و خطای typed. مسیرهای HTTP نهایی TBD.
## 12. داده
Policy(id,version,scope,enabled,mandatory,definition,approval); Conversation(request_id,question,response,source_refs,channel,created_at); AuditEvent(event_id,actor,entity,operation,redacted_change,timestamp); Outbox(event_id,payload,status,retry); BotConfig(version,secret_ref,status); BackupManifest(id,files,checksums,created_at,status). آرشیو changes/YYYY/MM/YYYY-MM-DD.jsonl و conversations/YYYY/MM/DD/request_ID.txt. ثبت تغییرات دامنه در تراکنش DB همراه outbox؛ پوشش تغییرات مستقیم DB نیازمند audit/CDC و آزمون جداگانه. حذف مجاز باید در آرشیو و سیاست نگهداری نیز لحاظ شود.
## 13. الگوریتم‌ها (۴)
MADAR-ALG-PLATFORM-001: policy evaluation با قواعد typed و index بر scope؛ قواعد مرتبط فقط، کنترل اجباری مقدم. MADAR-ALG-PLATFORM-002: transactional outbox با retry/idempotency و نوشتن اتمیک فایل. MADAR-ALG-PLATFORM-003: backup snapshot سازگار، manifest/checksum، رمزنگاری و restore test. MADAR-ALG-PLATFORM-004: inbound dedup با شناسه update تلگرام؛ ارسال خارجی exactly-once تضمین نمی‌شود.
## 14. توابع پیشنهادی (۸)
MADAR-FN-PLATFORM-001 receive_update؛ 002 evaluate_policy؛ 003 dispatch_request؛ 004 render_telegram_message؛ 005 append_audit_event؛ 006 export_conversation؛ 007 create_backup؛ 008 verify_restore. قرارداد ورودی/خروجی typed، خطاهای authorization/validation/timeout/storage؛ امضای نهایی پس از طراحی قرارداد.
## 15. تکنالوژی‌ها
Django/Python، Rust/Tokio/Axum/Teloxide/SQLx/Serde/Tracing، PostgreSQL، HTTPS داخلی در صورت نیاز، HTML/CSS/JS. نسخه‌ها TBD؛ سرعت چندبرابری بدون benchmark ادعا نشود.
## 16. مراحل پیاده‌سازی (۸)
- MADAR-IMP-PLATFORM-001: workspace و پوشه‌ها؛ پیش‌نیاز ندارد؛ خروجی scaffold؛ آزمون TST-001؛ rollback commit.
- MADAR-IMP-PLATFORM-002: DB و API داخلی احراز هویت‌شده؛ پیش‌نیاز 001؛ خروجی قرارداد و migration؛ TST-002؛ rollback سازگار migration.
- MADAR-IMP-PLATFORM-003: Rust message/policy pipeline؛ پیش‌نیاز 002 و ARCH-001؛ خروجی dispatch و policy؛ TST-003؛ بازگشت policy version.
- MADAR-IMP-PLATFORM-004: Telegram ingress/render/delivery؛ پیش‌نیاز 003؛ خروجی بات؛ TST-004؛ توقف کانال و حفظ صف.
- MADAR-IMP-PLATFORM-005: Django shell/sidebar و Message؛ پیش‌نیاز 002,003؛ خروجی UI؛ TST-005؛ rollback UI.
- MADAR-IMP-PLATFORM-006: صفحات منابع، قوانین، Log، Bot Panel، Security، Settings؛ پیش‌نیاز 005 و ARCH-012؛ خروجی کنترل‌ها؛ TST-006؛ rollback config.
- MADAR-IMP-PLATFORM-007: audit/outbox/text export؛ پیش‌نیاز 002؛ خروجی آرشیو؛ TST-007؛ توقف exporter بدون حذف DB.
- MADAR-IMP-PLATFORM-008: backup 24h و restore drill؛ پیش‌نیاز 007؛ خروجی manifest و backup؛ TST-008؛ حفظ آخرین backup معتبر.
همه مراحل proposed؛ جزئیات قرارداد فایل/تابع و معیار کمی هنوز TBD.
## 17. UI (۷ بخش اولیه)
MADAR-UI-PLATFORM-001 Message: test chat؛ 002 Models Roles: جدول قوانین، On/Off، جستجو، نسخه و تایید؛ 003 Model Rource: TXT/JSON، Fast A&Q؛ 004 Users Message and Repey: جستجوی چندمنظوره، حذف مجاز، کاپی و review؛ 005 Bot panel: message designer، buttons، connection، settings؛ 006 Security: دسترسی، policy، audit؛ 007 Settings: اتصال مدل، سلامت، backup. نام‌های اولیه کاربر حفظ شده‌اند؛ اصلاح املایی نمایشی پیشنهادی Model Rules / Model Resources / User Messages & Replies. Sidebar باز: نام و آیکن؛ کلیک بیرون: فقط آیکن؛ کنترل keyboard و accessibility.
## 18. امنیت
Bind به loopback؛ احراز هویت و CSRF حتی در لوکال؛ least privilege؛ secrets خارج از فایل آرشیو؛ audit کنترل‌های مدیریتی؛ حذف و export محدود به صلاحیت. نمونه محدودیت سمبول‌ها قانون اختیاری است و باید روی متن چندزبانه و نشانه‌های معتبر آزمون شود.
## 19. عملکرد
صف bounded، I/O async، embedding batch، پایش P95 و throughput؛ هیچ ادعای سرعت تضمینی. هزاران قانون با انتخاب قواعد مرتبط، نه تزریق همه به prompt.
## 20. آزمون‌ها (۸)
MADAR-TST-PLATFORM-001 ساختار؛ 002 API/auth/migration؛ 003 policy و grounding؛ 004 bot/dedup/قطع اتصال؛ 005 sidebar/test chat؛ 006 RBAC و صفحات؛ 007 crash/retry/audit/export؛ 008 backup/restore/checksum.
## 21. پذیرش
مسیر کامل پیام معتبر؛ بات مستقل از UI؛ عدم عبور از قواعد اجباری؛ هر سوال/جواب مجاز فایل مستقل؛ آرشیو تغییرات قابل پیگیری؛ بکاپ روزانه بدون وزن مدل و بازیابی آزموده. هدف کمی latency/RPO/RTO پس از baseline.
## 22. سازگاری و ریسک
تضاد احتمالی حذف Log با آرشیو دائمی: سیاست retention و حذف هماهنگ لازم. بکاپ محلی تنها در برابر خرابی همان دیسک کافی نیست؛ نسخه مستقل رمزنگاری‌شده پیشنهاد می‌شود. مدل خارج از backup وزن، اما manifest و تنظیمات لازم برای بازیابی حفظ شود.
## 23. منابع و محدودیت‌ها
https://docs.djangoproject.com/ ، https://core.telegram.org/bots/api ، https://tokio.rs/ ؛ بررسی آنلاین و benchmark انجام نشده.
## 24. انتشار و rollback
نسخه config/policy، migration سازگار، تست قبل از انتشار، backup معتبر و rollback کنترل‌شده. هیچ فایل اجرایی ایجاد نشده.
## 25. تاریخچه
نسخه مستند 0.1؛ متن اصلی ارسالی حفظ شده (فاصله‌های typographic ممکن است عادی‌سازی شده باشند). ۱۲ نیازمندی، ۸ مرحله، ۴ الگوریتم، ۸ تابع، ۴ قرارداد، ۷ بخش UI و ۸ آزمون پیشنهادی. شناسه PLATFORM برای رفع برخورد شماره‌گذاری انتخاب شده و نیازمند تایید نهایی است.

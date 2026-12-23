# MADAR-ARCH-015 — Shared Intelligence Architecture (SIE)
## 01 هویت
بند هفتم؛ پیشنهاد در متن ارسالی؛ تایید مستقل صریح در این متن مشخص نیست.
## 02 محتوای مبنا (بازسازی ساختاریافته)
مدار نباید برای چند کاربر عملیات فکری مشترک را همزمان چند بار اجرا کند. ۱۰۰ کاربر ممکن است ۱۰۰ retrieval و inference مستقل ایجاد کنند. سه سطح Shared Retrieval (نتایج منابع)، Shared Context (اطلاعات آماده مدل)، Shared Inference (پاسخ سوال واقعاً معادل). مثال TCP چیست/تعریف TCP/مفهوم TCP پس از تطابق قصد می‌توانند یک inference داشته باشند؛ تفاوت TCP و UDP فقط دانش مشترک و پاسخ مستقل. In-Flight Intelligence: پاسخ پنج ثانیه‌ای در جریان، کاربران بعدی معادل به همان عملیات متصل شوند؛ Request Coalescing/Singleflight. مثال نظری ۱۰۰ درخواست و ۲۰ گروه معادل، ۲۰ عملیات و ۸۰٪ کاهش. RAM موقت: بردار سوالات، نتایج retrieval، context، عملیات جاری و نتایج معتبر نسخه‌دار. Tokio/Moka نامزد. سوال شخصی، تاریخچه، محرمانگی و صلاحیت متفاوت بدون بررسی مستقل قابل اشتراک نیست. انتقال خودکار SIE به Fast A&Q ممنوع. Fast A&Q پاسخ گذشته، FK دانش گذشته، SIE عملیات جاری؛ Adaptive Controller کاهش مصرف غیرضروری، Innovation Engine بهبود، Rust کاهش سربار. سرعت وابسته به همزمانی، تطابق و هزینه تشخیص است.
## 03 هدف
حذف پردازش تکراری با حفظ استقلال اعتبارسنجی هر کاربر.
## 04 نیازمندی‌ها (۶)
REQ-015-01 اشتراک retrieval؛ 02 context؛ 03 inference معادل؛ 04 اتصال in-flight؛ 05 RAM cache نسخه‌دار؛ 06 امنیت و عدم promotion خودکار.
## 05 قوانین
SIE-001 تطابق معنایی به تنهایی کافی نیست؛ 002 scope/نسخه/شرایط یکسان؛ 003 کنترل مستقل هر درخواست؛ 004 حافظه محدود؛ 005 عدم انتقال خودکار A&Q؛ 006 لغو یک waiter نباید دیگران را متوقف کند.
## 06 مسئولیت
Rust scheduler و cache موجود؛ مدل inference؛ validation مستقل؛ Django کنترل.
## 07 مرز
نه موتور مدل جدید، نه سرویس cache مستقل اجباری؛ درخواست شخصی default non-shareable.
## 08 وابستگی
ARCH-001/012/013/014، ADR-001.
## 09 جریان
request → classify → authorize → canonical key → lookup cache/inflight → leader compute یا join → validate per user → deliver/log.
## 10 پوشه
rust_core/crates/orchestration/shared_intelligence/{identity,coalescing,waiters,eligibility}/؛ rust_core/crates/madar-cache/؛ configuration/shared_intelligence/؛ tests/shared_intelligence/.
## 11 قرارداد
MADAR-API-015-001 get_or_join؛ 002 cancel_waiter؛ 003 cache_status.
## 12 داده
SharedKey{stage,canonical_input_hash,context_hash,language,model_version,kb_version,policy_version,security_scope,settings_hash}; InFlight{key,leader_id,waiters,deadline,status}; CacheEntry{key,result,expiry,dependencies}. داده خصوصی در cache مشترک ممنوع.
## 13 الگوریتم‌ها (۳)
MADAR-ALG-015-001 eligibility: مقایسه قصد/شرایط/تاریخچه/صلاحیت/نسخه؛ اشتراک فقط مرحله معادل.
MADAR-ALG-015-002 singleflight: ثبت اتمیک key؛ leader اجرا؛ waiter subscribe؛ نتیجه یا خطا به منتظران؛ cleanup در موفقیت/شکست/timeout؛ لغو مستقل؛ اجرای مجدد کنترل‌شده. lookup hash متوسط O(1)، fanout O(w).
MADAR-ALG-015-003 bounded cache: TTL، سقف وزن حافظه، invalidation نسخه/وابستگی، eviction نتایج مشتق‌شده.
## 14 توابع (۷)
MADAR-FN-015-001 build_shared_key؛ 002 check_share_eligibility؛ 003 get_or_join؛ 004 complete_shared_work؛ 005 cancel_waiter؛ 006 validate_for_user؛ 007 invalidate_cache. امضاهای نهایی TBD.
## 15 تکنالوژی
Rust/Tokio/Moka؛ SQLx برای log پایدار؛ نسخه‌ها TBD.
## 16 مراحل (۵)
MADAR-IMP-015-001 key و eligibility؛ TST-015-001؛ disable sharing.
MADAR-IMP-015-002 singleflight retrieval؛ پیش‌نیاز 001؛ TST-015-002؛ مسیر مستقل.
MADAR-IMP-015-003 context و bounded cache؛ پیش‌نیاز 002؛ TST-015-003؛ flush cache.
MADAR-IMP-015-004 inference sharing و validation مستقل؛ پیش‌نیاز 003؛ TST-015-004؛ disable inference sharing.
MADAR-IMP-015-005 metrics/UI/benchmark؛ پیش‌نیاز 004؛ TST-015-005؛ rollback policy. همه proposed.
## 17 UI
Settings → Intelligence Center → Shared Intelligence: toggle هر سطح، TTL، سقف RAM، timeout، تعداد waiter، metrics؛ Message Diagnostics مسیر اشتراک؛ Audit Log تغییرات. امنیت غیرقابل خاموش‌سازی.
## 18 امنیت
scope، منع leakage، کنترل دسترسی مستقل، عدم اشتراک اطلاعات خصوصی، عدم promotion خودکار.
## 19 عملکرد
N=100، G=20؛ کاهش نظری 1-G/N=80% فقط در فرض گروه‌های کاملاً معادل. اندازه‌گیری P95/P99، goodput، hit/join rate، RAM، هزینه تطابق، خطا و fairness.
## 20 آزمون‌ها (۵)
MADAR-TST-015-001 equivalence/privacy/version؛ 002 concurrent leader/failure/cancel؛ 003 TTL/memory/invalidation؛ 004 independent validation؛ 005 load/benchmark.
## 21 پذیرش
بدون نشت یا افت علمی؛ کاهش واقعی کار تکراری و سربار قابل قبول.
## 22 سازگاری
A&Q و FK مستقل؛ reuse نتایج نه حقیقت جدید؛ عدم حذف کنترل‌های علمی.
## 23 منابع
متن ارسالی؛ Singleflight و Request Coalescing مفاهیم مبنا؛ منابع بیرونی بررسی نشده.
## 24 انتشار
ابتدا retrieval، سپس context، سپس inference فقط پس از آزمون؛ rollback مستقل هر سطح.
## 25 تاریخچه
v0.1 بازسازی؛ متن کامل هنوز آرشیو نشده؛ ۶ نیازمندی، ۳ الگوریتم، ۷ تابع، ۵ مرحله، ۵ آزمون.

## تایید نهایی مالک پروژه
تمام معماری‌های ارسالی تایید شده‌اند. وضعیت جاری: Approved؛ وضعیت پیشنهادی تاریخی دیگر معتبر نیست.

# MADAR-ARCH-012 — Fast A&Q و Log
ترتیب ارسال فعلی: بند دوم. شناسه تاریخی 012 حفظ شده است.

## متن اصلی کاربر (بدون تغییر)

خوب در کنار بایگاه دانش یک بخش دیگر است بنام Fast A&Q یعنی سوال و پاسخ سریع. ساختار این بخش طوری اس که مدل از پایگاه دانش اطلاعاتی را که استخراج میکند و توسط ان به کاربران جواب میدهد. در یک بخش دیگر بنام Log ذخیره میشود ادمین سوالات را و پاسخ ها را بررسی میکند سوال و جوابی که دقیق باشند انها را کاپی میکند و در بخش سوال و پاسخ سریع قرار میدهد یک سوال و یک پاسخ . مدل بعد از هر زمانیکه سوالی ازش پرسیده شد ان سوال را به سوالات این بخش تطابق میدهد اگر سوال مشابه یکی از سوالات fast a&q بود جواب انرا گرفته و به کاربر ارسال میکند.

## نیازمندی‌ها
- REQ-012-01: Fast A&Q مستقل در کنار Knowledge Base.
- REQ-012-02: ثبت سوال و پاسخ تولیدشده از دانش در Log.
- REQ-012-03: بررسی دقت سوال و پاسخ توسط ادمین.
- REQ-012-04: انتقال جفت سوال و پاسخ دقیق به Fast A&Q با تایید ادمین.
- REQ-012-05: تطبیق سوال جدید با سوالات Fast A&Q پیش از اجرای RAG.
- REQ-012-06: ارسال پاسخ تاییدشده در صورت تطابق معتبر؛ در غیر آن مسیر RAG.

## طراحی فنی تکمیلی پیشنهادی
تطابق دقیق متن نرمال‌شده ابتدا، سپس بازیابی معنایی نامزدها و بررسی قصد، شرایط، استثناها، زبان، دسترسی و نسخه دانش. شباهت برداری به تنهایی کافی نیست. پاسخ تاییدشده باید همچنان معتبر و متناسب با سوال باشد. پاسخ خصوصی یا شخصی نباید به کاربران دیگر منتقل شود. عدم تطابق یا ابطال اعتبار موجب بازگشت به ARCH-001 است.

### جریان
سوال → نرمال‌سازی → جستجوی دقیق → در صورت نیاز جستجوی معنایی → کنترل تطابق و اعتبار → پاسخ تاییدشده یا RAG → ثبت Log.
Log → بررسی ادمین → تایید/رد → ایجاد جفت نسخه‌دار Fast A&Q → نمایه‌سازی → انتشار.

### ساختار داده
FastAQ: id, question, answer, normalized_question, embedding_ref, source_refs, source_log_id, approved_by, approved_at, kb_version, policy_version, status, version, usage_count, security_scope.
Log: request_id, question, answer, source_refs, response_type, timings, token_counts, model_version, kb_version, review_status, created_at.
ثبت پایدار غیرهمزمان با outbox؛ بدون ذخیره اسرار و با کنترل دسترسی و سیاست نگهداری. انتقال خودکار پاسخ تاییدنشده ممنوع.

### الگوریتم‌ها و توابع پیشنهادی Rust
normalize_question(text)
find_exact_match(normalized, scope)
find_semantic_candidates(query_embedding, snapshot, top_k)
validate_match(question, candidate, context)
validate_answer_version(candidate, snapshot)
resolve_fast_answer(request, snapshot)
append_response_log(event)
approve_log_pair(log_id, reviewer)
publish_fast_pair(pair)
invalidate_stale_pairs(changed_sources)
تطابق دقیق با hash/index؛ جستجوی معنایی با cosine similarity برای بردارهای سازگار؛ آستانه با آزمون مستقل تنظیم شود. هیچ آستانه ثابت تضمین صحت نمی‌دهد.

### تکنالوژی و ساختار
Rust, SQLx, PostgreSQL, نمایه برداری مشترک ARCH-001، Tokio برای کارهای غیرهمزمان. استفاده از cache اختیاری و نسخه‌دار.
rust_core/crates/knowledge/fast_aq/{matching,validation,repository,invalidation}/
rust_core/crates/persistence/response_log/
configuration/fast_aq_policies/
tests/fast_aq/

### ویب‌سایت
Model Resources → Fast A&Q: فهرست، افزودن از Log، بررسی منابع، وضعیت، نسخه، ابطال، آمار استفاده.
User Messages & Replies → Questions / Responses / Review: مشاهده Log، فیلتر، تایید و رد.
Settings → Intelligence Center: تنظیم تطابق، بودجه جستجو و فعال‌سازی مسیر سریع؛ اعتبارسنجی علمی و دسترسی اجباری.
صلاحیت تایید جدا از مشاهده؛ ثبت تاریخچه تغییرات.

### آزمون و معیار پذیرش
تطابق دقیق، بازنویسی معنایی، تفاوت شرایط، پاسخ منقضی، دسترسی خصوصی، اختلاف زبان، شکست نمایه، ثبت پایدار و تایید همزمان. اندازه‌گیری نرخ پاسخ سریع معتبر، false-match rate، دقت علمی، P95 و صرفه‌جویی فراخوانی مدل. کیفیت علمی نباید برای سرعت کاهش یابد.
وابستگی: ARCH-001؛ Fast A&Q جایگزین پایگاه دانش نیست. طراحی تکمیلی پیشنهادی است؛ کد و benchmark هنوز اجرا نشده‌اند.

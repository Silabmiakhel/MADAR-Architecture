# MADAR-ARCH-013 — Adaptive Response & Continuous Improvement
ترتیب ارسال فعلی: بند سوم؛ شناسه تاریخی 013 حفظ شده است.

## متن اصلی کاربر (بدون تغییر)

خوب من نمیخواهم کل سیستم را استاتیک بکنم میخواهم مدل نیز در حالت های که فشار نیست ابتکار بکند حتی اگر سوالی در بخش سوال و پاسخ سریع بود باید هشتاد فیصد از انجا جواب را بگیرد بیست فیصد دیگر از افکار و ابتکار خود از پایگاه دانش اطلاعات کسب بکند و به کاربر بفرستد تا سیستم هم واقعا مبتکر باشد هم پاسخ های بعدی ان بررسی شود تا شاید به جواب های دقیق و خوبتر و کاربری تر برسیم.

## نیازمندی‌ها
- REQ-013-01: سیستم به پاسخ‌های ثابت محدود نشود.
- REQ-013-02: در فشار پایین، پاسخ معتبر Fast A&Q مبنای حدود ۸۰ فیصد پاسخ باشد.
- REQ-013-03: حدود ۲۰ فیصد غنی‌سازی از تحلیل مدل و شواهد پایگاه دانش حاصل شود.
- REQ-013-04: پاسخ‌های جدید در Log ثبت و برای بررسی ادمین آماده شوند.
- REQ-013-05: پاسخ‌های دقیق‌تر و کاربردی‌تر پس از تایید به نسخه جدید Fast A&Q تبدیل شوند.

## طراحی تکمیلی پیشنهادی
Adaptive Intelligence Controller (AIC) در هسته Rust، نه سرویس مستقل. نسبت‌ها سهم مفهومی پاسخ و بودجه غنی‌سازی هستند، نه الزام شمارش کلمات یا ترکیب مکانیکی. مدل اجازه افزودن ادعای علمی خارج از پایگاه دانش ندارد. اگر غنی‌سازی مفید و مستند وجود ندارد، پاسخ معتبر اولیه کافی است.

### حالت‌های اجرا
- فشار پایین: 80/20 (Fast A&Q / غنی‌سازی مدل).
- فشار متوسط: 90/10، مقدار پیشنهادی قابل تنظیم.
- فشار بالا: 100/0 فقط در صورت تطابق و اعتبار کامل پاسخ سریع.
- بدون تطابق معتبر: مسیر RAG مستقل از فشار؛ صف یا اعلام محدودیت منابع، نه پاسخ بی‌پشتوانه.

### الگوریتم کنترل فشار
پایش CPU، GPU، RAM، VRAM، طول صف، P95 latency و throughput. آستانه‌های اولیه پیشنهادی 40% و 75% برای شاخص فشار نرمال‌شده؛ تعریف شاخص و آستانه‌ها باید با benchmark تعیین شود. میانگین متحرک نمایی EMA: s_t = alpha*x_t + (1-alpha)*s_(t-1). Hysteresis و حداقل زمان ماندن در حالت برای جلوگیری از نوسان. محدودیت سخت حافظه و صف مقدم بر میانگین است. غنی‌سازی اختیاری در فشار بالا متوقف یا به تعویق افتد.

### جریان اجرا
سوال → تطابق و اعتبار Fast A&Q → سنجش فشار → انتخاب بودجه → بازیابی شواهد تکمیلی → ترکیب و اعتبارسنجی کل پاسخ → ارسال → Log → مقایسه با پاسخ قبلی → بررسی ادمین → تایید/رد نسخه پیشنهادی.
در شکست غنی‌سازی، فقط پاسخ پایه‌ای که هنوز معتبر و کامل است قابل ارسال است؛ در غیر آن مسیر RAG یا اعلام ناکافی بودن شواهد.

### توابع پیشنهادی Rust
collect_resource_metrics()
estimate_pressure(metrics, policy)
select_response_mode(pressure, previous_mode)
allocate_enrichment_budget(mode, request)
retrieve_enrichment_evidence(question, baseline, snapshot)
enrich_response(baseline, evidence, budget)
validate_enriched_response(draft, snapshot)
compare_response_versions(baseline, candidate)
record_improvement_candidate(log_id, baseline_id)
approve_improvement(candidate_id, reviewer)
publish_answer_version(candidate_id)
rollback_answer_version(pair_id, version)

### ساختار داده
ResponseMode: LowPressure, Balanced, HighPressure, FullRag.
ImprovementCandidate: id, request_id, baseline_pair_id, baseline_version, candidate_response, evidence_refs, kb_version, model_version, policy_version, mode, enrichment_budget, actual_tokens, latency, validation_status, review_status, reviewer_id, review_reason, created_at.
ResourceSnapshot: cpu, gpu, ram, vram, queue_depth, latency_p95, throughput, timestamp.
تاریخچه نسخه‌ها حفظ شود؛ پاسخ جدید بدون تایید ادمین جایگزین پاسخ رسمی نشود.

### تکنالوژی و ساختار پیشنهادی
Rust, Tokio, SQLx, PostgreSQL, tracing, Prometheus؛ sysinfo و telemetry معتبر backend/GPU در صورت نیاز.
rust_core/crates/orchestration/resource_governance/
rust_core/crates/intelligence/response/enrichment/
rust_core/crates/knowledge/fast_aq/improvement/
configuration/response_policies/adaptive_enrichment.toml
tests/adaptive_enrichment/
استفاده از مسیرهای موجود ARCH-001 و ARCH-012؛ بدون موتور یا دیتابیس تکراری.

### ویب‌سایت و صلاحیت‌ها
Settings → Intelligence Center → Adaptive Response: فعال‌سازی غنی‌سازی، نسبت‌های هدف، آستانه فشار، hysteresis، بودجه توکن و زمان، مشاهده وضعیت و تاریخچه.
Model Resources → Fast A&Q: مقایسه نسخه پایه و پیشنهادی، شواهد افزوده، تایید/رد، بازگشت نسخه.
User Messages & Replies → Review: بررسی پاسخ‌های جدید.
Security → Audit Log: تغییر سیاست و تایید نسخه. کنترل علمی و امنیتی قابل غیرفعال‌سازی نیست.

### سازگاری و آزمون
ARCH-001: دانش تنها منبع ادعاهای علمی. ARCH-012: تایید ادمین، اعتبار تطابق و نسخه همچنان اجباری. غنی‌سازی به معنای آموزش خودکار وزن مدل نیست.
آزمون حالت‌های فشار، نوسان آستانه، بار همزمان، شکست مدل، شواهد ناکافی، تغییر نسخه دانش، حفظ شرایط و استثناها، عدم انتشار خودکار و بازگشت نسخه. مقایسه پاسخ ثابت با غنی‌سازی از نظر دقت، کامل بودن، کاربردپذیری، ارجاعات، P95، توکن و مصرف منابع. پذیرش تنها با حفظ کیفیت علمی و بودجه منابع.
نسبت 80/20 نیازمندی کاربر است؛ نسبت‌های دیگر، آستانه‌ها، توابع و ساختار اجرایی پیشنهاد تکمیلی‌اند و هنوز benchmark یا اجرای واقعی ندارند.

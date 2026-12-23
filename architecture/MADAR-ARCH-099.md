# MADAR-ARCH-099 — Adaptive Scientific Evidence Acquisition & Value of Information (ASEAVI)
تأییدشده؛ اجرا نشده؛ بازسازی ساختاریافته نه رونویسی لفظ‌به‌لفظ.
هدف: انتخاب ارزشمندترین عملیات تکمیلی برای رفع کمبود علمی. 044 gaps,083 evidence set,087 ambiguity/VOI,091 scope,093 necessary execution,095 granularity; 099 extends 086 planner and existing 087 estimation, no new engine.
Flow request→current knowledge→candidate search/analysis/clarification→value estimation→086→sufficiency→validated answer or bounded continuation/limitation.
SIG-001..012: definition,direct evidence,conditions,exceptions,context,premises,valid views,cross-domain,source authority,conflict,user information,analytical competence. Extend 044.
Example: definition 20ms low gain; conditions 35ms high; exceptions 45ms high; views 60ms high; master 1500ms evidence-dependent. Hypothetical only.
## الگوریتم‌ها
- [Expected Value of Information](../algorithms/099/MADAR-ALG-099-001.md)
- [Information Acquisition Action Selection](../algorithms/099/MADAR-ALG-099-002.md)
- [Sequential Information Acquisition](../algorithms/099/MADAR-ALG-099-003.md)
- [Marginal Information Gain](../algorithms/099/MADAR-ALG-099-004.md)
- [Bounded Information Acquisition](../algorithms/099/MADAR-ALG-099-005.md)
- [Experience-Guided Value Calibration](../algorithms/099/MADAR-ALG-099-006.md)
## توابع
- [resolve_information_state](../functions/099/MADAR-FN-099-001.md)
- [identify_information_gaps](../functions/099/MADAR-FN-099-002.md)
- [classify_gap_importance](../functions/099/MADAR-FN-099-003.md)
- [collect_acquisition_actions](../functions/099/MADAR-FN-099-004.md)
- [filter_eligible_actions](../functions/099/MADAR-FN-099-005.md)
- [estimate_action_success](../functions/099/MADAR-FN-099-006.md)
- [estimate_information_gain](../functions/099/MADAR-FN-099-007.md)
- [estimate_acquisition_cost](../functions/099/MADAR-FN-099-008.md)
- [calculate_information_value](../functions/099/MADAR-FN-099-009.md)
- [rank_acquisition_actions](../functions/099/MADAR-FN-099-010.md)
- [select_next_action](../functions/099/MADAR-FN-099-011.md)
- [update_information_state](../functions/099/MADAR-FN-099-012.md)
- [detect_repeated_acquisition](../functions/099/MADAR-FN-099-013.md)
- [evaluate_stopping_conditions](../functions/099/MADAR-FN-099-014.md)
- [validate_scientific_sufficiency](../functions/099/MADAR-FN-099-015.md)
- [calibrate_action_estimates](../functions/099/MADAR-FN-099-016.md)
- [record_acquisition_metrics](../functions/099/MADAR-FN-099-017.md)
- [register_acquisition_experience](../functions/099/MADAR-FN-099-018.md)
## قوانین
- [IVR-001](../rules/099/IVR-001.md): عملیات براساس نیاز علمی انتخاب شوند.
- [IVR-002](../rules/099/IVR-002.md): اطلاعات موجود بدون ضرورت مجدداً بازیابی نشوند.
- [IVR-003](../rules/099/IVR-003.md): ارزش اطلاعات براساس وضعیت فعلی محاسبه شود.
- [IVR-004](../rules/099/IVR-004.md): شواهد ضروری تابع امتیاز اقتصادی نباشند.
- [IVR-005](../rules/099/IVR-005.md): شرایط و استثناهای ضروری محافظت شوند.
- [IVR-006](../rules/099/IVR-006.md): گیت‌های علمی حذف نشوند.
- [IVR-007](../rules/099/IVR-007.md): گیت‌های امنیتی حذف نشوند.
- [IVR-008](../rules/099/IVR-008.md): هزینه عملیات اندازه‌گیری شود.
- [IVR-009](../rules/099/IVR-009.md): تخمین موفقیت براساس تجربه معتبر باشد.
- [IVR-010](../rules/099/IVR-010.md): عدم قطعیت تخمین ثبت شود.
- [IVR-011](../rules/099/IVR-011.md): عملیات تکراری غیرضروری شناسایی شوند.
- [IVR-012](../rules/099/IVR-012.md): جستجوی تکمیلی محدود باشد.
- [IVR-013](../rules/099/IVR-013.md): نبود شواهد معادل اثبات عدم وجود نباشد.
- [IVR-014](../rules/099/IVR-014.md): کمبود بودجه موجب اختراع دانش نشود.
- [IVR-015](../rules/099/IVR-015.md): عملیات مکمل و وابسته در نظر گرفته شوند.
- [IVR-016](../rules/099/IVR-016.md): مدل اصلی تنها در مسیر واجد صلاحیت فراخوانی شود.
- [IVR-017](../rules/099/IVR-017.md): صلاحیت دسترسی به اطلاعات حفظ شود.
- [IVR-018](../rules/099/IVR-018.md): موتور تصمیم‌گیری موازی ایجاد نشود.
- [IVR-019](../rules/099/IVR-019.md): دیتابیس مستقل غیرضروری ایجاد نشود.
- [IVR-020](../rules/099/IVR-020.md): چهار زبان رسمی مستقلاً ارزیابی شوند.
- [IVR-021](../rules/099/IVR-021.md): تجربه نامعتبر وارد آموزش نشود.
- [IVR-022](../rules/099/IVR-022.md): سیاست انتخاب عملیات نسخه‌دار باشد.
- [IVR-023](../rules/099/IVR-023.md): سربار تخمین از طریق Benchmark بررسی شود.
- [IVR-024](../rules/099/IVR-024.md): کیفیت علمی بر صرفه‌جویی مقدم باشد.
## اسناد
[ساختار](../project_structure/099/structure.md) | [قرارداد](../contracts/099/acquisition.md) | [ذخیره](../database/099/storage.md) | [تکنالوژی](../technologies/099/README.md) | [ویب‌سایت](../website/099/controls.md) | [آزمون](../testing/099/acceptance.md) | [مراحل](../implementation/099/stages.md)
Formula example R=80,p=.75,R_success=20,C=10, expected risk 35, net 35. Hypothetical 10000 requests,30% avoid 600ms,2ms overhead each: 1780s aggregate net, not latency. Complexity hash average O(1), scoring O(mg), best O(m), sort O(m log m), counters O(1), graph O(V+E); backend costs separate. Fast A&Q bypass if no acquisition decision.
Deputy L1 existing info,L2 missing,L3 importance,L4 route,L5 value,L6 stopping,L7 improved routes; 024/080 training,051/098 qualification.
Compatibility 014,016,019,020,021,022,024,033,038,042,044,051,056,057,059,062,077,080,082,083,086,087,089,091,093,094,095,096,097,098. Six directly reviewed 044/083/087/091/093/095; full audit pending. Priority very high; low-medium complexity; no measured benefit.
# MADAR-ARCH-092 — Adaptive Multi-Resource Scheduling & Workload Interference Control (AMRS)
تأییدشده؛ اولویت بسیار بالا؛ اجرا نشده. بازسازی ساختاریافته نه رونویسی لفظ‌به‌لفظ.
هدف: مدیریت تداخل CPU/GPU/RAM/VRAM/پهنای باند حافظه/SSD/شبکه. Existing Resource Governor → compatibility evaluation → execute/throttle/defer. Resource vector R(t)=(C,G,M,V,B,I,N), normalize against measured capacity; keep physical units. Directional interference matrix measured per hardware/model/batch; unknown combinations conservative.
## الگوریتم‌ها
- [ALG-092-001 — Multi-Resource Admission Evaluation](../algorithms/092/MADAR-ALG-092-001.md)
- [ALG-092-002 — Dominant Resource Fairness](../algorithms/092/MADAR-ALG-092-002.md)
- [ALG-092-003 — Empirical Workload Interference Estimation](../algorithms/092/MADAR-ALG-092-003.md)
- [ALG-092-004 — Adaptive Background Workload Throttling](../algorithms/092/MADAR-ALG-092-004.md)
- [ALG-092-005 — Compatible Workload Co-Scheduling](../algorithms/092/MADAR-ALG-092-005.md)
## توابع
- [load_resource_profile](../functions/092/MADAR-FN-092-001.md)
- [normalize_resource_demand](../functions/092/MADAR-FN-092-002.md)
- [evaluate_resource_capacity](../functions/092/MADAR-FN-092-003.md)
- [calculate_dominant_share](../functions/092/MADAR-FN-092-004.md)
- [load_interference_profile](../functions/092/MADAR-FN-092-005.md)
- [estimate_workload_interference](../functions/092/MADAR-FN-092-006.md)
- [evaluate_workload_compatibility](../functions/092/MADAR-FN-092-007.md)
- [select_compatible_workloads](../functions/092/MADAR-FN-092-008.md)
- [evaluate_latency_objectives](../functions/092/MADAR-FN-092-009.md)
- [adjust_background_budget](../functions/092/MADAR-FN-092-010.md)
- [apply_workload_throttle](../functions/092/MADAR-FN-092-011.md)
- [restore_background_capacity](../functions/092/MADAR-FN-092-012.md)
- [reserve_resource_lease](../functions/092/MADAR-FN-092-013.md)
- [record_resource_pressure](../functions/092/MADAR-FN-092-014.md)
- [update_interference_profile](../functions/092/MADAR-FN-092-015.md)
- [detect_scheduler_oscillation](../functions/092/MADAR-FN-092-016.md)
- [validate_scheduling_decision](../functions/092/MADAR-FN-092-017.md)
- [record_scheduling_metrics](../functions/092/MADAR-FN-092-018.md)
## قوانین
- [MRS-001](../rules/092/MRS-001.md): تمام منابع ضروری پیش از اجرا بررسی شوند.
- [MRS-002](../rules/092/MRS-002.md): ظرفیت آزاد تنها معیار پذیرش نباشد.
- [MRS-003](../rules/092/MRS-003.md): تداخل عملیات اندازه‌گیری شود.
- [MRS-004](../rules/092/MRS-004.md): پاسخگویی کاربران در برابر فعالیت فرعی محافظت شود.
- [MRS-005](../rules/092/MRS-005.md): اولویت‌های معماری 038 حفظ شوند.
- [MRS-006](../rules/092/MRS-006.md): تخصیص منابع عادلانه باشد.
- [MRS-007](../rules/092/MRS-007.md): عملیات فرعی به‌صورت تطبیقی تنظیم شوند.
- [MRS-008](../rules/092/MRS-008.md): توقف کامل عملیات آخرین راه عادی باشد.
- [MRS-009](../rules/092/MRS-009.md): رزرو منابع اتمیک باشد.
- [MRS-010](../rules/092/MRS-010.md): ظرفیت نامعلوم صفر فرض نشود.
- [MRS-011](../rules/092/MRS-011.md): کیفیت علمی برای افزایش سرعت کاهش نیابد.
- [MRS-012](../rules/092/MRS-012.md): Scheduler مستقل ایجاد نشود.
- [MRS-013](../rules/092/MRS-013.md): پروفایل‌ها با سخت‌افزار و نسخه مرتبط باشند.
- [MRS-014](../rules/092/MRS-014.md): نوسان مکرر تنظیمات جلوگیری شود.
- [MRS-015](../rules/092/MRS-015.md): تصمیمات تخصیص قابل نظارت باشند.
- [MRS-016](../rules/092/MRS-016.md): سربار نظارت محدود باشد.
- [MRS-017](../rules/092/MRS-017.md): تکنالوژی‌های وابسته به سخت‌افزار اختیاری باشند.
- [MRS-018](../rules/092/MRS-018.md): آموزش معاون دچار محرومیت دائمی نشود.
- [MRS-019](../rules/092/MRS-019.md): آزادسازی منابع تابع معماری 089 باشد.
- [MRS-020](../rules/092/MRS-020.md): الگوریتم جدید بدون Benchmark فعال نشود.
## اسناد
[ساختار](../project_structure/092/structure.md) | [قرارداد](../contracts/092/resources.md) | [تکنالوژی](../technologies/092/README.md) | [ویب‌سایت](../website/092/controls.md) | [آزمون](../testing/092/acceptance.md) | [مراحل](../implementation/092/stages.md)
## پیچیدگی
Capacity/DRF O(R), profile lookup average O(1), active interference O(A), N candidates O(N(R+A)), heap O(log N), AIMD O(1). Bound candidate count; in-memory profiles.
## معاون
Idle: more permitted training; low pressure concurrent; medium smaller batches/workers; high defer new jobs; critical checkpoint pause; resume safely. Prevent indefinite starvation subject to security/production capacity.
## کارایی
فرض base 200ms, interference 60%, mitigation 75%, overhead 2ms: 320→232ms, 27.5% theoretical reduction. Not benchmark. No new model/DB/scheduler; low-medium complexity; components A, combination D.
## سازگاری
013,015,024,027,029,030,034,038,043,050,059,062,064,066,069,071,075,078,086,089,090,091. 038 owns resources; 092 extends policy. Full audit pending.
اصل: هماهنگی منابع برای کمترین تداخل و حفظ کیفیت علمی.
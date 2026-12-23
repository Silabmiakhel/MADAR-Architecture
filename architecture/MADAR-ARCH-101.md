# MADAR-ARCH-101 — Adaptive Computational Precision & Scientific Error Control (ACPSEC)
Approved; implementation pending; structured reconstruction, not verbatim. Distinct from 065 model quantization. Model understands and extracts; Rust typed allowlisted execution; validate errors/dimensions; bind to 081.
CP0 Boolean,CP1 Integer,CP2 Rational,CP3 Decimal,CP4 Floating Point,CP5 Arbitrary Precision,CP6 Interval,CP7 restricted Symbolic; not ordinal precision.
MOP-001..016 Arithmetic,Rational,Decimal,Percentage,Ratio,Unit Conversion,Descriptive Statistics,Probability,Linear Algebra,Geometry,Date/Time,Numerical Integration,Numerical Differentiation,Root Finding,Restricted Symbolic,Interval. Each typed domain/budget/tests; advanced conditional.
## Algorithms
- [Adaptive Numerical Representation Selection](../algorithms/101/MADAR-ALG-101-001.md)
- [Dimensional Analysis & Unit Validation](../algorithms/101/MADAR-ALG-101-002.md)
- [Numerical Error Measurement](../algorithms/101/MADAR-ALG-101-003.md)
- [Scientific Error Propagation](../algorithms/101/MADAR-ALG-101-004.md)
- [Adaptive Numerical Stability](../algorithms/101/MADAR-ALG-101-005.md)
- [Numerical Conditioning & Precision Escalation](../algorithms/101/MADAR-ALG-101-006.md)
- [Deterministic Calculation Validation](../algorithms/101/MADAR-ALG-101-007.md)
## Formulas
- [Representation selection](../formulas/101/MADAR-FML-101-001.md)
- [Error constraint](../formulas/101/MADAR-FML-101-002.md)
- [Dimension vector](../formulas/101/MADAR-FML-101-003.md)
- [Addition/subtraction](../formulas/101/MADAR-FML-101-004.md)
- [Multiplication](../formulas/101/MADAR-FML-101-005.md)
- [Division](../formulas/101/MADAR-FML-101-006.md)
- [Absolute error](../formulas/101/MADAR-FML-101-007.md)
- [Relative error](../formulas/101/MADAR-FML-101-008.md)
- [Percentage error](../formulas/101/MADAR-FML-101-009.md)
- [First-order propagation](../formulas/101/MADAR-FML-101-010.md)
- [Covariance propagation](../formulas/101/MADAR-FML-101-011.md)
- [Kahan summation](../formulas/101/MADAR-FML-101-012.md)
- [Relative condition number](../formulas/101/MADAR-FML-101-013.md)
## Functions
- [resolve_calculation_intent](../functions/101/MADAR-FN-101-001.md)
- [resolve_formula_reference](../functions/101/MADAR-FN-101-002.md)
- [normalize_numeric_input](../functions/101/MADAR-FN-101-003.md)
- [resolve_numeric_type](../functions/101/MADAR-FN-101-004.md)
- [validate_formula_domain](../functions/101/MADAR-FN-101-005.md)
- [validate_dimensions](../functions/101/MADAR-FN-101-006.md)
- [convert_units](../functions/101/MADAR-FN-101-007.md)
- [resolve_precision_requirement](../functions/101/MADAR-FN-101-008.md)
- [select_numeric_algorithm](../functions/101/MADAR-FN-101-009.md)
- [execute_checked_operation](../functions/101/MADAR-FN-101-010.md)
- [detect_numeric_overflow](../functions/101/MADAR-FN-101-011.md)
- [validate_finite_result](../functions/101/MADAR-FN-101-012.md)
- [calculate_absolute_error](../functions/101/MADAR-FN-101-013.md)
- [calculate_relative_error](../functions/101/MADAR-FN-101-014.md)
- [propagate_uncertainty](../functions/101/MADAR-FN-101-015.md)
- [evaluate_numeric_stability](../functions/101/MADAR-FN-101-016.md)
- [escalate_numeric_precision](../functions/101/MADAR-FN-101-017.md)
- [validate_calculation_result](../functions/101/MADAR-FN-101-018.md)
- [generate_calculation_receipt](../functions/101/MADAR-FN-101-019.md)
- [bind_calculation_to_response](../functions/101/MADAR-FN-101-020.md)
- [record_calculation_metrics](../functions/101/MADAR-FN-101-021.md)
- [register_calculation_experience](../functions/101/MADAR-FN-101-022.md)
## Rules
- [CPR-001](../rules/101/CPR-001.md): عملیات قطعی به اجزای محاسباتی واجد صلاحیت منتقل شوند.
- [CPR-002](../rules/101/CPR-002.md): مدل مجاز به اجرای کد دلخواه نباشد.
- [CPR-003](../rules/101/CPR-003.md): نوع عدد براساس نیاز علمی انتخاب شود.
- [CPR-004](../rules/101/CPR-004.md): سرریز عددی بدون گزارش پذیرفته نشود.
- [CPR-005](../rules/101/CPR-005.md): تقسیم نامعتبر بر صفر رد شود.
- [CPR-006](../rules/101/CPR-006.md): NaN و Infinity نتیجه علمی معتبر تلقی نشوند.
- [CPR-007](../rules/101/CPR-007.md): سازگاری واحدها بررسی شود.
- [CPR-008](../rules/101/CPR-008.md): تبدیل واحدها تابع قواعد معتبر باشد.
- [CPR-009](../rules/101/CPR-009.md): فرمول علمی دارای منبع معتبر باشد.
- [CPR-010](../rules/101/CPR-010.md): دامنه اعتبار فرمول بررسی شود.
- [CPR-011](../rules/101/CPR-011.md): شرایط و استثناهای فرمول حفظ شوند.
- [CPR-012](../rules/101/CPR-012.md): نتیجه تقریبی به‌عنوان نتیجه دقیق معرفی نشود.
- [CPR-013](../rules/101/CPR-013.md): عدم قطعیت ورودی‌ها حفظ شود.
- [CPR-014](../rules/101/CPR-014.md): انتشار خطا در صورت ضرورت بررسی شود.
- [CPR-015](../rules/101/CPR-015.md): گردکردن تابع سیاست علمی مشخص باشد.
- [CPR-016](../rules/101/CPR-016.md): دقت بیشتر تنها هنگام ضرورت فعال شود.
- [CPR-017](../rules/101/CPR-017.md): محاسبات دارای بودجه منابع باشند.
- [CPR-018](../rules/101/CPR-018.md): نتیجه محاسباتی به فرمول و ورودی‌ها وابسته باشد.
- [CPR-019](../rules/101/CPR-019.md): نتیجه ناسازگار با Snapshot استفاده نشود.
- [CPR-020](../rules/101/CPR-020.md): محاسبات مالی دارای سیاست اعشاری مشخص باشند.
- [CPR-021](../rules/101/CPR-021.md): اطلاعات دقیق بدون ضرورت به Float تبدیل نشوند.
- [CPR-022](../rules/101/CPR-022.md): اعتبار محاسبه جایگزین اعتبار علمی پاسخ نشود.
- [CPR-023](../rules/101/CPR-023.md): موتور محاسباتی تکراری ایجاد نشود.
- [CPR-024](../rules/101/CPR-024.md): دیتابیس مستقل غیرضروری ایجاد نشود.
- [CPR-025](../rules/101/CPR-025.md): تجربه نامعتبر وارد آموزش نشود.
- [CPR-026](../rules/101/CPR-026.md): چهار زبان رسمی ارزیابی شوند.
- [CPR-027](../rules/101/CPR-027.md): عملیات قابل نظارت و نسخه‌دار باشند.
- [CPR-028](../rules/101/CPR-028.md): الگوریتم‌ها قبل از فعال‌سازی آزمایش شوند.
- [CPR-029](../rules/101/CPR-029.md): خطای نامعلوم معادل صفر نباشد.
- [CPR-030](../rules/101/CPR-030.md): صحت علمی بر کاهش هزینه مقدم باشد.
## Documents
[Structure](../project_structure/101/structure.md) | [Contracts](../contracts/101/calculation.md) | [Storage](../database/101/storage.md) | [Technology](../technologies/101/README.md) | [Website](../website/101/controls.md) | [Tests](../testing/101/acceptance.md) | [Implementation](../implementation/101/stages.md)
Deputy curriculum L1 intent,L2 variables/units,L3 formula,L4 domain,L5 method,L6 error/uncertainty,L7 scientific integration,L8 optimization. Lab invalid units/missing inputs/wrong formulas; deterministic evaluation.
Response example 12m×8m=96m² exact relative to assumed inputs, measurement uncertainty unknown. 090 controls detail.
Hypothetical cost 200 tokens/40 tok/s=5s vs 500ms extraction+5ms Rust=505ms,89.9% reduction in assumed segment only, not measured. Complexity fixed integer/dimensions/error O(1), n fixed operations O(n), matrix classical O(n³), bigint bit-dependent, symbolic expression-dependent. Limit expression size, operations, bits, precision, iterations.
Compatibility 018,019,021,022,024,027,030,038,042,049,051,055,056,057,061,062,064,065,073,074,080,081,082,084,086,090,093,096,097,098,099,100. Reviewed 018/065/081/096/100; 030 missing. No new model, service or DB. Low-medium initial complexity; high priority; benchmark pending.
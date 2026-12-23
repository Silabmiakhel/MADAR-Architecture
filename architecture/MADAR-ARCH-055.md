# MADAR-ARCH-055 — Intelligence Knowledge-to-Skill Consolidation (IKSC)
تأییدشده؛ حیاتی؛ Level B/D.
## هدف و جریان
Experience Memory → Pattern Discovery → Experience Consolidation → Skill Extraction → Skill Compilation → Independent Validation → Executable Skill. حفظ تجربیات و منشأ. Raw Experience → Experience Patterns → Abstract Procedures → Compiled Skills → Composite Capabilities.
## نمونه Skill DNA
SKL-000125 Scientific Comparison، experience_count 3000 از 10000 سوال، procedure: identify_views, retrieve_evidence, extract_conditions, compare_arguments, identify_disagreements, generate_response, validate_sources؛ status qualified؛ source_traceability true. روش نه نتیجه؛ شواهد تازه برای هر مسئله.
زمان فرضی master 8000ms، deputy با تجربه 3000ms، مهارت 800ms، Rust قطعی 50ms؛ نه benchmark.
## الگوریتم و توابع پیشنهادی
ALG-055-001: گروه‌بندی تجربه معتبر → کشف توالی پرتکرار → استخراج روش و شرایط → DSL محدود → اعتبارسنجی نوع/عملیات/منابع → آزمون مستقل → ثبت صلاحیت و lineage → اندازه‌گیری صرفه‌جویی. group_experiences, mine_patterns, abstract_procedure, compile_skill, validate_skill, register_skill. مدل فقط پیشنهاد؛ اجرای آزاد کد ممنوع.
## تکنالوژی
Program Synthesis، Library Learning، Procedural Memory، Pattern Mining، Frequent Sequence Mining، Skill Compilation، Symbolic Abstraction، Domain-Specific Language، Minimum Description Length، E-Graph، Equality Saturation، Knowledge Consolidation.
## منابع ارسالی
DreamCoder PLDI 2021 https://dspace.mit.edu/entities/publication/86d768ab-558f-4fb1-b92e-9288de643ccb
https://people.csail.mit.edu/asolar/papers/EllisWNSMHCST21.pdf
Royal Society 2023 https://pubmed.ncbi.nlm.nih.gov/37271169/
پشتوانه کتابخانه مهارت، نه اثبات فقه؛ بررسی زنده نشده.
## ویب‌سایت
Model Resources → Deputy Intelligence Center → Consolidation. نمونه فرضی experiences 845200، patterns 24800، compiled 1248، qualified 1186، pending 62، tasks 18. Scientific Comparison 3000 qualified، Context Understanding 1850 qualified، Evidence Extraction 4200 qualified، Argument Analysis 1250 testing. منشأ، ساختار، نسخه، استفاده، صرفه‌جویی، محدودیت، آزمون.
## ساختار
rust_core/crates/intelligence/madar-skills/src/{consolidation,pattern_mining,abstraction,compilation,skill_validation}/
rust_core/crates/learning/madar-learning/src/library_learning/
intelligence/skills/
configuration/consolidation/
tests/skill_consolidation/
docs/architecture/MADAR-ARCH-055.md
## سازگاری
018 اجرای روش، 055 کشف روش؛ 021 اعتبار، 024 تجربه، 025 inheritance، 030 Rust، 051 صلاحیت، 052 تعمیم، 053 حفظ اصل، 054 اولویت، MEM/GOV-001. کتابخانه مشترک.
## مراحل
1 گروه‌بندی کم، 2 الگو متوسط، 3 روش متوسط، 4 DSL متوسط، 5 library learning بالا، 6 بهینه‌سازی بالا. چهار مرحله اول مقدم. آزمون حفظ منشأ، محدودیت DSL، صحت و سرعت. مدار کارخانه تبدیل تجربه به هوشمندی اجرایی؛ بدون کود اجرایی.
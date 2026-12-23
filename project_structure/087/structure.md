# ساختار پیشنهادی ARCH-087
بدون موتور، مدل، دیتابیس یا سرویس جدید. توسعه clarification موجود ARCH-045.
```text
MADAR/
  rust_core/crates/foundation/madar-contracts/src/types/request_requirements.rs
  rust_core/crates/intelligence/madar-dialogue/src/clarification/
    mod.rs
    conditions.rs
    ambiguity.rs
    materiality.rs
    information_value.rs
    resolution.rs
  rust_core/crates/intelligence/madar-evaluation/src/dialogue_evaluation/
  configuration/dialogue_policies/clarification.toml
  tests/ambiguity_resolution/{conditions,materiality,clarification,multilingual}.rs
  docs/architecture/MADAR-ARCH-087.md
  docs/algorithms/MADAR-ALG-087-001.md
```
اینها مسیرهای هدف هستند، نه فایل اجرایی ایجادشده.
[معماری](../../architecture/MADAR-ARCH-087.md) | [الگوریتم](../../algorithms/087/MADAR-ALG-087-001.md)

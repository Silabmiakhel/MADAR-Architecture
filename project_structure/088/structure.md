# ساختار هدف 088
rust_core/crates/foundation/madar-contracts/src/types/delivery.rs
rust_core/crates/orchestration/madar-scheduler/src/{idempotency,retry}/
rust_core/crates/communication/madar-delivery/src/{inbox.rs,outbox.rs,dispatcher.rs,reconciliation.rs,adapters/{telegram.rs,web.rs,api.rs}}
rust_core/crates/persistence/madar-storage/src/delivery/
configuration/delivery_policies/delivery.toml
tests/reliable_delivery/
ماژول یا crate در communication، نه سرویس مستقل. مسیرها پیشنهادی؛ فایل اجرایی ایجاد نشده.
[معماری](../../architecture/MADAR-ARCH-088.md)
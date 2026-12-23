# MADAR-ARCH-028 — Intelligence Governance & Observability Architecture
Status: Approved (owner instruction)
Priority: Critical

## مبنا (بازسازی ساختاریافته، نه متن کامل اصلی)
حیاتی: خودمختاری وظایف نه استقلال از انسان. Control Center نمونه فرضی 1284 کاربران، G04،78.4% autonomy،12480 skills،240ms،36 approvals؛ CPU34 RAM58 GPU72 VRAM81. نظارت Core/Deputy/KB/Atlas/MEM/A&Q/FK/Learning/Reward/Academy/Evolution/Security/Performance/Audit. Activity Stream رویداد واقعی، منابع، مسیر، تصمیم و اعتبارسنجی نه افکار داخلی. کنترل شروع/توقف/ادامه/لغو آموزش، اولویت سازماندهی، پاداش، تایید مهارت/نسل، منابع، idle، نسخه/rollback، بات، اضطرار. L0 manual، L1 observation، L2 assisted (پیشنهاد آغاز)، L3 controlled، L4 advanced؛ همه تحت علم/امنیت/تایید جانشینی. تاریخچه کیفیت/استقلال/پوشش و تاییدکننده. Sidebar تاریخی هفت بخش Message, Model Rules, Model Resources, User Messages & Replies, Bot Panel, Security, Settings؛ تب‌های مرتبط، بدون تغییر مستقل ساختار جاری. Django UI، Rust اجرای صلاحیت. پنج اصل: سند، اعتبارسنجی آموزش، ثبت فعالیت، تایید ارتقا، خودمختاری محدود.
## تکنالوژی‌های پیشنهادی
Tracing, OpenTelemetry, Prometheus, SSE/WebSocket, PostgreSQL, append-only audit, model registry, RBAC, Django, Rust Control API
## توابع پیشنهادی (امضا و پیاده‌سازی TBD)
MADAR-FN-028-001: emit_activity
MADAR-FN-028-002: authorize_control
MADAR-FN-028-003: set_autonomy_level
MADAR-FN-028-004: pause_task
MADAR-FN-028-005: resume_task
MADAR-FN-028-006: cancel_task
MADAR-FN-028-007: enforce_resource_limits
MADAR-FN-028-008: approve_release
MADAR-FN-028-009: emergency_stop
MADAR-FN-028-010: audit_action
## ساختار پیشنهادی
rust_core/crates/governance/madar-control/; observability/madar-telemetry/
## کنترل ویب‌سایت
Settings → Intelligence Center, Autonomy Control, Resource Governance, Emergency Control؛ Security → Audit Log, Approval Center
## وابستگی‌ها
ARCH-021, ARCH-024, ARCH-025, ARCH-026, ARCH-027
## پیاده‌سازی و آزمون
قرارداد typed و نسخه‌دار، اجرای محدود، آزمون مستقل مثبت/منفی/regression، benchmark کیفیت و P95 و منابع، بررسی امنیت و EKG، تایید و rollback. جزئیات و آستانه‌ها نیازمند طراحی و آزمون هستند. هیچ کد اجرایی ساخته نشده است.

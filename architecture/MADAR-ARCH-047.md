# MADAR-ARCH-047 — User Management & Access Governance (UMAG)
وضعیت: تأییدشده. معماری 046 v0.2 نیز تأییدشده.
## Sidebar (۸ گزینه)
Message | Model Rules | Model Resources | Users | User Messages & Replies | Bot Panel | Security | Settings
## Users
User List, Groups, Access, Devices, Sessions, Usage, Blocked.
نمونه فرضی: Total Users 12,480; Active 8,240; Online 1,285; Blocked 42.
User List filters: All, Active, Limited, Blocked. Profile action.
| Name | ID | Channel | Questions | Status |
|---|---|---|---|---|
| Ahmad | 10001 | Telegram | 248 | Active |
| Mahmood | 10002 | Web | 120 | Active |
| Hamid | 10003 | Mini App | 86 | Active |
| Abdullah | 10004 | Telegram | 420 | Limited |
| Omar | 10005 | Android | 62 | Blocked |
## User DNA
User ID (یکتا), Username, Channel, Registration Date, Last Activity, Account Status, Access Level, User Group, Total Questions, Total Responses, Token Usage, Connected Devices, Memory Mode, Resource Limits, Language Preference, Privacy Settings.
## User Access & Resource Policy
ادمین برای کاربر یا گروه سیاست مستقل تعیین کند: Telegram Access, Web Access, Mini App Access, Advanced Thinking, Client-Side Memory, Cross-Device Sync (On/Off). نمونه محدودیت: 10 سوال/دقیقه، 200 سوال/روز، 2 درخواست همزمان. Resource Governor موجود اجرا کند؛ اعتبارسنجی علمی حذف نشود.
## تکنالوژی‌ها
Identity Management (هویت)، RBAC (نقش)، ABAC (ویژگی و شرایط)، Rate Limiting (نرخ)، Token Bucket (کنترل نرخ)، Session Management (نشست)، Device Management (دستگاه ثبت‌شده)، Usage Metering (مصرف)، Account Lifecycle (چرخه حساب)، Audit Logging (تغییر مدیریتی)، Data Isolation (جداسازی). همه در Technology Management.
## منابع ارسالی
https://docs.djangoproject.com/en/5.2/topics/auth/
https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
https://csrc.nist.gov/projects/role-based-access-control
https://core.telegram.org/bots/api
بررسی زنده انجام نشده.
## ساختار
```
MADAR/
  django_admin/apps/users/
    views/
    forms/
    templates/
    services/
  rust_core/crates/security/madar-access/src/
    identity/
    permissions/
    user_groups/
    sessions/
    devices/
    quotas/
    account_status/
  configuration/user_policies/
  tests/users/
  docs/architecture/MADAR-ARCH-047.md
```
## سازگاری و مرز
Rust-first اجرای صلاحیت؛ ARCH-028 نظارت؛ 031 ساختار؛ 038 منابع؛ 040 دستگاه مجاز؛ 046 حافظه محلی؛ RULE-TECH-001 کنترل. Users حساب، User Messages & Replies سوال و پاسخ، Security سیاست عمومی. رمز و توکن محرمانه و حافظه صرفاً محلی در پنل نمایش داده نشوند. بات تلگرام تمام مشخصات دستگاه را دریافت نمی‌کند.
## قرارداد مهندسی پیشنهادی
ALG-047-001: احراز هویت → وضعیت حساب → نقش و ویژگی → سیاست کانال → سهمیه اتمیک Governor → اجازه یا رد → ثبت مصرف و ممیزی. توابع پیشنهادی resolve_identity, authorize_access, resolve_user_policy, reserve_quota, revoke_session, meter_usage. آزمون جداسازی، ابطال نشست، همزمانی سهمیه، عدم نمایش اسرار. بدون کود اجرایی.
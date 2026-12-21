---
title: Network Labs
tags: [network, lab, practice]
---
<div dir="rtl">

# آزمایشگاه‌های شبکه

تمرین‌ها را در شبکه شخصی، ماشین مجازی یا محیطی که مجوز داری انجام بده.

## Lab 1 — شناسایی تنظیمات شبکه
**ویندوز:** `ipconfig /all`

مواردی که ثبت می‌کنی:
- IPv4:
- Subnet Mask:
- Default Gateway:
- DNS Servers:

## Lab 2 — بررسی ارتباط
1. `ping 127.0.0.1`
2. آدرس Gateway را ping کن.
3. `ping 1.1.1.1`
4. `ping example.com`

برای هر مرحله بنویس چه چیزی را آزمایش می‌کنی و اگر شکست خورد، چه علت‌هایی ممکن است داشته باشد.

## Lab 3 — بررسی DNS
`nslookup example.com`

سرور DNS پاسخ‌دهنده و آدرس‌های برگشتی را یادداشت کن.

## Lab 4 — بررسی پورت
در PowerShell:
`Test-NetConnection example.com -Port 443`

مفهوم `TcpTestSucceeded` را توضیح بده.

## Lab 5 — مدل OSI
برای باز کردن یک وب‌سایت، نمونه‌ای از نقش لایه‌های OSI را از لایه فیزیکی تا کاربردی توضیح بده.
</div>

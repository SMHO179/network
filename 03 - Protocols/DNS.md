---
title: DNS
tags: [network, protocol]
---
<div dir="rtl">

# DNS

**Domain Name System** نام دامنه‌هایی مثل `example.com` را به اطلاعاتی مانند آدرس IP تبدیل می‌کند.

## روند ساده
![dns-flow.svg](../Assets/Images/dns-flow.svg)

1. دستگاه ابتدا ممکن است cache محلی را بررسی کند.
2. پرس‌وجو به DNS resolver ارسال می‌شود.
3. Resolver در صورت نیاز سراغ سرورهای DNS دیگر می‌رود.
4. پاسخ برمی‌گردد و برای مدتی cache می‌شود.

## رکوردهای رایج
- `A`: نام به IPv4
- `AAAA`: نام به IPv6
- `CNAME`: نام مستعار
- `MX`: سرور دریافت ایمیل
- `TXT`: متن، معمولاً برای تأیید مالکیت یا سیاست‌های ایمیل
- `NS`: سرورهای نام دامنه
- `PTR`: جست‌وجوی معکوس

## تمرین
`nslookup example.com` را اجرا کن و آدرس‌های برگشتی را بررسی کن.
</div>

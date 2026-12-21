---
title: TCP
tags: [network, protocol, transport]
---
<div dir="rtl">

# TCP

**Transmission Control Protocol** پروتکلی در لایه انتقال است که ارتباط قابل‌اعتماد و ترتیبی بین برنامه‌ها فراهم می‌کند.

ویژگی‌ها:
- برقراری اتصال پیش از تبادل داده
- شماره‌گذاری و مرتب‌سازی داده‌ها
- تأیید دریافت و ارسال مجدد داده‌های ازدست‌رفته
- کنترل جریان و کنترل ازدحام

## Three-way handshake
![tcp-handshake.svg](../Assets/Images/tcp-handshake.svg)

سه مرحله مفهومی:
1. Client پیام SYN می‌فرستد.
2. Server با SYN-ACK پاسخ می‌دهد.
3. Client پیام ACK می‌فرستد.

## کاربردها
وب (HTTP/HTTPS)، SSH و انتقال فایل می‌توانند از TCP استفاده کنند.
</div>

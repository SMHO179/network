---
title: Network Tools
tags: [network, tools, troubleshooting]
---
<div dir="rtl">

# ابزارهای شبکه

## Windows
- `ipconfig /all` — جزئیات کارت‌های شبکه
- `ping 1.1.1.1` — تست دسترسی IP
- `nslookup example.com` — بررسی DNS
- `tracert example.com` — مسیر شبکه
- `Test-NetConnection example.com -Port 443` — تست اتصال TCP به پورت
- `netstat -ano` — اتصالات و پورت‌ها

## Linux
- `ip addr`, `ip route`
- `ping`, `dig`, `ss`
- `curl -I`
- `tcpdump` — مشاهده بسته‌ها (نیازمند مجوز مناسب)
- Wireshark — تحلیل گرافیکی ترافیک

## روش عیب‌یابی
1. اتصال فیزیکی یا Wi‑Fi را بررسی کن.
2. IP و Gateway را بررسی کن.
3. ارتباط با Gateway را تست کن.
4. یک IP عمومی را تست کن.
5. سپس DNS را بررسی کن.
6. در پایان سرویس و پورت مقصد را بررسی کن.

فقط شبکه‌ها و دستگاه‌هایی را بررسی کن که مالک آن‌ها هستی یا اجازه آزمایششان را داری.
</div>

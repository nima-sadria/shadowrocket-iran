# Shadowrocket Iran Rules

قوانین آماده برای Shadowrocket با تمرکز بر سرویس‌ها و دامنه‌های ایرانی.

این پروژه از فایل‌های متنی Shadowrocket تولید می‌کند و از فرمت‌های باینری `geoip.dat` و `geosite.dat` پروژه‌های v2ray استفاده نمی‌کند.

## خروجی‌ها

- `rules/iran-direct.list`: دامنه‌ها و شبکه‌هایی که باید مستقیم باز شوند.
- `rules/iran-proxy.list`: سرویس‌هایی که معمولاً از داخل ایران نیاز به پروکسی دارند.
- `rules/iran-ads-reject.list`: تبلیغات و trackerهای فارسی برای مسدودسازی.
- `configs/example.conf`: نمونه کانفیگ قابل وارد کردن در Shadowrocket.

## لینک مستقیم کانفیگ

برای افزودن مستقیم به Shadowrocket این لینک را وارد کنید:

`https://raw.githubusercontent.com/nima-sadria/shadowrocket-iran/main/shadowIR.conf`

## استفاده

در Shadowrocket، `shadowIR.conf` را به‌عنوان کانفیگ remote اضافه کنید. نام سیاست‌های `DIRECT`، `PROXY` و `REJECT` باید با نام‌های موجود در کانفیگ شما هماهنگ باشد.

قوانین منتشرشده پس از اولین انتشار مخزن از این الگو قابل استفاده‌اند:

```ini
RULE-SET,https://raw.githubusercontent.com/nima-sadria/shadowrocket-iran/main/rules/iran-direct.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nima-sadria/shadowrocket-iran/main/rules/iran-proxy.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nima-sadria/shadowrocket-iran/main/rules/iran-ads-reject.list,REJECT
```

## منابع

منابع در `sources/sources.json` ثبت شده‌اند. اسکریپت `scripts/build.py` آن‌ها را دریافت، پاک‌سازی و به فرمت Shadowrocket تبدیل می‌کند.

## مجوز

کد و قالب‌های این پروژه با MIT منتشر می‌شوند. هر منبع upstream مجوز و شرایط خودش را دارد؛ فهرست آن‌ها در `NOTICE.md` آمده است.

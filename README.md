# CODM CODE HUB — نسخه آماده انتشار

این بسته یک سایت استاتیک آماده انتشار در GitHub Pages دارد.

## انتشار رایگان در GitHub Pages
1. در GitHub یک repository جدید و Public بساز (مثلاً `codm-code-hub`).
2. فایل‌های این بسته را داخل repository آپلود کن.
3. از Settings → Pages گزینه Deploy from a branch را انتخاب و branch `main` و پوشه `/ (root)` را تنظیم کن.
4. چند دقیقه بعد آدرس سایت در بخش Pages نمایش داده می‌شود.

## افزودن کد
فایل `data/codes.json` را ویرایش کن و کد را با ساختار زیر اضافه کن:
```json
[
  {
    "code": "CODEHERE",
    "reward": "Reward (if verified)",
    "status": "pending",
    "publishedAt": "2026-11-27",
    "region": "Global",
    "source": "https://official-source.example",
    "notes": "Needs redemption verification"
  }
]
```
- `status`: `active`, `pending`, یا `expired`
- کد را تنها با منبع قابل اتکا ثبت کنید؛ `active` به معنی تضمین موفقیت روی همه حساب‌ها نیست.
- فعلاً در بسته هیچ کد نمونه‌ای درج نشده است.

## توجه به خودکارسازی
سایت برای نمایش خودکار داده از JSON آماده است؛ اما کشف، تأیید و انتشار خودکار کدها هنوز متصل نشده. برای اتوماسیون واقعی باید منبع‌های قابل اعتماد (مثلاً RSS/APIهای رسمی/ناشران معتبر) تعریف و یک workflow زمان‌بندی‌شده برای جمع‌آوری، اعتبارسنجی و به‌روزرسانی داده اضافه شود. بدون منابع معتبر، اتوماتیک‌کردن استخراج ممکن است کد جعلی یا منقضی منتشر کند.

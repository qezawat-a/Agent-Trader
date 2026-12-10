# Agent Trader — دستیار هوشمند معاملات بیت‌یونیکس

[English README](README.md) · [نسخه‌ها و APKها](https://github.com/qezawat-a/Agent-Trader/releases) · [گزارش مشکل](https://github.com/qezawat-a/Agent-Trader/issues)

**Agent Trader** یک اپلیکیشن اندرویدی مبتنی بر Kotlin و Jetpack Compose است که یک مدل زبانی را به موتور معاملات Futures صرافی Bitunix متصل می‌کند. حالت پیش‌فرض **PAPER** است و معاملات واقعی فقط با کلیدهای API و فعال‌سازی صریح حالت **LIVE** امکان‌پذیر است.

> این پروژه ابزار آزمایشی و فنی است، نه توصیه مالی. معاملات اهرمی می‌تواند باعث از دست رفتن سریع سرمایه شود.

## چه کاری انجام می‌دهد؟

- گفت‌وگوی فارسی و انگلیسی با عامل معاملاتی
- خواندن موجودی، پوزیشن‌ها، سفارش‌ها، Funding، سیگنال‌ها و وضعیت TP/SL از داده واقعی صرافی
- ۳۷ استراتژی در گروه‌های روند، بازگشت، شکست، ریسک و مومنتوم
- اجماع چند تایم‌فریمی و نمایش دلیل رد شدن هر سیگنال
- Breakeven و Trailing Stop با قانون «استاپ فقط می‌تواند بهتر شود»
- پشتیبانی از Position TP/SL و Partial TP/SL
- کنترل ریسک، اندازه پوزیشن، حداکثر پوزیشن‌ها و فاصله بین ورودها
- اتصال REST امضاشده و WebSocket عمومی/خصوصی رسمی Bitunix
- نوتیفیکیشن برای باز و بسته شدن پوزیشن، تغییر استاپ، سفارش‌ها و گزارش دوره‌ای
- ابزارهای تشخیص و تعمیر امن برای مشکلات مدل، فید و حلقه معاملات

## نمای برنامه

![صفحه کنترل](docs/screenshots/control-paper.jpg)

![صفحه سیگنال‌ها](docs/screenshots/signals.jpg)

مقادیر تصاویر نمونه مربوط به حالت PAPER هستند و توصیه معاملاتی محسوب نمی‌شوند.

## چهار بخش اصلی برنامه

| بخش | کاربرد |
|---|---|
| **Chat** | پرسش طبیعی، فرمان‌ها و پاسخ بر اساس داده واقعی؛ نه حدس مدل |
| **Trade** | ورود دستی، مشاهده پوزیشن‌ها، سفارش‌ها، TP/SL و قیمت لیکوئیدیشن |
| **Signals** | مشاهده رأی استراتژی‌ها، اعتماد، تایم‌فریم‌ها و گیت‌های معاملاتی |
| **Control** | کنترل موتور، معاملات، اسکن، گزارش، ریسک، Breakeven و Trailing |
| **Settings** | مدل زبانی، Provider، کلیدهای Bitunix و حالت PAPER/LIVE |

## شروع سریع

1. از بخش [Releases](https://github.com/qezawat-a/Agent-Trader/releases) فایل مناسب را دریافت کنید.
2. در Settings، آدرس Provider، کلید مدل و نام مدل را وارد کنید.
3. ابتدا در حالت PAPER با فرمان‌های `status`، `balance`، `positions` و `signals` برنامه را بررسی کنید.
4. برای معاملات Bitunix، کلید API و Secret را فقط در تنظیمات خصوصی برنامه وارد کنید.
5. حالت LIVE را فقط پس از آزمایش کامل فعال کنید.

کلیدها در چت نمایش داده نمی‌شوند و در لاگ برنامه ثبت نمی‌شوند. حالت LIVE بدون کلیدهای معتبر فعال نمی‌شود و ابزارهایی که پول، ریسک یا چرخه معاملات را تغییر می‌دهند نیازمند تأیید کاربر هستند.

## فرمان‌های مهم

```text
status
balance
positions
orders
signals
funding
tiers
tpsl
scan once
set universe BTCUSDT,ETHUSDT
set leverage 10
set risk 5
set sl 1
set breakeven 25
set trail trigger 40
set trail distance 25
fire breakeven BTCUSDT
fire trailing BTCUSDT
close position BTCUSDT
```

فرمان‌های Slash برای قابلیت‌های عامل:

```text
/models
/check_ai
/diagnose
/repair
/code_review
/bug_fix
/verify
/backup
/restore
```

## ایمنی معاملات

- PAPER حالت پیش‌فرض است.
- LIVE فقط با کلیدهای Bitunix و سوییچ صریح فعال می‌شود.
- موجودی LIVE از صرافی خوانده می‌شود و با موجودی PAPER قاطی نمی‌شود.
- هر عملیات حساس دارای سیاست دسترسی و تأیید کاربر است.
- استاپ‌ها فقط در جهت کاهش ریسک حرکت می‌کنند.
- اهرم با جدول ریسک و Tier زنده هر نماد بررسی می‌شود.
- اندازه سفارش کمتر از حداقل مجاز صرافی به‌صورت مخفیانه بزرگ نمی‌شود.
- تغییر استاپ LIVE تنها بعد از تأیید مجدد از صرافی گزارش می‌شود.
- هیچ کلید API یا Secret در README، چت یا لاگ چاپ نمی‌شود.

## API رسمی Bitunix

مسیرها، پارامترها، enumها، امضای درخواست، محدودیت نرخ، TP/SL، جدول Tier و کانال‌های WebSocket بر اساس مستندات رسمی Bitunix بررسی شده‌اند. چند نکته مهم:

- امضای REST و WebSocket یکسان نیست.
- timestamp در REST میلی‌ثانیه و در login/ping وب‌سوکت ثانیه است.
- Position TP/SL و Partial TP/SL دو API متفاوت هستند.
- Trailing Stop در موتور برنامه مدیریت می‌شود و نباید پارامتر ساختگی به endpoint نسبت داده شود.
- قیمت MARK و قوانین لیکوئیدیشن از وضعیت و جدول واقعی صرافی استفاده می‌شوند.

## توسعه و تست

این پروژه Gradle Wrapper ندارد. CI از Gradle `8.14.3` و JDK `17` استفاده می‌کند:

```bash
gradle :app:testDebugUnitTest
gradle :app:lintDebug
gradle :app:assembleDebug
```

منبع اصلی در `app/src/main` است و `src/main` آینه byte-for-byte آن برای CodeAssist است. پس از هر تغییر:

```bash
rsync -a --delete app/src/main/ src/main/
rsync -a --delete app/src/test/ src/test/
diff -rq app/src/main src/main
diff -rq app/src/test src/test
```

## ساخت و انتشار

Workflow انتشار با tagهایی مانند `v1.0.0` اجرا می‌شود و موارد زیر را می‌سازد:

- `Agent-Trader-debug.apk`
- `Agent-Trader-release.apk` در صورت تنظیم secrets امضا
- `Agent-Trader-release.aab` در صورت تنظیم secrets امضا
- `SHA256SUMS.txt`

برای امضای Release این secrets لازم هستند:

```text
KEYSTORE_BASE64
KEYSTORE_PASSWORD
KEY_ALIAS
KEY_PASSWORD
```

این پروژه اپلیکیشن Android است؛ بسته npm جایگزین APK نیست. اگر بعداً ابزارهای JavaScript یا یک gateway برای عامل ساخته شود، می‌توان آن را به‌عنوان پکیج جداگانه منتشر کرد.

## مجوز و مسئولیت

قبل از معامله واقعی، endpointها، دسترسی کلید API، حجم سفارش و تنظیمات ریسک را خودتان بررسی کنید. استفاده از این نرم‌افزار با مسئولیت کاربر است.

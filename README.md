# مستندات API مسدودکنندهٔ پیامک تبلیغاتی

مستندات رسمی API سرویس **Ad Blocker**. این مخزن فقط مستندات را نگه می‌دارد و شامل کد بک‌اند یا اطلاعات محرمانه نیست.

- [مشخصات OpenAPI 3.1](openapi.yaml)
- آدرس محلی API: `http://localhost:8080`
- فرمت بدنه و پاسخ‌ها: JSON با UTF-8
- زمان‌ها: RFC 3339 / UTC

## احراز هویت

مسیرهای مدیریتی به هدر زیر نیاز دارند:

```http
Authorization: Bearer <ADMIN_API_KEY>
```

کلید را در مخزن، اپلیکیشن موبایل یا کد سمت مرورگر قرار ندهید. برای محیط عملیاتی از HTTPS استفاده کنید.

## فهرست مسیرها

| متد | مسیر | نیازمند کلید ادمین | توضیح |
| --- | --- | :---: | --- |
| `GET` | `/healthz` | خیر | بررسی سلامت سرویس و اتصال دیتابیس |
| `GET` | `/v1/blocklist` | خیر | دریافت فرستنده‌های مسدود |
| `GET` | `/v1/rules` | خیر | دریافت قواعد مسدود و محافظت‌شده برای کلاینت |
| `POST` | `/v1/reports` | خیر | ثبت گزارش یک فرستنده |
| `GET` | `/v1/admin/summary` | بله | شمارنده‌های مدیریتی |
| `GET` | `/v1/admin/reports` | بله | دریافت حداکثر ۵۰۰ گزارش اخیر |
| `PATCH` | `/v1/admin/reports/{id}` | بله | تغییر وضعیت گزارش |
| `GET` | `/v1/admin/audit` | بله | دریافت حداکثر ۵۰۰ رویداد ممیزی |
| `GET` | `/v1/admin/settings` | بله | خواندن تنظیمات ذخیره‌شده |
| `PUT` | `/v1/admin/settings` | بله | ذخیرهٔ تنظیمات |
| `POST` | `/v1/admin/blocklist` | بله | افزودن یا به‌روزرسانی فرستندهٔ مسدود |
| `DELETE` | `/v1/admin/blocklist/{sender}` | بله | حذف فرستنده از فهرست مسدود |
| `POST` | `/v1/admin/protected-senders` | بله | افزودن یا به‌روزرسانی فرستندهٔ محافظت‌شده |
| `DELETE` | `/v1/admin/protected-senders/{sender}` | بله | حذف فرستنده از فهرست محافظت‌شده |

## مدل‌های داده

### فرستنده

```json
{
  "address": "AD-SENDER",
  "reason": "Unwanted advertising",
  "created_at": "2026-01-15T10:30:00Z"
}
```

### ورودی فرستنده

برای ثبت گزارش، مسدودسازی و محافظت از فرستنده استفاده می‌شود. `sender` الزامی و حداکثر ۶۴ بایت است. `reason` اختیاری و حداکثر ۵۰۰ بایت است. هر دو مقدار در سمت سرور trim می‌شوند.

```json
{
  "sender": "AD-SENDER",
  "reason": "Unwanted advertising"
}
```

### خطا

```json
{
  "error": "invalid sender or reason"
}
```

## مسیرهای عمومی

### سلامت سرویس

```http
GET /healthz
```

نمونهٔ پاسخ `200 OK`:

```json
{
  "status": "ok"
}
```

اگر دیتابیس در دسترس نباشد، پاسخ `503 Service Unavailable` است:

```json
{
  "status": "database unavailable"
}
```

### دریافت فهرست مسدود

```http
GET /v1/blocklist
```

پاسخ شامل فرستنده‌های مسدود است. فرستنده‌ای که در فهرست محافظت‌شده باشد از این فهرست کنار گذاشته می‌شود.

```json
{
  "items": [
    {
      "address": "AD-SENDER",
      "reason": "Unwanted advertising",
      "created_at": "2026-01-15T10:30:00Z"
    }
  ]
}
```

### دریافت قواعد کلاینت

```http
GET /v1/rules
```

```json
{
  "blocked_senders": [
    {
      "address": "AD-SENDER",
      "reason": "Unwanted advertising",
      "created_at": "2026-01-15T10:30:00Z"
    }
  ],
  "protected_senders": [
    {
      "address": "OTP-SENDER",
      "reason": "Verification codes",
      "created_at": "2026-01-15T10:35:00Z"
    }
  ]
}
```

کلاینت باید قواعد محافظت‌شده را بر قواعد مسدود اولویت دهد. API محتوای پیامک را دریافت یا ذخیره نمی‌کند؛ فقط شناسهٔ فرستنده و دلیل گزارش نگهداری می‌شود.

### ثبت گزارش فرستنده

```http
POST /v1/reports
Content-Type: application/json
```

بدنهٔ درخواست:

```json
{
  "sender": "AD-SENDER",
  "reason": "Repeated promotional messages"
}
```

پاسخ `201 Created`:

```json
{
  "id": 42,
  "sender": "AD-SENDER"
}
```

اگر `reason` ارسال نشود، مقدار خالی ثبت می‌شود. `sender` خالی یا بزرگ‌تر از ۶۴ بایت و `reason` بزرگ‌تر از ۵۰۰ بایت با پاسخ `400` رد می‌شوند.

## مسیرهای مدیریتی

برای همهٔ درخواست‌های این بخش هدر احراز هویت را بفرستید:

```http
Authorization: Bearer <ADMIN_API_KEY>
```

### خلاصهٔ مدیریتی

```http
GET /v1/admin/summary
```

```json
{
  "total_reports": 120,
  "new_reports": 18,
  "blocked_senders": 34,
  "protected_senders": 12
}
```

`blocked_senders` فرستنده‌هایی را می‌شمارد که هم‌زمان در فهرست محافظت‌شده نیستند.

### دریافت گزارش‌ها

```http
GET /v1/admin/reports
```

این مسیر حداکثر ۵۰۰ گزارش اخیر را با جدیدترین مورد در ابتدا برمی‌گرداند. پارامتر query یا صفحه‌بندی در حال حاضر پشتیبانی نمی‌شود.

```json
{
  "items": [
    {
      "id": 42,
      "sender": "AD-SENDER",
      "reason": "Repeated promotional messages",
      "created_at": "2026-01-15T10:30:00Z",
      "status": "new"
    }
  ]
}
```

وضعیت گزارش یکی از این مقادیر است: `new`، `reviewing`، `blocked`، `rejected`. گزارش بررسی‌نشده وضعیت `new` دارد.

### تغییر وضعیت گزارش

```http
PATCH /v1/admin/reports/{id}
Content-Type: application/json
```

پارامتر مسیر `id` باید عدد صحیح مثبت باشد. بدنه:

```json
{
  "status": "blocked"
}
```

پاسخ `200 OK`:

```json
{
  "id": 42,
  "sender": "AD-SENDER",
  "status": "blocked"
}
```

با وضعیت `blocked`، فرستنده به فهرست مسدود هم اضافه یا به‌روزرسانی می‌شود. تغییر وضعیت به مقادیر دیگر، ورودی موجود در فهرست مسدود را خودکار حذف نمی‌کند. شناسهٔ نامعتبر یا وضعیت نامعتبر `400` و شناسهٔ گزارش ناشناخته `404` می‌دهد.

### دریافت رویدادهای ممیزی

```http
GET /v1/admin/audit
```

حداکثر ۵۰۰ رویداد، از جدیدترین به قدیمی‌ترین:

```json
{
  "items": [
    {
      "id": 91,
      "action": "blocked",
      "target": "AD-SENDER",
      "details": "Report #42 reviewed",
      "created_at": "2026-01-15T10:32:00Z"
    }
  ]
}
```

### خواندن تنظیمات

```http
GET /v1/admin/settings
```

اگر هنوز تنظیماتی ذخیره نشده باشد:

```json
{
  "settings": null
}
```

در غیر این صورت `settings` شیء JSON ذخیره‌شده است.

### ذخیرهٔ تنظیمات

```http
PUT /v1/admin/settings
Content-Type: application/json
```

بدنه باید یک شیء JSON با حجم حداکثر ۱۶ کیلوبایت باشد. ساختار کلیدهای تنظیمات را مصرف‌کنندهٔ API تعیین می‌کند.

```json
{
  "sensitivity": 0.75,
  "notifications": {
    "enabled": true
  }
}
```

پاسخ موفق `204 No Content` و بدون بدنه است. بدنهٔ خالی، آرایه یا مقدار غیرشیء پاسخ `400` می‌دهد.

### افزودن یا به‌روزرسانی فرستندهٔ مسدود

```http
POST /v1/admin/blocklist
Content-Type: application/json
```

```json
{
  "sender": "AD-SENDER",
  "reason": "Confirmed promotional sender"
}
```

اگر فرستنده از قبل وجود داشته باشد، دلیل آن به‌روزرسانی می‌شود. پاسخ موفق `204 No Content` است.

### حذف فرستندهٔ مسدود

```http
DELETE /v1/admin/blocklist/{sender}
```

`sender` پارامتر مسیر و حداکثر ۶۴ بایت است. اگر شامل نویسهٔ ویژهٔ URL باشد، آن را URL-encode کنید. پاسخ موفق `204 No Content` است؛ اگر فرستنده وجود نداشته باشد نیز خطا برنمی‌گردد.

### افزودن یا به‌روزرسانی فرستندهٔ محافظت‌شده

```http
POST /v1/admin/protected-senders
Content-Type: application/json
```

```json
{
  "sender": "OTP-SENDER",
  "reason": "Verification codes"
}
```

پاسخ موفق `204 No Content` است.

### حذف فرستندهٔ محافظت‌شده

```http
DELETE /v1/admin/protected-senders/{sender}
```

`sender` پارامتر مسیر و حداکثر ۶۴ بایت است. پاسخ موفق `204 No Content` است؛ اگر فرستنده وجود نداشته باشد نیز خطا برنمی‌گردد.

## نمونهٔ cURL

### دریافت قواعد

```bash
curl http://localhost:8080/v1/rules
```

### ثبت گزارش

```bash
curl -X POST http://localhost:8080/v1/reports \
  -H 'Content-Type: application/json' \
  -d '{"sender":"AD-SENDER","reason":"Repeated promotional messages"}'
```

### مسدودکردن فرستنده

```bash
curl -X POST http://localhost:8080/v1/admin/blocklist \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"sender":"AD-SENDER","reason":"Confirmed promotional sender"}'
```

### محافظت از فرستندهٔ کد ورود

```bash
curl -X POST http://localhost:8080/v1/admin/protected-senders \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"sender":"OTP-SENDER","reason":"Verification codes"}'
```

## کدهای وضعیت HTTP

| کد | معنی |
| ---: | --- |
| `200` | درخواست موفق و دارای پاسخ |
| `201` | گزارش با موفقیت ساخته شد |
| `204` | درخواست موفق بدون بدنهٔ پاسخ |
| `400` | JSON، شناسه، وضعیت یا ورودی نامعتبر |
| `401` | کلید ادمین نامعتبر یا ارسال‌نشده |
| `404` | گزارش موردنظر پیدا نشد |
| `500` | خطای داخلی یا دیتابیس |
| `503` | دیتابیس در دسترس نیست (مسیر سلامت) |

تمام خطاهای JSON به شکل `{"error":"..."}` هستند، به‌جز خطای سلامت دیتابیس که `{"status":"database unavailable"}` برمی‌گرداند.

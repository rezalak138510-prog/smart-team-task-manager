# Backend API

این پوشه شامل یک API اولیه با Node.js 22 و ماژول داخلی HTTP است؛ برای اجرای نسخه فعلی به وابستگی خارجی نیاز نیست.

## اجرای محلی

از داخل پوشه `backend` اجرا کنید:

```bash
npm start
```

سرور به‌صورت پیش‌فرض روی پورت `3000` و آدرس `0.0.0.0` اجرا می‌شود. با تنظیم متغیر محیطی `PORT` می‌توان پورت را تغییر داد.

### مسیرهای فعلی

| Method | Path | توضیح |
|---|---|---|
| GET | `/` | اطلاعات پایه سرویس |
| GET | `/health` | بررسی سلامت API |

نمونه پاسخ مسیر سلامت:

```json
{"status":"ok"}
```

## ساخت و اجرای Docker

دستورات زیر را از ریشه مخزن اجرا کنید:

```bash
docker build -t smart-task-api ./backend
docker run --name smart-task-api -d -p 3000:3000 smart-task-api
docker ps
docker logs smart-task-api
```

برای بررسی سلامت سرویس، آدرس `http://localhost:3000/health` را باز کنید.

توقف و حذف Container:

```bash
docker stop smart-task-api
docker rm smart-task-api
```

## نکات

- تصویر بر پایه Node.js 22 Alpine ساخته می‌شود.
- برنامه داخل Container با کاربر غیر root یعنی `node` اجرا می‌شود.
- Health check داخلی Docker مسیر `/health` را بررسی می‌کند.
- فایل‌های محیطی و Secretها نباید وارد Image یا مخزن Git شوند.
- این نسخه فقط یک اسکلت اجرایی و مسیر سلامت دارد؛ قابلیت‌های مدیریت تسک، کاربران، احراز هویت و اتصال پایگاه داده هنوز پیاده‌سازی نشده‌اند.

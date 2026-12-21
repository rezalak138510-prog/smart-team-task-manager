# Activity 3 — Backend Docker Setup

## هدف
آماده‌سازی محیط اجرای Backend در Docker برای ساخت Image، اجرای Container و بررسی سلامت سرویس.

## فایل‌های موردنیاز
- `backend/Dockerfile`
- `backend/.dockerignore`
- `backend/package.json`
- `backend/server.js`

## ساختار Dockerfile
Dockerfile از Node.js 22 Alpine استفاده می‌کند، وابستگی‌های Production را نصب می‌کند، سورس Backend را کپی می‌کند و برنامه را با کاربر غیر root اجرا می‌کند. همچنین یک Health check برای مسیر `/health` تعریف شده است.

## دستورات اجرا
از ریشه مخزن:

```bash
docker build -t smart-task-api ./backend
docker run --name smart-task-api -d -p 3000:3000 smart-task-api
docker ps
docker logs smart-task-api
```

## نکات
- برنامه به‌صورت پیش‌فرض روی پورت 3000 گوش می‌دهد.
- مسیر `GET /health` وضعیت سرویس را برمی‌گرداند.
- فایل‌های محیطی و اطلاعات محرمانه نباید وارد Image یا مخزن Git شوند.
- برای توقف و حذف Container از `docker stop smart-task-api` و سپس `docker rm smart-task-api` استفاده کنید.

## محدوده پیاده‌سازی
Backend فعلی یک اسکلت اجرایی با مسیر سلامت است. قابلیت‌های اصلی مدیریت تسک و کاربران هنوز در این نسخه پیاده‌سازی نشده‌اند.

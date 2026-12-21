# Activity 7 — Docker Build and Run Guide

این راهنما مراحل ساخت Image، اجرای Container و بررسی وضعیت Backend را نشان می‌دهد.

## 1. ساخت Image

از ریشه مخزن:

```bash
docker build -t smart-task-api ./backend
```

## 2. اجرای Container

```bash
docker run --name smart-task-api -d -p 3000:3000 smart-task-api
```

## 3. بررسی Containerهای در حال اجرا

```bash
docker ps
```

## 4. مشاهده لاگ‌ها

```bash
docker logs smart-task-api
```

## 5. بررسی سلامت API

مسیر زیر را در مرورگر باز کنید:

```text
http://localhost:3000/health
```

پاسخ مورد انتظار:

```json
{"status":"ok"}
```

Docker همچنین Health check داخلی دارد که این مسیر را به‌صورت دوره‌ای بررسی می‌کند.

## 6. توقف و حذف Container

```bash
docker stop smart-task-api
docker rm smart-task-api
```

## پیش‌نیازها و نکات
- Docker باید نصب و در حال اجرا باشد.
- پوشه backend باید شامل Dockerfile، package.json و server.js باشد.
- برنامه باید روی پورت 3000 گوش دهد.
- فایل‌های حاوی Secret نباید به Image اضافه شوند.
- این Backend در حال حاضر یک اسکلت اولیه با مسیر سلامت است؛ قابلیت‌های اصلی سامانه هنوز توسعه داده نشده‌اند.

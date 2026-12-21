# Activity 7 — Docker Build and Run Guide

این راهنما دستورات اصلی ساخت Image، اجرای Container و بررسی وضعیت Backend را نشان می‌دهد.

## 1. ساخت Image
    docker build -t smart-task-api ./backend

## 2. اجرای Container
    docker run -d -p 3000:3000 smart-task-api

## 3. بررسی Containerهای در حال اجرا
    docker ps

## 4. مشاهده لاگ‌ها
    docker logs <container-id>

## پیش‌نیازها و نکات
- Docker باید روی سیستم نصب و در حال اجرا باشد.
- مسیر backend باید شامل Dockerfile و سورس برنامه باشد.
- برای اجرای npm start، فایل package.json باید اسکریپت start داشته باشد.
- برنامه باید روی پورت 3000 گوش دهد.
- فایل‌های حاوی Secret نباید به Image اضافه شوند.

## بررسی نهایی
پس از اجرای Container، با docker ps وضعیت آن را بررسی کنید و در صورت بروز مشکل، خروجی docker logs را ببینید.

# Activity 3 — Backend Docker Setup

## هدف
آماده‌سازی محیط اجرای Backend در Docker برای ساخت Image، اجرای Container و مشاهده وضعیت و لاگ‌ها.

## فایل‌های موردنیاز
- backend/Dockerfile
- backend/.dockerignore

## Dockerfile
    FROM node:22-alpine
    WORKDIR /app
    COPY package*.json ./
    RUN npm install --omit=dev
    COPY . .
    EXPOSE 3000
    CMD ["npm", "start"]

## .dockerignore
    node_modules
    .env
    .env.*
    !.env.example
    .git
    logs
    *.log
    tmp
    .cache
    coverage
    dist
    build

## نکات اجرا
- پروژه باید فایل backend/package.json و اسکریپت start داشته باشد.
- برنامه باید روی پورت 3000 گوش دهد.
- فایل‌های محیطی و اطلاعات محرمانه نباید وارد Image یا مخزن Git شوند.

## نتیجه
Backend می‌تواند با یک Image مستقل بسته‌بندی و به‌صورت Container اجرا شود. اجرای واقعی به وجود سورس Backend و تنظیمات معتبر پروژه نیاز دارد.

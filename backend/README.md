# Backend Docker

این راهنما مراحل ساخت Image، اجرای Container و بررسی وضعیت و لاگ‌های سرویس Backend را نشان می‌دهد.

## دستورات اجرا

### ۱. ساخت Image
```bash
docker build -t smart-task-api ./backend
```

### ۲. اجرای Container با Port Mapping
```bash
docker run -d -p 3000:3000 smart-task-api
```

### ۳. بررسی وضعیت Container
```bash
docker ps
```

### ۴. دیدن لاگ
```bash
docker logs <container-id>
```

> نکته: این Dockerfile برای Backend مبتنی بر Node.js 22 نوشته شده است. فایل `backend/package.json` باید وجود داشته باشد و اسکریپت `start` را تعریف کرده باشد. پورت برنامه نیز باید روی `3000` گوش دهد.

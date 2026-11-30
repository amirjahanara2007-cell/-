# چارت مستر | انجمن علمی بازارهای مالی و سرمایه‌گذاری

بازی تعاملی پیش‌بینی نمودارهای کندل‌استیک واقعی بازارهای مالی (PAXG/USDT) با ظاهر ترمینال معاملاتی، موسیقی ژاپنی داستان هُما و جدول رده‌بندی زنده.

## انتشار سریع روی GitHub Pages

این پروژه به‌صورت کامل برای **GitHub Pages** آماده شده است (مسیرهای نسبی در `vite.config.ts` و ورک‌فلو خودکار `.github/workflows/deploy.yml`).

1. یک ریپازیتوری جدید در GitHub بسازید و فایل‌های پروژه را داخل آن پوش (Push) کنید (روی شاخه `main` یا `master`):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
   git push -u origin main
   ```
2. در صفحه ریپازیتوری در GitHub به مسیر **Settings → Pages** بروید.
3. در بخش **Build and deployment** گزینه **Source** را روی **GitHub Actions** قرار دهید.
4. پس از حدود ۱ دقیقه، سایت شما به‌صورت خودکار بیلد و روی آدرس زیر منتشر می‌شود:
   `https://<USERNAME>.github.io/<REPO_NAME>/`

## اجرای محلی (Local)

```bash
npm install
npm run dev
```

برای گرفتن خروجی نهایی (Production Build):

```bash
npm run build
npm run preview
```

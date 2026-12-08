# تحويل تطبيق مدرسة أگدال الرائدة إلى APK

## الطريقة 1: البناء التلقائي عبر GitHub Actions (بدون تثبيت أي برامج)
1. أنشئ مستودعاً جديداً على GitHub وارفَع محتويات هذا المجلد إليه.
2. انتقل إلى تبويب **Actions** في المستودع.
3. سيبدأ مسار **Build Android APK** تلقائياً، وعند انتهائه حمّل ملف `agdal-daam-app-apk` الذي يحتوي على `app-debug.apk` الجاهز للتثبيت على أندرويد.

## الطريقة 2: عبر موقع PWABuilder (الأسرع)
1. ارفع مجلد `www/` على Netlify Drop (`app.netlify.com/drop`) للحصول على رابط `https://`.
2. أدخل الرابط في موقع `pwabuilder.com` واختر **Package for stores -> Android** لتحميل ملف `.apk` مباشرة.

## الطريقة 3: البناء المحلي (Android Studio)
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
ثم من Android Studio اختر **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

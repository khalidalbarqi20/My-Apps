# تطبيقاتي

صفحة تعرض تطبيقاتي (APK وروابط) وتشتغل على GitHub Pages.

## التركيب (من Termux)
```
cd my-apps
git init && git branch -M main
git add . && git commit -m "first"
git remote add origin https://github.com/USERNAME/my-apps.git
git push -u origin main
```
بعدها: Settings ← Pages ← Source: Deploy from a branch ← main / root.
الرابط: https://USERNAME.github.io/my-apps/

## الإضافة والحذف من الصفحة
1. GitHub ← Settings ← Developer settings ← Fine-grained tokens ← Generate.
2. Repository access: هذا المستودع فقط. Permissions: Contents = Read and write.
3. في الصفحة: ⚙️ ← الرمز 1323 ← الصق التوكن مرة وحدة (يتحفظ في جوالك فقط).

## ملفات APK
ارفعها في Releases وخذ رابط الملف المباشر:
https://github.com/USERNAME/my-apps/releases/download/v1/app.apk
أو حطها في مجلد apks/ واكتب في الرابط: apks/app.apk

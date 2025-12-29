# Flutter GitHub Actions Demo (APK + Web)

هذا مشروع Flutter بسيط جدًا. ما لازم يكون عندك Flutter على جهازك.

## ماذا يفعل؟
- يبني **APK Debug** تلقائيًا على GitHub Actions (تحميله من Artifacts).
- يبني **Flutter Web** وينشره على GitHub Pages.

## كيف تستخدمه؟
1) ارفع هذا المجلد كامل على GitHub (Public أفضل).
2) افتح تبويب **Actions** وتأكد أول تشغيل ينجح.
3) لتحميل APK: Actions -> Build Flutter APK -> آخر Run -> Artifacts.

## GitHub Pages
بعد أول تشغيل للـ Web deploy:
- روح Settings -> Pages
- Source: **Deploy from a branch**
- Branch: **gh-pages** و Folder: **/(root)**

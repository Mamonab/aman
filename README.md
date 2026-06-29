# aman

مستودع مشروع Android باسم "aman".

هذا ملف README بسيط يتضمن تعليمات بناء وتشغيل أساسية.

## متطلبات
- JDK 17
- Gradle wrapper (مضمن عادة في مشروع Android)
- Android SDK (إذا كنت تبني على جهازك المحلي)

## بناء المشروع

بناء الـ APK (Debug):

```bash
./gradlew assembleDebug
```

تشغيل اختبارات الوحدة:

```bash
./gradlew testDebugUnitTest
```

## تكامل مستمر

يحتوي المستودع على GitHub Actions workflow لتجميع المشروع وتشغيل الاختبارات تلقائياً: `github/workflows/android-build.yml`.

## ترخيص

يُمنَح هذا المشروع بموجب ترخيص MIT. راجع ملف LICENSE لمزيد من التفاصيل.

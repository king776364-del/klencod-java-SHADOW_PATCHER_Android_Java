# SHADOW PATCHER — Android Java

نسخة أولية احترافية بواجهة سوداء وذهبية، دون مكتبات خارجية.

## الوظائف
- عرض التطبيقات المثبتة والبحث بالاسم أو اسم الحزمة.
- عرض معلومات التطبيق وإصدار الحزمة.
- تصدير ملف APK عبر منتقي الملفات الرسمي في أندرويد.
- قراءة الأذونات المعلنة في التطبيق.
- مختبر محلي لمحاكاة حالات شراء تجريبية (لا ينفذ دفعاً حقيقياً ولا يفتح مشتريات مدفوعة).
- لا يحتاج إلى صلاحية root.

## متطلبات البناء
- Android SDK Platform 35
- Android Gradle Plugin 8.6.1
- Gradle 8.7 أو أحدث متوافق
- JDK 17 للبناء باستخدام Gradle الحديث
- الحد الأدنى للنظام: Android 8.0 (API 26)

## فتح المشروع
افتح مجلد SHADOW_PATCHER كمشروع Android/Gradle في بيئة التطوير التي تدعم مشاريع Android Java. إذا كانت KlenCode IDE تستخدم قالب مشروع خاصاً، أنشئ مشروع Java جديداً ثم انسخ:
- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/com/shadow/patcher/MainActivity.java`
- إعدادات `app/build.gradle` إلى إعدادات التطبيق في القالب.

## ملاحظات التوافق
- يتطلب عرض قائمة التطبيقات إذن QUERY_ALL_PACKAGES. هذا مناسب لأداة إدارة تطبيقات جانبية، لكن Google Play يقيّد استخدام هذا الإذن.
- على بعض إصدارات Android أو واجهات الشركات قد لا يكون مسار APK متاحاً لبعض الحزم.
- التصدير ينسخ ملف APK الأساسي فقط؛ لا يجمع split APKs أو ملفات OBB أو بيانات التطبيق.
- لا توجد وظيفة لتجاوز الفوترة أو التحقق من الترخيص أو الحماية أو الإعلانات.
- لا يتم منح صلاحية root أو تعديل ملفات التطبيقات الأخرى.

## هيكل المشروع
```
SHADOW_PATCHER/
  settings.gradle
  build.gradle
  gradle.properties
  app/
    build.gradle
    src/main/AndroidManifest.xml
    src/main/java/com/shadow/patcher/MainActivity.java
```

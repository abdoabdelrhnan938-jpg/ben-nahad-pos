# تفعيل المزامنة اللحظية وإشعارات الخلفية (Firebase + FCM)

## 1. إنشاء مشروع Firebase
1. افتح [Firebase Console](https://console.firebase.google.com/) وأنشئ مشروعاً جديداً (مثلاً `ben-nahad-pos`).
2. من القائمة الجانبية ادخل **Firestore Database** ← **Create database** وابدأ بوضع الاختبار أو الصق القواعد الموجودة في `firebase/firestore.rules`.

## 2. ربط تطبيق الويب/الـ HTML (للمزامنة الفورية + الصوت)
1. من إعدادات المشروع (**Project Settings**) أضف تطبيق **Web**.
2. انسخ كائن `firebaseConfig` (`apiKey`, `projectId`, `appId`, ...).
3. افتح التطبيق ← **الإعدادات ← النسخ والضبط ← المزامنة اللحظية وإشعارات الأجهزة**.
4. الصق `firebaseConfig` واكتب اسم ودور الجهاز (**كاشير / تجهيز / دليفري**) واضغط **حفظ وتشغيل المزامنة**.

## 3. تفعيل إشعارات الخلفية وشاشة القفل (Android APK / FCM)
1. من إعدادات مشروع Firebase أضف تطبيق **Android** باسم الحزمة: `com.bennahad.pos`.
2. حمّل ملف **`google-services.json`** وارفعه في **المجلد الرئيسي** لمستودع GitHub (`abdoabdelrhnan938-jpg/ben-nahad-pos`).
3. ملف `.github/workflows/build-apk.yml` جاهز تلقائياً لنسخ `google-services.json` وتفعيل صلاحية `POST_NOTIFICATIONS` عند بناء الـ APK الجديد.
4. لنشر دالة إرسال الإشعارات التلقائية (تحتاج ترقية خطة Firebase إلى **Blaze** — تظل داخل الحد المجاني للاستخدام الصغير):
   ```bash
   cd firebase
   firebase init functions  # أو ربط المشروع بـ firebase use <PROJECT_ID>
   cd functions && npm install
   firebase deploy --only functions,firestore:rules
   ```

## طريقة العمل
- أي فاتورة جديدة تُحفظ تلقائياً بحالة **«قيد التجهيز»** وتُرسل فوراً لكل الأجهزة المتصلة مع صوت جرس وإشعار.
- عند طباعة الفاتورة (طباعة المتصفح أو **RawBT**) تتحول تلقائياً إلى **«جاهز»** ويتحدث العداد عند كل الأجهزة.

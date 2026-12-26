# دليل البناء والتثبيت — Router Master Pro (الإصدار النهائي v1.0.0)

يوضح هذا الدليل كيفية بناء ملف التثبيت النهائي **`RouterMasterPro-Final.apk`** من حزمة المصدر **`RouterMasterPro-Source.zip`** وتثبيته بأمان على هاتف أندرويد.

---

## المتطلبات الأساسية

1. جهاز كمبيوتر (Windows أو macOS أو Linux).
2. **Android Studio Ladybug / Meerkat** أو أحدث (يتضمن JDK 17 و Android SDK تلقائياً).
3. **Android SDK Platform 35** و **Build-Tools 35** (يتم تثبيتها تلقائياً عند فتح المشروع).
4. هاتف أندرويد يعمل بنظام **Android 8.0 (API 26)** أو أحدث.

---

## الخطوة 1: فك ضغط حزمة المصدر

1. نزّل ملف **`RouterMasterPro-Source.zip`** من لوحة المشروع.
2. فك الضغط في مجلد خالٍ من المسافات الخاصة، مثلاً:
   `C:\Projects\RouterMasterPro-Source` أو `~/Projects/RouterMasterPro-Source`.

---

## الخطوة 2: فتح المشروع وبناء APK النهائي

### الطريقة الأولى: عبر Android Studio (الأسهل)

1. افتح Android Studio واختر **Open** ثم حدد مجلد `RouterMasterPro-Source`.
2. انتظر حتى يكتمل **Gradle Sync** (يتم تنزيل المكتبات الرسمية تلقائياً).
3. لتشغيل اختبارات الوحدة أولاً، افتح نافذة Terminal داخل Android Studio ونفّذ:
   ```bash
   ./gradlew :app:testDebugUnitTest
   ```
4. لبناء ملف APK النهائي بالاسم الرسمي `RouterMasterPro-Final.apk` نفّذ:
   ```bash
   ./gradlew :app:copyFinalApk
   ```
5. ستجد ملف التثبيت الجاهز في المسار:
   ```
   app/build/outputs/apk/RouterMasterPro-Final.apk
   ```

> **ملاحظة لإصدار المتجر (Release Signed APK)**: يمكنك أيضاً من القائمة العلوية اختيار **Build -> Generate Signed Bundle / APK** لتوقيع نسخة Release بمفتاح التوقيع الخاص بك (Keystore).

---

## الخطوة 3: التثبيت على هاتف أندرويد

### عبر كابل USB (موصى به)
1. فعّل **خيارات المطور (Developer Options)** ثم **تصحيح أخطاء USB (USB Debugging)** على هاتفك.
2. وصّل الهاتف بالكمبيوتر واضغط زر **Run (▶)** في Android Studio أو نفّذ:
   ```bash
   adb install -r app/build/outputs/apk/RouterMasterPro-Final.apk
   ```

### عبر نقل ملف APK يدوياً
1. انسخ `RouterMasterPro-Final.apk` إلى ذاكرة الهاتف.
2. افتح الملف من مدير الملفات على الهاتف واسمح بالتثبيت من هذا المصدر عند الطلب.
3. بعد التثبيت ستظهر أيقونة **Router Master Pro** (باللون الكحلي الداكن والسماوي).

---

## الخطوة 4: الأذونات المطلوبة عند التشغيل

- **الشبكة والواي فاي**: مفعّلة تلقائياً لاكتشاف بوابة الشبكة والاتصال بالراوتر.
- **الإشعارات (Android 13+)**: تُطلب فقط عند تفعيل خيار **إشعارات الأحداث** داخل تبويب **المزيد**.
- **البصمة / قفل الشاشة**: تُستخدم عبر النظام (`BiometricPrompt`) فقط لحماية إظهار ونسخ واسترداد وحذف كلمة سر الراوتر المحفوظة.

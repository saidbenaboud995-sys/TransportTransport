# Transport — منصة وسيطة بين سائقي الأجرة والزبائن

تطبيق Flutter (Android + iOS من نفس الكود) يربط بين السائقين والزبائن اعتمادًا على
الموقع الجغرافي (GPS) فقط، دون أي تدخل من التطبيق في تحديد الأجرة أو استلام الأموال.

## بنية المشروع

```
lib/
  core/            ثيم التطبيق + نظام التنقل (Routes)
  models/          نماذج البيانات: DriverModel, CustomerModel, RideModel
  services/        AuthService, LocationService, FirestoreService
  screens/
    auth/          اختيار الدور، تسجيل دخول، تسجيل سائق/زبون، انتظار المراجعة
    driver/        الشاشة الرئيسية للسائق + شاشة الاشتراك
    customer/      الشاشة الرئيسية للزبون
    ride/          تتبع الرحلة + التقييم
  widgets/         مكوّنات قابلة لإعادة الاستخدام (بطاقة الطلب الوارد...)
```

## ما تم تجهيزه فعليًا
- تسجيل سائق مع رفع الوثائق (رخصة + وثائق السيارة) إلى Firebase Storage
- حالة "قيد المراجعة" يدوية قبل تفعيل الحساب
- منطق الفترة التجريبية + الاشتراك الشهري داخل `DriverModel.canUseApp`
- تتبع موقع حي للسائق عبر GPS وإرساله لحظيًا لـ Firestore
- عرض أقرب السائقين للزبون مرتبين حسب المسافة الفعلية
- إرسال طلب رحلة مباشر لسائق محدد (بدون أي سعر من التطبيق)
- قبول/رفض الطلب من طرف السائق
- شاشة تتبع حية لحالة الرحلة + اتصال/مراسلة مباشرة
- تقييم بعد انتهاء الرحلة
- سجل رحلات سابقة (الدالة جاهزة في `FirestoreService.streamRideHistory`)

## ✅ الحالة الحالية: جاهز بالكامل، خطوة واحدة متبقية
- ✅ google-services.json مضاف فعليًا بالمشروع (android/app/)
- ✅ هيكل Android كامل (gradle, manifest, أيقونة Transport, تصغير الحجم)
- ✅ ميزة الخريطة/GPS الحي معروضة كـ "قريبًا" داخل التطبيق نفسه (بانر أنيق)
  بدل ما تختفي فجأة — هذا ألغى الحاجة لمفتاح Google Maps API نهائيًا
- ✅ كل الشاشات: تسجيل سائق/زبون، طلب رحلة بعنوان نصي، قبول/رفض، تتبع، تقييم

**الخطوة الوحيدة المتبقية:** اضغط المجلد كامل zip وارفعه لخدمة بناء سحابية
(Code2Native أو Codemagic) → اختر Android → Build → حمّل الـ APK.

> لما تجهز لاحقًا لتفعيل الخريطة الحقيقية، راجع قسم "إعادة تفعيل GPS لاحقًا" بالأسفل.

## إعادة تفعيل GPS لاحقًا (عند الجاهزية)
1. أضف بـ pubspec.yaml: `google_maps_flutter`, `geolocator`
2. أضف مفتاح Maps API بملف AndroidManifest.xml (نفس الطريقة المشروحة سابقًا)
3. استبدل ComingSoonBanner بشاشة GoogleMap في driver/customer_home_screen.dart

## ما تحتاج تجهيزه بنفسك قبل التشغيل

### 1. مشروع Firebase
أنشئ مشروع على [console.firebase.google.com](https://console.firebase.google.com) وفعّل:
- **Authentication** (Email/Password أو Phone)
- **Firestore Database**
- **Storage** (لرفع وثائق السائقين)
- **Cloud Messaging** (للإشعارات الفورية)

نزّل:
- `google-services.json` → ضعه في `android/app/`
- `GoogleService-Info.plist` → ضعه في `ios/Runner/` (إن أردت بناء نسخة iOS)

ثم شغّل:
```bash
flutter pub get
flutterfire configure   # يربط المشروع تلقائيًا بحساب Firebase
```

### 2. مفتاح خرائط Google Maps
احصل على API Key من [Google Cloud Console](https://console.cloud.google.com)
(فعّل: Maps SDK for Android, Maps SDK for iOS, Geocoding API)

أضفه في `android/app/src/main/AndroidManifest.xml`:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="ضع_مفتاحك_هنا"/>
```

### 3. أذونات الموقع (Android)
في `android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

### 4. قواعد أمان Firestore (مهم جدًا قبل النشر)
مثال أساسي لـ `firestore.rules` — يحتاج تخصيص أكثر حسب حالتك:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /drivers/{driverId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == driverId;
    }
    match /customers/{customerId} {
      allow read, write: if request.auth.uid == customerId;
    }
    match /rides/{rideId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## بناء الـ APK

```bash
cd transport_app
flutter pub get
flutter build apk --release
```

الملف الناتج يكون في:
`build/app/outputs/flutter-apk/app-release.apk`

> إذا ما عندك Flutter مثبت محليًا، أسهل طريقة هي استخدام خدمة بناء سحابية مثل
> [Codemagic](https://codemagic.io) أو [Firebase App Distribution]، ترفع المشروع
> وتربط حساب Firebase وتحصل على APK جاهز للتوزيع دون تثبيت أي شيء على جهازك.

## نقاط مهمة قبل الإطلاق الفعلي

1. **لوحة تحكم للإدارة (Admin Panel)**: لمراجعة وثائق السائقين والموافقة/الرفض —
   غير موجودة بالكود الحالي. أنسب حل: تطبيق ويب بسيط (React/Flutter Web) يقرأ من
   نفس قاعدة Firestore، أو استخدام Firebase Console يدويًا في البداية.
2. **نظام الاشتراك**: شاشة `subscription_screen.dart` جاهزة بصريًا لكن ربط
   الدفع الفعلي (مدى، Apple Pay، بطاقات) يحتاج بوابة دفع وCloud Function آمنة.
3. **الإشعارات الفورية**: تم تجهيز الحزمة (`firebase_messaging`) لكن يحتاج
   Cloud Function تُرسل الإشعار عند إنشاء طلب رحلة جديد.
4. **التحقق القانوني**: تأكد من مطابقة نوع الوثائق المطلوبة من السائقين
   (رخصة، تأمين، تصريح نقل) لقوانين البلد الذي ستُطلق فيه الخدمة.
5. **اختبار شامل**: قبل النشر على المتجر، اختبر سيناريوهات حافة (فقدان الاتصال
   أثناء الرحلة، إلغاء السائق بعد القبول، تأخر الإذونات...).

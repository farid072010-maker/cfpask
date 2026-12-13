# CFPA – المنصة الرقمية لمركز التكوين المهني والتمهين

تطبيق Android وiOS (Flutter) + خادم Supabase آمن + لوحة إدارة ويب.

## البنية

```
cfpa_app/
├─ lib/                         تطبيق Flutter (عربي/فرنسي، RTL، وضع ليلي)
├─ assets/images/logo.png       شعار المركز
├─ supabase/
│  ├─ migrations/001_schema.sql قاعدة البيانات + صلاحيات RLS + التخزين
│  └─ functions/
│     ├─ facebook-feed/         الربط مع Meta Graph API (الرمز السري على الخادم فقط)
│     ├─ ai-assistant/          مساعد التوجيه المهني (مبني على بيانات المركز فقط)
│     └─ send-push/             إرسال الإشعارات عبر Firebase Cloud Messaging
└─ admin/                       لوحة الإدارة (صفحة ويب، تعمل من الحاسوب)
```

## 1) إعداد Supabase (مرة واحدة)

1. أنشئ مشروعاً على supabase.com، ثم من SQL Editor نفّذ `supabase/migrations/001_schema.sql`.
2. من Authentication ← Providers فعّل Email. (يُنصح بتفعيل تأكيد البريد.)
3. أنشئ حسابك من التطبيق أو من لوحة Supabase، ثم اجعله مديراً:
   ```sql
   update profiles set role='admin'
   where id = (select id from auth.users where email='بريدك@example.com');
   ```
4. انشر الوظائف الخلفية:
   ```bash
   npm i -g supabase
   supabase login && supabase link --project-ref <REF>
   supabase functions deploy facebook-feed ai-assistant send-push
   ```
5. السرّيات (تُحفظ على الخادم ولا تدخل التطبيق أبداً):
   ```bash
   supabase secrets set FB_PAGE_ID=<معرّف الصفحة> FB_PAGE_TOKEN=<Page Access Token>
   supabase secrets set ANTHROPIC_API_KEY=<مفتاح API للمساعد الذكي>
   supabase secrets set FCM_SERVICE_ACCOUNT="$(cat firebase-service-account.json)"
   ```

## 2) ربط صفحة فيسبوك (https://web.facebook.com/cfpask1)

يلزم أن يكون **مدير الصفحة** هو من ينفّذ هذه الخطوات، دون مشاركة كلمة مروره مع أي أحد:

1. من developers.facebook.com أنشئ تطبيقاً (نوع Business).
2. في Graph API Explorer اختر التطبيق ثم الصفحة، واطلب الصلاحيتين `pages_show_list` و`pages_read_engagement` (وقد تحتاج `pages_read_user_content`).
3. أنتج **Page Access Token** طويل الأمد (Long-lived)، وخذ **Page ID** (يظهر في «معلومات الصفحة» أو من `me/accounts`).
4. ضعهما في `supabase secrets` كما في الخطوة 5 أعلاه.
5. بعض الصلاحيات تتطلب **App Review** من Meta قبل أن تعمل مع غير مديري التطبيق؛ وطالما التطبيق في وضع التطوير والمدير هو من أنشأ الرمز فالقراءة تعمل.
6. اختبر: افتح في التطبيق «صفحتنا على فيسبوك». إن لم تُضبط الأسرار تظهر رسالة «لا توجد بيانات» ويبقى زر فتح الصفحة يعمل.

الوظيفة تخزّن آخر 25 منشوراً مؤقتاً لمدة 10 دقائق لتقليل الطلبات، وكل منشور يفتح على فيسبوك للتفاعل معه.

## 3) تشغيل تطبيق Flutter

يلزم تثبيت Flutter SDK (3.22+).

```bash
cd cfpa_app
flutter create . --org dz.cfpa --project-name cfpa_app   # يولّد مجلدي android/ و ios/
cp .env.example .env      # ضع SUPABASE_URL و SUPABASE_ANON_KEY (المفتاح العام anon فقط)
flutter pub get
dart run flutter_launcher_icons
flutter run
```

### الإشعارات (Firebase)
1. أنشئ مشروع Firebase وأضف تطبيقي Android وiOS.
2. ضع `google-services.json` في `android/app/` و`GoogleService-Info.plist` في `ios/Runner/`.
3. في Android أضف إضافة `com.google.gms.google-services` في ملفات Gradle (تعليمات FlutterFire الرسمية: `dart pub global activate flutterfire_cli && flutterfire configure`).
4. على iOS فعّل Push Notifications وBackground Modes، وارفع مفتاح APNs في Firebase.
5. حمّل حساب الخدمة (Service Account JSON) وضعه في `FCM_SERVICE_ACCOUNT`.

بدون هذه الخطوات يعمل التطبيق كاملاً ما عدا الإشعارات.

## 4) لوحة الإدارة

```bash
cd admin
cp config.example.js config.js     # ضع SUPABASE_URL و anon key
# تشغيل محلي:
python3 -m http.server 8080        # ثم افتح http://localhost:8080
```
للنشر: ارفع مجلد `admin/` على أي استضافة ثابتة (Netlify، Cloudflare Pages، Supabase Hosting…) عبر HTTPS.
الدخول لا ينجح إلا لحساب دوره `admin`، والصلاحيات مفروضة في قاعدة البيانات (RLS) وليس في الواجهة فقط.

الأقسام: الإحصائيات، التخصصات، الإعلانات، فترات التسجيل، الأفواج، الامتحانات، طلبات التسجيل (تغيير الحالة + ملاحظة)، الاستفسارات (الرد)، الحسابات (تعيين الدور والفوج)، الإشعارات، بيانات المركز والصفحة الرئيسية، معرفة المساعد الذكي. التصدير: Excel لكل جدول، وPDF عبر «طباعة ← حفظ كـ PDF» (لضمان صحة الخط العربي).

## 5) إدخال المحتوى الحقيقي (قبل النشر)

التطبيق لا يتضمن أي بيانات وهمية. قبل الإطلاق أدخل من لوحة الإدارة:
- بيانات المركز (الاسم، العنوان، الهاتف، صورة الغلاف).
- التخصصات الفعلية بمعلوماتها الرسمية (المدة، المستوى، الشروط…). حقل «عدد المناصب» يُملأ فقط إذا توفرت أرقام رسمية.
- فترة التسجيل الحالية والملفات المطلوبة.
- معرفة المساعد الذكي (أسئلة وأجوبة معتمدة). المساعد مُلزَم بعدم اختلاق الشروط أو المواعيد.

## 6) الأمان
- لا كلمات مرور فيسبوك ولا Access Tokens داخل التطبيق؛ كلها أسرار على الخادم.
- RLS مفعّل على كل الجداول؛ المتربص يرى محتوى فوجه فقط، والوثائق في مخزن خاص بروابط مؤقتة.
- منع تصعيد الصلاحيات: المستخدم لا يستطيع تغيير دوره بنفسه (Trigger).
- النسخ الاحتياطي: فعّل Daily Backups (خطة Pro) أو نفّذ `supabase db dump` دورياً.

## 7) النشر على المتاجر
- **Google Play**: `flutter build appbundle --release` بعد إنشاء keystore وضبط `android/key.properties`. حساب مطوّر (25$ مرة واحدة). أضف سياسة خصوصية.
- **App Store**: يلزم جهاز Mac وXcode وحساب Apple Developer (99$/سنة): `flutter build ipa --release`.
- سياسة الخصوصية مطلوبة في المتجرين لأن التطبيق يجمع بيانات شخصية (الاسم، الهاتف، تاريخ الميلاد).

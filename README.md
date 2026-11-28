# منصة وكالة المؤتمن — المرحلة الأولى

الموقع الحالي (ملفات ثابتة) + Backend على Cloudflare Workers + قاعدة D1 + R2.
كل شيء داخل مشروع واحد يُنشر على نفس الموقع: agenceelmoutamen13.agenceelmoutamen.workers.dev

## هيكل المشروع
- `public/` الموقع العام + الصفحات الجديدة: `login.html` (حساب للعامة: اسم مستخدم وكلمة مرور، وGoogle اختياري)، `admin.html` (المدير عبر Google)، `accounting.html` (نظام الوكالات)
- `src/worker.js` الـAPI كاملاً (الدخول، الصلاحيات، المحاسبة، لوحة المدير، الملفات)
- `migrations/0001_init.sql` جداول قاعدة البيانات
- `test/run.mjs` اختبارات الـBackend (تعمل بـ `node test/run.mjs`)
- `wrangler.jsonc` إعدادات النشر

## خطوات الإعداد (مرة واحدة)

> تحتاج Node.js 20+ على حاسوبك (من nodejs.org). افتح الطرفية داخل مجلد المشروع.

1. **تثبيت الأداة:** `npm install`
2. **تسجيل الدخول لـCloudflare:** `npx wrangler login` (يفتح المتصفح، اقبل الصلاحيات).
3. **إنشاء قاعدة البيانات:** `npx wrangler d1 create mtm-db`
   انسخ قيمة `database_id` التي تظهر، وضعها في `wrangler.jsonc` مكان `ضع_هنا_database_id`.
4. **إنشاء الجداول:** `npx wrangler d1 migrations apply mtm-db --remote`
5. **إنشاء مخزن الملفات R2:** `npx wrangler r2 bucket create mtm-files`
   (إن طلب منك تفعيل R2: Cloudflare Dashboard ← R2 Object Storage ← Enable. الطبقة المجانية تكفي لكن قد يطلب بطاقة دفع للتفعيل).
6. **إعداد Google OAuth:**
   - ادخل https://console.cloud.google.com ← أنشئ مشروعاً (أو اختر واحداً).
   - APIs & Services ← **OAuth consent screen** ← User type: External ← اسم التطبيق "وكالة المؤتمن" وبريد الدعم ← احفظ.
     أضف بريدك `agenceelmoutamen@gmail.com` ضمن **Test users** (أو اضغط Publish app).
   - APIs & Services ← **Credentials** ← Create credentials ← **OAuth client ID** ← Web application.
   - **Authorized JavaScript origins:** أضف `https://agenceelmoutamen13.agenceelmoutamen.workers.dev` (وأي نطاق خاص لاحقاً). لا تحتاج Redirect URIs.
   - انسخ **Client ID** وضعه في `wrangler.jsonc` مكان `ضع_هنا_Client_ID_من_Google`.
   - لا تحتاج Client Secret ولا أي Secret آخر في هذا التصميم.
7. **النشر:** `npx wrangler deploy`
   (الاسم في `wrangler.jsonc` هو `agenceelmoutamen13` ليحدّث نفس الموقع الحالي.)

## الاختبار بعد النشر
1. افتح `/admin.html` ← سجّل بـ Google بالبريد agenceelmoutamen@gmail.com ← تفتح لوحة الإدارة.
2. سجّل ببريد Google آخر في `/admin.html` ← يرفض الدخول (ليس مديراً).
2.ب. افتح `/login.html` ← أنشئ حساب عضو (اسم مستخدم وكلمة مرور) ← يظهر اسمك في أعلى الموقع، ويُملأ اسمك وهاتفك تلقائياً في صفحة الحجز.
3. افتح `/accounting.html` ← أنشئ حساب وكالة ← أضف عميلاً ورحلة وحجزاً وإيراداً ومصروفاً.
4. افتح الصفحة من جهاز آخر وسجّل الدخول بنفس الحساب ← تظهر البيانات نفسها.
5. تأكد من البيانات: `npx wrangler d1 execute mtm-db --remote --command "SELECT id,username,substr(pass_hash,1,12) h FROM agencies"`

## استعادة كلمة المرور (وكالة أو عضو)
من `/admin.html` ← الوكالات أو أعضاء الموقع ← "كلمة مرور مؤقتة". تظهر مرة واحدة، ويُطلب من صاحب الحساب تغييرها.

## أنواع الحسابات
- **المدير الرئيسي:** Google فقط، والبريد agenceelmoutamen@gmail.com حصراً (يُتحقَّق في الخادم).
- **أعضاء الموقع (العامة):** اسم مستخدم وكلمة مرور (Google اختياري). لا يصلون لنظام المحاسبة.
- **الوكالات:** حساب منفصل في نظام المحاسبة ببياناتها المستقلة.
الأنواع الثلاثة لها جلسات وكوكيز مستقلة، ولا تفتح جلسة نوع منها واجهة نوع آخر.

## ملاحظات مهمة
- **تجزئة كلمات المرور:** PBKDF2-SHA256 بـ 100,000 دورة (الحد الأعلى في Workers). إن ظهر خطأ 1102 (تجاوز CPU) في الباقة المجانية عند الدخول، فعّل Workers Paid (5$ شهرياً).
- **KV:** غير مستخدم عمداً، فلا حاجة لإنشائه.
- **الأمان:** الصلاحيات تُفحص في الخادم لكل طلب، والمدير يُحدَّد بالبريد المؤكد من Google في الـBackend فقط.

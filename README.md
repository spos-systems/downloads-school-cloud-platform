# المنظومة السحابية للمدارس — حزم التحميل

حزم تحميل المنظومة السحابية للمدارس (SPOS School Cloud Platform) — المنصة
السحابية متعددة المدارس: خادم تستضيفه المدرسة (أو الشركة) عبر Docker، وتطبيقات
سطح المكتب للإدارة والموظفين وأولياء الأمور، مع لوحة مالك للاشتراكات.

## ما الجديد في آخر إصدار (0.4.0) — التطابق مع منظومة المبيعات المرجعية

**ببساطة:** هذا الإصدار يأخذ كل شيء من منظومة المبيعات المرجعية كما طلب المالك:

- **إصلاح جذر شعار الشركة في شريط المهام** — أيقونة المنظومة الآن داخل الحزمة
  بجوار البرنامج بأسلوب المرجع فلا تسقط أبداً.
- **قفل المثيل الواحد** — فلا نسختين تتنازعان قاعدة البيانات.
- **كلب مراقبة الإظهار** — النافذة تظهر إجبارياً بعد 12 ثانية مهما تأخر العرض.
- **شريط نافذة الدخول بزر الإغلاق وحده أقصى اليسار** — الدخول/التسجيل بمقاس
  ثابت لا يُحجَّم ولا يُكبَّر، والشريط الكامل بعد الدخول فقط.
- **أيقونة قائمة التطبيقات وسطح المكتب على لينكس بمسار مطلق** تظهر فوراً في
  كل بيئة — وأيقونات كل الحزم من شعار المنظومة نفسه.

**إصلاح روابط التنزيل (20 ديسمبر 2026):** وسم إصدار 0.4.0 نُشر أولاً بلا
حرف `v` فتعطلت كل روابط التنزيل في مظهر التحديث (كانت ترجع 404) وعلق
المثبّتان عند «جاري تحضير التنزيل…». صُحّح الوسم إلى `v0.4.0` فعادت كل
الروابط تعمل — لا حاجة لإعادة تنزيل المثبّت، اضغطوا «تحديث الآن» مجدداً.

### v0.3.0 — التطبيق المحلي الكامل: نهاية «لا يظهر شيئاً»

**ببساطة:** الإصدار السابق كان قشرة تشير لنطاق غير منشور — **بلا أي خادم ولا
قاعدة بيانات** — فلم يكن يظهر شيء عند فتحها في ويندوز ولم تفتح في لينكس
أصلاً. الآن المنظومة السحابية **تعمل كاملة وبلا إنترنت بعد التثبيت**:

- **خادم المنظومة وقاعدة بيانات PostgreSQL مدمجان داخل التطبيق** — نفس
  التقنية المعتمدة في نسخة الكمبيوتر.
- **أول تشغيل يفتح على إنشاء المدرسة الأولى وحساب مديرها** (بدل صفحة دخول
  لا حسابات لها) — ثم دخول طبيعي برمز مدرستك.
- **نافذة الدخول/التسجيل بمقاس ثابت لا يُحجَّم ولا يُكبَّر — والتكبير بعد
  الدخول تلقائياً** (كمنظومة المبيعات).
- شعار المنظومة الأخضر في شريط المهام + أيقونة قائمة التطبيقات وسطح المكتب
  على لينكس + اختصار سطح المكتب على ويندوز.
- بلا أي حسابات تجريبية (أزرار التجربة لا تظهر أصلاً).
- إصلاح عطل مكتبة تحسين الصور الذي كان يقتل الخادم + 13 مسار API معطلاً.

**التحديث يُثبَّت فوق v0.2.0 بأمان — بياناتكم لا تُمس.**

### v0.2.0 وما قبلها — مثبّتات وقنوات

## التثبيت — الطريقة الموصى بها 🌟

### لينكس (سطر واحد)
```bash
curl -fsSL https://raw.githubusercontent.com/spos-systems/downloads-school-cloud-platform/main/School-Cloud-Linux-Install.sh | sudo bash
```
أو معرّج الواجهة الخفيف (بلا صلاحيات root):
```bash
bash <(curl -fsSL https://github.com/spos-systems/downloads-school-cloud-platform/releases/latest/download/SchoolCloud-Setup-linux-x64.run)
```

### ويندوز — المثبّت الجميل ⭐
حمّلوا المثبّت الصغير وشغّلوه — ينزّل أحدث إصدار ويثبّته تلقائياً:

```
https://github.com/spos-systems/downloads-school-cloud-platform/releases/latest/download/SchoolCloud-Setup.exe
```

## تنزيل مباشر للحزم (v0.1.0)

> **قاعدة النشر (قرار المالك):** كل حزمة تُرفع باسمها المرقّم مرة واحدة، وتوزيع
> أندرويد حصراً عبر قناة المالك — لا تظهر حزمه في المستودعات العامة أبداً.

| الجهاز | الملف |
| --- | --- |
| 🪟 ويندوز — المثبّت الجميل ⭐ | [SchoolCloud-Setup.exe](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SchoolCloud-Setup.exe) |
| 🪟 ويندوز — كامل دون اتصال | [SchoolCloud-Windows-Setup-x64-v0.1.0.exe](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SchoolCloud-Windows-Setup-x64-v0.1.0.exe) |
| 🪟 ويندوز — محمولة | [SchoolCloud-Windows-x64-v0.1.0.zip](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SchoolCloud-Windows-x64-v0.1.0.zip) |
| 🐧 لينكس — المعرّج الخفيف | [SchoolCloud-Setup-linux-x64.run](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SchoolCloud-Setup-linux-x64.run) |
| 🐧 لينكس — كامل دون اتصال | [SchoolCloud-Setup-Offline-linux-x64-v0.1.0.run](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SchoolCloud-Setup-Offline-linux-x64-v0.1.0.run) |
| 🐧 لينكس — المثبّت (أوبونتو/ديبيان) | [SchoolCloud-Linux-x64-v0.1.0.deb](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SchoolCloud-Linux-x64-v0.1.0.deb) |
| 🐧 لينكس — محمولة (أي توزيعة) | [SchoolCloud-Linux-x64-v0.1.0.AppImage](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SchoolCloud-Linux-x64-v0.1.0.AppImage) |
| البصمات | [SHA256SUMS.txt](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0/SHA256SUMS.txt) |

## خادم المدرسة السحابي (Docker)

الخادم ليس ملف تحميل هنا — يُنشأ بأمر واحد على خادم المدرسة من صورة Docker
الرسمية المنشورة آلياً مع كل إصدار، وملفات النشر الكاملة (compose + نسخ احتياطي
PITR + استرجاع) في مستودع النظام:
[spos-systems/school-cloud-platform](https://github.com/spos-systems/school-cloud-platform) —
انظر `docs/cloud/deployment.md`.

## أول تشغيل

1. افتح التطبيق وأدخل عنوان خادم المدرسة السحابي.
2. سجّل الدخول بحساب المدير الذي أنشأه مالك المنظومة.
3. من الإعدادات: بيانات المدرسة والسنة الدراسية والمراحل والصفوف والمواد.

## الدعم

الدعم الفني عبر قنوات شركة صولة للأنظمة (SPOS Systems) المعلنة داخل التطبيق.

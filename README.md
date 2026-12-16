# المنظومة السحابية للمدارس — حزم التحميل

حزم تحميل المنظومة السحابية للمدارس (SPOS School Cloud Platform) — المنصة
السحابية متعددة المدارس: خادم تستضيفه المدرسة (أو الشركة) عبر Docker، وتطبيقات
الأندرويد وسطح المكتب للإدارة والموظفين وأولياء الأمور، مع لوحة مالك للاشتراكات.

> النظام في مرحلة ألفا التجريبية (v0.1.0-alpha.6) — كل الجداول والميزات موجودة
> وتعمل، والإصدار يجمع نتائج مراجعة أمنية معمقة (عزل المدارس، التحقق الحي من
> الجلسات، حدود الخطط، ودقة عشرية كاملة لكل حقول المال).

## ما الجديد في alpha.6 — ببساطة

- 🔒 **عزل بيانات كل مدرسة أُحكم سدّه نهائياً** — لا يمكن لمدرسة الوصول لبيانات
  مدرسة أخرى مهما كانت صلاحية المستخدم.
- 🔑 **الجلسات تُتحقق حياً في كل طلب** — الحظر أو الخروج يسري فوراً على كل الأجهزة.
- ❄️ **تجميد الاشتراك وحدود الخطة مفروضة على كل المسارات** (عدد الطلبة عند الإضافة).
- 💰 **كل حقول المال بدقة عشرية كاملة** — لا فواقد تقريب في الدينار ولا القروش.
- 📲 بطاقة النسخ الاحتياطي في لوحة المالك صارت خلفية مسار حقيقي يعمل، وإشعارات
  اللوحة من قاعدة البيانات، وقنوات التكامل (ليبيانا/المدار/واتساب) صادقة التوصيف.

## التنزيل (v0.1.0-alpha.6)

| المنصة | الملف |
| --- | --- |
| 📱 أندرويد — تطبيق المنظومة (تثبيت مباشر) | [SchoolCloud-Android-0.1.0.apk](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0-alpha.6/SchoolCloud-Android-0.1.0.apk) |
| 🐧 لينكس — المثبّت ⭐ (أوبونتو/ديبيان) | [SchoolCloud-0.1.0.deb](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0-alpha.6/SchoolCloud-0.1.0.deb) |
| 🐧 لينكس — محمول بلا تثبيت (أي توزيعة) | [SchoolCloud-0.1.0.AppImage](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0-alpha.6/SchoolCloud-0.1.0.AppImage) |
| 🪟 ويندوز — حزمة كاملة (zip) | [SchoolCloud-Windows-0.1.0.zip](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0-alpha.6/SchoolCloud-Windows-0.1.0.zip) |
| البصمات | [SHA256SUMS.txt](https://github.com/spos-systems/downloads-school-cloud-platform/releases/download/v0.1.0-alpha.6/SHA256SUMS.txt) |

### 🐧 لينكس — سطر واحد (نُزّل ونتحقق ونثبّت ونضع الاختصار)
```bash
curl -fsSL https://raw.githubusercontent.com/spos-systems/downloads-school-cloud-platform/main/School-Cloud-Linux-Install.sh | sudo bash
```
أو نزّل حزمة `.deb` يدوياً: `sudo apt install ./SchoolCloud-0.1.0.deb`
(AppImage يعمل مباشرة: `chmod +x SchoolCloud-0.1.0.AppImage && ./SchoolCloud-0.1.0.AppImage`)

> ⚠️ مركز تطبيقات أوبونتو الرسومي لا يثبّت ملفات .deb المحلية في الإصدارات الحديثة —
> استخدم سطر الأوامر أعلاه أو المثبّت بسطر واحد.

### 📱 أندرويد
نزّل ملف APK وثبّته مباشرة (فعّلوا «التثبيت من مصادر غير معروفة» عند الطلب) —
النسخة الحالية موقّعة توقيعاً تجريبياً، والنسخة النهائية الموقّعة تُنشر عبر
متجر Google Play عند الإطلاق العام. الحزمة تعمل على أندرويد 7.0 فأحدث.

### 🪟 ويندوز
فك الضغط عن الحزمة وشغّل `SchoolCloud.exe` مباشرة — لا يحتاج تثبيت.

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

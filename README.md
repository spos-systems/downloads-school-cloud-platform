# المنظومة السحابية للمدارس — حزم التحميل

حزم تحميل المنظومة السحابية للمدارس (SPOS School Cloud Platform) — المنصة
السحابية متعددة المدارس: خادم تستضيفه المدرسة (أو الشركة) عبر Docker، وتطبيقات
سطح المكتب للإدارة والموظفين وأولياء الأمور، مع لوحة مالك للاشتراكات.

## ما الجديد في آخر إصدار (v0.1.0) — أول إصدار رسمي بتجربة تثبيت كاملة

**ببساطة:** تثبيت المنظومة صار جميلاً على كل الأجهزة:

- 🪟 **ويندوز — المثبّت الجميل**: ملف `SchoolCloud-Setup.exe` واحد — حمّلوه
  وشغّلوه، ينزّل أحدث إصدار ويثبّته بنفسه بواجهة عربية متحركة وخط Cairo،
  مع تحقق بصمة SHA256 وتنزيل قابل للاستئناف.
- 📦 **نسخة كاملة دون اتصال** لويندوز ولينكس — ملف واحد يحمل كل شيء ويثبّت
  على جهاز بلا إنترنت من وسيط تخزين.
- 🐧 **معرّج لينكس خفيف** بسطر واحد يرحّب بكم بخطوات مرئية ويضع المنظومة
  في قائمة تطبيقاتكم مع أداة إزالة حقيقية.
- 🪶 **الحزمة نحفت 54%**: تنزيل أسرع للمدارس بنفس الوظائف تماماً.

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

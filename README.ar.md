# HeimanHomeHub

**هايمان للذكاء المكاني · مركز سطح المكتب للمنزل الذكي على macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

يجلب HeimanHomeHub تجربة هايمان للمنزل الذكي كاملة إلى جهاز Mac لديك: تحكم فوري بالأجهزة، تسليح الأمن، المشاهد والأتمتة، مخطط ثلاثي الأبعاد ورؤى المنزل — كل ذلك في مركز سطح مكتب بتصميم زجاجي أصيل، دائمًا في شريط القوائم.

> يستضيف هذا المستودع **إصدارات ثنائية فقط** (بدون كود مصدري).

## أبرز المزايا

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## لقطات الشاشة

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## التنزيل

احصل على أحدث إصدار من [الإصدارات](https://github.com/heimanhome/HeimanHomeHub/releases):

| | |
|---|---|
| DMG | موصى به — افتح واسحب **HeimanHomeHub** إلى **التطبيقات** |
| ZIP | محمول — فك الضغط وشغّل |
| SHA256 | المجاميع الاختبارية — تحقق عبر `shasum -a 256 -c SHA256SUMS.txt` |

## المتطلبات

- macOS 12 أو أحدث، Apple Silicon (osx-arm64 أصلي)
- حساب هايمان للمنزل الذكي (هاتف أو بريد إلكتروني)
- أول تشغيل: إذا أبلغ macOS عن مطوّر غير معروف، انقر بزر الفأرة الأيمن على التطبيق → **فتح** (توقيع ad-hoc، غير موثق)

## البداية

1. نزّل وثبّت (انظر أعلاه).
2. شغّل HeimanHomeHub من التطبيقات — التطبيق في **شريط القوائم**.
3. سجّل الدخول بحساب هايمان: تُزامن الأسر والأجهزة والمشاهد وأوضاع الأمن تلقائيًا.
4. اختياري: افتح **الإعدادات → مكونات سطح المكتب** لتثبيت مكونات زجاجية على المكتب وضبط الاختصارات العامة.

## الخصوصية والأمان

- تُحفظ بيانات الدخول مشفرة محليًا (`AES-256-GCM`)؛ لا يُرسل شيء لأي طرف ثالث.
- تُتجاهل أحداث MQTT من أسر أخرى أو أجهزة محذوفة — الإنذارات تعود دائمًا للمنزل المختار.
- الملخص اليومي والتقرير السنوي مرئيان للعائلة فقط.

## الترخيص

توزيع ثنائي فقط. المكونات الخارجية (Noto Sans SC — OFL، أيقونات Lucide — ISC، Three.js — MIT وحزم NuGet MIT) توزَّع وفق تراخيصها الأصلية؛ انظر `THIRD-PARTY-NOTICES.md` و `Licenses/` داخل حزمة التطبيق. شروط التوزيع: [LICENSE](LICENSE).

**أسماء وشعارات Heiman / heySmart علامات لأصحابها ولا تمنحها هذه البرمجية.**

---
© 2026 HeimanHomeHub Contributors

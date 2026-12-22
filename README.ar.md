# محرك تيدي فاكتور لتنظيف وتحسين بيئات التطوير (TidyFactor Cleaner) `v1.4.0`

[![Version](https://img.shields.io/badge/version-1.4.0-blue.svg)](package.json)
[![TidyFactor](https://img.shields.io/badge/TidyFactor-Standard-blue.svg)](https://github.com/tidyfactor)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Platform: Cross-Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-orange.svg)]()
[![Trust & Benchmark](https://img.shields.io/badge/Trust-Card%20%26%20Benchmark-10b981.svg?style=flat-square)](BENCHMARK.md)

[ English ](README.md) • [ العربية ](README.ar.md) • [ فارسی ](README.fa.md) • [ Español ](README.es.md) • [ Português ](README.pt.md) • [ 简体中文 ](README.zh.md) • [ Deutsch ](README.de.md) • [ Français ](README.fr.md)

> **محرك عام وعالمي لتنظيف وتحسين محطات عمل المطورين وبيئات الذكاء الاصطناعي** مبني وفق القواعد الهيكلية الـ 15 لمنهجية TidyFactor وطبقة اتخاذ القرار السياقية (CDL).

---

## 🎯 القيمة الاستثنائية للمطورين

أدوات التنظيف التقليدية غير مخصصة للمطورين: فهي لا تدرك تعاقب إصدارات إضافات المحررات، وتعجز عن التعامل مع العمليات الخلفية العالقة، أو تخاطر بحذف جلسات المتصفح وكلمات المرور.

يقدم `tidyfactor-cleaner` حلاً حتمياً ومتدرجاً مبنياً على حالات استخدام دقيقة:
- **تشخيص فوري دون تجميد القرص**: فحص ذكي وسريع باستخدام روبوكوبي وأوامر النظام يمنع استهلاك الذاكرة عند فحص المسارات العميقة.
- **إزالة التكرار من إضافات المحررات**: كشف الإصدارات المتقادمة من الإضافات وحذفها، وإلغاء إقفال العمليات العالقة (`codex-code-mode-host`, `kilo`) بأمان، وتفريغ حزم VSIX المتراكمة.
- **عزل آمن لكاش المتصفحات متعددة الحسابات**: تفريغ كاش الويب والأكواد المجمعة ومعالجات الرسوميات دون أي مساس بكلمات المرور أو الجلسات النشطة أو المفضلة.
- **تسريع وكلاء الذكاء الاصطناعي**: فحص الخطافات (`hooks.json`) لإلغاء أي بطء في الاستجابة، وحذف آلاف إطارات تسجيلات المتصفح المؤقتة، وضبط مستشعرات فحص الملفات (`watchers`).
- **تنظيف شامل لأطر العمل والمشروعات (Universal Framework Hygiene)**: تفريغ كاش أطر العمل الحديثة (Next.js, Vite, Nuxt, Laravel, Symfony, WordPress) وحاويات Docker ومديري الحزم المعاصرة (PNPM, Bun, Yarn) بنمط استدعاء الأدوات الأصلية أولاً.

---

## ⚡ الأوامر المباشرة

| الأمر | المهمة | الملفات المحمّلة |
| :--- | :--- | :--- |
| `brief` / `audit` | فحص وتصنيف استهلاك التخزين وحساب المساحة الممكن استعادتها | `diagnose-storage.md` + `storage-matrix.md` |
| `ide` / `vscode` | تنظيف الإضافات القديمة وحزم التثبيت وحل إقفال العمليات | `clean-ide.md` + `lock-matrix.md` |
| `browser` | تفريغ كاش متصفحات كروميوم وإيدج بأمان تام لكافة الحسابات | `clean-browser.md` + `safety-matrix.md` |
| `devtools` | تنظيف كاش حزم npm وpnpm وbun وpip وcomposer وcargo وكاش أطر العمل | `clean-devtools.md` + `storage-matrix.md` |
| `agent` | تسريع وكيل Antigravity وحذف تسجيلات المتصفح وضبط المستشعرات | `tune-agent.md` + `agent-tuning.md` |

---

## 🛡️ قواعد الأمان غير القابلة للتفاوض

1. **حماية مطلقة للهويات**: ملفات `Login Data` و`Cookies` و`Bookmarks` و`Preferences` محمية ولا يتم المساس بها نهائياً.
2. **الاستكشاف الذاتي أولاً**: صفر أسئلة للمستخدم حول نظام التشغيل أو المسارات؛ يتم الكشف عنها آلياً.
3. **لا حذف بدون استئذان**: عرض أرقام دقيقة وحسابات واضحة قبل أي عملية حذف.
4. **حماية أصول المشروعات والذكاء الاصطناعي**: حظر قاطع لحذف نماذج وأوزان الذكاء الاصطناعي المحلية (`.gguf`, `.safetensors`)، وأسرار البيئة (`.env`)، والكود وقواعد البيانات.

---

## 📄 الترخيص
مرخص تحت رخصة MIT. جزء من منظومة مهارات TidyFactor.

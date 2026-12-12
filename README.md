# MyBB 1.8.41 — Complete Arabic Language Pack + Auto RTL
# حزمة التعريب الكاملة لـ MyBB 1.8.41 + إضافة التوجيه التلقائي (Auto RTL)

- **Author / المطور:** eCorpLab
- **Official Website & Support / الموقع والدعم الرسمي:** https://ecorplab.xyz
- **Version / الإصدار:** 1.0
- **Compatible With / متوافق مع:** MyBB 1.8.41 (`1841`) & 1.8.x series
- **Direction / الاتجاه:** Native RTL (`rtl = 1`)
- **License / الترخيص:** GPL-3.0

---

## ✨ المميزات (العربية)

- **تعريب شامل بنسبة 100% (أكثر من 7,100 نص):** يغطي واجهة المنتدى، لوحة تحكم العضو (UserCP)، لوحة المشرفين (ModCP)، ولوحة تحكم الإدارة (AdminCP) بالكامل.
- **تعريب كامل لإعدادات المنتدى (Board Settings):** يشمل ترجمة جميع مجموعات وإعدادات لوحة التحكم (29 مجموعة / +260 إعداداً) داخل ملف `admin/config_settings.lang.php`.
- **إضافة التوجيه التلقائي الذكية (`arabrtl.php`):** إضافة خفيفة ومجانية مرفقة مع الحزمة (بدون استعلامات قاعدة بيانات وبدون تعديل أي قوالب)، تقوم بتحميل `rtl.css` وقلب التصميم الافتراضي إلى اليمين لليسار (**RTL**) **فقط** عند تفعيل اللغة العربية—مما يحافظ على سلامة اللغة الإنجليزية في المنتديات ثنائية اللغة.
- **حماية اتجاه الأكواد البرمجية:** تبقى صناديق الأكواد (`[code]` و `[php]`) باتجاه LTR سليم داخل الواجهة العربية حتى لا يتشوه الكود.
- **جودة برمجية مضمونة:** جميع الملفات بترميز `UTF-8` بدون `BOM`، وخالية من الأخطاء البرمجية، مع الحفاظ الكامل على جميع المتغيرات (`{1}`, `{2}`, `%s`).
- **الأشهر الميلادية (الصيغة المغاربية/الجزائرية):** جانفي، فيفري، مارس، أفريل، ماي، جوان، جويلية، أوت، سبتمبر، أكتوبر، نوفمبر، ديسمبر.

---

## ✨ Features (English)

- **100% Complete Coverage (7,100+ Strings):** Full translation for Forum Frontend, User CP, Moderator CP, and Admin CP—built cleanly from MyBB `1.8.41`.
- **Translated Board Settings:** Includes translations for all **29 Board Setting Groups & 260+ settings** inside `admin/config_settings.lang.php`.
- **Bundled Smart Auto-RTL Plugin (`arabrtl.php`):** Zero-query, zero-template-edit plugin that dynamically loads `inc/languages/arabic/rtl.css` **only** when an RTL language (`rtl = 1`) is active. Bilingual forums keep their English LTR layout intact without manual CSS hacks.
- **Clean RTL Details:** Properly mirrors header, welcome panel, postbit (classic & horizontal), star ratings, quote timestamps, and forms while keeping `[code]` / `[php]` blocks LTR.
- **Clean QA:** Verified `UTF-8` (no BOM), zero PHP syntax errors, and 100% intact placeholders (`{1}`, `{2}`, `%s`).
- **Date Format:** Uses Algerian/Maghrebi Gregorian month names (`جانفي، فيفري، مارس...`).

---

## 📦 محتويات الحزمة (Package Structure)

```text
Upload/
└── inc/
    ├── languages/
    │   ├── arabic.php
    │   └── arabic/
    │       ├── index.html
    │       ├── rtl.css
    │       ├── *.lang.php
    │       └── admin/
    │           ├── index.html
    │           └── *.lang.php
    └── plugins/
        └── arabrtl.php

-----------------------------
طريقة التثبيت والتفعيل (Installation)
العربية
فك الضغط عن الملف ثم ارفع محتويات مجلد Upload/ إلى المجلد الرئيسي لمنتداك (بحيث تندمج الملفات داخل مجلد inc/).
تفعيل اللغة في المنتدى:
انتقل إلى: لوحة الإدارة ← الإعدادات ← الإعدادات العامة ← اللغة الافتراضية (Default Language) واختر العربية (Arabic) ثم احفظ الإعدادات.
تفعيل اللغة في لوحة تحكم الإدارة:
انتقل إلى: لوحة الإدارة ← الإعدادات ← تفضيلات لوحة التحكم (العامة) ← لغة لوحة التحكم واختر العربية (Arabic) ثم احفظ الإعدادات.
تفعيل القلب التلقائي للتصميم (RTL):
انتقل إلى: لوحة الإدارة ← الإعدادات ← الإضافات البرمجية (Plugins) واضغط تفعيل (Activate) بجانب إضافة التوجيه التلقائي للعربية (Auto RTL).
-----------------------------

-----------------------------
English
Extract the archive and upload the contents of the Upload/ directory to your MyBB root folder (merging with inc/).
Set Forum Language:
Go to Admin CP → Configuration → Settings → General Configuration → Default Language → select العربية (Arabic) and save.
Set Admin CP Language (Optional):
Go to Admin CP → Configuration → Control Panel Preferences (Global) → Control Panel Language → select العربية (Arabic) and save.
Enable Auto RTL Layout:
Go to Admin CP → Configuration → Plugins and click Activate next to التوجيه التلقائي للعربية (Auto RTL).
🔄 التحديث أو إلغاء التثبيت (Upgrading / Uninstalling)
To disable automatic RTL CSS injection without deleting the language pack, simply Deactivate the Auto RTL plugin in Admin CP → Plugins.
No database tables or core MyBB files are modified.
 الترخيص والدعم (License & Credits)
Released under the GNU General Public License v3.0 (GPL-3.0).
Maintained & published by eCorpLab — https://ecorplab.xyz
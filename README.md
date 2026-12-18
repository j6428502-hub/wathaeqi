# موقع «وثائقي» — النشر على GitHub Pages

موقع عربي ثابت لعرض مهارات إنتاج الفيديو وتنزيلها مجانًا (ملفات ZIP في مجلد `skills/`).
لا يحتاج أي بناء أو أدوات: ارفع الملفات كما هي وفعّل GitHub Pages.

## بنية الملفات

```
index.html          الصفحة الرئيسية
assets/
  logo.png          شعار «وثائقي»
  favicon.png       أيقونة الموقع
  *.jpg             صور معاينة المهارات
skills/
  documentary-satellite.zip
  islamic-animated-shorts.zip
  khaam-whatif.zip
  maven-3d.zip
README.md           هذا الملف
```

## خطوات النشر

1. **أنشئ مستودعًا جديدًا** على GitHub (زر **New repository**)، وسمّه مثلًا `wathaeqi`
   أو `documentary`، واجعله **Public** (عامًا) — GitHub Pages المجاني يحتاج مستودعًا عامًا.
2. **ارفع الملفات**: من صفحة المستودع اختر **Add file ← Upload files**،
   واسحب كل محتويات هذا المجلد ( `index.html` ومجلدَي `assets` و`skills` و`README.md` )
   — المهم أن يكون `index.html` في جذر المستودع، لا داخل مجلد فرعي.
   ثم اضغط **Commit changes**.
3. **فعّل GitHub Pages**: ادخل **Settings ← Pages**، وفي قسم **Build and deployment**
   اختر المصدر **Deploy from a branch**، ثم الفرع **main** والمجلد **/ (root)**، واضغط **Save**.
4. **انتظر دقيقة أو دقيقتين** حتى يظهر رابط الموقع أعلى صفحة **Settings ← Pages**.

## الرابط المتوقع

```
https://USERNAME.github.io/REPO/
```

حيث `USERNAME` اسم حسابك على GitHub و`REPO` اسم المستودع.
مثال: لو حسابك `jalil` والمستودع `wathaeqi` فالرابط: `https://jalil.github.io/wathaeqi/`

> ملحوظة: لو سمّيت المستودع `USERNAME.github.io` بالضبط، يصير الرابط
> `https://USERNAME.github.io/` بدون اسم مستودع بعده.

## كيف تحدّث الموقع لاحقًا؟

- **مهارة جديدة**: ارفع ملفها ZIP إلى مجلد `skills/` (من **Add file ← Upload files**
  داخل المجلد)، وصورة معاينتها إلى `assets/`، ثم عدّل `index.html` وأضف بطاقة جديدة
  بنسخ بطاقة موجودة وتغيير الاسم والوصف والروابط. التعديل من GitHub نفسه:
  افتح `index.html` واضغط أيقونة القلم ✏️ ثم **Commit changes**.
- **تحديث مهارة موجودة**: ارفع ملف ZIP الجديد بنفس الاسم فوق القديم، وحدّث رقم
  الإصدار والحجم في بطاقتها داخل `index.html`.
- كل تعديل يُنشر تلقائيًا بعد دقيقة أو دقيقتين على نفس الرابط، دون أي خطوة إضافية.

## تنبيهات

- أزرار «حمّل مجانًا ZIP» روابط نسبية عادية إلى `skills/*.zip`، فتعمل من أي رابط
  يُنشر عليه الموقع دون تعديل.
- لا تحذف مجلد `skills/` أو تغيّر أسماء ملفات ZIP، وإلا انكسرت أزرار التنزيل.

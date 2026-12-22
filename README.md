# موقع شركة المهندس للعوازل

صفحة واحدة، عربي RTL، من غير أي مكتبات خارجية. الملفات:

- `index.html` — الصفحة
- `styles.css` — التصميم
- `script.js` — قائمة الموبايل + حركة ظهور العناصر
- `assets/fonts/` — خط Cairo (مجاني، رخصة SIL Open Font License)
- `assets/img/` — صور الشغل

## إضافة صور الشغل

حطّ الصور في `assets/img/` بالأسماء دي بالظبط:

```
work-1.jpg  work-2.jpg  work-3.jpg
work-4.jpg  work-5.jpg  work-6.jpg
```

الصفحة هتقرأها لوحدها. أي صورة ناقصة هيفضل مكانها إطار فاضي مكتوب عليه «صورة من شغلنا»،
فمفيش أي صورة وهمية في الموقع. المقاس الأفضل: مربع، 1000 بكسل أو أكتر، أقل من 400 كيلوبايت.

## تعديل الأرقام

الأرقام مكتوبة في `index.html` في 5 أماكن: زرار الهيدر، كارت الهيرو، قسم التواصل، الفوتر،
وشريط الموبايل السفلي — وكمان لينكات `tel:` و`wa.me`. لو الرقم اتغير، غيّره في الخمسة كلهم.

## ملفات السيو (الظهور على جوجل)

- `sitemap.xml` و`robots.txt` في جذر الموقع.
- بيانات الشركة (JSON-LD LocalBusiness) جوّه `index.html`: الاسم، الرقمين، الخدمات، المنطقة (مصر + الجيزة).
- Open Graph وTwitter card للشير على واتساب وفيسبوك، وصورة الشير `assets/img/og-image.jpg` (1200×630).

اللينك النهائي متسجّل خلاص: `https://elmohandes-insulation.github.io/mohandes-insulation-site/`
في `index.html` (canonical + og + schema) وفي `sitemap.xml` و`robots.txt`. لو اسم الريبو اتغير،
بدّل اللينك في الأربع ملفات.

بعد النشر: اعمل Site في [Google Search Console](https://search.google.com/search-console)،
أضف اللينك، وابعت `sitemap.xml`. الظهور على اسم الشركة بياخد من أيام لأسبوعين عادةً.

## النشر على GitHub Pages

الخطوات (من الكمبيوتر، مش من الموبايل):

1. افتح <https://github.com/new> واسم الريبو: `mohandes-insulation-site`، واختار **Public**، واضغط **Create repository**.
2. في الصفحة اللي بعدها اضغط **uploading an existing file**.
3. فك ضغط الـ ZIP، وبعدين اسحب **محتويات** فولدر `mohandes-site` (مش الفولدر نفسه) على الصفحة، واضغط **Commit changes**.
4. من **Settings** → **Pages**: اختار Source = **Deploy from a branch**، وBranch = **main**، والفولدر = **/(root)**، واضغط **Save**.
5. استنى دقيقة–دقيقتين، وافتح: <https://elmohandes-insulation.github.io/mohandes-insulation-site/>

## ملاحظات

- مفيش أي تتبع أو إعلانات أو ملفات كوكيز.
- الخط محمّل من نفس الفولدر، فالصفحة بتفتح من غير إنترنت خارجي.
- الصفحة متوافقة مع الموبايل من 320 بكسل وطالع.

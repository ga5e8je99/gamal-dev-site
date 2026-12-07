# gamal-dev-site

موقع صفحة واحدة بالعربي لجلب عملاء (مواقع، متاجر، أنظمة ERP) — لجمال أحمد.

## الملفات
- `index.html` — الموقع كامل: HTML + CSS + JS في ملف واحد، من غير أي build أو مكتبات.

## تشغيله محليًا
افتح `index.html` في المتصفح مباشرة، أو:

```bash
python3 -m http.server 8080
```

## فورم العميل
الفورم بيبعت على Supabase (جدول `leads`) عن طريق REST، وبعدها بتشوف الطلبات في لوحة الليدز.
المفتاح المستخدم في `index.html` هو `anon` ومصلحته الوحيدة `insert` على جدول `leads` — مش بيقدر يقرأ ولا يعدّل.

القيم في أعلى الـ`<script>`:

```js
var SUPABASE_URL = "...";
var SUPABASE_ANON_KEY = "...";
```

## النشر
الموقع مستضاف على Vercel من الريبو ده. أي commit على `main` بيتنشر تلقائي.

## تعديل المحتوى
كل النصوص في `index.html`. الخدمات في `<section id="services">`، والشغل في `<section id="work">`، والفورم في `<section id="contact">`.

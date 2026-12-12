# أدوات — نسخة احتياطية

مصدر موقع «أدوات»: 71 أداة عربية تعمل في المتصفح (Astro + React).
الموقع: https://site-9v48aa.freebuff.site

## أين الملفات

الأرشيف الكامل محفوظ في تخزين R2 الخاص بالموقع، وليس في هذا المستودع.
حمّله بمفتاح الإحصاءات (`STATS_KEY`):

```bash
curl -H "Authorization: Bearer $STATS_KEY" \
  -o adawat-source.tar.xz \
  https://site-9v48aa.freebuff.site/api/backup

sha256sum adawat-source.tar.xz   # 8708c04d47ea9c0a4dedddcd20bf2e1140794b23419ea29cdbf0d2249849eba9
tar -xJf adawat-source.tar.xz
cd tools-site && npm ci && npm run build
```

الأرشيف (102 كيلوبايت) يحوي: `src/` و`sites/` و`scripts/` والملفات الرسمية.
الصور المولّدة (أيقونات، صور مشاركة، معرض) ليست فيه: تُبنى بـ `node scripts/build-art.mjs`
و`npm run og`، أو تُحمّل من الموقع المنشور.

## لماذا ليس هنا

رفع 134 ملفًا عبر واجهة GitHub يحتاج نقل محتوى كبير. الأرشيف في R2 أنظف وأسرع.
لمن يريد نسخة مستقلة كاملة على GitHub: أضف مفتاحًا في Secrets باسم `GITHUB_TOKEN`
وسأدفع السجل الكامل بكل الملفات.

بتاريخ 2026-12-12.

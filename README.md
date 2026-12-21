# يوم العائلة | واجهة الحجز

[معاينة الموقع](https://mohammedaabakhsh.github.io/familydaybooking/) · [دليل المبرمج](HANDOFF.md) · [نقاط الربط](HANDOFF.md#الربط-المطلوب-قبل-استقبال-حجوزات-حقيقية)

واجهة عربية متجاوبة لاستعراض 12 كوخًا وقسمَي الاستراحة والشاليه. يستطيع الضيف المقارنة وتحديد الموعد واختيار الإضافات ومراجعة التكلفة. تعمل الواجهة ببيانات عرض محلية. لا ترسل حجزًا أو دفعة مالية.

ابدأ من `app/experience.tsx` لتتبع الشاشات و`app/booking/use-booking.ts` لتتبع حالة الحجز. يشرح [دليل المبرمج](HANDOFF.md) مكان تعديل كل قسم وقواعد الأسعار والربط المطلوب للحجز الفعلي.

[المشاركة وربط تطبيق iPhone](HANDOFF.md#مشاركة-الروابط) · [إعدادات العروض والهدايا وربط لوحة التحكم](HANDOFF.md#عروض-حصرية-لفترة-محدودة) · [جرس الإشعارات](HANDOFF.md#جرس-الإشعارات) · [كتالوج العروض التجريبية](app/offers/limited-offer-catalog.ts)

## التشغيل السريع

استخدم Node.js 22.13 أو أحدث وpnpm 11.25.0. اختُبرت النسخة محليًا بإصدار Node.js 24.

```sh
git clone https://github.com/mohammedaabakhsh/familydaybooking.git
cd familydaybooking
pnpm install --frozen-lockfile
pnpm dev:pages
```

افتح الرابط الذي يطبعه Vite، وعادةً يكون `http://127.0.0.1:5173/familydaybooking/`. تعمل نسخة العرض محليًا دون مفاتيح أو حسابات خارجية.

## التحقق من التعديلات

شغّل `pnpm check` ثم `pnpm check:ui` للتحقق من النسخة المبنية. يفتح `pnpm preview:pages` المعاينة المحلية بعد البناء.

| الأمر | النتيجة |
| --- | --- |
| `pnpm check` | فحص TypeScript وESLint والتنسيق ومنطق الحجز ثم بناء نسخة Pages |
| `pnpm check:assets` | فحص مسارات الصور والجولات والخطوط والملفات المكررة وغير المستخدمة |
| `pnpm check:services` | فحص المواصفات والخدمات والتسعير والتواريخ واسترجاع المسودات |
| `pnpm build:pages` | إنتاج الموقع الثابت في `dist-pages/` |
| `pnpm check:ui` | اختبار نسخة Pages المبنية في Chromium على خادم محلي مؤقت |
| `pnpm dev` | تشغيل بيئة تطوير Vinext |
| `pnpm build` ثم `pnpm start` | بناء نسخة Cloudflare وتجربتها محليًا عبر Wrangler |

لاختبار المتصفح، نفّذ `pnpm exec playwright install chromium` مرة واحدة أو عيّن `CHROMIUM_PATH` لمسار Chromium المثبّت. أعد بناء Pages بعد أي تعديل وقبل اختبار الواجهة.

## بنية المشروع والنشر

تستخدم الواجهة React 19 وTypeScript. تستورد كل من `static-site/main.tsx` و`app/page.tsx` الواجهة من `app/experience.tsx`. تُفتح صفحات الإقامة مباشرة بروابط مثل [بيت الدوم 1](https://mohammedaabakhsh.github.io/familydaybooking/#cabin/1). الصور والخطوط والجولات كلها داخل `public/`.

يشغّل تحديث `main` إجراء النشر في `.github/workflows/pages.yml`. يفحص الإجراء المشروع ويبني نسخة GitHub Pages على مسار المستودع. تابع نتيجة كل نشر في [GitHub Actions](https://github.com/mohammedaabakhsh/familydaybooking/actions). يمكن تشغيل الإجراء يدويًا أيضًا.

لتجربة مسار مختلف اضبط `PAGES_BASE_PATH` بالقيمة نفسها عند البناء والمعاينة والاختبار. استخدم `/` عند الاستضافة على جذر النطاق.

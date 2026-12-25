# Noryomi

**A manga, webtoon and comic reader for Android that translates the pages as you read.**

Free. No ads, no account. [العربية بالأسفل ⬇](#العربية)

☕ [Support the developer on Ko-fi](https://ko-fi.com/noryxdev) (optional, everything works without it)

![A Japanese page, then the same page translated to English and to Arabic](screenshots/translation.png)

*A test page drawn for this demo: the Japanese original, then translated to English and to Arabic by the app.*

## Download

| Your phone | File | Size |
| --- | --- | --- |
| **Most phones (recommended)** | [Noryomi-arm64-v8a.apk](https://github.com/Nory-xDev/Noryomi-app/releases/latest/download/Noryomi-arm64-v8a.apk) | about 80 MB |
| Older 32-bit phones | [Noryomi-armeabi-v7a.apk](https://github.com/Nory-xDev/Noryomi-app/releases/latest/download/Noryomi-armeabi-v7a.apk) | about 62 MB |
| Not sure, or the others don't install | [Noryomi-universal.apk](https://github.com/Nory-xDev/Noryomi-app/releases/latest/download/Noryomi-universal.apk) | about 268 MB |

Needs **Android 8.0 or newer**. Checksums are in `SHA256SUMS.txt` on the [releases page](https://github.com/Nory-xDev/Noryomi-app/releases/latest).

## Install

1. Open this page on your phone and tap the file for your phone.
2. Open the downloaded file. If Android asks, allow your browser to **install unknown apps**.
3. Noryomi is not on Google Play, so Play Protect may warn you. Choose **Install anyway** if you trust this download.
4. Open the app and follow the welcome steps: theme, a folder for your library and permissions.

To update, install the new file over the old one. Your library stays.

## Add a source

Noryomi comes with **no sources**. Add an extension store you trust in **Browse → Extensions → ⋮ → Extension stores**,
then install the extensions you want. You can also read files already on your phone with the **Local source**.

## Turn on translation

Translation is **off** after installing.

1. Go to **Settings → Reader → Automatic translation settings** and turn on **Enable translation**. Choose the language
   and the engine there too.
2. Open a chapter: the translation is drawn over the bubbles as you read.
3. To translate a whole chapter in advance, download it first, then tap the translate icon next to it.

It reads **Korean, Japanese, Chinese and English** pages and translates them to **English or Arabic**.

Engines: ML Kit (on the phone, works offline after its models are downloaded), Google, AI services with your own key
(Google Gemini, OpenRouter, Groq, Mistral, Cloudflare), a model on your own computer (LM Studio or Ollama), or copy and
paste. The **User guide** inside the app explains each one.

Machine translation makes mistakes, especially with small, stylised or hand-drawn lettering.

## Also

* Move downloaded chapters to your computer and read them over Wi-Fi. The app explains how to set up the computer.
* Faster downloads, a download check, and a trash for what you delete there.
* Library with categories, tracking, backups and scheduled updates.
* The interface is in English, or in Arabic if your phone or the app is set to Arabic.

| | |
| --- | --- |
| ![More screen](screenshots/more.png) | ![Translation settings](screenshots/translation-settings.png) |

## Good to know

* The app has no ads, no account and no analytics of its own. Google's ML Kit, used to read the pages, may send Google
  usage and performance data.
* When you use an online engine, the text of the page (and, for some AI engines, the page picture) is sent to that
  service under its own terms.
* The app hosts no content and is not affiliated with any content provider. Sources are installed separately, as
  extensions. Please respect the authors and the laws of your country.

## Problems

Open an [issue](https://github.com/Nory-xDev/Noryomi-app/issues) with your phone model, your Android version and what
you did. If the app stopped, use **Share crash logs** on the error screen, and check the file before attaching it, as
issues are public.

## License

Noryomi is built on open-source code under the [Apache License 2.0](LICENSE) and has been modified. It is not affiliated
with the original projects.

Copyright © 2015 Javier Tomás · © 2024 Mihon Open Source Project · © 2026 Noryomi

---

<div dir="rtl">

## العربية

**قارئ مانغا ومانهوا وقصص مصوّرة لأندرويد، يترجم الصفحات أثناء القراءة.**

مجاني، بلا إعلانات ولا حساب.

### التنزيل

| هاتفك | الملف | الحجم |
| --- | --- | --- |
| **أغلب الهواتف (الموصى به)** | [Noryomi-arm64-v8a.apk](https://github.com/Nory-xDev/Noryomi-app/releases/latest/download/Noryomi-arm64-v8a.apk) | نحو 80 ميغا |
| الهواتف القديمة 32-bit | [Noryomi-armeabi-v7a.apk](https://github.com/Nory-xDev/Noryomi-app/releases/latest/download/Noryomi-armeabi-v7a.apk) | نحو 62 ميغا |
| لست متأكداً، أو لم يثبت غيره | [Noryomi-universal.apk](https://github.com/Nory-xDev/Noryomi-app/releases/latest/download/Noryomi-universal.apk) | نحو 268 ميغا |

يحتاج **أندرويد 8.0 أو أحدث**.

### التثبيت

1. افتح هذه الصفحة من هاتفك واضغط على الملف المناسب.
2. افتح الملف بعد تنزيله، وإن طلب أندرويد فاسمح للمتصفح **بتثبيت التطبيقات غير المعروفة**.
3. التطبيق ليس على Google Play، فقد يظهر تحذير من Play Protect. اختر **التثبيت على أي حال** إن كنت تثق بهذا التنزيل.
4. افتح التطبيق واتبع خطوات الترحيب: المظهر، ومجلد المكتبة، والأذونات.

للتحديث: ثبّت الملف الجديد فوق القديم، ومكتبتك تبقى.

### إضافة مصدر

التطبيق يأتي **بلا أي مصدر**. أضف مستودع إضافات تثق به من **تصفح ← الإضافات ← ⋮ ← Extension stores**، ثم ثبّت الإضافات التي تريدها.
وتستطيع أيضاً قراءة ملفات موجودة على هاتفك من **المصدر المحلي**.

### تشغيل الترجمة

الترجمة **مُطفأة** بعد التثبيت.

1. ادخل إلى **الإعدادات ← القارئ ← إعدادات الترجمة التلقائية** وشغّل **تفعيل الترجمة**. واختر اللغة والمحرّك من المكان نفسه.
2. افتح أي فصل: تظهر الترجمة فوق الفقاعات أثناء القراءة.
3. لترجمة فصل كامل مسبقاً: نزّله أولاً، ثم اضغط على أيقونة الترجمة بجانبه.

يقرأ الصفحات **الكورية واليابانية والصينية والإنجليزية** ويترجمها إلى **العربية أو الإنجليزية**.

المحرّكات: ML Kit (على الهاتف، يعمل بلا إنترنت بعد تنزيل نماذجه)، وGoogle، وخدمات الذكاء بمفتاحك (Gemini وOpenRouter
وGroq وMistral وCloudflare)، ونموذج على حاسوبك (LM Studio أو Ollama)، أو النسخ واللصق. و**دليل الاستخدام** داخل التطبيق
يشرح كل واحد.

الترجمة الآلية تخطئ، خصوصاً مع الخط الصغير أو المزخرف أو المرسوم باليد.

### للعلم

* التطبيق بلا إعلانات ولا حساب ولا إحصاءات خاصة به. ومكتبة ML Kit من Google التي تقرأ الصفحات قد ترسل إلى Google بيانات
  استخدام وأداء.
* عند استعمال محرّك عبر الإنترنت يُرسل نص الصفحة (ومع بعض محرّكات الذكاء صورتها) إلى تلك الخدمة وفق شروطها.
* التطبيق لا يستضيف أي محتوى ولا علاقة له بأي مزوّد محتوى. المصادر تُثبَّت منفصلة كإضافات. احترم حقوق المؤلفين وقوانين بلدك.

☕ [ادعم المطوّر على Ko-fi](https://ko-fi.com/noryxdev) — التبرع اختياري، وكل شيء يعمل بدونه.

</div>

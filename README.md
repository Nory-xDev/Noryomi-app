# Noryomi — Manga, Manhwa & Webtoon Reader and Translator for Android

**Noryomi is a free Android manga reader with a built-in translator.** It translates Japanese manga, Korean manhwa,
Chinese manhua and English comics into **Arabic or English** while you read.

Free. No ads, no account. [Website](https://nory-xdev.github.io/Noryomi-app/) · [Download](#download) · [العربية بالأسفل ⬇](#العربية)

☕ [Support the developer on Ko-fi](https://ko-fi.com/noryxdev) (optional, everything works without it)

| Before | After |
| :---: | :---: |
| <img src="screenshots/before.jpg" width="360" alt="A manhwa page in English"> | <img src="screenshots/after.jpg" width="360" alt="The same page translated to Arabic by Noryomi"> |

*The same page before and after. Here the original text is left faintly visible; by default it is hidden completely.*

**Contents:** [Download](#download) · [Install](#install) · [How translation works](#how-translation-works) ·
[Engines](#choose-an-engine) · [Missing chapters](#find-missing-chapters) · [Downloads and library](#downloads-and-library) · [Common problems](#common-problems) ·
[Questions](#questions)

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
then install the extensions you want. Then open **Browse → Sources**, search for a series and add it to your library.
You can also read files already on your phone with the **Local source**.

## How translation works

The app reads the text in the bubbles from the page picture, translates it, and writes the translation over the same
bubble. A translated page is saved, so it is not translated again.

1. Go to **Settings → Reader → Automatic translation settings** and turn on **Enable translation**. Choose the language
   and the engine there too.
2. Open a chapter. Tap the middle of the screen to show the buttons; the **translation button (文A)** shows or hides the
   translation.
3. A small badge says what is happening: reading the text, translating, or waiting for the internet or a limit.

### Choose an engine

| Engine | What you need | What you get |
| --- | --- | --- |
| **ML Kit** (on the phone) | Nothing; works offline after its models are downloaded | Fast, but literal and weak |
| **Google** | Internet, no setup | Good, but it does not follow the story or recognise names |
| **AI** | A free key from Gemini, OpenRouter, Groq, Mistral or Cloudflare | The best: follows who is speaking and remembers names |
| **Your computer** | LM Studio or Ollama on the same Wi-Fi | No daily limit; needs a good graphics card (8 GB or more) |
| **Manual** | The ChatGPT or Gemini app | AI quality with no key, by copy and paste |

Free keys have daily limits set by those companies. Add several keys and the app moves between them by itself.

### Get a free Gemini key

1. Open [Google AI Studio](https://aistudio.google.com/apikey) and sign in with a Google account.
2. Tap **Create API key**, then copy it.
3. In the app: **AI keys → Add key → Google Gemini**, paste and save. The app checks it at once.

Do not share your key or show it in a picture.

### Translate with your computer

1. Install LM Studio and download a translation model.
2. In its **Developer** tab, start the server and turn on **Serve on Local Network**.
3. In the app: **AI keys → Add key → My computer**, and enter the address, for example `192.168.1.20:1234`.

### Manual translation

1. Set the engine to **Manual** and open a chapter. A card appears with a batch of bubbles.
2. Tap **Share**, send the message as it is to ChatGPT or Gemini, and copy the whole reply.
3. Back in the app, tap **Paste reply**, then **Apply**.

### Translate before you read

* **Translate automatically after download:** downloaded chapters are translated in the background.
* On a series page: **⋮ → Translate downloaded chapters**, or long-press chapters and tap the translate button.
* The circle next to a chapter shows its state, and the **Translation queue** shows what is waiting and why.

### Character names and genders

* AI engines note the names they meet and whether each character is a man or a woman, so later chapters stay
  consistent. **Translation memory** keeps them for each series: correct a name or a gender once.
* **Learn from a translated copy** teaches the app a series' names from a copy that is already translated.
* **Automatic correction** (optional) fixes earlier unread pages when a name or gender is learned late.
* You can turn character names off, or treat unknown characters as men.

### Second text reader

For English pages you can download a second reader inside the app. It reads doubtful bubbles again and keeps the better
reading.

### Fixes

* In the reader: retranslate a page or a chapter, switch the engine, or set the text language if the app guessed wrong.
* The description of a series can be translated from its page.
* Chapters the phone translated because the internet dropped or the keys ran out are translated again later by your
  engine.

### How it looks

Choose the translation font, its size, and how much of the original text stays visible behind it.

## Find missing chapters

A series with gaps? On its page: **⋮ → Find missing chapters**.

1. The app searches your installed Arabic sources and checks that each chapter really opens.
2. If you agree, it searches English sources too.
3. You tick the entries that are the same work and see the list before anything is added.

Added chapters are marked with **⇄** and their source. English ones have a translate button. When your own source later
publishes the chapter, it takes its place.

## Downloads and library

* **Several chapters at once** from the same source (2 or 3 is usually safe; a high number can get you blocked).
* **Download check** finds missing, duplicate and broken downloads, and what you delete there goes to a **trash** first.
* **Chapters on your computer:** move downloaded chapters to it to free space, and read them over Wi-Fi. The next
  chapters are copied to the phone while you read. The app explains how to set up the computer.
* Library with categories, tracking, backups and scheduled updates. Backups also keep saved translations and names
  (they do not yet keep chapters added from other sources).
* The interface is in English, or in Arabic if your phone or the app is set to Arabic.

## Common problems

* **Waiting for a limit:** your keys reached their daily limit. Add a key, turn on ML Kit as a fallback, or wait.
* **Key rejected:** it was copied incompletely or deleted on the company's site. Add it again.
* **No translation on a page:** it may have no text, or the text language is wrong. Set it from the reader menu.
* **The computer does not answer:** is the server running, and is the phone on the same Wi-Fi?

Every translation setting has a **(?)** button, and the app has a full **Translation guide**.

## Questions

**Can it translate manga to Arabic?** Yes. It reads Japanese, Korean, Chinese and English pages and draws the Arabic or
English text over the bubbles.

**Is it free?** Yes, with no ads and no account. Some AI engines need your own key, under that service's terms.

**Does translation work offline?** With the ML Kit engine, after its models are downloaded, for chapters that are already
on your phone.

**Is there an iPhone version or a Google Play page?** No. Noryomi is an Android APK, for Android 8.0 or newer.

**Does it include manga?** No. It comes with no sources and hosts no content.

## Good to know

* Machine translation makes mistakes, especially with small, stylised or hand-drawn lettering.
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

### Noryomi: قارئ ومترجم مانجا ومانهوا للأندرويد

**تطبيق أندرويد لقراءة المانجا (المانغا) والمانهوا والويبتون، يترجمها إلى العربية أثناء القراءة** — من اليابانية والكورية
والصينية والإنجليزية.

مجاني، بلا إعلانات ولا حساب. [الموقع](https://nory-xdev.github.io/Noryomi-app/ar/)

| قبل | بعد |
| :---: | :---: |
| <img src="screenshots/before.jpg" width="360" alt="صفحة مانهوا بالإنجليزية"> | <img src="screenshots/after.jpg" width="360" alt="الصفحة نفسها مترجمة إلى العربية بتطبيق Noryomi"> |

*الصفحة نفسها قبل الترجمة وبعدها. هنا تُرك النص الأصلي ظاهراً بخفّة، والإعداد الافتراضي يخفيه تماماً.*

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

التطبيق يأتي **بلا أي مصدر**. أضف مستودع إضافات تثق به من **تصفح ← الإضافات ← ⋮ ← Extension stores**، ثم ثبّت الإضافات
التي تريدها. بعدها افتح **تصفح ← المصادر**، وابحث عن العمل وأضفه إلى المكتبة. وتستطيع أيضاً قراءة ملفات على هاتفك من
**المصدر المحلي**.

### كيف تعمل الترجمة

يقرأ التطبيق نص الفقاعات من صورة الصفحة، ثم يترجمه، ثم يكتب الترجمة فوق الفقاعة نفسها. الصفحة المترجمة تُحفظ فلا تُترجم
مرة ثانية.

1. ادخل إلى **الإعدادات ← القارئ ← إعدادات الترجمة التلقائية** وشغّل **تفعيل الترجمة**، واختر اللغة والمحرّك.
2. افتح أي فصل واضغط وسط الشاشة لتظهر الأزرار. **زر الترجمة (文A)** يُظهرها أو يُخفيها.
3. شارة صغيرة تقول ما يحدث: يقرأ النص، أو يترجم، أو ينتظر الإنترنت أو الحصة.

### أي محرّك أختار؟

| المحرّك | ما تحتاجه | ما تحصل عليه |
| --- | --- | --- |
| **ML Kit** (على الهاتف) | لا شيء، ويعمل بلا إنترنت بعد تنزيل نماذجه | سريع لكنه حرفي وضعيف |
| **Google** | إنترنت فقط | جيد، لكنه لا يفهم القصة ولا يميّز الأسماء |
| **الذكاء الاصطناعي** | مفتاح مجاني من Gemini أو OpenRouter أو Groq أو Mistral أو Cloudflare | الأفضل: يفهم من يتكلم ويحفظ الأسماء |
| **حاسوبك** | LM Studio أو Ollama على نفس الواي فاي | بلا حد يومي، ويحتاج بطاقة رسوميات جيدة (8 GB أو أكثر) |
| **يدوي** | تطبيق ChatGPT أو Gemini | جودة الذكاء بلا مفتاح، بالنسخ واللصق |

المفاتيح المجانية لها حدّ يومي تضعه تلك الشركات. أضف عدة مفاتيح فينتقل التطبيق بينها وحده.

### كيف تحصل على مفتاح Gemini مجاني

1. افتح [Google AI Studio](https://aistudio.google.com/apikey) وسجّل الدخول بحساب Google.
2. اضغط **Create API key** ثم انسخ المفتاح.
3. في التطبيق: **مفاتيح الذكاء الاصطناعي ← إضافة مفتاح ← Google Gemini**، الصق واحفظ. يفحصه التطبيق فوراً.

لا تشارك مفتاحك ولا تنشره في صورة.

### الترجمة بحاسوبك

1. ثبّت LM Studio ونزّل فيه نموذج ترجمة.
2. من تبويب **Developer** شغّل الخادم وفعّل **Serve on Local Network**.
3. في التطبيق: **مفاتيح الذكاء الاصطناعي ← إضافة مفتاح ← حاسوبي**، واكتب العنوان، مثلاً `192.168.1.20:1234`.

### الترجمة اليدوية

1. اختر محرّك **يدوي** وافتح فصلاً، فتظهر بطاقة فيها دفعة من الفقاعات.
2. اضغط **مشاركة** وأرسل الرسالة كما هي إلى ChatGPT أو Gemini، ثم انسخ الرد كاملاً.
3. ارجع إلى التطبيق واضغط **لصق الرد** ثم **تطبيق**.

### ترجمة الفصول قبل قراءتها

* **ترجمة تلقائية بعد التنزيل:** الفصول المنزَّلة تُترجم في الخلفية.
* من صفحة العمل: **⋮ ← ترجمة الفصول المنزّلة**، أو اضغط مطولاً على فصول ثم زر الترجمة.
* الدائرة بجانب الفصل تبيّن حالته، و**قائمة الترجمة** تعرض ما ينتظر ولماذا.

### أسماء الشخصيات وجنسها

* محرّكات الذكاء تسجّل الأسماء وهل الشخصية ذكر أم أنثى، فتبقى الفصول التالية متسقة. **ذاكرة الترجمة** تحفظها لكل عمل:
  صحّح الاسم أو الجنس مرة واحدة.
* **تعلّم من نسخة مترجمة** يعلّم التطبيق أسماء العمل من نسخة مترجمة مسبقاً.
* **التصحيح التلقائي** (اختياري) يصحّح الصفحات السابقة غير المقروءة حين يُعرف اسم أو جنس متأخراً.
* يمكنك إطفاء استعمال الأسماء، أو اعتبار المجهول ذكراً.

### القارئ الثاني للنص

لصفحات الإنجليزية يمكنك تنزيل قارئ ثانٍ من داخل التطبيق، يعيد قراءة الفقاعات المشكوك فيها ويأخذ القراءة الأفضل.

### التصحيح

* من القارئ: أعد ترجمة صفحة أو فصل، أو بدّل المحرّك، أو حدّد لغة النص إن أخطأ التطبيق.
* وصف العمل (القصة) يمكن ترجمته من صفحته.
* ما ترجمه الهاتف لانقطاع الإنترنت أو نفاد المفاتيح يُعاد لاحقاً بمحرّكك.

### شكل الترجمة

اختر خط الترجمة وحجمه، ومقدار ظهور النص الأصلي خلفها.

### البحث عن الفصول الناقصة

العمل فيه فصول مفقودة؟ من صفحته: **⋮ ← ابحث عن الفصول الناقصة**.

1. يبحث التطبيق في مصادرك العربية المثبّتة ويتأكد أن كل فصل يُفتح فعلاً.
2. وإن وافقت يبحث في المصادر الإنجليزية أيضاً.
3. تؤشّر على ما هو العمل نفسه، وترى القائمة قبل إضافة أي شيء.

الفصول المضافة عليها علامة **⇄** واسم مصدرها، وعلى الإنجليزية زر الترجمة. وحين ينشر مصدرك الأصلي الفصل يأخذ مكانها.

### التنزيل والمكتبة

* **عدة فصول معاً** من المصدر نفسه (2 أو 3 آمن غالباً، والرقم الكبير قد يجعل الموقع يحظرك).
* **فحص التنزيلات** يجد الناقص والمكرر والتالف، وما تحذفه منه يذهب إلى **سلة المحذوفات** أولاً.
* **فصول على الحاسوب:** انقل الفصول المنزَّلة إليه لتوفير المساحة واقرأها عبر الواي فاي. وتُنسخ الفصول التالية إلى الهاتف
  أثناء القراءة. التطبيق يشرح كيف تجهّز الحاسوب.
* مكتبة بفئات وتتبّع ونسخ احتياطي وتحديثات مجدولة. النسخة الاحتياطية تحفظ الترجمات والأسماء أيضاً (ولا تحفظ بعدُ
  الفصول المضافة من مصادر أخرى).
* الواجهة بالعربية أو الإنجليزية.

### مشاكل شائعة

* **بانتظار الحد:** مفاتيحك وصلت حدها اليومي. أضف مفتاحاً، أو فعّل ML Kit بديلاً، أو انتظر.
* **المفتاح مرفوض:** نُسخ ناقصاً أو حُذف من موقع الشركة. أضفه من جديد.
* **لا تظهر ترجمة لصفحة:** ربما لا نص فيها، أو لغة النص خاطئة. حدّدها من قائمة القارئ.
* **الحاسوب لا يجيب:** هل الخادم يعمل؟ وهل الهاتف على نفس الواي فاي؟

كل إعداد للترجمة بجانبه زر **(؟)**، وفي التطبيق **دليل ترجمة** كامل.

### أسئلة شائعة

**هل يترجم المانجا إلى العربية؟** نعم، يقرأ الصفحات اليابانية والكورية والصينية والإنجليزية ويكتب الترجمة العربية فوق
الفقاعات.

**هل هو مجاني؟** نعم، بلا إعلانات ولا حساب. وبعض محرّكات الذكاء تحتاج مفتاحك أنت وفق شروط خدمتها.

**هل تعمل الترجمة بلا إنترنت؟** بمحرّك ML Kit بعد تنزيل نماذجه، للفصول المنزَّلة على الهاتف.

**هل له نسخة للآيفون أو صفحة على Google Play؟** لا، هو ملف APK لأندرويد 8.0 أو أحدث.

**هل يحتوي على مانجا؟** لا، يأتي بلا أي مصدر ولا يستضيف أي محتوى.

### للعلم

* الترجمة الآلية تخطئ، خصوصاً مع الخط الصغير أو المزخرف أو المرسوم باليد.
* التطبيق بلا إعلانات ولا حساب ولا إحصاءات خاصة به. ومكتبة ML Kit من Google التي تقرأ الصفحات قد ترسل إلى Google بيانات
  استخدام وأداء.
* عند استعمال محرّك عبر الإنترنت يُرسل نص الصفحة (ومع بعض محرّكات الذكاء صورتها) إلى تلك الخدمة وفق شروطها.
* التطبيق لا يستضيف أي محتوى ولا علاقة له بأي مزوّد محتوى. المصادر تُثبَّت منفصلة كإضافات. احترم حقوق المؤلفين وقوانين بلدك.

☕ [ادعم المطوّر على Ko-fi](https://ko-fi.com/noryxdev) — التبرع اختياري، وكل شيء يعمل بدونه.

</div>

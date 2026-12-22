# سجل التغييرات / Changelog

## 1.0.11 (2026-12-23)

- خيار جديد في التنظيف الأساسي: "كاش برامج الألعاب" لـ Epic و Battle.net و GOG Galaxy و Ubisoft Connect. يمسح بس المجلدات اللي اسمها كاش، فالألعاب وتسجيل الدخول والإعدادات ما تنمس، وإذا البرنامج مفتوح يتخطاه.
- خيار جديد في التنظيف العميق، مطفي افتراضياً: "ملفات تثبيت تعريفات كرت الشاشة". يمسح C:\NVIDIA و C:\AMD اللي تبقى بعد تثبيت التعريف، وملفات التعريفات اللي نزّلها تطبيق NVIDIA (لو احتاجها ينزّلها من جديد). التعريف المثبّت ما ينمس.
- كاش المتصفحات صار يشمل Opera و Opera GX و Vivaldi، بنفس الطريقة: الكاش بس، بدون كلمات السر والسجل والكوكيز.
- كاش البرامج صار يمسح كاش كرت الشاشة حق Discord بعد.

- New Basic option: "Game launcher caches" for Epic, Battle.net, GOG Galaxy and Ubisoft Connect. It removes only folders named as caches, so games, sign-ins and settings are not touched, and a launcher that is open is skipped.
- New Deep option, off by default: "Graphics driver installer leftovers". It removes C:\NVIDIA and C:\AMD, which stay behind after a driver install, and the driver files the NVIDIA app downloaded (it downloads them again if needed). The installed driver is not touched.
- Browser caches now include Opera, Opera GX and Vivaldi, the same way: cache only, no passwords, history or cookies.
- App caches now also clear Discord's GPU caches.

## 1.0.10 (2026-12-22)

- زر "تنظيف عميق" صار يشغّل Prefetch بعد، لأن Prefetch انتقل لقسم التنظيف العميق. وزر "الأساسي" يحدد قسم التنظيف الأساسي كله وبس.

- "Deep clean" now turns Prefetch on too: Prefetch moved to the Deep cleaning section. "Basic" selects the whole Basic cleaning section and nothing else.

## 1.0.9 (2026-12-22)

- شلنا صفحتي المعالج وكرت الشاشة. لو كنت مشغّل خطة الأداء العالي من البرنامج تبقى زي ما هي، وتغيّرها من إعدادات الطاقة في ويندوز أو ترجع خطتك القديمة لو حذفت البرنامج. وتسكير برامج الخلفية كل فترة وقف معها.
- تحسين الذاكرة صار ما يفرّغ ذاكرة البرنامج اللي قدامك (اللعبة مثلاً) ولا K-Clean نفسه ولا برامج الشاشة والصوت، ويمسح الكاش قبل ما يفرّغ البرامج بدل بعدها، فاللي ينسحب من البرامج يرجع لها بسرعة لو احتاجته.
- التحسين التلقائي يشتغل بالخلفية بدون نافذة ولا إشعار، وأخف من "حسّن الآن"، ولو فيه لعبة أو فيديو بملء الشاشة ما يمسح الكاش ولا يكتب على القرص.
- لما يكون التحسين التلقائي شغال، زر الإغلاق يخلي البرنامج جنب الساعة عشان يكمل شغله. وإذا فتحته وهو شغال يرجع نفس البرنامج بدل ما تنفتح نسخة ثانية.
- رسالة الخطأ اللي كانت ممكن تطلع فوق الألعاب انشالت. الأخطاء، وأي مرة تعلّق فيها النافذة أكثر من ثانيتين، تنكتب في `%LOCALAPPDATA%\K-Clean\k-clean.log`.

- The CPU and Graphics card pages are gone. If you turned on High performance from K-Clean it stays on; change it in Windows power settings, or uninstall K-Clean to get your previous plan back. Closing background apps on a timer stopped with them.
- Memory optimization no longer empties the memory of the app in front of you (a game, say), K-Clean itself, or the display and audio processes. It purges the cache before trimming apps instead of after, so what it takes from an app comes back quickly if the app needs it.
- Auto optimize runs quietly in the background with no window and no notification, is lighter than Optimize now, and never purges the cache or writes to disk while a game or video is full screen.
- While auto optimize is on, closing the window keeps K-Clean in the tray so it can keep working. Opening K-Clean again brings that copy back instead of starting a second one.
- The error message box that could appear over games is gone. Errors, and any time the window stops responding for more than two seconds, are written to `%LOCALAPPDATA%\K-Clean\k-clean.log`.

## 1.0.8 (2026-12-07)

- أمان: "مخلفات التحديث على كل الأقراص" ما عاد يمسح مجلد Temp و tmp في جذر الأقراص، لأنها ممكن تكون مجلدات للمستخدم.
- أمان: "فحص كل الأقراص" صار يحذف بس ملفات .tmp و Thumbs.db الأقدم من يوم، وما يدخل AppData ومجلدات الألعاب والمشاريع. ما عاد يحذف .dmp و .chk وملفات ~$ حق Office.
- التحديث التلقائي يستخدم بصمة SHA-256 اللي يحسبها GitHub للملف، وما يثبّت أي تحديث بدون بصمة.
- إلغاء التثبيت يسكّر البرنامج لو شغال، ويشيل التشغيل مع ويندوز، ويرجّع خطة الطاقة القديمة.
- بعد تنظيف كاش التحديثات ترجع خدمة BITS تشتغل.
- Prefetch صار مطفي افتراضياً.
- المساحة المحررة من السلة ونقاط الاستعادة و DISM تنحسب من كل الأقراص.
- زر الأداء العالي ما عاد ينسى خطة الطاقة القديمة لو ضغطته مرتين.
- الشاشة السودا اللي كانت تطلع مع تشغيل الجهاز: البرنامج يبدأ مخفي جنب الساعة بدون ما تطلع نافذة سودا.

- Safety: "Update leftovers on all drives" no longer wipes Temp and tmp folders at drive roots, which can be user folders.
- Safety: "Scan all drives" now removes only .tmp and Thumbs.db files older than a day and skips AppData, game and code folders. It no longer deletes .dmp, .chk or Office ~$ files.
- Updates use GitHub's own SHA-256 of the installer, and an update without a checksum is never installed.
- Uninstall closes a running K-Clean, removes the startup task and restores your previous power plan.
- The BITS service is started again after the Windows Update cache cleanup.
- Prefetch cleanup is now off by default.
- Space freed by the Recycle Bin, restore points and DISM is counted on every drive.
- The High performance switch keeps your previous power plan when pressed twice.
- Fix: a black window no longer appears at Windows startup. K-Clean now starts hidden in the tray.

## 1.0.7 (2026-12-03)

- إصلاح الشاشة السودا اللي كانت تطلع أحياناً لما تفتح البرنامج من جنب الساعة أو بعد قفل الجهاز أو السكون.
- Fix: the window sometimes turned black when opened from the tray or after lock or sleep, mostly on PCs with two GPUs or virtual displays.

## 1.0.6 (2026-12-02)

- صفحتين جديدة: المعالج وكرت الشاشة.
- New CPU and Graphics card pages.

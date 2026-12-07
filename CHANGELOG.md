# سجل التغييرات / Changelog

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

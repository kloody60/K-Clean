# دليل استخدام K-Clean / K-Clean User Guide

النسخة: 1.0.8 · Version 1.0.8

[العربي](#العربي) · [English](#english)

---

## العربي

### قبل ما تبدأ

- K-Clean يحتاج صلاحية مدير عشان يوصل لمجلدات النظام. أول ما تشغله يطلب منك موافقة ويندوز.
- التنظيف يحذف ملفات. أول مرة، اضغط **فحص بدون حذف** عشان تشوف وش بيتحذف وكم المساحة، وبعدها اضغط **ابدأ التنظيف**.
- أي شي في صفحة التنظيف ينحذف نهائياً، ما يروح لسلة المحذوفات. الحذف من صفحة **تحليل المساحة** يروح للسلة إلا لو اخترت "حذف نهائي".

### الصفحات

البرنامج فيه خمس صفحات من الأزرار اللي فوق:

| الصفحة | وش تسوي |
|---|---|
| التنظيف | تختار وش تنظف وتشغّل التنظيف أو الفحص |
| تحليل المساحة | يوريك أي مجلد وأي ملف ماكل مساحة قرصك |
| الذاكرة | يفضّي الرام بضغطة، أو تلقائياً |
| المعالج | معلومات المعالج، وتسكير برامج الخلفية اللي تختارها، وخطة الطاقة |
| كرت الشاشة | معلومات الكرت، ومسح كاش الشيدرات |

### صفحة التنظيف

فوق تشوف كل أقراصك والمساحة الفاضية فيها. تحت فيه أزرار سريعة: **الأساسي** يحدد الخيارات الآمنة، **تنظيف عميق** يحدد كل شي ما عدا الحساس، **تحديد الكل** و **إلغاء التحديد**.

#### التنظيف الأساسي

| الخيار | وش يحذف | ملاحظة |
|---|---|---|
| الملفات المؤقتة | مجلد Temp حقك و Windows\Temp | الملفات المفتوحة تنتخطى |
| كاش تحديثات ويندوز | SoftwareDistribution\Download | يوقف خدمة التحديث لحظات ويرجّعها |
| Prefetch | ملفات تسريع فتح البرامج | مطفي افتراضياً، لأن البرامج تفتح أبطأ أول مرة بعده |
| كاش الصور المصغرة والأيقونات | كاش المستكشف | يتبني من جديد |
| كاش المتصفحات | كاش Chrome و Edge و Brave و Firefox | ما يلمس كلمات السر ولا السجل ولا الكوكيز |
| كاش الشيدرز | كاش DirectX و NVIDIA و AMD | أول تشغيل للعبة ممكن يكون أبطأ شوي |
| كاش البرامج | npm و pip و VS Code و Discord و Steam | |
| تقارير الأعطال | CrashDumps و WER و Minidump | |
| سلة المحذوفات | السلة في كل الأقراص | ما ترجع |
| كاش Steam على كل الأقراص | shadercache و temp داخل steamapps | الألعاب والـ workshop ما تنمس |

#### التنظيف العميق

| الخيار | وش يسوي | ملاحظة |
|---|---|---|
| Disk Cleanup الكامل | يشغّل cleanmgr بكل الفئات ما عدا Downloads | ياخذ دقائق |
| تنظيف مخزن مكونات ويندوز (DISM) | يحذف نسخ التحديثات القديمة | بعده ما تقدر تلغي تثبيت التحديثات القديمة |
| سجلات ويندوز | Windows\Logs و Panther | |
| كاش Delivery Optimization | ملفات مشاركة التحديثات | |
| كاش تطبيقات المتجر | TempState و INetCache للتطبيقات | |
| ملفات dump الكبيرة | MEMORY.DMP و LiveKernelReports | تحتاجها بس لو تحلل شاشة زرقا |
| مخلفات التحديث على كل الأقراص | $Windows.~BT و $Windows.~WS و found.* | |
| فحص كل الأقراص | ملفات .tmp و Thumbs.db | بس الأقدم من يوم، وما يدخل Windows و Program Files و AppData ومجلدات الألعاب والمشاريع |
| تنظيف الرامات | يفضّي الرام | البرامج ممكن تبطى لحظة |

#### خيارات حساسة

هذي تطلع لها رسالة تأكيد، وما تقدر ترجعها:

- **مسح سجلات الأحداث**: يمسح كل سجلات Event Viewer.
- **نقاط الاستعادة**: يحذف كل نقاط استعادة النظام. بعدها ما تقدر ترجع الجهاز لتاريخ قديم.
- **كاش المطورين**: gradle و nuget و huggingface. ينزل من جديد لما تحتاجه، وممكن يكون كبير.

### صفحة تحليل المساحة

اختر قرص أو مجلد واضغط فحص. تطلع لك شجرة المجلدات مرتبة من الأكبر. تقدر:

- تضغط على أي عمود عشان ترتب فيه.
- تسوي كليك يمين على أي ملف أو مجلد: فتح، فتح مكانه، نسخ المسار، إعادة تسمية، فتح PowerShell هنا، قائمة ويندوز الكاملة، وحذف.
- `Del` يرسل للسلة، و `Shift+Del` يحذف نهائياً.
- تشوف أكبر 300 ملف، وتبحث، وتصدّر النتيجة CSV.

### صفحة الذاكرة

- **حسّن الآن** يفضّي الرام بثلاث طرق تقدر تختارها: تفريغ ذاكرة البرامج، مسح قائمة Standby، و Defrag.
- **التحسين التلقائي**: لما الرام تنزل تحت نسبة تحددها، أو كل فترة، وبس لما المعالج فاضي.
- تقدر تخلي نسبة الرام تطلع على أيقونة البرنامج جنب الساعة، وتحط اختصار لوحة مفاتيح، وتشغّله مع ويندوز.

### صفحة المعالج

- تعرض اسم المعالج والاستخدام والسرعة وعدد الأنوية والخيوط ومدة التشغيل وخطة الطاقة.
- **برامج الخلفية**: قائمة البرامج اللي شغالة بدون نافذة. حدد اللي تبي تسكّرها واضغط **حسّن الآن**. برامج النظام والحماية والتعريفات ما تطلع في القائمة، والبرامج اللي فاتحها قدامك ما تتسكر.
- **خطة الأداء العالي**: تخلي المعالج يشتغل بسرعته الكاملة. لما تطفيها يرجع لخطتك القديمة. لو حذفت البرنامج يرجّع خطتك القديمة بعد.

### صفحة كرت الشاشة

تعرض الاستخدام والحرارة والسرعة ونسخة التعريف والذاكرة. **مسح كاش الكرت** يحذف كاش الشيدرات، وهذا مفيد بعد تحديث التعريف أو لو لعبة صارت تقطّع.

### الإعدادات والتحديثات

زر الترس فوق يفتح الإعدادات: الشكل (داكن، فاتح، حسب ويندوز)، اللغة، والتحديثات.

البرنامج يتحقق من GitHub عند التشغيل وكل 6 ساعات. لو فيه إصدار جديد يحمّله ويتأكد من بصمته SHA-256، ولو البصمة ما تطابق أو مو موجودة ما يثبّت شي. تقدر تطفي التحديث التلقائي من نفس المكان.

### حذف البرنامج

من **الإعدادات ← التطبيقات** في ويندوز، أو `Uninstall.exe` في مجلد البرنامج. الحذف يسكّر البرنامج لو شغال، ويشيل التشغيل مع ويندوز، ويرجّع خطة الطاقة، ويحذف الإعدادات.

### مشاكل معروفة وحلولها

| المشكلة | الحل |
|---|---|
| ويندوز يقول "Windows protected your PC" | المثبّت مو موقّع رقمياً. اضغط More info ثم Run anyway. وتقدر تقارن بصمة الملف مع اللي في صفحة الإصدار |
| النافذة تطلع سودا | حدّث لآخر إصدار، ولو استمرت بلّغ عنها في Issues |
| البرنامج طلع رسالة خطأ | الخطأ ينحفظ في `%TEMP%\kc_error.txt`. أرسله مع البلاغ |
| المساحة المحررة أقل من الفحص | الملفات اللي برامج فاتحتها ما تنحذف، وهذا طبيعي |

---

## English

### Before you start

- K-Clean needs administrator rights to reach system folders. Windows asks for permission when it starts.
- Cleaning deletes files. The first time, press **Scan only** to see what would be removed and how much space it frees, then press **Start cleaning**.
- Files removed by the Cleaner are deleted permanently, not sent to the Recycle Bin. Deleting from the **Disk analyzer** uses the Recycle Bin unless you choose "Delete permanently".

### Pages

| Page | What it does |
|---|---|
| Cleaning | Pick what to clean, then clean or scan |
| Disk analyzer | Shows which folders and files use your disk space |
| Memory | Frees RAM with one click, or automatically |
| CPU | Processor details, closing the background apps you pick, power plan |
| Graphics card | GPU details and shader cache cleanup |

### Cleaning page

The top row shows every drive and its free space. **Basic** selects the safe options, **Deep clean** selects everything except the sensitive ones, plus **Select all** and **Clear**.

#### Basic cleaning

| Option | What it removes | Note |
|---|---|---|
| Temp files | Your Temp folder and Windows\Temp | Files in use are skipped |
| Windows Update cache | SoftwareDistribution\Download | Stops the update services for a moment, then starts them again |
| Prefetch | App launch speed-up files | Off by default: apps open slower once afterwards |
| Thumbnail & icon cache | Explorer cache | Rebuilt automatically |
| Browser caches | Chrome, Edge, Brave and Firefox cache | Passwords, history and cookies are not touched |
| GPU shader cache | DirectX, NVIDIA and AMD cache | A game's first start may be a little slower |
| App caches | npm, pip, VS Code, Discord, Steam | |
| Crash reports | CrashDumps, WER, Minidump | |
| Recycle Bin | The Recycle Bin on every drive | Cannot be undone |
| Steam cache on all drives | shadercache and temp inside steamapps | Games and workshop content are not touched |

#### Deep cleaning

| Option | What it does | Note |
|---|---|---|
| Full Disk Cleanup | Runs cleanmgr with every category except Downloads | Takes several minutes |
| Component store cleanup (DISM) | Removes old update copies | Old updates can no longer be uninstalled |
| Windows logs | Windows\Logs and Panther | |
| Delivery Optimization cache | Update sharing files | |
| Store apps cache | TempState and INetCache of Store apps | |
| Large dump files | MEMORY.DMP and LiveKernelReports | Only needed to analyse a blue screen |
| Update leftovers on all drives | $Windows.~BT, $Windows.~WS, found.* | |
| Scan all drives | .tmp and Thumbs.db files | Only files older than a day; skips Windows, Program Files, AppData, game and code folders |
| Free up RAM | Frees memory | Apps may pause briefly |

#### Sensitive options

These ask for confirmation and cannot be undone:

- **Clear Event Logs**: clears every Event Viewer log.
- **System Restore points**: deletes all restore points, so you can no longer roll Windows back.
- **Developer caches**: gradle, nuget and huggingface. They are downloaded again when needed and can be large.

### Disk analyzer

Pick a drive or folder and scan. The folder tree is sorted by size. Click a column header to sort by it. Right-click any item to open it, open its location, copy its path, rename it, open PowerShell there, show the full Windows menu, or delete it. `Del` sends to the Recycle Bin, `Shift+Del` deletes permanently. You can also list the 300 largest files, search, and export to CSV.

### Memory

**Optimize now** frees RAM in up to three ways: trimming app working sets, purging the standby list, and defrag. **Auto optimize** runs when free memory drops below your threshold or on a timer, and only while the CPU is idle. The tray icon can show memory usage, and you can set a hotkey and start with Windows.

### CPU

Shows the processor name, usage, speed, cores and threads, uptime and power plan. The **background apps** list shows programs running without a window. Tick the ones you want closed and press **Optimize now**. System, security and driver programs are never listed, and apps you have open are never closed. The **High performance** switch runs the CPU at full speed; turning it off returns to your previous plan, and so does uninstalling K-Clean.

### Graphics card

Shows usage, temperature, clock, driver version and video memory. **Clear GPU cache** removes the shader cache, which helps after a driver update or when a game starts stuttering.

### Settings and updates

The gear button opens settings: theme (dark, light, follow Windows), language and updates. K-Clean checks GitHub at startup and every 6 hours. A new version is downloaded and its SHA-256 is checked; if the checksum is missing or does not match, nothing is installed. Automatic updating can be turned off there.

### Uninstall

Use Windows **Settings → Apps**, or `Uninstall.exe` in the install folder. Uninstalling closes K-Clean if it is running, removes the startup task, restores your power plan and deletes its settings.

### Troubleshooting

| Problem | Fix |
|---|---|
| "Windows protected your PC" | The installer is not code-signed. Click More info, then Run anyway. You can compare the file's SHA-256 with the one on the release page |
| The window turns black | Update to the latest version; if it persists, report it in Issues |
| An error message appears | The details are saved to `%TEMP%\kc_error.txt`. Attach it to your report |
| Less space freed than the scan showed | Files that other apps have open cannot be deleted; this is normal |

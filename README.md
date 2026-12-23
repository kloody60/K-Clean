<div align="center">

# K-Clean

برنامج مجاني لتنظيف الكمبيوتر وتسريعه: تنظيف عميق، تحليل مساحة الأقراص، وتحسين الرام<br>
A free Windows PC cleaner: deep cleaning, disk space analysis and RAM optimization

### [حمّل آخر إصدار · Download the latest version](https://github.com/kloody60/K-Clean/releases/latest)

[العربية](#العربية) · [English](#english) · [الموقع · Website](https://kloody60.github.io/K-Clean/)

![K-Clean](docs/screenshots/01-cleaning.png)

### شرح بالفيديو · Video guide

[![شرح K-Clean بالفيديو · K-Clean video guide](docs/video/poster-play.jpg)](https://kloody60.github.io/K-Clean/video/k-clean-guide.mp4)

أقل من دقيقة: التثبيت، الاستخدام، والتحديثات<br>
Under a minute: install, use and updates (on-screen text in Arabic)

</div>

---

<div dir="rtl">

## العربية

K-Clean يرجّع لك مساحة القرص ويخفف الجهاز بدون ما تحتاج كذا برنامج. فيه ثلاث صفحات:

1. صفحة التنظيف تمسح الملفات المؤقتة، كاش المتصفحات وكرت الشاشة وبرامج الألعاب، تقارير الأعطال، سلة المحذوفات وغيرها، على كل الأقراص مو بس C:.
2. صفحة تحليل المساحة توريك أي مجلد وأي ملف ماكل مساحة قرصك، وتفتحه أو تحذفه من نفس المكان.
3. صفحة الذاكرة تفضّي الرام بضغطة، وفيها تحسين تلقائي يشتغل بالخلفية بدون ما يطلع لك.

مجاني بالكامل، بدون إعلانات ولا اشتراك، وواجهته عربي وإنجليزي، داكن وفاتح.

### التثبيت

1. من [صفحة الإصدارات](https://github.com/kloody60/K-Clean/releases/latest) حمّل `K-Clean-Setup.exe`.
2. شغّله. لو طلع لك تحذير ويندوز الأزرق "Windows protected your PC" اضغط More info ثم Run anyway. التحذير يطلع لأن الملف مو موقّع رقمياً، وتقدر تتأكد إنه سليم بمقارنة بصمته SHA-256 مع المكتوبة في ملاحظات الإصدار.
3. اختر اللغة ومسار التثبيت (الافتراضي `C:\Program Files (x86)\K-Clean`) واضغط «تثبيت».

البرنامج يحتاج صلاحية مدير عشان يوصل لمجلدات النظام، فويندوز يسألك أول ما تفتحه.

### طريقة الاستخدام الصحيحة

1. افتح صفحة التنظيف واضغط «فحص بدون حذف». يوريك وش بينحذف وكم المساحة اللي بتتحرر، وما يحذف شي.
2. اضغط «الأساسي» للتنظيف اليومي، يحدد قسم التنظيف الأساسي وبس. أو «تنظيف عميق» اللي يزيد عليه Prefetch و Disk Cleanup الكامل و DISM وغيرها. العميق ياخذ وقت أطول، و DISM يمنع إلغاء تثبيت التحديثات القديمة، فخلّه كل فترة مو كل يوم.
3. اضغط «ابدأ التنظيف». تقدر توقفه بزر «إيقاف التنظيف» في أي لحظة.

الخيارات الحساسة (سجلات الأحداث، نقاط الاستعادة، كاش المطورين) ما يحددها «الأساسي» ولا «تنظيف عميق». تنحدد بيدك أو مع «تحديد الكل»، وقبل ما تشتغل تطلع رسالة تأكيد.

### المميزات

#### التنظيف

قسم التنظيف الأساسي، وكله آمن للاستخدام اليومي:

- ملفات Temp وكاش Windows Update وكاش الصور المصغرة
- كاش المتصفحات: Chrome و Edge و Brave و Firefox و Opera و Vivaldi، وكلمات السر والسجل والكوكيز ما تنمس
- كاش الشيدرز (كرت الشاشة) وكاش البرامج وتقارير الأعطال
- سلة المحذوفات وكاش Steam على كل الأقراص
- كاش برامج الألعاب: Epic و Battle.net و GOG Galaxy و Ubisoft Connect. يمسح مجلدات الكاش بس، وتسجيل الدخول يبقى، واللي مفتوح منها يتخطاه

التنظيف العميق يزيد عليه:

- Prefetch و Disk Cleanup الكامل وتنظيف مخزن مكونات ويندوز (DISM)
- سجلات ويندوز وكاش Delivery Optimization وكاش تطبيقات المتجر
- ملفات dump الكبيرة وملفات تثبيت تعريفات كرت الشاشة (التعريف المثبّت ما ينمس)
- مخلفات التحديث، وملفات .tmp و Thumbs.db على كل الأقراص
- تفضية الرام

والحساسة، وتطلب تأكيد قبل ما تشتغل: مسح سجلات الأحداث، حذف نقاط الاستعادة، وكاش المطورين (gradle و nuget و huggingface).

#### تحليل المساحة

- تفحص أي قرص أو مجلد، وتطلع لك شجرة مرتبة من الأكبر مع نسبة كل مجلد من اللي فوقه.
- أعمدة للحجم والحجم المخصص وعدد الملفات وآخر تعديل، وتقدر ترتب بأي عمود.
- الكليك اليمين فيه: فتح، فتح المكان في المستكشف، نسخ المسار والاسم، إعادة تسمية، مجلد جديد، فتح PowerShell هنا، خصائص، قائمة ويندوز الكاملة، والحذف لسلة المحذوفات أو نهائي.
- تختار أكثر من عنصر، تبحث، تشوف أكبر 300 ملف، وتصدّر النتيجة CSV.

#### الذاكرة

- عداد حي للمستخدمة والمتاحة، مع تفاصيل Cached و Standby و Modified والحرة.
- «حسّن الآن» يفرّغ ذاكرة البرامج ويمسح قائمة Standby. ما يلمس البرنامج أو اللعبة اللي قدامك.
- التحسين التلقائي يشتغل لما الرام تنزل تحت نسبة تحددها أو كل فترة. يشتغل بالخلفية بدون نافذة، ولو فيه لعبة أو فيديو بملء الشاشة يخفف شغله وما يمسح الكاش.
- لما يكون التحسين التلقائي شغال، زر الإغلاق يخلي البرنامج جنب الساعة عشان يكمل شغله. للخروج: كليك يمين على أيقونته جنب الساعة ثم «خروج».

### التحديث التلقائي

K-Clean يتحقق من آخر إصدار هنا في GitHub أول ما ينفتح وكل 6 ساعات. إذا نزل إصدار جديد يطلع لك إشعار جنب الساعة، وبعدها ينزّل التحديث ويتأكد من بصمته SHA-256 ويثبّته فوق النسخة الحالية ويعيد التشغيل. لو البصمة ناقصة أو ما تطابق ما يثبّت شي. ولو فيه تنظيف أو فحص شغّال ينتظر لين يخلص.

تقدر تطفي التثبيت التلقائي أو تضغط «تحقق الآن» من الإعدادات ← التحديثات. لو طفّيته يعلمك بس، وأنت تثبّت التحديث من نفس المكان.

### ملاحظات مهمة

- **التنظيف يحذف الملفات نهائياً، ما تروح لسلة المحذوفات.** راجع المحدد قبل «ابدأ التنظيف».
- الحذف من صفحة تحليل المساحة يروح لسلة المحذوفات، إلا لو اخترت حذف نهائي.
- ملفات OneDrive اللي على السحابة بس ما تنحسب لأنها ما تاخذ مساحة فعلية.
- مبني ومجرّب على Windows 11، ويشتغل على Windows 10.
- لو علّق البرنامج أو صار فيه خطأ ينكتب في `%LOCALAPPDATA%\K-Clean\k-clean.log`، أرفقه مع البلاغ.

### الخصوصية

البرنامج يشتغل على جهازك بس. ما يتصل بالإنترنت إلا عشان يتحقق من التحديثات وينزّلها من GitHub، وما يرسل أي معلومة عنك أو عن جهازك. ما فيه تتبع ولا إعلانات.

### حذف البرنامج

من إعدادات ويندوز ← التطبيقات. الحذف يسكّر البرنامج لو شغال، ويشيله من التشغيل مع ويندوز، ويحذف اختصاراته وإعداداته.

شرح كل خيار ووش يحذف بالضبط في [دليل الاستخدام](docs/USER-GUIDE.md#العربي)، وأوامر التثبيت من سطر الأوامر في [آخر الصفحة](#command-line--سطر-الأوامر).

</div>

---

## English

K-Clean gives you back disk space and keeps your PC light without juggling several tools. It has three pages:

1. The Cleaning page removes temp files, browser, GPU and game launcher caches, crash reports, the Recycle Bin and more, on every drive, not just C:.
2. The Disk analyzer shows which folders and files use your disk space, and lets you open or delete them right there.
3. The Memory page frees RAM in one click, with an auto mode that runs quietly in the background.

Completely free, no ads, no subscription. Arabic and English, dark and light.

### Install

1. Download `K-Clean-Setup.exe` from the [Releases page](https://github.com/kloody60/K-Clean/releases/latest).
2. Run it. If Windows shows the blue "Windows protected your PC" screen, click *More info*, then *Run anyway*. It appears because the installer is not code-signed; you can check the file by comparing its SHA-256 with the one in the release notes.
3. Pick your language and install folder (default `C:\Program Files (x86)\K-Clean`) and click *Install*.

K-Clean needs administrator rights to reach system folders, so Windows asks for permission when it starts.

### How to use it

1. Open the Cleaning page and press *Scan only*. It shows what would be removed and how much space it frees, and deletes nothing.
2. Press *Basic* for everyday cleaning; it selects the Basic section only. Or press *Deep clean*, which adds Prefetch, the full Disk Cleanup, DISM and more. Deep takes longer, and DISM stops old updates from being uninstalled, so run it now and then rather than every day.
3. Press *Start cleaning*. *Stop cleaning* ends it at any moment.

The sensitive options (Event Logs, restore points, developer caches) are never selected by Basic or Deep clean. You tick them yourself or with *Select all*, and they ask for confirmation before they run.

### Features

#### Cleaning

The Basic section, all safe for everyday use:

- Temp files, Windows Update cache and the thumbnail cache
- Browser caches for Chrome, Edge, Brave, Firefox, Opera and Vivaldi; passwords, history and cookies are kept
- GPU shader cache, app caches and crash reports
- The Recycle Bin and Steam's cache on every drive
- Game launcher caches for Epic, Battle.net, GOG Galaxy and Ubisoft Connect. Only cache folders are removed, sign-ins are kept, and a launcher that is open is skipped

Deep clean adds:

- Prefetch, the full Disk Cleanup and Windows component store cleanup (DISM)
- Windows logs, the Delivery Optimization cache and the Store apps cache
- Large dump files and graphics driver installer leftovers (the installed driver is not touched)
- Update leftovers, plus .tmp and Thumbs.db files on every drive
- Freeing RAM

The sensitive options, which ask for confirmation first: clear Event Logs, delete restore points, and developer caches (gradle, nuget, huggingface).

#### Disk analyzer

- Scan any drive or folder and get a tree sorted by size, with each folder's share of its parent.
- Columns for size, allocated size, file count and last modified; sort by any of them.
- The right-click menu has open, open location in Explorer, copy path and name, rename, new folder, open PowerShell here, properties, the full Windows menu, and delete to the Recycle Bin or permanently.
- Select several items, search, list the 300 largest files and export to CSV.

#### Memory

- A live gauge of used and available memory, with cached, standby, modified and free.
- *Optimize now* trims app memory and purges the standby list. It never touches the app or game in front of you.
- Auto optimize runs when free memory drops below a level you set, or on a timer. It works in the background with no window, and while a game or video is full screen it goes easy and leaves the cache alone.
- While auto optimize is on, closing the window keeps K-Clean by the clock so it can keep working. To quit, right-click its tray icon and choose *Exit*.

### Automatic updates

K-Clean checks for the latest release here on GitHub when it starts and every 6 hours. When a new version is out you get a notification by the clock; then it downloads the update, verifies its SHA-256, installs it over the current version and restarts. If the checksum is missing or does not match, nothing is installed. If a clean or a scan is running, it waits until it finishes.

You can turn automatic install off, or press *Check now*, in Settings → Updates. With it off, K-Clean only tells you, and you install the update from the same place.

### Good to know

- **The Cleaner deletes files permanently; they do not go to the Recycle Bin.** Review the selection before *Start cleaning*.
- Deleting from the Disk analyzer uses the Recycle Bin unless you choose to delete permanently.
- Cloud-only OneDrive files are not counted, as they use no disk space.
- Built and tested on Windows 11; it also runs on Windows 10.
- If K-Clean freezes or hits an error, it is written to `%LOCALAPPDATA%\K-Clean\k-clean.log`. Attach it to your report.

### Privacy

K-Clean runs on your PC only. It goes online only to check for and download updates from GitHub, and it sends nothing about you or your PC. No tracking, no ads.

### Uninstall

Use Windows Settings → Apps. Uninstalling closes K-Clean if it is running, removes it from startup and deletes its shortcuts and settings.

Every option and exactly what it deletes is in the [User guide](docs/USER-GUIDE.md#english).

---

## Screenshots / لقطات الشاشة

| | |
|---|---|
| ![Cleaning](docs/screenshots/01-cleaning.png)<br>التنظيف · Cleaning | ![Light theme, English](docs/screenshots/02-cleaning-light-english.png)<br>الثيم الفاتح بالإنجليزي · Light theme, English |
| ![Disk analyzer](docs/screenshots/03-disk-analyzer.png)<br>تحليل المساحة · Disk analyzer | ![Right-click menu](docs/screenshots/04-right-click-menu.png)<br>قائمة الكليك اليمين · Right-click menu |
| ![Memory](docs/screenshots/05-memory.png)<br>الذاكرة · Memory | ![Settings](docs/screenshots/06-settings-updates.png)<br>الإعدادات والتحديثات · Settings and updates |
| ![Update](docs/screenshots/07-update.png)<br>تحديث جديد يتثبت لحاله · An update installing itself | |

---

## Command line / سطر الأوامر

Scoop:

```
scoop bucket add kclean https://github.com/kloody60/scoop-kclean
scoop install k-clean
```

winget: the package is waiting for review at Microsoft; `winget install kloody60.K-Clean` works once it is accepted.

<div dir="rtl">

winget: الطلب ينتظر مراجعة Microsoft، وأول ما ينقبل يشتغل الأمر `winget install kloody60.K-Clean`.

</div>

Silent install and uninstall / التثبيت والحذف الصامت:

```
K-Clean-Setup.exe /S "/D=C:\Program Files (x86)\K-Clean" /LANG=en
K-Clean-Setup.exe /uninstall /S
```

## More / المزيد

- [دليل الاستخدام · User guide](docs/USER-GUIDE.md)
- [سجل التغييرات · Changelog](CHANGELOG.md)
- [الترخيص · License](LICENSE)
- [بلاغ عن مشكلة أو اقتراح · Report a problem or suggest a feature](https://github.com/kloody60/K-Clean/issues)

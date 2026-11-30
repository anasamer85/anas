# 🏡 نظام محاضر لجان بيع المزارع والميزان (Offline-First Modular PWA — الإصدار v105 Performance & Enterprise Sync)

تطبيق ويب تقدمي متكامل (**Offline-First Modular PWA**) لإدارة محاضر لجان بيع المزارع وموازين السيارات على مدار **10 أيام** لكل دورة، مع **ربط ثنائي الاتجاه (Two-Way Sync)** مع شيت الإكسيل المكون من **15 شيت بالمعادلات الحية**، ومحرك **المزامنة الجزئية السحابية اللحظية (End-to-End Cloud Delta Sync & GAS LockService)**، وتحسينات الأداء والذاكرة الميدانية (**v86**).

---

## 📁 هيكلة ملفات المشروع المقسمة (`v97 Modular Architecture`)
1. **`index.html`**: الهيكل الرئيسي للواجهة، بوابة تسجيل الدخول، شاشة الإعداد الأولي، الـ 6 تبويبات رئيسية، الشريط السفلي العائم للميزان، وسكربت تمهيد الأوفلاين (`#pwaOfflineBootstrapScript`) مع تحميل غير حاجب (`defer`) لمكتبة Tailwind.
2. **`style.css`**: التنسيقات المخصصة، قواعد الطباعة (`@media print` بحجم A4 Landscape)، فئات التثبيت الاختياري للجداول الـ 12، وقواعد وضع شاشة المندوب المبسط (`body.lite-field-mode-active` و `.sticky-lite-banner`).
3. **`excel-template.js`**: القالب الهيكلي ومحرك بناء وتنسيق شيتات الإكسيل الـ 15 بالمعادلات الحية والألوان والحدود الرسمية.
4. **`vendor/vendor-loader.js`**: محرك التحميل المحلي الذكي للمكتبات (`XLSX`, `Chart`, `html2canvas`, `jspdf`) + درع منع التحديث اللانهائي (`Infinite Reload Loop Guard`).
5. **`sw.js`**: عامل الخدمة بإصدار الكاش الجديد (`farm-sales-v105-sync-loop-and-ui-fix`) المزود بمهلة شبكة زمنية (`3 ثوانٍ`) عبر `Promise.race` و `AbortController` ودالة المطابقة الذكية `matchFromCacheSmart`.
6. **الوحدات البرمجية الـ 6 داخل مجلد `./js/`**:
   - `js/core-state.js`: النواة، كائن الحالة العام `appState` (شاملاً `syncOutbox` و `lastDeltaSyncAt` و `stickyLiteBanner`)، تشفير رابط السحابة، ومعايرة التوقيت السحابي المونوتوني.
   - `js/accounting.js`: المحرك المحاسبي الصارم، معادلات الخزينة والترحيل، التوزيع المتدرج للعهدة، وتكويد التجار الموحد مع حماية شاملة ضد أخطاء الفاصلة العائمة عبر `roundMoney2`.
   - `js/storage-sync.js`: التخزين المحلي و IndexedDB، محرك طابور الحركات الجزئية (`enqueueDeltaSyncEvent` و `applyIncomingDeltaEvents`)، وبروتوكول المزامنة السحابية الجزئية (`delta_sync` و `delta_pull`).
   - `js/excel-engine.js`: محرك الربط الثنائي مع الإكسيل (15 شيت) والمفتاح المركب المحصّن (`buildExcelSaleCompositeKey`) والنسخ الاحتياطي الشامل بصيغة JSON.
   - `js/print-export.js`: محرك الطباعة المعزولة، كارتة/بون الميزان (3 نسخ)، وتصدير الصور `PNG` وملفات `PDF`.
   - `js/ui-controllers.js`: المتحكمات، الرسم الذكي للتبويب النشط، محرك الفلاتر ذو الاستنساخ المؤجل (`Lazy DOM Cloning`)، وضع المندوب المبسط، وكود السحابة المطور (`Google Apps Script v86`).

---

## 🚀 ملخص التحديثات والتحسينات الشاملة في الإصدار `v94`

1. **إحكام طابور المزامنة الجزئية (`syncOutbox` للتجار والمستخدمين):**
   - إدراج تعديلات أسماء التجار (`UPSERT_MERCHANT`) وإضافة وتعديل المستخدمين وتحديث الملف الشخصي وكلمة المرور (`UPSERT_USER`) داخل طابور `syncOutbox` قبل الحفظ لضمان رفعها فوراً عبر مسار `delta_sync` وتحديثها لحظياً على جميع الأجهزة.

2. **حماية كاملة من أخطاء الفاصلة العائمة (`100% Floating-Point Precision`):**
   - تغليف كافة عمليات الجمع والطرح المباشرة والتراكمية بدالة `roundMoney2` في `renderCloudDatabaseHub` و `computeMerchantDetailedLedger` و `computeMerchantCurrentDebtExcluding` و `computeFarmCumulativeTrialBalance` لمنع أي كسور عشرية وهمية.

3. **تحسينات واجهة وتجربة المندوب على الهواتف (`Lite Field Mode UI/UX`):**
   - إلغاء ازدواجية الهيدر العلوي بإخفاء `#mainHeader` تماماً عند تفعيل `body.lite-field-mode-active` والاكتفاء بشريط المندوب (`#liteFieldModeActiveBanner`).
   - إضافة خيار **"📌 تثبيت شريط المندوب في أعلى الشاشة أثناء التمرير"** (`#chkStickyLiteBanner` والفئة `.sticky-lite-banner`) مع حفظ تفضيل المندوب تلقائياً في `LocalStorage` (`pref_sticky_lite_banner`).
   - زيادة الهامش السفلي (`padding-bottom: 135px` للموبايل و `150px` للشاشات `<= 400px`) لمنع الشريط السفلي العائم (`#mobileWeighbridgeActionBar`) من تغطية البطاقات السفلية عند ظهور زر توزيع العهدة.

4. **تطوير محرك الأوفلاين ومهلة الشبكة (`3s Network Timeout & Cache v86`):**
   - ترقية اسم الكاش في `sw.js` و `vendor-loader.js` و `index.html` إلى `farm-sales-v105-sync-loop-and-ui-fix` لضمان تحميل التحديثات فوراً على هواتف المندوبين، مع حصر `caches.delete` داخل حدث `activate` في `sw.js` فقط.
   - إضافة مهلة زمنية قدرها **3 ثوانٍ** (`fetchCoreWithTimeout` عبر `Promise.race`) في `sw.js` لقطع محاولات الشبكة البطيئة في المزارع والتحول الفوري للكاش المحلي.

5. **تحسين الأداء وتقليل استهلاك الذاكرة (`Performance & Lazy DOM Cloning`):**
   - تأجيل استنساخ صفوف الجداول (`cloneNode(true)`) في دالة `applyDomTableExcelEngine` (`domTableRawCache`) ليتم تنفيذه **فقط** عند تفعيل أو استخدام الفلتر/الفرز فعلياً (`captureDomTableRawRows`)، مما يوفر الذاكرة ويسرّع الرسم اليومي على الهواتف الاقتصادية.
   - تحديث دوال النسخ للحافظة (`copyTextToClipboardReliable`) لتعتمد على `navigator.clipboard.writeText` أولاً مع بديل احتياطي `document.execCommand('copy')`، وإضافة السمة `defer` لسكربت Tailwind CDN، وتنظيف الأكواد والمتغيرات غير المستخدمة.

6. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix`):**
   - **إصلاح ظهور شريط المندوب في صفحة الدخول:** إزالة الكلاس `lite-field-mode-active` وإخفاء `#liteFieldModeActiveBanner` (`style.display = 'none'`) فور تسجيل الخروج اليدوي أو التلقائي (`Session Timeout`) أو عند عدم تسجيل الدخول.
   - **جعل وضع المندوب المبسط هو الوضع الافتراضي للموبايل:** تفعيل وضع المندوب المبسط تلقائياً وإظهار شريط المندوب فور تسجيل الدخول من الهواتف المحمولة (`window.innerWidth <= 768`) دون الحاجة لتفعيله يدوياً في كل جلسة.

7. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — الانتقال الكامل والمؤمّن إلى Firebase Realtime Database):**
   - تم الانتقال بالكامل إلى Firebase Realtime Database (REST API). تم تأمين طلبات PATCH عبر آلية الجلب والدمج المسبق الذري (Atomic Pre-Fetch Merge) لمنع تضارب المصفوفات، وتم تأمين الواجهة بإخفاء الرمز السري عن المندوبين.
   - تمت إزالة زر نسخ كود Google Apps Script القديم (`#btnCopyCloudScriptCode`)، وإنشاء حقلين مخصصين لمدير الموقع فقط (`firebaseUrlInput` و `firebaseSecretInput` من نوع `password`) داخل قسم `#adminFirebaseSettingsSection` مع حفظهما في `LocalStorage` وتشفيرهما داخل خزينة الدخول (`v70_vault`).

8. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix`):**
   - **تحسين رسائل أخطاء الاتصال:** تم تعديل محرك المزامنة لالتقاط أخطاء المصادقة الخاصة بـ Firebase (مثل خطأ 401 عند إدخال رمز سري خاطئ أو 404 لرابط غير صحيح) وإظهار رسالة واضحة للمدير بدلاً من إظهار رسالة (الشبكة غير مستقرة) العشوائية.

9. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — إغلاق الثغرات الأمنية وإعادة هيكلة منطق الصلاحيات):**
   - **حصر النسخ الاحتياطي وسجل الرقابة والتصفير بالمدير فقط (`isAdm`):** إخفاء بطاقة `#fullJsonBackupAndAuditCard` وزر `#btnResetDemoData` ودوال التصفير الثلاث بالكامل عن غير المديرين.
   - **إخفاء بطاقة التحكم السريع بالكامل عند عدم وجود صلاحية:** ربط ظهور `#syncQuickControlCard` بشرط `!showQuickCtrl` بدلاً من ترك هيكلها ظاهراً.
   - **فك التداخل بين الصلاحيات:** جعل `showCloudHub` مستقلة تماماً ومرتبطة بـ `uPerms.showSyncCloud` فقط دون تفعيلها خفياً مع صلاحية `farms`.
   - **تنظيم نموذج الصلاحيات (`#addUserForm`):** تقسيم مربعات الصلاحيات إلى 3 مجموعات بصرية واضحة (`fieldset`) مع تفعيل التحديد والقفل التلقائي التفاعلي لجميع المربعات عند اختيار `👑 صلاحيات مدير كامل` (`chkPermAdmin`).

10. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — إعادة الهيكلة البصرية لنظام التبويبات الفرعية):**
   - **إنشاء شريط التبويبات الفرعية (`#syncSubNavBar`):** تقسيم شاشة التحكم والمزامنة (`#view-sync`) إلى 5 تبويبات فرعية مستقلة (`🗂️ المزارع والإكسيل`، `🎨 تفضيلات الواجهة`، `🔐 المستخدمون والصلاحيات`، `☁️ الربط السحابي`، `🕵️ الرقابة والنسخ`) مع إظهار التبويب النشط فقط وإخفاء التبويبات الإدارية الثلاثة الأخيرة عن غير المديرين.
   - **تأسيس تبويب `🎨 تفضيلات الواجهة` (`#syncSubView-ui_prefs`):** تجميع بطاقة الملف الشخصي (`#myProfileCardSection`) مع كافة إعدادات شكل الواجهة والجداول (وضع شاشة المندوب المبسط، الشريط العائم، تثبيت الرؤوس والأعمدة، وإظهار/إخفاء نصوص الرقابة بجدول البيع) في شاشة واحدة منظمة ومريحة.

11. **تحديثات الإصدار النهائي `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — تسكين التبويبات الخمسة وتنظيف الهياكل القديمة):**
   - **تسكين تبويب `🗂️ المزارع والإكسيل` (`#syncSubView-farms_excel`):** يضم شريط الإكسيل الموحد (بزر واحد لتصدير الإكسيل الشامل وزر استيراد الإكسيل بعد حذف الأزرار المكررة) + قسم إدارة الأيام + جدول سجل أرشيف المزارع.
   - **تسكين تبويبات الإدارة الثلاثة (للمدير فقط `isAdm`):**
     * **تبويب `🔐 المستخدمون والصلاحيات` (`#syncSubView-users_perms`):** يضم جدول المستخدمين ونموذج إضافة/تعديل مستخدم مقسماً لـ 3 مجموعات بصرية ووقت الخروج التلقائي.
     * **تبويب `☁️ الربط السحابي` (`#syncSubView-cloud_link`):** يضم إعدادات Firebase والرمز السري وسرعة المزامنة اللحظية وأزرار تنزيل مكتبات الأوفلاين وتصدير GitHub/Google Sites.
     * **تبويب `🕵️ الرقابة والنسخ` (`#syncSubView-audit_backup`):** يضم جدول سجل الرقابة الزمني (`Audit Trail`) وأزرار النسخ الاحتياطي الشامل (`.json`) ولوحة التصفير الذكي للموقع (`#btnResetDemoData` / `#smartResetInlineBox`).
   - **التنظيف المعماري الشامل:** حذف الهياكل القديمة للبطاقات الست العملاقة (`#syncQuickControlCard`، `#syncCloudDbHubCard`، `#fullJsonBackupAndAuditCard`، `#syncTwoWayExcelCard`، `#usersPermissionsModal`) وإخفاء التبويبات الإدارية الثلاثة عن المندوبين العاديين، مع ترقية الكاش إلى `farm-sales-v105-sync-loop-and-ui-fix`.

12. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — تحسين واجهة الموبايل ووضع المندوب المبسط):**
   - **معالجة التكدس في الشريط السفلي العائم للشاشات الصغيرة جداً (`max-width: 360px`):** تحويل تخطيط `#mobileWeighbridgeActionBar` إلى `display: grid` وإخفاء النصوص التوضيحية الطويلة (`.sticky-bar-label-txt`) مع الإبقاء على الأيقونات التعبيرية والأرقام المالية فقط لمنع أي تداخل.
   - **تحسين تصفح بطاقات المبيعات الطويلة (`> 15 بطاقة`):** إضافة زري تنقل عائمين (`#btnLiteScrollToTop` ⬆️ و `#btnLiteScrollToBottom` ⬇️ داخل `#liteScrollNavFloatingBtns`) يظهران تلقائياً في وضع المندوب عند تجاوز عدد بطاقات المبيعات لليوم الحالي 15 بطاقة مع تمرير سلس (`behavior: 'smooth'`).

13. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — تبسيط شاشة الكمبيوتر وتقليل التعقيد البصري):**
   - **التجميع البصري والإخفاء التدريجي في محضر البيع (`Progressive Disclosure`):** إضافة فئات التجميع البصري الهادئة (`.form-visual-group-identity`, `.form-visual-group-weights`, `.form-visual-group-payments`) في `style.css`، وإخفاء قسم تحصيل المديونية ووضع "سند تحصيل مديونية فقط" افتراضياً خلف خيار التبديل (`#chkShowDebtCollectionOptions` / `#btnToggleDebtCollectionOptions`) مع فتحه تلقائياً عند وجود تحصيل مديونية.
   - **دمج جدولي التحويلات والمزارع السابقة بنظام التبويبات الفرعية (`#transfersSubNavBar`):** وضع جدول التحويلات (`#transfersSubPane-transfers`) وجدول تحصيلات المزارع السابقة (`#transfersSubPane-prev_farms`) داخل حاوية واحدة للتبديل الفوري بنقرة واحدة وتقليل التمرير العمودي.
   - **إضافة تلميحات المساعدة (`Tooltips`):** إضافة شارات المساعدة التفاعلية (`.ui-tooltip-badge` مع `title` و `data-tooltip`) بجوار الخانات المحاسبية لشرح وظيفتها عند تمرير الماوس.

14. **تحديثات الإصدار النهائي `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — إضافة زر "➕ حركة جديدة" السريع وتحسينات الشاشات الضيقة):**
   - **إضافة زر `➕ حركة جديدة` (`#btnStickyNewSale` و `#btnInlineNewSale`):** إضافة زر بدء حركة جديدة في كل من شريط الإجراءات السفلي العائم ومنطقة أزرار النموذج بالترتيب القياسي ليد المندوب: `(➕ حركة جديدة) | (✕ إلغاء الإدخال) | (⏳ حفظ مؤقت وزنة 1) | (💾 حفظ نهائي)`.
   - **التهيئة والتركيز التلقائي المتمركز (`resetSaleForm`):** تفريغ النموذج والانتقال بتمرير سلس (`scrollIntoView({ behavior: 'smooth', block: 'center' })`) مع تركيز تلقائي (`focus()`) على حقل اسم التاجر (`#inpMerchantName`).
   - **تخطيط شبكي رباعي للشاشات الصغيرة (`< 360px`):** ضبط الأزرار الأربعة بنظام `display: grid; grid-template-columns: repeat(4, 1fr);` مع إخفاء النصوص والاكتفاء بالأيقونات المكبرة (`➕`, `✕`, `⏳`, `💾`) لسهولة النقر بيد واحدة، وترقية الكاش في `sw.js` إلى `farm-sales-v105-sync-loop-and-ui-fix`.

15. **تحديثات الإصدار `v86` (`farm-sales-v105-sync-loop-and-ui-fix` — إصلاح أخطاء الواجهة وإدارة الأيام وتبويب الرقابة):**
   - إصلاح أخطاء اختفاء محتوى تبويب الرقابة، وإصلاح جميع وظائف إدارة الأيام والقوائم المنسدلة التي تعطلت بعد إعادة هيكلة الواجهة.
   - فصل إغلاق حاوية التبويب الرابع (`#syncSubView-cloud_link`) عن التبويب الخامس (`#syncSubView-audit_backup`) في `index.html`، وتصدير دوال إدارة الأيام (`refreshDayManagementBoxesUI`, `openDayManagementBox`, `openDailyQuickAddDayBox`) للنطاق العام واستدعاؤها فور التهيئة في `js/ui-controllers.js`.

16. **تحديثات الإصدار `v87` (`farm-sales-v105-sync-loop-and-ui-fix`):**
   - إصلاح مزامنة عمليات الحذف (التجار والمزارع) عبر دعم إرسال `null` في فايربيز `PATCH`، وإصلاح آلية التصفير الشامل للأجهزة المتعددة.

17. **تحديثات الإصدار `v88` (`farm-sales-v105-sync-loop-and-ui-fix`):**
   - تنظيف الشريط العلوي، إزالة الأزرار المكررة، وتطبيق الإخفاء الذكي التلقائي لأزرار المحضر عند تفعيل الشريط العائم.

18. **تحديثات الإصدار `v89` (`farm-sales-v105-sync-loop-and-ui-fix`):**
   - إصلاح حالة تسابق الإقلاع، ومعالجة تحول المصفوفات في فايربيز، وحماية طابور المزامنة من المسح الأعمى.

19. **تحديثات الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`):**
   - تفعيل ميزة استلام العهدة المبدئية عبر الزر الذكي المؤقت دون التأثير على تسلسل الميزان، مع تثبيت الحركات أسفل الجداول.


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- استخراج المتغيرات المحاسبية الدقيقة داخل دوال العرض وبناء ميزان تفصيلي لليوم وللمزرعة بنظام القوائم المطوية (Progressive Disclosure)


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- إيقاف خاصية المتصفح للاقتراحات التلقائية (Autocomplete) في حقول الإدخال، وتفعيل روتين الحذف التلقائي لنسخ الكاش القديمة من هواتف المستخدمين


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- تضمين مكتبات التصدير الشامل، برمجة دالة تصدير مركزية تدعم التوجيه التلقائي Portrait/Landscape وتقسيم الصفحات للـ PDF، دمج الخيارات في قائمة منسدلة، وتفعيل حذف الكاش القديم إجبارياً


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- إصلاح التنزيل المزدوج لصور الـ PDF/Image، إصلاح مشكلة نافذة الطباعة البيضاء، وتوحيد قالب البون ليكون 3 نسخ متطابقة موزعة بالتساوي على مقاس A4 Portrait، مع تحديث وحذف الكاش القديم


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- دمج أزرار البون في قائمة منسدلة (⚙️ تصدير) محمية من الاقتصاص، وتأمين الموقع بنظام تأكيد حذف مدمج (DOM Modal) لمنع الحذف بالخطأ بديلاً عن الدوال الافتراضية المحظورة، مع تفعيل الحذف التلقائي للكاش القديم.


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- المرحلة الأولى: إصلاح الواجهة وتجربة المستخدم (UI/UX) - تطبيق التموضع الثابت العائم الذكي (Fixed Position) للقوائم المنسدلة لمنع قفز الجداول، بناء مصائد تركيز للنوافذ المنبثقة (Focus Traps) مع دعم زر Escape ومنع التمرير الخلفي، وضبط طبقات Z-Index للرسائل.
- المرحلة الثانية: سد الثغرات الأمنية وإدارة الذاكرة - حذف المفتاح السري المكشوف لمنع تسريب رابط Firebase، توفير 50% من مساحة LocalStorage بإلغاء تخزين المزرعة النشطة المزدوج، تطبيق كابح (Debounce) لمنع سيل الحفظ المتكرر عند إدخال العهدة، وإغلاق منافذ XSS في ملفات الطباعة.
- المرحلة الثالثة والأخيرة: ترقية محرك المزامنة (Sync Engine) - تطبيق طابور متسلسل لـ IndexedDB، تحويل رفع Firebase إلى Granular PATCH لمنع مسح بيانات المندوبين الآخرين، إضافة نظام Trailing Retry لمنع سقوط التعديلات المتلاحقة، وضبط استهلاك البث الحي.


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- الإصدار v105 (الجزء الأول): إصلاح تضارب فهارس Firebase عبر استبدال مصفوفة القسم بالكامل بعد الدمج الذري في مسار PATCH، وإضافة أحداث طابور المزامنة (UPDATE_DAY_META) لأزرار الخزينة السريعة.
- الإصدار v105 (النهائي): تحسين الأداء عبر إيقاف التحميل الشبكي المسبق للملفات (Lazy Load)، حماية قوائم الواجهة من المزامنة الخلفية، وتوحيد جميع مراجع الكاش إلى v97 لتأكيد الاستقرار المؤسسي للنظام.
- رقعة طوارئ (Hotfix v97-2 — `farm-sales-v105-sync-loop-and-ui-fix`): تحصين أرشيف المزارع (`farmsArchive`) عند استيراد الإكسيل أو إنشاء/تبديل مزرعة جديدة مع إجبار الرفع الشامل (`PUT`)، وتطبيق الاتحاد التراكمي للأرشيف وفك الضغط التلقائي في `mergeCloudDataIntoLocal` و`applyParsedStateObject` لمنع اختفاء المزارع المحلية أو الفارغة.
- رقعة التعزيز المالي الميداني (Hotfix — `farm-sales-v105-sync-loop-and-ui-fix`): إضافة شريط التسوية التكميلية الذكي (`#smartSupplementalSettlementStrip`) وحماية متغيرات التعزيز (`supplementalCashAdded` / `supplementalTransferAdded`) داخل `distributeCustodyWaterfall` لتقفيل باقي الفاتورة أو إضافة دفعات نقدية/تحويل فوق العهدة بضغطة زر مع إمكانية التراجع الفوري.


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- توحيد المحاذاة المسطرية (`items-end` وارتفاع `38px`) لخانات سداد فاتورة اليوم، وتصميم شريط التسوية التكميلية كصف شبكي رباعي نظيف (`34px`) بدون عناوين وصفية طويلة.
- إعادة هيكلة شريط الإجراءات السفلي العائم (`#mobileWeighbridgeActionBar`) والأزرار البديلة (`#inlineSaleFormActionsMobile`) بنظام الشبكات الصريح (`Grid Layouts`) على الموبايل والكمبيوتر مع توحيد الارتفاع (`h-10`) وتحديث الكاش إلى `farm-sales-v105-sync-loop-and-ui-fix` (`?v=98`).


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- الإصدار v105: دمج لوحة مفاتيح محاسبية افتراضية (POS Numpad) بتخطيط الآلة الحاسبة، لحل مشكلة الذاكرة العضلية ومنع ظهور لوحة مفاتيح الهاتف العشوائية عبر inputmode='none'، مع دعم التنقل الذكي والتحديث الحي للمستندات.


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- الإصدار v105: تحسين واجهة شريط التسوية التكميلية (`#smartSupplementalSettlementStrip`) عبر تقريب قيمة الآجل (`Math.round` مع `fmtInt` بدون كسور عشرية)، واختصار نصوص الأزرار إلى `تقفيل كاش (...)` و`تقفيل تحويل (...)`، وتفعيل التفاف النص التلقائي (`whitespace-normal break-words`) والارتفاع المرن (`min-h-[38px] h-auto py-1 px-1`) لمنع انقطاع النصوص على الشاشات الضيقة، مع توحيد الكاش إلى `farm-sales-v105-sync-loop-and-ui-fix` (`?v=100`).


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- الإصدار v105: إصلاح عدم ظهور اللوحة الافتراضية عبر الحقن الذاتي للـ DOM، حماية التفاعل من الـ Event Bubbling، وإزالة الكسور من خانة آجل اليوم عبر Math.round().


---
### تحديث الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)
- الإصدار v105: إزالة ترويسة لوحة الأرقام لتوفير المساحة، دمج شريط الإجراءات العائم (Action-Dock) فوق الأزرار لتسريع الحفظ، ونقل إعدادات اللوحة لصفحة التفضيلات.


---

## 🏗️ التحديث المعماري الشامل ومرجع التسليم النهائي — الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)

> **حالة النظام المرجعية للانتقال الفوري إلى محادثة جديدة (Zero-Context-Loss Handover Snapshot):**
> - **رقم الإصدار الحالي:** `v105` (`?v=105`)
> - **اسم الكاش المعتمد في `sw.js` و`index.html` و`vendor/vendor-loader.js`:** `farm-sales-v105-sync-loop-and-ui-fix`
> - **نموذج الأمان السحابي (Firebase):** قفل قواعد Realtime Database بـ `".read": false, ".write": false` (أو `auth != null`) مع الاتصال عبر `Database Secret` (`?auth=`) المحفوظ والمشفر في الخزينة.

### 1. معمارية العزل الصارم للمزارع (`Strict Farm Isolation Architecture — v103`)
تم القضاء جذرياً على تداخل بيانات المزارع (`Cross-Farm Contamination`) بين التبويبات المفتوحة على نفس الجهاز أو بين الأجهزة المتصلة بنفس قاعدة بيانات Firebase عبر 4 ركائز:
1. **عزل جلسة كل تبويب في `sessionStorage` (`js/core-state.js`):**
   - توليد معرف فريد لكل تبويب `TAB_INSTANCE_ID` عند الإقلاع.
   - حفظ المزرعة النشطة (`TAB_SESSION_FARM_KEY`) واليوم النشط (`TAB_SESSION_DAY_KEY`) داخل `sessionStorage` لكل تبويب بشكل مستقل، بينما يحتفظ `localStorage` بمفتاح `LAST_OPENED_FARM_KEY` كقيمة افتراضية عند فتح تبويب جديد لأول مرة فقط؛ مما يمنع سرقة مزرعة أي تبويب عند عمل `Refresh`.
   - دالة `hydrateActiveFarmFieldsFromArchive()` تعيد تحميل `appState.days` وبيانات اليوم حصرياً من `appState.farmsArchive[activeFarm]`.
2. **التحديث الذري `Atomic Read-Modify-Write` والاحتفاظ الكامل بـ `farmsArchive` في `saveState()` (`js/storage-sync.js`):**
   - إلغاء استبعاد المزرعة النشطة من `farmsArchive` عند الحفظ المحلي (`buildCompactStateForLocalStorage` تحفظ جميع المزارع كاملة دائماً داخل `farmsArchive`).
   - قبل الكتابة في `localStorage`، تقرأ `saveState()` النسخة الأحدث وتدمج عبر `mergeOtherTabLocalStorageBeforeWrite()` تعديلات المزارع الأخرى (`fKey !== activeFarmKey`) والتجار والمستخدمين و`deletedIds` وطابور `syncOutbox` للمزارع الأخرى دون مسح عمل أي تبويب مفتوح.
3. **توجيه رسائل التبويبات المعزول بالمزرعة (`BroadcastChannel` & `storage` — `js/ui-controllers.js` & `js/storage-sync.js`):**
   - إرفاق `tabId: TAB_INSTANCE_ID` و`farmName` في جميع رسائل البث وتجاهل الرسائل الصادرة من نفس التبويب.
   - دالة `applyCrossTabStorageSync()` تحدّث `farmsArchive` في الخلفية عند وصول تعديل يخص مزرعة أخرى **دون لمس `appState.days` ودون إعادة رسم الواجهة النشطة** إلا إذا كان التحديث يخص المزرعة المفتوحة حالياً في التبويب.
4. **عزل مسارات الرفع السحابي (`Farm-Scoped Firebase PATCH`) والتوافق الرجعي (`js/storage-sync.js` & `js/excel-engine.js`):**
   - في `pushDatabaseToCloud()`، يكتب مسار Firebase `PATCH` **حصرياً** تحت عقدة المزرعة المستهدفة: `farmsArchive/${safeFarmKey}/days/${dNum}/${cat}` و`farmsArchive/${safeFarmKey}/days/${dNum}/...meta` وبيانات المزرعة الوصفية، مع **منع كامل للكتابة على الجذر `/days` أو تغيير `/farmName`** أثناء العمليات اليومية أو إنشاء مزرعة أو استيراد إكسيل (`UPSERT_FARM` / `IMPORT_FARM`).
   - حصر طلب `PUT` الجذري في Firebase على عملية **التصفير المصنعي الشامل (`Factory Zero Wipe`)** فقط.
   - عدم تصفير `syncOutbox` عند التبديل بين المزارع (`activateFarmFromArchive` / `setFarmName`) مع ختم كل حدث بـ `payload.farmName`.
   - في `normalizeIncomingCloudPayload()` و`mergeCloudDataIntoLocal()`: ترحيل تلقائي آمن (`Zero-Downtime Migration`) لأي بيانات جذر قديمة (`schemaVersion < 103`) إلى `farmsArchive[cloudFarmName]`، ثم دمج كل مزرعة داخل `farmsArchive[fKey]` بشكل مستقل وإعادة تعبئة `appState.days` من مزرعة التبويب النشطة فقط.

### 2. خريطة الوحدات والمزايا الميدانية الحالية (للاستكمال الفوري في أي محادثة جديدة)
| الملف | الدور المعماري وأبرز الدوال والمزايا المعتمدة حتى `v103` |
| :--- | :--- |
| **`index.html`** | الواجهة الرئيسية، التبويبات الـ 6، شريط الإجراءات الشبكي العائم (`#mobileWeighbridgeActionBar`) والأزرار البديلة (`#inlineSaleFormActionsMobile`)، درج لوحة الأرقام الافتراضية الخالي من الترويسة (`#virtualPosNumpadDrawer`)، وإعدادات اللوحة داخل تبويب "تفضيلات الواجهة" (`#virtualNumpadControlBox`). جميع الروابط موحدة على `?v=103`. |
| **`style.css`** | التنسيقات المحلية للعمل أوفلاين، محاذاة مسطرية لخانات سداد فاتورة اليوم (`38px`) وشريط التسوية التكميلية (`min-h-[38px]` مع التفاف النصوص)، تخطيط `Grid` للشريط العائم (`lg:grid-cols-12`)، وتنسيق تموضع `Action-Dock` فوق `Virtual POS Numpad`. |
| **`sw.js`** | كاش موحد `farm-sales-v105-sync-loop-and-ui-fix`؛ `self.skipWaiting()` في `install`، وحذف إجباري لجميع الكاشات القديمة (`v102`, `v101`, `v100`, ...) + `self.clients.claim()` في `activate`، مع مهلة شبكة `3s`. |
| **`vendor/vendor-loader.js`** | تحميل المكتبات الـ 4 محلياً (`XLSX`, `Chart`, `html2canvas`, `jspdf`) + درع منع التحديث اللانهائي (`Infinite Reload Loop Guard`) مربوط بـ `./sw.js?v=103`. |
| **`js/core-state.js`** | `appState`، `TAB_INSTANCE_ID`، عزل `sessionStorage` (`persistTabSessionSelection` / `hydrateActiveFarmFieldsFromArchive`)، خزينة الرابط المشفر (`v70_vault`)، معايرة التوقيت، ومنع تكرار السجلات. |
| **`js/accounting.js`** | المحرك المحاسبي الثابت (لم يُمس في `v103`): معادلات اليوم والتراكمي (`roundMoney2`)، تكويد التجار الموحد، التوزيع المتدرج للعهدة، وأوضاع التصفير الذكي الثلاثة. |
| **`js/storage-sync.js`** | محرك العزل الصارم للمزارع (`v103`): `Atomic Read-Modify-Write` في `saveState()`، `applyCrossTabStorageSync()`، `Farm-Scoped Firebase PATCH` تحت `farmsArchive/<safeFarmKey>/...`، والترحيل الرجعي في `normalizeIncomingCloudPayload()` و`mergeCloudDataIntoLocal()`. |
| **`js/excel-engine.js`** | الاستيراد والتصدير الثنائي لـ 15 شيت إكسيل (`importWorkbookIntoAppState` يرفع المزرعة المستوردة عبر `IMPORT_FARM` + `PATCH` معزول دون مسح مزارع أخرى) والنسخ الاحتياطي JSON. |
| **`js/print-export.js`** | طباعة بون الميزان (3 نسخ A4)، المحاضر الرسمية، كشوف التجار، وتصدير `PNG`/`PDF` (`?v=103`). |
| **`js/ui-controllers.js`** | لوحة المفاتيح المحاسبية الافتراضية (`Virtual POS Numpad` — `7-8-9` بالأعلى، `inputmode="none"`، حقن ذاتي `ensureVirtualPosNumpadMounted`، دمج `Action-Dock` فوق اللوحة)، شريط التسوية التكميلية الذكي (`#smartSupplementalSettlementStrip` مع تقريب الآجل بـ `Math.round`), ووضع المندوب المبسط (`Lite Field Mode`). |


---

## ☁️ تحديث الإصدار `v104` (`farm-sales-v105-sync-loop-and-ui-fix`) — استرجاع المزارع السحابية تلقائياً للمتصفح الجديد والمخفي
- **الإصدار الحالي واسم الكاش المعتمد:** `v104` (`?v=104`) — `farm-sales-v105-sync-loop-and-ui-fix`.
- **الملخص التنفيذي:** إصلاح استرجاع المزارع السحابية تلقائياً في المتصفح الجديد والوضع المخفي (Incognito): معالجة غياب مصفوفة `merchants` في Firebase، تصحيح ترتيب احتساب `isLocalEffectivelyFresh`، احتساب حركات `farmsArchive` في فحص التصفير، وتفعيل أحدث مزرعة سحابية تلقائياً عند الإقلاع وتسجيل الدخول.
- **التفاصيل الهندسية المنفذة في `v104`:**
  1. **`js/storage-sync.js` (`normalizeIncomingCloudPayload` & `hasValidCloudStatePayload`):** ضمان تحويل `data.merchants` دائماً إلى مصفوفة صالحة (بالاستخراج من `data.merchants` أو `data.merchantsRegistry` أو `data.farmsArchive` أو الافتراضي `[]`) وتهيئة `data.users` كمصفوفة، مع إزالة اشتراط وجود `merchants` في الجذر في `pullDatabaseFromCloud` و`mergeCloudDataIntoLocal` و`performAtomicPreFetchMerge` و`triggerThrottledFirebaseStreamPull` و`applyParsedStateObject`.
  2. **`js/storage-sync.js` (`isCloudWipedOrReset` & `mergeCloudDataIntoLocal` & `sanitizeMergedTombstonesAgainstLiveData`):** جمع حركات جميع مزارع `data.farmsArchive` مع `data.days` ومنع التصفير المحلي نهائياً عند وجود أي مزرعة في الأرشيف السحابي؛ احتساب `isLocalEffectivelyFresh` قبل دمج `cloudData.farmsArchive`؛ فرز المزارع الحية تنازلياً حسب أحدث `updatedAt` (ثم عدد الحركات) لتفعيل أحدث مزرعة تلقائياً وحفظها في `sessionStorage` و`LAST_OPENED_FARM_KEY`؛ وتضمين `farmsArchive[fn].updatedAt` في تطهير شواهد قبور المزارع.
  3. **`js/ui-controllers.js` (`initFarmSalesApp`, `#gatewayLoginForm`, `checkAndEnforceNewFarmCreationModal`):** دعم معامل الرابط `?cloud=...` / `?webhook=...`، ضمان `isInitialCloudPullPending = true` في كافة مسارات الإقلاع (بما فيها فرع `.catch()` عند تقييد `IndexedDB` في الوضع المخفي)، إطلاق السحب التلقائي عند وجود رابط سحابة صالح قبل إظهار شاشة إنشاء المزرعة، وعرض رسائل الخطأ الحقيقية (`lastCloudPullError` مثل `401` أو انقطاع الشبكة) بوضوح داخل النافذة.


---

## ⚡ تحديث الإصدار `v105` (`farm-sales-v105-sync-loop-and-ui-fix`) — كسر حلقة المزامنة وتثبيت خانة التاريخ ومنع وميض الرسم البياني
- **الإصدار الحالي واسم الكاش المعتمد:** `v105` (`?v=105`) — `farm-sales-v105-sync-loop-and-ui-fix`.
- **الملخص التنفيذي:** كسر حلقة المزامنة المفرغة (syncOutbox Resurrection Loop) وكتم الصدى الذاتي للـ Firebase Stream، حماية خانة التاريخ/البيان من الارتداد أثناء الكتابة، ومنع وميض الرسم البياني عبر مقارنة بصمة البيانات والتحديث الموضعي `update('none')`.
- **التفاصيل الهندسية المنفذة في `v105`:**
  1. **`js/storage-sync.js` (منع إحياء `syncOutbox` + كابح الأمان + كتم الصدى الذاتي):**
     - إضافة سجل المعرفات المرفوعة حديثاً `recentlySyncedOutboxIds` (بصلاحية 30 ثانية) وتمرير `sentIds` إلى `saveState(false, false, sentIds)` و`mergeOtherTabLocalStorageBeforeWrite()` لتجاهل أي حدث مرفوع حديثاً ومنع إعادته إلى `appState.syncOutbox`.
     - إضافة كابح أمان (`Circuit Breaker` عبر `consecutiveNonShrinkingPushCount` و`outboxShrank`) في كتلة `finally` داخل `pushDatabaseToCloud()` لمنع إعادة الجدولة اللانهائية، مع تسجيل `lastSelfPushedUpdatedAt` و`lastSelfPushedAtMs` لكتم صدى حدث `patch`/`put` العائد من `firebaseEventSource`.
     - إضافة دالة `computeActiveFarmRenderFingerprint()` ومقارنة البصمة قبل وبعد الدمج في `performAtomicPreFetchMerge()` و`pullDatabaseFromCloud()` و`triggerThrottledFirebaseStreamPull()` لعدم استدعاء `renderAllPreservingActiveInputs()` إلا عند تغير بيانات المزرعة المعروضة فعلياً.
  2. **`js/ui-controllers.js` (`recordUserActivity` + `#currentDayDateInput` + `renderDashboardView`):**
     - فصل حفظ `lastActivityAt` داخل `recordUserActivity()` إلى مفتاح مستقل `STORAGE_KEY + '_last_activity_at'` بدلاً من إعادة كتابة `STORAGE_KEY` كل 5 ثوانٍ، مما يمنع أحداث `storage` الوهمية بين التبويبات.
     - حماية `#currentDayDateInput` داخل `renderDailyView()` بشرط `document.activeElement !== dateInpEl`، وإضافة مستمع `input` حي بجانب `change` يحدث `dateLabel` و`labelUpdatedAt` والعناوين مع `debouncedSaveState()` لمنع ارتداد الخانة إلى `اليوم 1`.
     - حساب بصمة بيانات الرسم البياني `chartSignature` في `renderDashboardView()` ومقارنتها بـ `window.__lastRenderedDashChartSignature`، مع استخدام `dashChartInstance.update('none')` عند تغير البيانات فقط دون تدمير وإعادة بناء الرسم.

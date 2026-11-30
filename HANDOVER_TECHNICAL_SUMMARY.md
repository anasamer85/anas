# 📘 وثيقة التسليم التقنية الشاملة (Comprehensive Technical Handover Document)

**المشروع:** نظام محاضر لجان بيع المزارع (Offline-First PWA + Two-Way Excel Sync + Cloud Sync)
**الإصدار المرجعي الحالي:** `v105` (`farm-sales-v105-sync-loop-and-ui-fix` — Performance, QA Fortification & Enterprise Delta Sync) (Modular Architecture & Client-Side Delta Outbox Engine)
**الهدف القادم المباشر:** تنفيذ المرحلة الرابعة والأخيرة (`v75`: End-to-End Cloud Delta Sync & GAS LockService)

---

## 1. هيكلة المشروع والملفات الحالية (v74 Modular Architecture)

اعتمد النظام بدءاً من الإصدار `v73` وحتى `v74` معمارية الوحدات البرمجية المقسمة (Modular Architecture) بدلاً من الملف الأحادي الضخم، ويتم استدعاء الملفات بالترتيب الصارم التالي داخل `index.html`:

### أ. الملفات الأساسية في الجذر والمجلدات الفرعية:
| المسار / اسم الملف | الوظيفة التقنية الدقيقة في الإصدار `v74` |
| :--- | :--- |
| `index.html` | الهيكل الرئيسي للواجهة، بوابة تسجيل الدخول (`#loginGatewayOverlay`)، شاشة الإعداد الأولي للمتصفح الجديد (`#forceCreateFarmOverlay`)، نافذة السؤال عن السعر المفقود (`#askMissingPriceModal`)، الهيدر المدمج، الـ 6 تبويبات رئيسية، الشريط السفلي العائم للميزان (`#mobileWeighbridgeActionBar`)، حاوية الطباعة المعزولة (`#merchantPrintOnlyContainer`)، وسكربت تمهيد الأوفلاين (`#pwaOfflineBootstrapScript`). |
| `style.css` | التنسيقات المخصصة، قواعد الطباعة الحرجة (`@media print` بحجم A4 Landscape)، فئات التثبيت الاختياري للجداول الـ 12 (`sticky-headers-on`, `sticky-footers-on`, `sticky-right-cols-on`, `sticky-left-cols-on`)، وقواعد إخفاء العناصر غير الضرورية عند تفعيل وضع المندوب (`body.lite-field-mode-active`). |
| `excel-template.js` | القالب الهيكلي ومحرك بناء وتنسيق شيتات الإكسيل الـ 15 بالمعادلات الحية والألوان والحدود الرسمية. |
| `vendor/vendor-loader.js` | **محرك التحميل المحلي الذكي للمكتبات + درع منع التحديث اللانهائي:** يحمل المكتبات الـ 4 (`XLSX`, `Chart`, `html2canvas`, `jspdf`) بترتيب (`CacheStorage -> CDN -> Local Fallback`)، ويوفر دالة `downloadAndBundleVendorPackagesLocally()` لتنزيلها محلياً للعمل أوفلاين بنسبة 100%، كما يعترض `navigator.serviceWorker.register` وحدث `controllerchange` لمنع دخول الصفحة في حلقة تحديث لا نهائية (Infinite Reload Loop). |
| `sw.js` | عامل الخدمة (Service Worker) بإصدار كاش `farm-sales-v105-sync-loop-and-ui-fix`؛ يدير التخزين المسبق للأصول المحلية والـ CDN ودالة المطابقة الذكية `matchFromCacheSmart`. |
| `manifest.json` & Icons | إعدادات تطبيق الـ PWA (`icon-192.png`, `icon-512.png`) لدعم التثبيت المباشر على شاشة الهاتف والكمبيوتر. |

### ب. الوحدات البرمجية الـ 6 داخل مجلد `./js/` (تُحمّل بهذا الترتيب):
1. **`js/core-state.js` (النواة، الحالة، التشفير، ومعايرة الوقت):**
   - تعريف مفاتيح التخزين والدالة التأسيسية `getDefaultState()` وكائن الحالة العام `appState`.
   - محرك خزينة رابط السحابة المشفر والمربوط بكلمة مرور تسجيل الدخول (`v70_vault` عبر دوال `fnv32MixHash`, `encryptWebhookWithPassphrase`, `decryptWebhookWithPassphrase`, `unlockWebhookVaultWithCredentials`).
   - معايرة التوقيت السحابي المونوتوني (`calibrateCloudClockOffset` و `getSyncedNow`) وتوليد المعرفات الفريدة عالمياً (`generateRecordUUID` و `isCollisionProofUUID`).
   - دوال منع تكرار السجلات (`areSalesRowsDuplicate`, `arePendingSalesDuplicate`, `areExpensesDuplicate`, `deduplicateAllDaysInState`) وتوحيد سجل التجار العالمي (`unifyGlobalMerchantsRegistry`).
   - بناء بيانات الرقابة وحساب فروق التعديل النصية (`buildRecordAuditMeta`, `computeRecordFieldDiffText`, `renderAuditTrailBadgeHtml`) وإدارة قفل اليوم المحاسبي (`isDayLocked`, `toggleDayLockState`).
2. **`js/accounting.js` (المحرك المحاسبي، الخزينة، وتكويد التجار):**
   - إدارة أيام الدورة (`addSpecificDayToCycle`, `editSpecificDayInCycle`, `deleteSpecificDayFromCycle`).
   - أوضاع التصفير الذكي الثلاثة (`clearActiveFarmMovementsKeepMerchants`, `clearAllSiteMovementsAndArchiveKeepMerchants`, `clearEverythingToFactoryZeroState`).
   - الترقيم المتسلسل المستقل للميزان والسندات (`getNextSequentialScaleNo`, `getNextSequentialVoucherNo`).
   - التكويد الموحد للتجار وفصل السيارات الفرعية (`cleanMerchantBaseName`, `normalizeArabicMerchantCompareKey`, `resolveMerchantCode`, `ensureMerchantExists`).
   - المعادلات المحاسبية اليومية والتراكمية (`roundMoney2`, `computeSaleRow`, `computeDaySummary`, `computeFarmCumulativeTrialBalance`, `computeMerchantAggregates`, `computeMerchantDetailedLedger`, `computeMerchantCrossFarmDebtReference`).
3. **`js/storage-sync.js` (التخزين المحلي، IndexedDB، الدمج السحابي، وطابور Delta Outbox):**
   - القراءة والكتابة في `LocalStorage` و `window.name` و `IndexedDB` (`loadState`, `saveState`, `saveToIndexedDB`, `loadFromIndexedDBAsync`).
   - إدارة أرشيف المزارع المتعددة (`syncActiveFarmIntoArchive`, `activateFarmFromArchive`).
   - إدارة شواهد القبور وتقليمها (`recordDeletedItem`, `unrecordDeletedItem`, `pruneDeletedTombstones`, `sanitizeMergedTombstonesAgainstLiveData`).
   - محرك الدمج الذري على مستوى السجل (`mergeArraysById`, `mergeDaysObjects`, `mergeCloudDataIntoLocal`).
   - الاتصال السحابي والمزامنة الحية (`pushDatabaseToCloud`, `pullDatabaseFromCloud`, `startLiveRealtimeSyncEngine`).
   - **محرك طابور الحركات الجزئية (`v74`):** دالة `enqueueDeltaSyncEvent(actionType, payload)` مع ميزة ضغط الطابور (Outbox Compaction) ودالة `applyIncomingDeltaEvents(eventsList)`.
4. **`js/excel-engine.js` (محرك الربط الثنائي مع الإكسيل والنسخ الاحتياطي JSON):**
   - استيراد وتصدير ملف الإكسيل الكامل المكون من 15 شيت (`importWorkbookIntoAppState`, `exportFullWorkbookXlsx`) وتصدير كشف حساب تاجر منفرد (`exportMerchantDrillDownToExcel`).
   - تصدير واسترجاع النسخة الاحتياطية الشاملة بصيغة JSON (`exportFullJsonBackup`, `restoreFullJsonBackupFromText`) وعرض جدول سجل الرقابة الزمني (`renderBackupAndAuditCenterUI`).
5. **`js/print-export.js` (محرك الطباعة المعزولة، البون، الصور، والـ PDF):**
   - العزل الطباعي (`activateIsolatedPrintMode`, `deactivateMerchantPrintMode`, `triggerTablePrint`).
   - طباعة وتصدير كارتة/بون الميزان (3 نسخ في ورقة واحدة) ومحضر تصفية اليوم الرسمي وكشف حساب التاجر كصورة `PNG` أو ملف `PDF` (`exportScaleReceiptAsImageOrPdf`, `exportMerchantStatementAsImageOrPdf`, `exportPrintTargetAsImageOrPdf`).
   - توليد ملف `index.html` خفيف لـ GitHub Pages (مشفر بتسجيل الدخول) وكود التضمين الشامل لـ Google Sites (`buildEmbeddedGoogleSitesHtml`).
6. **`js/ui-controllers.js` (المتحكمات، الرسم الذكي، الفلاتر، ووضع المندوب):**
   - دوال الرسم الذكي (`renderAll`, `renderDailyView`, `renderDashboardView`, `renderMerchantsAndStatements`, `renderExpensesStatementView`, `renderUsersAndPermissionsUI`).
   - محرك الفلترة والفرز الشبيه بالإكسيل لجميع جداول الموقع (`applyExcelSortAndFilter`, `applyDomTableExcelEngine`).
   - محرك التوزيع التلقائي المتدرج للعهدة (`distributeCustodyWaterfall`, `depositCustodySurplusToMerchantAccount`).
   - إدارة وضع المندوب المبسط (`isLiteFieldModeEffective`, `setLiteFieldMode`, `renderLiteFieldModeComponents`) ووضع سند تحصيل المديونية (`setSaleEntryMode`) والتنقل السريع بزر `Enter` داخل `initFarmSalesApp()`.

---

## 2. القواعد المحاسبية الصارمة (Strict Business & Accounting Rules)

> **⚠️ قاعدة ذهبية:** يُمنع منعاً باتاً تعديل أو تقريب أو اختصار أي معادلة من المعادلات المحاسبية التالية تحت أي ظرف. جميع العمليات الحسابية المالية تمر عبر دالة `roundMoney2(v)` لمنع أخطاء الفاصلة العائمة (`Floating-Point Precision Errors`).

### أ. معادلات الوزن والفاتورة (وشرط منع `w2 < w1`):
1. **الوزنة الأولى (`w1`):** وزن السيارة فارغة (كجم).
2. **الوزنة الثانية (`w2`):** وزن السيارة محملة/قائم (كجم).
3. **شرط التحقق الصارم:** يجب دائماً أن تكون `w2 >= w1` و `w2 > 0`.
   - إذا أدخل المستخدم `w2 < w1`، يتم إظهار بانر التحذير الأحمر (`#weightValidationAlert`) فوراً، وتكون قيمة الوزن الصافي `netWeight = 0`، ويُمنع إتمام الحفظ النهائي للحركة.
4. **الوزن الصافي (`netWeight`):**
   $$\text{netWeight} = (\text{w2} \ge \text{w1} \land \text{w2} > 0) \ ? \ \text{roundMoney2}(\text{w2} - \text{w1}) : 0$$
5. **إجمالي الفاتورة بالإكرامية (`totalWithTip`):**
   $$\text{baseAmount} = \text{roundMoney2}(\text{netWeight} \times \text{price})$$
   $$\text{totalWithTip} = \text{roundMoney2}(\text{baseAmount} + \text{tip})$$
6. **مطابقة توازن الفاتورة (`invoiceDiff`):**
   $$\text{totalPaidAndCredit} = \text{roundMoney2}(\text{cashSales} + \text{transferSales} + \text{creditSales})$$
   $$\text{invoiceDiff} = \text{roundMoney2}(\text{totalPaidAndCredit} - \text{totalWithTip})$$
   *(تكون الفاتورة متزنة عندما يكون $|\text{invoiceDiff}| \le 1$)*.

### ب. معادلة الخزينة النقدية وفصل التحويلات والعهدة:
1. **إجمالي وارد النقدية لليوم قبل المصاريف (`totalCashBeforeExpenses`):**
   $$\text{totalCashBeforeExpenses} = \text{roundMoney2}(\text{sumCashSales} + \text{sumDebtCash} + \text{sumPrevCash})$$
   *(يشمل حصرياً: نقدي مبيعات اليوم + نقدي تحصيل مديونيات المزرعة الحالية + نقدي تحصيلات المزارع السابقة)*.
2. **صافي نقدية حركات اليوم بعد المصاريف (`netCashInBox`):**
   $$\text{netCashInBox} = \text{roundMoney2}(\text{totalCashBeforeExpenses} - \text{sumExpenses})$$
3. **الرصيد النقدي الافتتاحي المرحّل من أمس (`openingCashFromPrevDay`):**
   - في اليوم الأول ($d = 1$): يساوي `Number(dayObj.openingCash) || 0`.
   - في الأيام ($d > 1$): يساوي تلقائياً `carriedForwardCash` المسجل في اليوم السابق ($d - 1$).
4. **إجمالي النقدية المتاحة بالخزنة (`totalAvailableCashInBox`):**
   $$\text{totalAvailableCashInBox} = \text{roundMoney2}(\text{openingCashFromPrevDay} + \text{netCashInBox})$$
5. **إجمالي النقدية المسلمة والمرحّلة (`totalSettledAndCarriedCash`) وفرق الخزينة (`cashBoxDiff`):**
   $$\text{totalSettledAndCarriedCash} = \text{roundMoney2}(\text{deliveredCash} + \text{carriedForwardCash})$$
   $$\text{cashBoxDiff} = \text{roundMoney2}(\text{totalAvailableCashInBox} - \text{totalSettledAndCarriedCash})$$
   *(إذا كان الفرق $0$ فالخزينة مطابقة ✓، وإذا كان $> 0$ فهو عجز توريد/متبقي بالصندوق، وإذا كان $< 0$ فهو زيادة توريد)*.
   *(في ميزان المراجعة التراكمي للمزرعة بالكامل `computeFarmCumulativeTrialBalance`، يُحسب `totalCashInflowBeforeExpenses` بجمع النقدية الداخلة عبر كل الأيام دون تكرار الرصيد المرحّل بين الأيام، ويُقارن مع مجموع `sumDeliveredCash` لكل الأيام مضافاً إليه `lastDayCarriedForwardCash` لآخر يوم نشط فقط لمنع الازدواج المحاسبي)*.
6. **قاعدة فصل التحويلات البنكية والشيكات:**
   - جميع التحويلات (`transferSales`, `debtTransfer`, `prevTransfer`) **لا تدخل الخزينة النقدية إطلاقاً** وتُعامل معاملة الآجل بالنسبة لصندوق النقدية.
   - تحويلات المزرعة الحالية (`currentFarmTransfers = sumTransferSales + sumDebtTransfer`) تُخصم من مديونية التاجر في المزرعة الحالية.
   - تحويلات المزارع السابقة (`sumPrevTransfer`) ونقدي المزارع السابقة (`sumPrevCash`) تخص مواقع أخرى **ولا تُخصم أبداً من مديونية التاجر في المزرعة الحالية**.
7. **قاعدة العهدة المستقلة والتوزيع المتدرج (`Custody Waterfall`):**
   - حقول العهدة (`custodyCash`, `custodyTransfer`, `custodyTransferType`) هي بيان مستقل يُوزع تلقائياً عبر دالة `distributeCustodyWaterfall` بالترتيب المحاسبي التالي:
     1. **أولاً:** سداد المديونية السابقة على التاجر في المزرعة الحالية (`debtCash`, `debtTransfer`).
     2. **ثانياً:** توجيه المتبقي من العهدة لسداد فاتورة اليوم (`cashSales`, `transferSales`) عند إدخال الوزنة الثانية.
     3. **ثالثاً:** حساب باقي الفاتورة آجلاً (`creditSales`)، أو إظهار الفائض في `netCustodyRemaining` مع توفير زر (`#btnDepositCustodySurplusToAccount`) لإيداع الفائض كرصيد دائن تحت حساب التاجر.

### ج. آليات "سند تحصيل مديونية فقط" (`isDebtCollectionOnly`) وحساب الذمم:
1. **تعريف سند التحصيل المستقل:** يُصنف السجل كـ `isDebtCollectionOnly = true` إذا لم يكن وزنة مؤقتة (`!row.isPending`) وكانت (`w1 === 0 && w2 === 0 && totalWithTip === 0 && cashSales === 0 && transferSales === 0 && creditSales === 0`) مع وجود تحصيل فعلي (`debtCash > 0 || debtTransfer > 0 || prevCash > 0 || prevTransfer > 0` أو `entryMode === 'debt_only'`).
2. **معاملته برمجياً ومحاسبياً:**
   - يأخذ رقم سند متسلسل مستقل (`voucherNo` عبر `getNextSequentialVoucherNo`) منفصل عن مسلسل الميزان (`scaleNo`).
   - لا يُضاف إلى عدد سيارات التحميل (`countCars`) حتى لا يشوه متوسط وزن السيارة (`avgCarWeight`)، بل يُحصى في `countDebtVouchers`.
   - يُرتب دائماً في نهاية جدول المبيعات اليومي بعد جميع حركات الميزان عبر دالة `sortSalesListByScaleNo`.
3. **معادلة التكويد الموحد ومديونية التاجر:**
   - أي سيارة فرعية تحمل رقماً (مثل: `كرنك 1`، `كرنك 2`) تُربط تلقائياً بنفس الكود الموحد للتاجر الأساسي (`104 - كرنك`) عبر `resolveMerchantCode`.
   - صافي مديونية التاجر أو المزرعة الحالية في أي لحظة:
     $$\text{ClosingDebt} = \sum (\text{creditSales} - \text{debtCash} - \text{debtTransfer})$$

---

## 3. هيكل البيانات الدقيق (Data Schema & Storage - v74)

### أ. الهيكل الكامل لكائن الحالة `appState` في `v74`:
> **⚠️ تنبيه هيكلي هام:** يقع الحقلان `syncOutbox: []` و `lastDeltaSyncAt: 0` في **المستوى الأعلى (Root Level)** لكائن `appState`، ويُحظر وضعهما داخل كائن `deletedIds`.

```javascript
{
  farmName: "اسم المزرعة النشطة",
  lastFarmSwitchAt: 1730000000000,
  lastExcelSync: "نص حالة آخر مزامنة",
  currentDay: 1,                  // اليوم المفتوح حالياً (1..10)
  visibleDays: [1],               // مصفوفة أرقام الأيام المفتوحة والنشطة
  activeTab: "daily",             // daily | dashboard | merchants | transfers | expenses | sync
  merchantsViewFilter: "all",     // all | active
  transfersViewFilter: "all",     // all | active
  prevFarmsViewFilter: "all",     // all | active
  expensesViewFilter: "all",      // all | active
  pendingChanges: 0,              // عداد التعديلات المحلية
  hasLocalEdits: false,
  liveSyncEnabled: true,
  liveSyncIntervalSec: 5,
  syncOutbox: [],                 // [v74] طابور الحركات الجزئية المعلقة للرفع: [{ action, payload, ts }]
  lastDeltaSyncAt: 0,             // [v74] آخر طابع زمني (Timestamp ms) لمزامنة جزئية ناجحة مع السحابة
  deletedIds: {                   // قوائم المعرفات المحذوفة (Tombstone IDs)
    sales: [],
    pendingSales: [],
    expenses: [],
    merchants: [],
    users: [],
    farms: []
  },
  deletedTimestamps: {            // خرائط وقت الحذف الدقيق لكل معرف { [id]: timestampMs }
    sales: {},
    pendingSales: {},
    expenses: {},
    merchants: {},
    users: {},
    farms: {}
  },
  webhookUrl: "https://script.google.com/macros/s/.../exec",
  updatedAt: "2026-10-29T...",
  farmResetAt: 0,
  factoryZeroWipeAt: 0,
  lastBulkImportAt: 0,
  defaultPrice: 0,                // السعر الافتراضي الثابت لليوم
  defaultTip: 0,                  // الإكرامية الافتراضية الثابتة
  lastScaleNo: 0,
  lastVoucherNo: 0,
  inactivityTimeoutMin: 20,       // زمن الخروج التلقائي لعدم النشاط بالدقائق (0 = متوقف)
  showFloatingActionBar: true,
  showAuditMetadata: true,
  liteFieldMode: false,           // حالة تفعيل وضع شاشة المندوب المبسط
  autoLiteFieldOnMobile: true,    // التفعيل التلقائي لوضع المندوب على شاشات الهاتف
  stickyTableOptions: {
    headers: true,
    footers: true,
    rightCols: true,
    leftCols: true
  },
  activeUserId: "admin",
  isLoggedIn: false,
  lastActivityAt: 1730000000000,
  users: [
    {
      id: "admin",
      username: "admin",
      password: "admin",
      name: "مدير الموقع (كامل الصلاحيات)",
      phone: "",
      jobTitle: "مدير عام المزرعة",
      isSystem: true,
      updatedAt: 1730000000000,
      perms: {
        sales: true, expenses: true, merchants: true, farms: true, admin: true,
        liteFieldMode: false, showSyncExcel: true, showSyncCloud: true, showSyncWebhook: true
      }
    }
  ],
  merchants: [
    { code: 101, name: "اسم التاجر الأساسي", updatedAt: 1730000000000 }
  ],
  days: {
    "1": {
      dayNumber: 1,
      dateLabel: "اليوم 1",
      labelUpdatedAt: 0,
      sales: [],                  // حركات البيع المكتملة وسندات التحصيل
      pendingSales: [],           // السيارات المحجوزة مؤقتاً بانتظار الوزنة 2
      expenses: [],               // مصروفات ومكافآت اليوم
      deliveredCash: 0,           // النقدية الموردة للإدارة/البنك
      deliveredCashUpdatedAt: 0,
      carriedForwardCash: 0,      // الرصيد النقدي المرحّل لليوم التالي بالخزنة
      carriedForwardCashUpdatedAt: 0,
      isLocked: false,            // حالة تشميع وإقفال اليوم محاسبياً
      lockedBy: "",
      lockedAtTxt: "",
      lockUpdatedAt: 0,
      clearedAt: 0,
      addedAt: 0,
      isHidden: false
    }
    // ... حتى اليوم "10"
  },
  farmsArchive: {
    "اسم المزرعة": { /* نسخة كاملة مستقلة من بيانات المزرعة وأيامها الـ 10 */ }
  }
}
```

### ب. هيكل سجل الحركة الفردية (Sale / Pending / Expense Record Schema):
كل حركة داخل `sales` أو `pendingSales` أو `expenses` تحمل معرّف UUID مانعاً للتصادم (`d1_173..._...`) بالإضافة إلى بصمة الرقابة الكاملة: 
- `id`: معرف نصي فريد عالمياً يطابق النمط `/^[0-9]{10,}_[0-9a-z]{6,}_[0-9a-z]{8,}$/i`. 
- `createdAt`, `createdBy`, `createdTimeTxt`: ختم الإنشاء الأصلي واسم المندوب المسجل (لا يتغير أبداً عند التعديل). 
- `updatedAt`, `updatedBy`, `updatedTimeTxt`: ختم آخر تعديل واسم المعدل. 
- `isEdited`, `editVersion`: مؤشر التعديل ورقم الإصدار المتزايد (1, 2, 3...) لكسر التعادل عند الدمج. 
- `lastEditDiffText`, `editHistory`: سجل نصي تفصيلي للتعديلات بصيغة (قبل ⬅️ بعد) بحد أقصى 20 تعديلاً لكل حركة. 
- `importedAt`, `excelCompositeKey`: ختم الاستيراد من الإكسيل والمفتاح المركب لمنع تكرار صفوف الإكسيل المستوردة. 

### ج. مفاتيح التخزين المحلي (LocalStorage & IndexedDB):
- `STORAGE_KEY`: `'farm_sales_committee_v70_clean_slate_state'`.
- `LEGACY_STORAGE_KEYS`: `['farm_sales_committee_v68_clean_slate_state', 'farm_sales_committee_v67_clean_slate_state']`.
- `ENCRYPTED_VAULT_STORAGE_KEY`: `'farm_sales_encrypted_webhook_vault_v70'`.
- **مفاتيح التفضيلات المشتقة من `STORAGE_KEY`:**
  - `_webhook_url` (رابط السحابة). 
  - `_show_floating_bar` (إظهار/إخفاء الشريط العائم). 
  - `_show_audit_metadata` (إظهار/إخفاء شارات الرقابة بجدول البيع). 
  - `_lite_field_mode` و `_auto_lite_on_mobile` (تفضيلات وضع المندوب المبسط). 
  - `_sticky_table_options` (تفضيلات تثبيت الرؤوس والأعمدة الأربعة). 
- `window.name Fallback`: `'FARM_SALES_CLEAN_STATE_V67:' + serialized` (لضمان عمل الموقع داخل بيئات الـ iframe المقيدة مثل Google Sites). 
- **قاعدة بيانات IndexedDB:**
  - اسم القاعدة: `'FarmSalesCleanSlateDB_v67'`. 
  - اسم المخزن: `'farm_database_store'`. 
  - مفتاح السجل الرئيسي: `'master_cloud_state'`. 

---

## 4. محرك المزامنة الحالي والهدف القادم (Sync Engine - v74 to v75)

### أ. آليات الحماية والدمج المطبقة حالياً في v74:
- **منع الحذف الشبحي (Anti-Ghost Deletion & OR-Set Tombstones):**
  - عند حذف أي عنصر، يُسجل في `deletedIds[category]` مع توقيت حذفه الدقيق في `deletedTimestamps[category][id]` عبر `recordDeletedItem` (بحيث يكون وقت الحذف أكبر دائماً من وقت إنشاء/تحديث العنصر). 
  - قبل أي دمج سحابي، تعمل دالة `sanitizeMergedTombstonesAgainstLiveData` لمقارنة شواهد القبور مع السجلات الحية في الطرفين؛ فإذا وُجد سجل حي يحمل `updatedAt` أو `importedAt` أحدث من ختم الحذف (`deletedAt`)، يتم إبطال شاهد القبر القديم فوراً واستبقاء السجل الحي.
  - تعمل دالة `pruneDeletedTombstones` على تقليم شواهد القبور بحيث لا تتجاوز 2000 معرف لكل فئة لمنع تضخم حجم JSON.
- **معايرة فروق توقيت الأجهزة (Clock Skew Tolerance):**
  - يعتمد النظام هامش تسامح زمني قدره 60 دقيقة (`CLOCK_SKEW_BUFFER_MS = 60 * 60 * 1000`) لحماية حركات المندوبين الذين تعاني هواتفهم من تأخر الساعة.
  - دالة `calibrateCloudClockOffset(cloudUpdatedAtIso)` تعاير متغير `cloudClockOffsetMs` للأمام فقط (Monotonic Forward Calibration) إذا كان توقيت السحابة متقدماً على ساعة الجهاز المحلي، وتُقرأ جميع الأختام الزمنية عبر `getSyncedNow()`.
- **حل التعديلات المتزامنة ومطابقة الإكسيل (Concurrent Edits & Excel Composite Key):**
  - تدمج دالة `mergeArraysById` العناصر بناءً على المعرف الفريد (`id` أو `code`) أولاً؛ وعند وجود نسختين لنفس المعرف، تفوز النسخة صاحبة `updatedAt` الأحدث، وفي حال التساوي تفوز النسخة ذات `editVersion` الأكبر، مع دمج مصفوفة `editHistory` والحفاظ على `createdBy` الأصلي.
  - لمنع تكرار الحركات عند استيراد نفس ملف الإكسيل من جهازين مختلفين، تفحص دوال `areSalesRowsDuplicate` و `arePendingSalesDuplicate` و `areExpensesDuplicate` قيمة `excelCompositeKey` وتطابق بيانات التاجر والسيارة والأوزان والمبالغ المالية.
  - لمنع تداخل النبض الخلفي مع الإدخال المحلي (Race Conditions)، يتوقف السحب التلقائي الخلفي في `pullDatabaseFromCloud` إذا كان هناك رفع جاري (`isCloudSyncInProgress`) أو تعديلات معلقة أو خلال 10 ثوانٍ من آخر تعديل محلي (`Date.now() - lastLocalMutationAt < 10000`).
- **محرك طابور الحركات الجزئية المحلي (v74 Delta Outbox):**
  - دالة `enqueueDeltaSyncEvent(actionType, payload)` تلتقط كافة العمليات (`UPSERT_SALE`, `UPSERT_PENDING`, `UPSERT_EXPENSE`, `UPDATE_DAY_META`, `UPSERT_MERCHANT`, `UPSERT_USER`, `DELETE_*`) وتطبق خوارزمية Outbox Compaction لدمج الأحداث المتكررة لنفس المعرف داخل `appState.syncOutbox`. 
  - دالة `applyIncomingDeltaEvents(eventsList)` تطبق الحركات الجزئية الواردة مباشرة على الحالة المحلية مع احترام `updatedAt` و `deletedTimestamps`.

### ب. 🎯 خارطة الطريق والمطلوب تنفيذه في المحادثة الجديدة (المرحلة الرابعة: الإصدار v75):
المهمة الوحيدة والقادمة في المحادثة الجديدة هي تفعيل المزامنة الجزئية السحابية اللحظية (End-to-End Cloud Delta Sync & GAS LockService) لإصدار النسخة النهائية v75 عبر الخطوات الثلاث التالية:
1. **تطوير دوال `pushDatabaseToCloud` و `pullDatabaseFromCloud` في `js/storage-sync.js` لبروتوكول Delta Sync:**
   - عند الرفع (`pushDatabaseToCloud`): إذا كان `appState.syncOutbox.length > 0` ولم يكن الرفع تصفيرًا شاملاً (`!skipPreFetchMerge`)، يتم إرسال حزمة جزئية صغيرة (`mode: 'delta_sync'`, `deltaEvents: appState.syncOutbox`, `since: appState.lastDeltaSyncAt`, `farmName: appState.farmName`) بدلاً من إرسال قاعدة البيانات بالكامل. وعند استلام رد النجاح من السيرفر، يتم تفريغ العناصر التي تم رفعها من `appState.syncOutbox`، وتحديث `appState.lastDeltaSyncAt`، وتطبيق أي `incomingDeltaEvents` أعادها السيرفر في نفس الرد.
   - عند السحب الدوري الخلفي (`pullDatabaseFromCloud` في وضع `isLiveBackgroundTick`): إذا كان `appState.lastDeltaSyncAt > 0` والمتصفح يحتوي على بيانات المزرعة، يطلب المتصفح فقط الحركات التي تغيرت بعد آخر طابع زمني عبر (`?mode=delta_pull&since=${appState.lastDeltaSyncAt}&_t=${Date.now()}`)، ويطبقها فوراً عبر `applyIncomingDeltaEvents`، مما يقلل استهلاك البيانات بنسبة 98%.
2. **التوافق التلقائي الرجعي (Auto-Fallback):**
   - الحفاظ التام على آلية السحب الكامل والرفع الكامل (Full State Snapshot) عند فتح متصفح جديد لأول مرة (`lastDeltaSyncAt === 0` أو عدم وجود مزرعة محلياً)، أو عند تنفيذ تصفير للمزرعة، أو في حال أعاد سكربت جوجل القديم لدى المستخدم الحالة الكاملة بدلاً من رد `delta_sync`، بالإضافة إلى دعم طلبات PATCH الجزئية لروابط Firebase (`firebaseio.com` / `firebasedatabase.app`).
3. **تحديث كود Google Apps Script داخل زر (`#btnCopyCloudScriptCode`) في `js/ui-controllers.js`:**
   - دعم قفل التزامن الذري `LockService.getScriptLock()` (`lock.waitLock(15000)` / `lock.tryLock(15000)`) لمنع أي تضارب عند وصول طلبات من عدة مندوبين في نفس اللحظة.
   - قراءة الحالة المخزنة من القطع المقسمة (`DB_CHUNK_0` .. `DB_CHUNK_N` بحجم 2500 حرف لكل قطعة لتفادي حد 9KB في `PropertiesService`)، ومعالجة طلبات `mode === 'delta_sync'` بدمج `deltaEvents` الواردة داخل الحالة السحابية بالمعرفات والطوابع الزمنية، وحفظ سجل آخر حركات جزئية (`DELTA_LOG_EVENTS` مقلماً لآخر 300 حدث) لخدمة طلبات `doGet` عندما يكون `e.parameter.mode === 'delta_pull'` وإرجاع الأحداث التي لها `ts > since` فقط.
4. **تحديث الإصدار والوثائق وتغليف الحزمة النهائية (v75):**
   - تحديث رقم الإصدار والكاش في `index.html`، `sw.js`، `vendor/vendor-loader.js`، `README.md`، و `HANDOVER_TECHNICAL_SUMMARY.md` إلى `v75`، وإرفاق الملف المضغوط النهائي الشامل للمشروع باسم `farm-sales-committee-v75-enterprise-delta-sync.zip`.

---

## 5. واجهة وتجربة المستخدم (UI/UX & Mobile Mode)

### أ. آلية عمل "وضع شاشة المندوب المبسط" (Lite Field Mode):
- **الفلسفة الهندسية:** عند تفعيل وضع المندوب، يُضاف الكلاس `lite-field-mode-active` إلى وسم `<body>`، ويتم تثبيت التبويب النشط على `daily`، وإخفاء كافة الجداول المحاسبية المعقدة والتبويبات الأخرى للإبقاء حصرياً على 3 عناصر ميدانية فقط مصممة للاستخدام السريع بيد واحدة على الهاتف بدون تمرير أفقي: 
  1. **العنصر الأول (`#litePendingCardsStripContainer`):** شريط بطاقات أفقية قابلة للسحب للسيارات المحجوزة مؤقتاً بانتظار الوزنة الثانية، مزود بزر وشريط بحث سريع مدمج (`#inpLiteFilterPendingCards`)، وبمجرد لمس البطاقة يتم استدعاء `recallPendingSaleById` والتركيز فوراً على خانة الوزنة الثانية (`#inpW2`).
  2. **العنصر الثاني (`#saleFormCard`):** نموذج تسجيل حركة بيع / تحصيل مديونية مع التنقل السريع بزر Enter والشريط السفلي العائم للميزان (`#mobileWeighbridgeActionBar`).
  3. **العنصر الثالث (`#liteSalesCardsContainer`):** عرض حركات البيع المسجلة اليوم في شكل بطاقات موبايل مدمجة وواضحة بدلاً من الجدول ذي الـ 17 عموداً، مع أزرار طباعة البون والتعديل والحذف.
- **حفظ الحالة والتفعيل التلقائي:**
  - يُحفظ الوضع في `appState.liteFieldMode` (`STORAGE_KEY + '_lite_field_mode'`) وخيار التفعيل التلقائي للموبايل في `appState.autoLiteFieldOnMobile` (`STORAGE_KEY + '_auto_lite_on_mobile'`). 
  - إذا كان حساب المستخدم يمتلك صلاحية `perms.liteFieldMode === true` (وليس مديراً)، فإن دالة `applyAutoLiteFieldModeOnLoginOrSwitch()` تفعل وضع المندوب تلقائياً فور دخوله من شاشة موبايل (`window.innerWidth < 768`).

### ب. منع النوافذ المعيقة والاعتماد على Toast والنوافذ المدمجة:
- يُمنع استخدام `alert()` أو `confirm()` أو `prompt()` التقليدية لأنها توقف خيط التنفيذ (Main Thread) وغالباً ما تُحظر داخل بيئات الـ iframe مثل Google Sites.
- يتم استخدام دالة `showToast(msg, icon)` لعرض تنبيهات عائمة غير معيقة تختفي تلقائياً بعد 3600ms.
- القرارات التفاعلية تتم عبر نوافذ DOM مدمجة مثل نافذة إدخال السعر المفقود (`#askMissingPriceModal`) ولوحة التصفير الذكي ثلاثية الأوضاع (`#smartResetInlineBox`).

---

## 6. ⚠️ قواعد حماية محرك الأوفلاين (Offline Engine Guardrails - CRITICAL)

> 🚨 **تحذير معماري صارم:** أي إخلال بالقواعد الأربع التالية سيؤدي إما إلى تعطل العمل بدون إنترنت (Offline Mode) أو دخول المتصفح في حلقة تحديث لا نهائية (Infinite Reload Loop) أو توقف الأزرار عن العمل:

1. **الفصل الهندسي لإدارة الكاش ومنع حلقات التحديث (Cache Lifecycle & Loop Guard):**
   - إدارة الكاش وحذف الكاشات القديمة عند الترقية هي مسؤولية حدث `activate` في `sw.js` (أو عند ضغط المستخدم يدوياً على زر التحديث الصريح `forceAppHardReload` وهو متصل بالإنترنت فقط). 
   - يُمنع منعاً باتاً استدعاء `caches.delete` عشوائياً أثناء التشغيل العادي أو عندما يكون المتصفح أوفلاين (`!navigator.onLine`).
   - في `vendor/vendor-loader.js`، يقوم درع الحماية باعتراض `navigator.serviceWorker.addEventListener('controllerchange', ...)` ولا يسمح بإعادة تحميل الصفحة إلا إذا كان `window.__manualForceUpdateRequested === true`.
2. **التخزين الاستباقي من الصفحة (`#pwaOfflineBootstrapScript`):**
   - يحتوي `index.html` في نهايته على سكربت `initOfflineFirstPwaEngine` الذي يعمل عند حدث `window.load` (في حال الاتصال بالإنترنت) ليقوم بفتح الكاش النشط وتخزين الصفحة الحالية وجميع ملفات `CORE_URLS` (سواء بالمسار المجرد `./js/...` أو بالمسار المزود بـ `?v=...`) باستخدام `fetch(url, { cache: 'no-store' })` ثم `cache.put`، مما يضمن توفر جميع الملفات في CacheStorage حتى في البيئات التي يتأخر فيها تنشيط الـ Service Worker في الزيارة الأولى.
3. **المطابقة الذكية في عامل الخدمة (`matchFromCacheSmart` & `{ ignoreSearch: true }`):**
   - في `sw.js`، تعتمد دالة `matchFromCacheSmart(req, isHtmlNav)` استراتيجية بحث متعددة الطبقات:
     - المطابقة الدقيقة للطلب `cache.match(req)`. 
     - المطابقة مع تجاهل معاملات الاستعلام `cache.match(req, { ignoreSearch: true })` لضمان أن طلب `./js/core-state.js?v=75` يطابق `./js/core-state.js` المخزن في الكاش. 
     - لطلبات التصفح (`isHtmlNav`)، إرجاع `./index.html` أو `./` كبديل فوري عند انقطاع الشبكة. 
     - استخلاص اسم الملف (`fileName`) والبحث عنه في `./` و `./js/` و `./vendor/` مع `{ ignoreSearch: true }`.
4. **سلامة الصياغة البرمجية عند تعديل الملفات (Syntax & Comment Integrity):**
   - عند إجراء أي تعديل برمجي أو نصي على ملفات `./js/*.js` (وخاصة `js/ui-controllers.js`)، يجب الحفاظ التام على بادئة التعليقات الثنائية (`//`) في جميع الأسطر التعليقية، والتحقق من توازن الأقواس (`{}`) وسلامة جمل `if / else` قبل توليد ملف الـ `.zip` النهائي لضمان عدم حدوث أي SyntaxError يوقف تهيئة `initFarmSalesApp()`.

---

## 7. ✅ سجل إنجازات وترقيات الإصدار `v103` (`farm-sales-v105-sync-loop-and-ui-fix`)

تم في الإصدار **`v86`** إغلاق كافة ملاحظات الفحص التقني والجودة الشاملة (QA Audit) واعتماد التحسينات المعمارية والمحاسبية التالية:
1. **إحكام طابور المزامنة الجزئية (`syncOutbox`):** إدراج أحداث تعديل أسماء التجار (`UPSERT_MERCHANT`) وإضافة/تعديل المستخدمين وتحديث الملف الشخصي (`UPSERT_USER`) في طابور `syncOutbox` لضمان مزامنتها اللحظية عبر بروتوكول `delta_sync`.
2. **دقة الفاصلة العائمة بنسبة 100% (`roundMoney2`):** تغليف كافة العمليات الحسابية التراكمية والفرعية في `js/accounting.js` و `js/storage-sync.js` بدالة `roundMoney2`.
3. **تطوير تجربة المندوب الميداني (`Lite Field Mode`):** إخفاء الهيدر الرئيسي (`#mainHeader`) في وضع المندوب لمنع الازدواجية، ورفع الهامش السفلي (`padding-bottom: 135px / 150px`)، وإضافة خيار تثبيت شريط المندوب العلوي (`#chkStickyLiteBanner` / `.sticky-lite-banner`) المحفوظ في `LocalStorage` (`pref_sticky_lite_banner`).
4. **مهلة الشبكة الذكية (`3s Network Timeout`) وترقية الكاش (`v86`):** إضافة مهلة 3 ثوانٍ باستخدام `Promise.race` و `AbortController` لطلبات الملفات الأساسية في `sw.js` للتحول الفوري للكاش عند ضعف شبكة المزرعة، وترقية الكاش الموحد إلى `farm-sales-v86-bug-fixes` دون استخدام `caches.delete` خارج حدث `activate`.
5. **الاستنساخ الكسول للفلاتر (`Lazy DOM Cloning`):** تأجيل استنساخ عقد الـ DOM (`cloneNode(true)`) في `applyDomTableExcelEngine` ليتم فقط عند تفعيل الفلتر أو الفرز فعلياً عبر `captureDomTableRawRows` لتقليل استهلاك الذاكرة على الهواتف الضعيفة.

6. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes`):**
   - **إصلاح ظهور شريط المندوب في صفحة الدخول:** إزالة الكلاس `lite-field-mode-active` وإخفاء `#liteFieldModeActiveBanner` (`style.display = 'none'`) فور تسجيل الخروج اليدوي أو التلقائي (`Session Timeout`) أو عند عدم تسجيل الدخول.
   - **جعل وضع المندوب المبسط هو الوضع الافتراضي للموبايل:** تفعيل وضع المندوب المبسط تلقائياً وإظهار شريط المندوب فور تسجيل الدخول من الهواتف المحمولة (`window.innerWidth <= 768`) دون الحاجة لتفعيله يدوياً في كل جلسة.

7. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes` — الانتقال الكامل والمؤمّن إلى Firebase Realtime Database):**
   - تم الانتقال بالكامل إلى Firebase Realtime Database (REST API). تم تأمين طلبات PATCH عبر آلية الجلب والدمج المسبق الذري (Atomic Pre-Fetch Merge) لمنع تضارب المصفوفات، وتم تأمين الواجهة بإخفاء الرمز السري عن المندوبين.
   - تمت إزالة زر نسخ كود Google Apps Script القديم (`#btnCopyCloudScriptCode`)، وإنشاء حقلين مخصصين لمدير الموقع فقط (`firebaseUrlInput` و `firebaseSecretInput` من نوع `password`) داخل قسم `#adminFirebaseSettingsSection` مع حفظهما في `LocalStorage` وتشفيرهما داخل خزينة الدخول (`v70_vault`).

8. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes`):**
   - **تحسين رسائل أخطاء الاتصال:** تم تعديل محرك المزامنة لالتقاط أخطاء المصادقة الخاصة بـ Firebase (مثل خطأ 401 عند إدخال رمز سري خاطئ أو 404 لرابط غير صحيح) وإظهار رسالة واضحة للمدير بدلاً من إظهار رسالة (الشبكة غير مستقرة) العشوائية.

9. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes` — إغلاق الثغرات الأمنية وإعادة هيكلة منطق الصلاحيات):**
   - **حصر النسخ الاحتياطي وسجل الرقابة والتصفير بالمدير فقط (`isAdm`):** إخفاء بطاقة `#fullJsonBackupAndAuditCard` وزر `#btnResetDemoData` ودوال التصفير الثلاث بالكامل عن غير المديرين.
   - **إخفاء بطاقة التحكم السريع بالكامل عند عدم وجود صلاحية:** ربط ظهور `#syncQuickControlCard` بشرط `!showQuickCtrl` بدلاً من ترك هيكلها ظاهراً.
   - **فك التداخل بين الصلاحيات:** جعل `showCloudHub` مستقلة تماماً ومرتبطة بـ `uPerms.showSyncCloud` فقط دون تفعيلها خفياً مع صلاحية `farms`.
   - **تنظيم نموذج الصلاحيات (`#addUserForm`):** تقسيم مربعات الصلاحيات إلى 3 مجموعات بصرية واضحة (`fieldset`) مع تفعيل التحديد والقفل التلقائي التفاعلي لجميع المربعات عند اختيار `👑 صلاحيات مدير كامل` (`chkPermAdmin`).

10. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes` — إعادة الهيكلة البصرية لنظام التبويبات الفرعية):**
   - **إنشاء شريط التبويبات الفرعية (`#syncSubNavBar`):** تقسيم شاشة التحكم والمزامنة (`#view-sync`) إلى 5 تبويبات فرعية مستقلة (`🗂️ المزارع والإكسيل`، `🎨 تفضيلات الواجهة`، `🔐 المستخدمون والصلاحيات`، `☁️ الربط السحابي`، `🕵️ الرقابة والنسخ`) مع إظهار التبويب النشط فقط وإخفاء التبويبات الإدارية الثلاثة الأخيرة عن غير المديرين.
   - **تأسيس تبويب `🎨 تفضيلات الواجهة` (`#syncSubView-ui_prefs`):** تجميع بطاقة الملف الشخصي (`#myProfileCardSection`) مع كافة إعدادات شكل الواجهة والجداول (وضع شاشة المندوب المبسط، الشريط العائم، تثبيت الرؤوس والأعمدة، وإظهار/إخفاء نصوص الرقابة بجدول البيع) في شاشة واحدة منظمة ومريحة.

11. **تحديثات الإصدار النهائي `v86` (`farm-sales-v86-bug-fixes` — تسكين التبويبات الخمسة وتنظيف الهياكل القديمة):**
   - **تسكين تبويب `🗂️ المزارع والإكسيل` (`#syncSubView-farms_excel`):** يضم شريط الإكسيل الموحد (بزر واحد لتصدير الإكسيل الشامل وزر استيراد الإكسيل بعد حذف الأزرار المكررة) + قسم إدارة الأيام + جدول سجل أرشيف المزارع.
   - **تسكين تبويبات الإدارة الثلاثة (للمدير فقط `isAdm`):**
     * **تبويب `🔐 المستخدمون والصلاحيات` (`#syncSubView-users_perms`):** يضم جدول المستخدمين ونموذج إضافة/تعديل مستخدم مقسماً لـ 3 مجموعات بصرية ووقت الخروج التلقائي.
     * **تبويب `☁️ الربط السحابي` (`#syncSubView-cloud_link`):** يضم إعدادات Firebase والرمز السري وسرعة المزامنة اللحظية وأزرار تنزيل مكتبات الأوفلاين وتصدير GitHub/Google Sites.
     * **تبويب `🕵️ الرقابة والنسخ` (`#syncSubView-audit_backup`):** يضم جدول سجل الرقابة الزمني (`Audit Trail`) وأزرار النسخ الاحتياطي الشامل (`.json`) ولوحة التصفير الذكي للموقع (`#btnResetDemoData` / `#smartResetInlineBox`).
   - **التنظيف المعماري الشامل:** حذف الهياكل القديمة للبطاقات الست العملاقة (`#syncQuickControlCard`، `#syncCloudDbHubCard`، `#fullJsonBackupAndAuditCard`، `#syncTwoWayExcelCard`، `#usersPermissionsModal`) وإخفاء التبويبات الإدارية الثلاثة عن المندوبين العاديين، مع ترقية الكاش إلى `farm-sales-v86-bug-fixes`.

12. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes` — تحسين واجهة الموبايل ووضع المندوب المبسط):**
   - **معالجة التكدس في الشريط السفلي العائم للشاشات الصغيرة جداً (`max-width: 360px`):** تحويل تخطيط `#mobileWeighbridgeActionBar` إلى `display: grid` وإخفاء النصوص التوضيحية الطويلة (`.sticky-bar-label-txt`) مع الإبقاء على الأيقونات التعبيرية والأرقام المالية فقط لمنع أي تداخل.
   - **تحسين تصفح بطاقات المبيعات الطويلة (`> 15 بطاقة`):** إضافة زري تنقل عائمين (`#btnLiteScrollToTop` ⬆️ و `#btnLiteScrollToBottom` ⬇️ داخل `#liteScrollNavFloatingBtns`) يظهران تلقائياً في وضع المندوب عند تجاوز عدد بطاقات المبيعات لليوم الحالي 15 بطاقة مع تمرير سلس (`behavior: 'smooth'`).

13. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes` — تبسيط شاشة الكمبيوتر وتقليل التعقيد البصري):**
   - **التجميع البصري والإخفاء التدريجي في محضر البيع (`Progressive Disclosure`):** إضافة فئات التجميع البصري الهادئة (`.form-visual-group-identity`, `.form-visual-group-weights`, `.form-visual-group-payments`) في `style.css`، وإخفاء قسم تحصيل المديونية ووضع "سند تحصيل مديونية فقط" افتراضياً خلف خيار التبديل (`#chkShowDebtCollectionOptions` / `#btnToggleDebtCollectionOptions`) مع فتحه تلقائياً عند وجود تحصيل مديونية.
   - **دمج جدولي التحويلات والمزارع السابقة بنظام التبويبات الفرعية (`#transfersSubNavBar`):** وضع جدول التحويلات (`#transfersSubPane-transfers`) وجدول تحصيلات المزارع السابقة (`#transfersSubPane-prev_farms`) داخل حاوية واحدة للتبديل الفوري بنقرة واحدة وتقليل التمرير العمودي.
   - **إضافة تلميحات المساعدة (`Tooltips`):** إضافة شارات المساعدة التفاعلية (`.ui-tooltip-badge` مع `title` و `data-tooltip`) بجوار الخانات المحاسبية لشرح وظيفتها عند تمرير الماوس.

14. **تحديثات الإصدار النهائي `v86` (`farm-sales-v86-bug-fixes` — إضافة زر "➕ حركة جديدة" السريع وتحسينات الشاشات الضيقة):**
   - **إضافة زر `➕ حركة جديدة` (`#btnStickyNewSale` و `#btnInlineNewSale`):** إضافة زر بدء حركة جديدة في كل من شريط الإجراءات السفلي العائم ومنطقة أزرار النموذج بالترتيب القياسي ليد المندوب: `(➕ حركة جديدة) | (✕ إلغاء الإدخال) | (⏳ حفظ مؤقت وزنة 1) | (💾 حفظ نهائي)`.
   - **التهيئة والتركيز التلقائي المتمركز (`resetSaleForm`):** تفريغ النموذج والانتقال بتمرير سلس (`scrollIntoView({ behavior: 'smooth', block: 'center' })`) مع تركيز تلقائي (`focus()`) على حقل اسم التاجر (`#inpMerchantName`).
   - **تخطيط شبكي رباعي للشاشات الصغيرة (`< 360px`):** ضبط الأزرار الأربعة بنظام `display: grid; grid-template-columns: repeat(4, 1fr);` مع إخفاء النصوص والاكتفاء بالأيقونات المكبرة (`➕`, `✕`, `⏳`, `💾`) لسهولة النقر بيد واحدة، وترقية الكاش في `sw.js` إلى `farm-sales-v86-bug-fixes`.

15. **تحديثات الإصدار `v86` (`farm-sales-v86-bug-fixes` — إصلاح أخطاء الواجهة وإدارة الأيام وتبويب الرقابة):**
   - إصلاح أخطاء اختفاء محتوى تبويب الرقابة، وإصلاح جميع وظائف إدارة الأيام والقوائم المنسدلة التي تعطلت بعد إعادة هيكلة الواجهة.
   - فصل إغلاق حاوية التبويب الرابع (`#syncSubView-cloud_link`) عن التبويب الخامس (`#syncSubView-audit_backup`) في `index.html`، وتصدير دوال إدارة الأيام (`refreshDayManagementBoxesUI`, `openDayManagementBox`, `openDailyQuickAddDayBox`) للنطاق العام واستدعاؤها فور التهيئة في `js/ui-controllers.js`.

16. **تحديثات الإصدار `v87` (`farm-sales-v87-sync-deletions`):**
   - إصلاح مزامنة عمليات الحذف (التجار والمزارع) عبر دعم إرسال `null` في فايربيز `PATCH`، وإصلاح آلية التصفير الشامل للأجهزة المتعددة.

17. **تحديثات الإصدار `v88` (`farm-sales-v88-ui-cleanup`):**
   - تنظيف الشريط العلوي، إزالة الأزرار المكررة، وتطبيق الإخفاء الذكي التلقائي لأزرار المحضر عند تفعيل الشريط العائم.

18. **تحديثات الإصدار `v89` (`farm-sales-v89-core-sync-fix`):**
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

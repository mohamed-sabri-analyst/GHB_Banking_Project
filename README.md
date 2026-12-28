# Gulf Horizon Bank (GHB) – Banking & Compliance Analytics Platform

مشروع محاكاة كامل لبنك تجزئة/استثماري في قطر، لبناء Portfolio لدومين **Financial & Retail Operations BI Analyst**.

> **تنبيه مهم:** البنك "Gulf Horizon Bank" والعملاء والأرقام **كلها وهمية (Simulated)**، وحدود التنبيهات (مثل 50,000 ريال للإيداع النقدي) وتصنيف مخاطر الدول **افتراضية لأغراض العرض** وليست حدود تنظيمية رسمية. اذكر ده صراحة في صفحة About بالمشروع وعلى الموقع.

## الملفات

| الملف | النوع | الصفوف | الوصف |
|---|---|---|---|
| DimDate | Dim | 1,096 | 2023–2025، الويك إند الجمعة/السبت |
| DimCustomer | Dim | 3,000 | الشريحة، الجنسية، KYC، تصنيف المخاطر، PEP |
| DimBranch | Dim | 14 | فروع بالدوحة ولوسيل والريان والوكرة والخور… + إحداثيات للخريطة |
| DimProduct | Dim | 13 | ودائع/بطاقات/تمويل/استثمار + Conventional أو Islamic |
| DimMerchantCategory | Dim | 16 | فئات التجزئة (MCC) |
| DimCountry | Dim | 23 | العملة وتصنيف مخاطر الدولة |
| DimLoan | Dim | ~2.3K | بيانات القروض الثابتة |
| DimInstrument | Dim | 16 | صناديق/صكوك/ذهب/عقار |
| FactTransactions | Fact | ~90.5K | معاملات 2023–2025 مع FlagReason |
| FactComplianceAlerts | Fact | ~4.8K | تنبيهات AML/KYC/Sanctions مع SLA وSTR |
| FactLoanSnapshot | Fact | ~35.8K | لقطة شهرية: الرصيد، DPD، IFRS 9 Stage، المخصصات |
| FactInvestmentTrades | Fact | ~6K | عمليات شراء/بيع |
| FactInstrumentPrices | Fact | 576 | NAV شهري |
| FactBranchPnL | Fact | 504 | إيرادات/مصروفات/هدف/شكاوى/CSAT لكل فرع شهرياً |

> جداول الـ Facts مستقلة (مش مفروض تتطابق محاسبياً مع بعض)، وده طبيعي في محاكاة؛ كل صفحة في الداشبورد بتعتمد على نموذجها.

## الداشبورد المقترح (6 صفحات)

1. **Executive Overview** – بطاقات KPI (Revenue vs Target، Gross Loans، NPL %، Open Alerts، AUM، Cost-to-Income) + Line للإيراد الشهري + Map للفروع.
2. **Retail & Card Operations** – Card Spend بحسب RetailGroup (Bar)، Decomposition Tree للإنفاق، Digital Share، Heatmap (يوم × ساعة غير متاح؛ استخدم Matrix بالشهر × القناة)، Small Multiples للقنوات.
3. **Lending & Credit Risk** – Stage 1/2/3 (Stacked Column شهري)، NPL % trend، Waterfall لحركة المخصصات، Coverage Ratio، Scatter: Principal vs DPD.
4. **Compliance & AML** – Open Alerts حسب Severity، Backlog Aging، SLA Compliance %، False Positive vs STR (Donut)، Top 10 customers by risk score، Key Influencers على سبب STR.
5. **Investments & Wealth** – AUM trend، Allocation حسب AssetClass، Shariah share، Net Flows.
6. **Branch Performance** – Revenue vs Target (Bullet/KPI)، Cost-to-Income لكل فرع، CSAT، Complaints SLA.

مميزات حديثة تستخدمها: **New Card visual** مع reference labels، **Button slicers**، **Field Parameters** لتبديل المقياس، **Visual Calculations**، **Calculation Group** للـ YTD/PY/YoY، **Dynamic titles**، **Bookmarks + Page navigation**، **Tooltip pages**، **Drillthrough** من العميل للتنبيهات، وـ **Copilot/Smart narrative** لملخص تنفيذي.

## تطبيق الثيم

View → Themes → Browse for themes → `GHB_Banking_Theme.json`.
الألوان: Navy `#0B2545` (الثقة) · Maroon `#8A1538` (هوية قطر) · Gold `#C9A227` (الثروة/تنبيه) · Teal `#13A89E` (إيجابي/نمو) · Good `#2E8B57` · Bad `#C0392B`.
خلفية الصفحة `#F3F5F9` والبطاقات بيضاء بحواف مدورة وظل خفيف. الخط Segoe UI.

## خطوات البناء

1. Get Data → Folder/Text-CSV وحمّل كل ملفات `data/` وظبط الأنواع (Dates/Text IDs/Decimal).
2. اعمل العلاقات من ملف `DAX_Measures.md` (قسم 0) وعلّم DimDate كـ Date table.
3. أنشئ `_Measures` وضيف المقاييس.
4. طبّق الثيم، وابنِ الصفحات.
5. انشر على Power BI Service، وخد Screenshots + ملف PBIX + وصف المشروع للـ Portfolio.

## قصص تحليلية جاهزة للعرض (Insights)

- نمو حجم المعاملات 2023 → 2025 وتأثير القنوات الرقمية.
- ارتفاع نسبة الـ Stage 2/3 في قروض الأفراد والـ SME مقارنة بالرهن العقاري.
- أنماط Structuring (إيداعات نقدية متتالية أقل من الحد) كأقوى مصدر لتقارير STR.
- ضغط الـ Backlog وخرق الـ SLA في تنبيهات Critical/High.
- فروع الـ Digital Hub مقابل الفروع التقليدية في Cost-to-Income.

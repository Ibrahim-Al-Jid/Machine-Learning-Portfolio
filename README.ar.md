# معرض مشاريع تعلّم الآلة

[English](README.md) | **العربية**

10 مشاريع تعلّم آلة كاملة من أول البيانات لآخر النتيجة، في أنواع مشاكل مختلفة: تصنيف وانحدار وتجميع وسلاسل زمنية ومعالجة لغة وأنظمة توصية وتحليل البقاء، ومعاهم كشف الشذوذ وشرح النماذج ورؤية الحاسوب. كل مشروع في ريبو لوحده فيه كود واختبارات أو نوت بوك متنفّذ ونتائج محفوظة وREADME بالعربي والإنجليزي. الريبو ده هو نقطة الدخول لكل المشاريع.

## المشاريع في نظرة

| # | المشروع | النوع | أفضل نموذج | النتيجة الفعلية | الريبو |
| --- | --- | --- | --- | --- | --- |
| 1 | توقّع اشتراك العملاء في الوديعة البنكية | تصنيف | Gradient boosting | ROC-AUC 0.814 وPR-AUC 0.495 (خط الأساس 0.113). أعلى 10% من العملاء في الترتيب فيهم 47% من كل المشتركين (lift 4.7 مرة). | [bank-term-deposit-prediction](https://github.com/Ibrahim-Al-Jid/bank-term-deposit-prediction) |
| 2 | توقّع أسعار سيارات أودي المستعملة | انحدار | Gradient boosting (مضبوط) | متوسط خطأ حوالي 1,570 جنيه إسترليني (6.9%) على سيارات الاختبار. تخمين السعر الوسيط خطأه 8,340. | [audi-car-price-prediction](https://github.com/Ibrahim-Al-Jid/audi-car-price-prediction) |
| 3 | تقسيم عملاء BigMart | تجميع | K-Means (k = 5) | 5 شرائح ليها معنى تجاري وsilhouette 0.280. متاجر البقالة فيها 12.6% من الصفوف بس 1.9% من الإيراد. | [bigmart-customer-segmentation](https://github.com/Ibrahim-Al-Jid/bigmart-customer-segmentation) |
| 4 | التنبؤ بالطلب على الدراجات | سلاسل زمنية | Gradient boosting | متوسط خطأ 42.3 تأجيرًا في الساعة قبل 24 ساعة، أقل 31% من خط الأساس (نفس الساعة الأسبوع الماضي: 61.6). قبل ساعة: 29.2. ست فترات اختبار متحركة. | [bike-demand-forecasting](https://github.com/Ibrahim-Al-Jid/bike-demand-forecasting) |
| 5 | تصنيف نصوص مجموعات الأخبار | معالجة لغة، 20 فئة | Linear SVM على TF-IDF للكلمات والحروف | دقة 71.9% وmacro-F1 يساوي 0.706 على اختبار أحدث تاريخًا (الصدفة 5.3%). نفس النموذج بيوصل 86.2% لو الترويسات سرّبت الإجابة. | [newsgroups-text-classification](https://github.com/Ibrahim-Al-Jid/newsgroups-text-classification) |
| 6 | كشف احتيال بطاقات الائتمان | تصنيف غير متوازن / كشف شذوذ | LightGBM | PR-AUC 0.803 (فترة ثقة 95% من 0.715 لـ 0.884) على تقسيم زمني فيه 74 حالة احتيال في الاختبار. بيكشف 76% من الاحتيال عند precision 0.8. مش أفضل بوضوح من logistic regression (0.757). | [credit-card-fraud-detection](https://github.com/Ibrahim-Al-Jid/credit-card-fraud-detection) |
| 7 | نظام توصية أفلام MovieLens | نظام توصية | هجين (ALS + ItemKNN + محتوى) | NDCG@10 يساوي 0.121 مقابل 0.079 للأشهر شعبية على تقسيم زمني لكل مستخدم. ALS وItemKNN متعادلين إحصائيًا. | [movielens-recommender-system](https://github.com/Ibrahim-Al-Jid/movielens-recommender-system) |
| 8 | تصنيف حبوب الفاصوليا مع الشرح | تصنيف متعدد الفئات | XGBoost + TreeSHAP | دقة 0.921 وmacro-F1 يساوي 0.932 على 2,709 حبة اختبار. خمس نماذج داخل هامش الضجيج. قارنّا SHAP وpermutation importance. | [dry-bean-multiclass-explainability](https://github.com/Ibrahim-Al-Jid/dry-bean-multiclass-explainability) |
| 9 | تحليل البقاء لانسحاب عملاء الاتصالات | تحليل البقاء | Cox proportional hazards | C-index على الاختبار 0.854. على تسمية انسحاب 12 شهر، المصنّفات العادية رتّبت أحسن شوية (ROC-AUC 0.909 للـ logistic مقابل 0.894 لـ Cox). | [telco-churn-survival-analysis](https://github.com/Ibrahim-Al-Jid/telco-churn-survival-analysis) |
| 10 | تصنيف صور Fashion-MNIST بتعلّم الآلة الكلاسيكي | تصنيف صور | Histogram gradient boosting (على البكسلات) | دقة الاختبار 0.894 (فترة ثقة 95% من 0.887 لـ 0.900) وmacro-F1 يساوي 0.893، من غير تعلّم عميق. متعادل إحصائيًا مع MLP صاحب المركز الثاني (McNemar بقيمة p = 0.091). القميص أضعف فئة (F1 يساوي 0.694). | [fashion-mnist-classical-vision](https://github.com/Ibrahim-Al-Jid/fashion-mnist-classical-vision) |

الأرقام مأخوذة من `results/` في كل ريبو. كل مشروع بيشرح إزاي المقياس اتحسب وفين نقطة ضعفه. ولما النماذج بتتعادل في حدود الضجيج، الـ README بيقول كده صراحة.

## إيه المشترك بين المشاريع

- **من غير تسريب بيانات.** المعالجة بتتعلم من بيانات التدريب بس. والمشاكل المرتبطة بالزمن بتستخدم تقسيم زمني (نافذة متحركة، تقسيم زمني لكل مستخدم، تقسيم تاريخي) لأن التقسيم العشوائي بيجامل النموذج.
- **تقييم أمين.** البيانات بتتقسم قبل أي تدريب، والنماذج بتتقارن بـ cross-validation أو بجزء validation، وبيانات الاختبار بتتستخدم مرة واحدة. وكل نتيجة معاها خط أساس، والمشاريع الأكبر بتعرض فترات ثقة أو اختبارات مقارنة.
- **مقاييس تناسب المشكلة.** PR-AUC والـ recall عند ميزانية مراجعة للاحتيال النادر، وNDCG@10 للترتيب، وconcordance للبقاء، والخطأ بوحدات حقيقية للتنبؤ والأسعار، وsilhouette مع بروفايلات تجارية للشرائح.
- **مشاكل البيانات الحقيقية اتصلحت مش اتخبّت.** مثلًا: ميزات بتتعرف بعد النتيجة اتشالت، وترويسات بتسرّب اسم المجموعة اتشالت واتقاس تأثيرها (86.2% مقابل 71.9%)، والأصفار المستحيلة اتعاملت كقيم ناقصة.
- **قابلة لإعادة التشغيل.** كل ريبو فيه `requirements.txt` وسكريبت أو نوت بوك بيعيد توليد النتائج ووثائق بالعربي والإنجليزي مع changelog.

## المهارات

تنظيف البيانات وفحصها، هندسة الميزات، الـ pipelines، الـ cross-validation، البحث عن الـ hyperparameters، التصنيف مع بيانات غير متوازنة وكشف الشذوذ، اختيار الـ threshold من الاقتصاديات، الانحدار مع target لوغاريتمي، التنبؤ بالسلاسل الزمنية بميزات تأخير من غير تسريب، تصنيف النصوص بـ TF-IDF، الترشيح التعاوني وتحليل المصفوفات، تحليل البقاء (Kaplan-Meier وCox وAFT)، شرح النماذج (SHAP وpermutation importance)، PCA وK-Means وDBSCAN، تحليل الأخطاء وعرض النتائج.

الأدوات: Python وpandas وNumPy وscikit-learn وLightGBM وXGBoost وSHAP وlifelines وMatplotlib وSeaborn وJupyter.

## كمان على البروفايل

- [power-bi-analytics-portfolio](https://github.com/Ibrahim-Al-Jid/power-bi-analytics-portfolio): خمس مشاريع Power BI فيها بيانات منظفة ومقاييس DAX ولوحات تفاعلية.

## عن الريبو

يديره [إبراهيم حمدي](https://github.com/Ibrahim-Al-Jid). [زينب أحمد](https://github.com/ZeinbAhmed21) collaborator في الريبو.

أي مشروع جديد بيتضاف هنا أول ما يخلص. مرخّص تحت [MIT License](LICENSE).

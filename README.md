# SkillBadge AI — Student Job Readiness Classification (Decision Tree)

**Language / اللغة:** [English](#english) | [العربية](#arabic)

---

<a name="english"></a>
## English

### Overview
This folder contains the **Classification** stage of the **SkillBadge AI** Data Mining project, prepared by **Yazan**. It links job-market skill requirements with student proficiency scores and applies a **Decision Tree Classifier** to assign each student to one of three readiness tiers:

1. **Ready for Market** (`جاهز مبدئيا لسوق العمل`) — Masters **5 or more** skills (score `>= 6`) with `Average_Proficiency >= 6.0`.
2. **Needs Skill Development** (`يحتاج الى تطوير بعض المهارات`) — Masters **3 to 4** skills with `Average_Proficiency >= 4.0`.
3. **Needs Intensive Training** (`يحتاج الى تدريب مكثف`) — Masters **fewer than 3** skills or has `Average_Proficiency < 4.0`.

### Tools & Libraries
* **Environment:** Google Colab ([Open Original Notebook](https://google.com))
* **Language:** Python
* **Data Processing:** `pandas`, `numpy`, `collections.Counter`
* **Modeling & Evaluation:** `scikit-learn` (`DecisionTreeClassifier`, `train_test_split`, `accuracy_score`, `classification_report`)
* **Visualization:** `matplotlib` (`plot_tree`)

### Methodology
1. **Job-Market Data Integration:** Inner-merged `cleaned_job_postings.csv` and `cleaned_job_skills.csv` on `job_link`, resulting in **12,211** job records.
2. **Top 8 Skill Features:** Extracted the 8 most frequent skills from `job_skills` (lowercased):
   `python`, `sql`, `data analysis`, `machine learning`, `communication`, `data visualization`, `aws`, `project management`.
3. **Student Dataset Generation:** Generated an initial 500-student dataset (`STD_001`–`STD_500`), then expanded it to **1,500 students** (`STD_0001`–`STD_1500`, `np.random.seed(42)`) scored from `0` to `10` on each skill.
4. **Training & Tuning:** Split the 1,500 records into **80% training (1,200 students)** and **20% testing (300 students)** (`random_state=42`). Only the 8 raw skill columns were passed as features (`X`), hiding derived columns (`Mastered_Skills_Count` and `Average_Proficiency`).

### Model Results

| Run | Configuration | Test Accuracy |
| :--- | :--- | :---: |
| Baseline | `max_depth=4` | `61%` |
| Tuned Model | `criterion='entropy'`, `max_depth=7`, `min_samples_leaf=5`, `random_state=42` | **`72.33%`** |

### Decision Tree Visualization
The saved figure displays the top 4 levels (`max_depth=4`, 300 DPI), starting at the root node `data visualization <= 5.5` (`entropy = 1.398`, `samples = 1200`):

![Decision Tree Visualization](decision_tree_visualization.png)

### Output Schema (`students_classification_results.csv`)
Contains **1,500 rows** (`STD_0001`–`STD_1500`) encoded in `utf-8-sig` with the following columns:
* `Student_ID` — Unique student identifier
* `python`, `sql`, `data analysis`, `machine learning`, `communication`, `data visualization`, `aws`, `project management` — Skill proficiency scores (`0`–`10`)
* `Mastered_Skills_Count` — Number of skills scored `>= 6`
* `Average_Proficiency` — Mean score across the 8 skills (rounded to 2 decimals)
* `Readiness_Status` — Rule-based target label
* `Model_Prediction` — Label predicted by the tuned Decision Tree

### Files & Team Handoff

| File | Purpose |
| :--- | :--- |
| [`classification.ipynb`](classification.ipynb) | Complete Colab notebook for merging, skill extraction, training, evaluation, and plotting. |
| [`students_classification_results.csv`](students_classification_results.csv) | Shared 1,500-student table ready for **Clustering (`K-means`)**, **Association Rules (`Apriori`)**, and **Gap Analysis**. |
| [`decision_tree_visualization.png`](decision_tree_visualization.png) | High-resolution diagram (300 DPI) of the top levels of the Decision Tree. |
| Report (`.docx` / `.pdf`) | Written Arabic project report documenting the Classification stage. |

---

<a name="arabic"></a>
## العربية

### نظرة عامة
يحتوي هذا المجلد على مرحلة **التصنيف (Classification)** ضمن مشروع مادة تنقيب البيانات **SkillBadge AI** من إعداد الطالب **يزن**. يربط هذا الجزء متطلبات سوق العمل بمستوى إتقان الطلبة للمهارات، ويستخدم خوارزمية **شجرة القرار (Decision Tree)** لتصنيف جاهزية كل طالب إلى ثلاث فئات:

1. **جاهز مبدئيا لسوق العمل (`Ready for Market`):** يتقن **5 مهارات فأكثر** (بدرجة `>= 6`) مع معدل `Average_Proficiency >= 6.0`.
2. **يحتاج الى تطوير بعض المهارات (`Needs Skill Development`):** يتقن **3 إلى 4 مهارات** مع معدل `Average_Proficiency >= 4.0`.
3. **يحتاج الى تدريب مكثف (`Needs Intensive Training`):** يتقن **أقل من 3 مهارات** أو بمعدل `Average_Proficiency < 4.0`.

### الأدوات والمكتبات المستخدمة
* **بيئة التنفيذ:** Google Colab ([فتح الدفتر الأصلي](https://google.com))
* **لغة البرمجة:** Python
* **معالجة البيانات:** `pandas` و `numpy` و `collections.Counter`
* **بناء النموذج والتقييم:** `scikit-learn` (`DecisionTreeClassifier`, `train_test_split`, `accuracy_score`, `classification_report`)
* **الرسم والتوثيق:** `matplotlib` (`plot_tree`)

### خطوات التنفيذ
1. **دمج بيانات سوق العمل:** دمج ملفي `cleaned_job_postings.csv` و `cleaned_job_skills.csv` عبر `job_link` (`inner merge`) بإجمالي **12,211 وظيفة**.
2. **استخراج أهم 8 مهارات:** استخراج أكثر 8 مهارات تكراراً من عمود `job_skills` وهي:
   `python`، `sql`، `data analysis`، `machine learning`، `communication`، `data visualization`، `aws`، `project management`.
3. **بناء بيانات الطلبة:** إنشاء تجربة أولية لـ 500 طالب (`STD_001`–`STD_500`) ثم توسيعها إلى **1,500 طالب** (`STD_0001`–`STD_1500` مع `np.random.seed(42)`) بدرجات إتقان من `0` إلى `10` لكل مهارة.
4. **التدريب وضبط المعاملات:** تقسيم البيانات إلى **80% للتدريب (1,200 طالب)** و**20% للاختبار (300 طالب)** مع `random_state=42`، وتمرير أعمدة المهارات الثمانية الخام فقط كمدخلات (`X`) دون إدخال الأعمدة المشتقة (`Mastered_Skills_Count` و `Average_Proficiency`).

### نتائج النموذج

| التجربة | الإعدادات | الدقة على بيانات الاختبار |
| :--- | :--- | :---: |
| التجربة الأولية | `max_depth=4` | `61%` |
| النموذج المحسّن | `criterion='entropy'`, `max_depth=7`, `min_samples_leaf=5`, `random_state=42` | **`72.33%`** |

### مخطط شجرة القرار
تعرض الصورة المحفوظة المستويات الأربعة الأولى (`max_depth=4` بدقة 300 DPI)، وتبدأ بالعقدة الجذرية `data visualization <= 5.5` (`entropy = 1.398`, `samples = 1200`):

![مخطط شجرة القرار](decision_tree_visualization.png)

### بنية ملف النتائج (`students_classification_results.csv`)
يضم الملف **1,500 صف** (`STD_0001`–`STD_1500`) بترميز `utf-8-sig` ويحتوي على الأعمدة التالية:
* `Student_ID` — المعرّف الفريد للطالب
* `python`, `sql`, `data analysis`, `machine learning`, `communication`, `data visualization`, `aws`, `project management` — درجات إتقان المهارات (`0` إلى `10`)
* `Mastered_Skills_Count` — عدد المهارات التي درجتها `>= 6`
* `Average_Proficiency` — متوسط إتقان المهارات الثمانية (مقرّب لمنزلتين عشريتين)
* `Readiness_Status` — الفئة المستهدفة المحسوبة وفق القواعد
* `Model_Prediction` — التصنيف المتوقع من نموذج شجرة القرار المحسّن

### الملفات المرفقة وتكاملها مع الفريق

| الملف | الوصف |
| :--- | :--- |
| [`classification.ipynb`](classification.ipynb) | دفتر Google Colab الكامل لدمج البيانات واستخراج المهارات والتدريب والتقييم والرسم. |
| [`students_classification_results.csv`](students_classification_results.csv) | جدول موحّد لـ 1,500 طالب جاهز لمراحل **التجميع (`K-means`)** و**قواعد الارتباط (`Apriori`)** و**تحليل فجوة المهارات (`Gap Analysis`)**. |
| [`decision_tree_visualization.png`](decision_tree_visualization.png) | صورة عالية الدقة (300 DPI) للمستويات العليا من شجرة القرار. |
| ملف التقرير (`.docx` / `.pdf`) | التقرير المكتوب باللغة العربية لشرح مرحلة التصنيف. |

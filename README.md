# SkillBadge AI — Student Job Readiness Classification (Decision Tree)

![Python](https://shields.io)
![Scikit-Learn](https://shields.io)
![Google Colab](https://shields.io)
![Accuracy](https://shields.io)

**Language / اللغة:** [English](#english) | [العربية](#arabic)

---

<a name="english"></a>
## English

### Overview
This module implements the **Classification** stage of the **SkillBadge AI** Data Mining project (prepared by **Yazan**). It connects real job-market skill requirements with student proficiency scores and uses a **Decision Tree Classifier** to categorize each student's readiness for the job market into three tiers:

1. **Ready for Market** — Masters **5 or more** core skills with an average proficiency of at least **6.0 / 10**.
2. **Needs Skill Development** — Masters **3 to 4** core skills with an average proficiency of at least **4.0 / 10**.
3. **Needs Intensive Training** — Masters **fewer than 3** core skills or has a lower overall proficiency average.

### Tools & Libraries
* **Environment:** Google Colab
* **Language:** Python
* **Data Handling:** `pandas`, `numpy`
* **Modeling & Evaluation:** `scikit-learn` (`DecisionTreeClassifier`, `train_test_split`, `accuracy_score`, `classification_report`)
* **Visualization:** `matplotlib`

### Methodology
1. **Job-Market Data Integration:** Merged the cleaned job postings and job skills datasets on `job_link`, producing **12,211** linked job records.
2. **Feature Selection (Top 8 Skills):** Extracted the 8 most demanded technical and soft skills from the merged dataset:
   `Python`, `SQL`, `Data Analysis`, `Machine Learning`, `Communication`, `Data Visualization`, `AWS`, and `Project Management`.
3. **Student Dataset Construction:** Built a structured dataset of **1,500 students**, each scored from **0 to 10** across all 8 skills (a score of **6+** counts as a mastered skill).
4. **Training & Hyperparameter Tuning:** Split the dataset into **80% training (1,200 students)** and **20% testing (300 students)**. The model receives only the 8 raw skill scores as input features (`X`) without exposing derived totals or averages.

### Model Results

| Run | Configuration | Test Accuracy |
| :--- | :--- | :---: |
| Baseline | `max_depth=4` | `61.00%` |
| Tuned Model | `criterion='entropy'`, `max_depth=7`, `min_samples_leaf=5` | **`72.33%`** |

### Decision Tree Visualization
The top levels of the tuned tree (starting at the root split `data visualization <= 5.5`) are saved for presentation and documentation:

![Decision Tree Visualization](decision_tree_visualization.png)

### Repository Contents & Team Handoff

| File | Description |
| :--- | :--- |
| `*.ipynb` | Full Google Colab notebook covering merging, skill extraction, training, and plotting. |
| `students_classification_results.csv` | 1,500 labeled student records ready for downstream **Clustering (K-means)**, **Association Rules (Apriori)**, and **Gap Analysis**. |
| `decision_tree_visualization.png` | High-resolution diagram of the top levels of the Decision Tree (300 DPI). |

---

<a name="arabic"></a>
## العربية

### نظرة عامة
يمثل هذا المجلد مرحلة **التصنيف (Classification)** ضمن مشروع مادة تنقيب البيانات **SkillBadge AI** (إعداد: **يزن**). يربط النموذج متطلبات سوق العمل الفعلية بمستوى إتقان الطلبة للمهارات، ويستخدم خوارزمية **شجرة القرار (Decision Tree)** لتصنيف جاهزية كل طالب إلى ثلاث فئات:

1. **جاهز مبدئياً لسوق العمل (`Ready for Market`):** يتقن **5 مهارات فأكثر** بمعدل إتقان لا يقل عن **6.0 من 10**.
2. **يحتاج إلى تطوير بعض المهارات (`Needs Skill Development`):** يتقن **3 إلى 4 مهارات** بمعدل إتقان لا يقل عن **4.0 من 10**.
3. **يحتاج إلى تدريب مكثف (`Needs Intensive Training`):** يتقن **أقل من 3 مهارات** أو بمعدل إتقان أقل.

### الأدوات والمكتبات المستخدمة
* **بيئة التنفيذ:** Google Colab
* **لغة البرمجة:** Python
* **معالجة البيانات:** `pandas` و `numpy`
* **بناء النموذج والتقييم:** `scikit-learn` (`DecisionTreeClassifier`, `train_test_split`, `accuracy_score`, `classification_report`)
* **الرسم والتوثيق:** `matplotlib`

### خطوات العمل
1. **دمج بيانات الوظائف:** ربط ملفي الوظائف والمهارات المنظّفين عبر عمود `job_link` بإجمالي **12,211 وظيفة**.
2. **استخراج أهم 8 مهارات في السوق:** اعتماد أكثر المهارات طلباً وهي:
   `Python`، `SQL`، `Data Analysis`، `Machine Learning`، `Communication`، `Data Visualization`، `AWS`، و `Project Management`.
3. **بناء بيانات الطلبة:** إنشاء جدول يضم **1,500 طالب** بدرجات إتقان من **0 إلى 10** لكل مهارة (تُعد المهارة متقنة عند درجة **6 فأكثر**).
4. **التدريب وضبط المعاملات:** تقسيم البيانات إلى **80% للتدريب (1,200 طالب)** و**20% للاختبار (300 طالب)**، وتدريب النموذج على الدرجات الثمانية الخام فقط دون تمرير المجموع أو المعدل الحسابي.

### نتائج النموذج

| التجربة | الإعدادات | الدقة على بيانات الاختبار |
| :--- | :--- | :---: |
| التجربة الأولية | `max_depth=4` | `61.00%` |
| بعد التحسين | `criterion='entropy'`, `max_depth=7`, `min_samples_leaf=5` | **`72.33%`** |

### مخطط شجرة القرار
تبدأ الشجرة بالعقدة الجذرية `data visualization <= 5.5` وتعرض المستويات العليا لتسهيل القراءة والمناقشة:

![مخطط شجرة القرار](decision_tree_visualization.png)

### الملفات المرفقة وتكاملها مع الفريق

| الملف | الوصف |
| :--- | :--- |
| `*.ipynb` | دفتر Google Colab الكامل لخطوات الدمج والتدريب والرسم. |
| `students_classification_results.csv` | نتائج 1,500 طالب جاهزة للاستخدام في مراحل **التجميع (K-means)** و**قواعد الارتباط (Apriori)** و**تحليل فجوة المهارات (Gap Analysis)**. |
| `decision_tree_visualization.png` | صورة عالية الدقة (300 DPI) للمستويات العليا من شجرة القرار. |

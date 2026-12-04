## 🛠️ الفصل الخامس: تنفيذ النظام (Chapter 5 — System Implementation)

في الفصل ده بننزل من الورق والتخطيط للواقع الفعلي: إزاي بنينا السيستم، إيه الأدوات والتقنيات اللي استخدمناها، وكل جزء (Frontend، Backend، Database، و AI Service) اتبنى إزاي وبيكلم بعضه إزاي.

---

### 5.1 مقدمة الفصل (Introduction)
**بنعمل إيه في الفصل ده؟**  
الفصل ده بيشرح طريقة تنفيذ **OrthoGuardian AI**: التقنيات المستخدمة في البناء، تفاصيل كل مكون أساسي في النظام، وإزاي المكونات دي بتشتغل مع بعض كمنظومة واحدة متكاملة.

---

### 5.2 بيئة التطوير والتقنيات المستخدمة (Development Environment & Technologies)
السيستم متقسم لمكونات واضحة وكل مكون مختار له تقنية تناسبه عشان الكود يبقى منظم وسهل الصيانة (`Modular & Maintainable`):

* **الواجهة الأمامية (`Frontend`):** **React** مع **TypeScript** لبناء واجهات المستخدم التفاعلية بأنواع بيانات واضحة وتقليل الأخطاء البرمجية.
* **الواجهة الخلفية (`Backend`):** **ASP.NET Core Web API** بلغة **C#** لتنفيذ الـ Business Logic، استقبال طلبات الـ API، التحقق من البيانات، والتواصل مع باقي الأجزاء.
* **قاعدة البيانات (`Database`):** **Microsoft SQL Server** لتخزين وإدارة بيانات النظام بشكل منظم وآمن.
* **أداة ربط الكائنات بقاعدة البيانات (`ORM`):** **Entity Framework Core** لإدارة العمليات على قاعدة البيانات، ربط الجداول والعلاقات، وتنفيذ استعلامات SQL من خلال كود C#.
* **خدمة الذكاء الاصطناعي (`AI Service`):** **Python** مع **FastAPI** لتشغيل خدمة فحص الكسور واستقبال الصور وإرجاع النتائج بسرعة عبر API.
* **موديل الذكاء الاصطناعي (`AI Model`):** شبكة عصبية تلافيفية (**Convolutional Neural Network - CNN**) مبنية على **Transfer Learning** لتحليل صور الأشعة السينية (`X-ray`) المدعومة.

> **💡 مثال عملي:**  
> بدل ما نعمل برنامج واحد تقيل يجمع كل حاجة في حتة واحدة، فصلنا الـ AI في خدمة Python مستقلة بـ FastAPI، والـ Backend في ASP.NET Core Web API، والـ Frontend في React + TypeScript؛ فلو حبينا نحدّث موديل الـ AI مثلاً، بنحدّث خدمة البايثون من غير ما نبوّظ باقي السيستم.

---

### 5.3 تنفيذ الـ Backend (`Backend Implementation`)
الـ Backend مبني بـ **ASP.NET Core Web API** وهو العقل المدبر اللي بينفذ قواعد العمل، يتحقق من صحة البيانات (`Validation`)، ويكلم قاعدة البيانات وخدمة الذكاء الاصطناعي.

الوحدات الأساسية اللي بيغطيها الـ Backend:
* **المصادقة والصلاحيات (`User Authentication & Role-Based Access Control`):** بالاعتماد على **ASP.NET Core Identity** لإدارة الحسابات والأدوار؛ المرضى بيعملوا حسابات بنفسهم (`Self-Registration`)، بينما حسابات الموظفين بينشئها ويديرها **System Administrator**.
* **إدارة المرضى والموظفين (`Patient and Staff Management`).**
* **جداول الدكاترة وإدارة المواعيد (`Doctor Schedules and Appointment Management`).**
* **إدارة الطوابير والزيارات (`Queue and Visit Management`).**
* **تقييمات التمريض والعلامات الحيوية (`Nursing Assessments and Vital Signs`).**
* **كشوفات الدكاترة والتاريخ المرضي (`Doctor Consultations and Medical History`).**
* **إدارة فحوصات وصور الأشعة (`Radiology Examination and Image Management`).**
* **إدارة نتائج فحص الـ AI (`AI Screening Result Management`).**
* **إدارة الروشتات (`Prescription Management`).**
* **الإشعارات داخل التطبيق (`In-App Notifications`).**

> **💡 مثال عملي:**  
> لما موظف يحاول يفتح Endpoint خاص بتسجيل كشف أو فحص أشعة، الـ Backend بيتحقق الأول من التوكن والصلاحية عبر ASP.NET Core Identity؛ لو الموظف مش مصرح له، الطلب بيترفض فوراً.

---

### 5.4 تنفيذ الـ Frontend (`Frontend Implementation`)
الـ Frontend مبني بـ **React** و **TypeScript** وبيتعامل مع الـ Backend عن طريق طلبات **HTTP / HTTPS API Requests**، وبيعرض شاشات وميزات مختلفة حسب دور كل مستخدم:

* **المرضى (`Patients`):** إنشاء حساب، إدارة الملف الشخصي، حجز المواعيد، ومتابعة سجل المواعيد.
* **مديرو النظام (`System Administrators`):** إدارة حسابات الموظفين وإدارة شؤون النظام.
* **أطباء العظام (`Orthopedic Doctors`):** متابعة زيارات المرضى، الكشوفات، بيانات الأشعة، نتائج فحص الـ AI، والروشتات.
* **الممرضون (`Nurses`):** تقييم المرضى وتسجيل العلامات الحيوية.
* **موظفو الاستقبال (`Receptionists`):** تنسيق المواعيد وزيارات المرضى.

> **💡 مثال عملي:**  
> المريض بيفتح شاشة حجز المواعيد في React، ولما يختار موعد، الـ Frontend بيبعت `POST` request للـ ASP.NET Core Web API ويعرض للمريض النتيجة سواء تم التأكيد أو الميعاد بقى محجوز.

---

### 5.5 تنفيذ قاعدة البيانات (`Database Implementation`)
قاعدة البيانات مبنية على **Microsoft SQL Server**، و **Entity Framework Core** بيربط كيانات التطبيق بجداول قاعدة البيانات وينفذ استعلامات SQL.

البيانات اللي بتتخزن في قاعدة البيانات تشمل:
* حسابات المستخدمين، المرضى، والموظفين.
* المواعيد، الزيارات، والسجلات الطبية.
* فحوصات الأشعة ونتائج فحص الذكاء الاصطناعي.
* الروشتات والإشعارات.

مع تطبيق **العلاقات (`Relationships`)** و **القيود (`Constraints`)** لضمان تناسق البيانات وسلامتها (`Data Consistency & Integrity`).

> **💡 مثال عملي:**  
> وجود علاقة ربط بين `Visit` و `Prescription` و `RadiologyExam` بيخلي أي روشتة أو صورة أشعة تبقى مرتبطة بالزيارة والمريض الصح، ومن غير ما يحصل بيانات يتيمة أو متضاربة.

---

### 5.6 تنفيذ خدمة الذكاء الاصطناعي (`AI Service Implementation`)
الذكاء الاصطناعي شغال كخدمة مستقلة مكتوبة بـ **Python** باستخدام **FastAPI**:
1. تستقبل صور الأشعة المدعومة (`Supported X-ray Images`).
2. تعالجها وتمررها على موديل **CNN** مبني على **Transfer Learning** للتعرف على وجود أنماط تشبه الكسر (`Fracture-like patterns`).
3. ترجع للـ Backend نتيجة الفحص (`Screening Result`) ومعاها درجة/نسبة الموديل (`Model Score`).
4. الـ Backend يخزن النتيجة ويعرضها لطبيب العظام للمراجعة.

> **⚠️ تنبيه طبي مهم:** ناتج الـ AI هو أداة لدعم القرار السريري (`Clinical Decision Support`) فقط، ولا يحل أبداً محل تقدير الطبيب وتشخيصه.

---

### 5.7 تكامل مكونات النظام (`System Integration`)
كل الطبقات بتشتغل مع بعض كمنظومة واحدة مترابطة (`Figure 5.1` و `Figure 5.2`):

#### نظرة عامة على الطبقات (`Figure 5.1 — Frontend and Backend Implementation Overview`)
* **Frontend Layer (`React + TypeScript`):** بيبعت `HTTP / HTTPS API Requests` للـ Backend.
* **Backend Layer (`ASP.NET Core Web API`):**
  * بيكلم **ASP.NET Core Identity** للمصادقة والصلاحيات (`Authentication & Authorization`).
  * بيكلم **Entity Framework Core** لتنفيذ العمليات على البيانات (`Data Operations`) اللي بتتحول لـ `SQL Queries` على **Microsoft SQL Server**.
  * بيبعت `HTTP API Request` للـ AI Layer وبيستقبل منها `Screening Response`.
* **AI Layer (`Python FastAPI` + `CNN Transfer Learning Model`):** **FastAPI** بتبعت الصورة للموديل لتحليلها (`X-ray Image Analysis`) وترجع النتيجة (`Screening Result`).

#### مسار فحص الكسور خطوة بخطوة (`Figure 5.2 — AI Fracture Screening Integration Workflow`)
1. **Orthopedic Doctor:** يختار صورة أشعة ويطلب فحص الكسور بالـ AI.
2. **React Frontend:** يبعت طلب الفحص للـ Backend.
3. **ASP.NET Core Web API:** يتحقق من الطلب والصورة (`Validate request and image`)، ثم يبعت الصورة لخدمة الـ AI.
4. **Python FastAPI Service:** تستقبل صورة الـ X-Ray، تجهزها وتعملها معالجة مبدئية (`Preprocess image`)، وتشغل موديل الـ **CNN Transfer Learning**.
   * **لو معالجة الصورة نجحت (`Yes`):** تولّد نتيجة الفحص وترجع النتيجة مع `Model Score`.
   * **لو حصل خطأ في المعالجة (`No`):** ترجع خطأ معالجة (`Return processing error`).
5. **ASP.NET Core Web API:** يشوف هل الفحص اكتمل (`Screening completed?`):
   * **لو `Yes`:** يخزن نتيجة الـ AI ويتيحها لمراجعة الدكتور.
   * **لو `No`:** يسجل فشل المعالجة (`Record processing failure`).
6. **React Frontend:** يعرض حالة الفحص والنتيجة للدكتور.
7. **Orthopedic Doctor:** يراجع نتيجة الـ AI وياخد قراره الطبي (`Make clinical assessment`).

> **💡 مثال عملي متكامل:**  
> دكتور العظام فتح أشعة لمريض وداس "Request AI fracture screening". الـ React بعت الطلب للـ ASP.NET Core، اللي راجع صلاحية الدكتور وبعت الصورة لـ FastAPI. موديل الـ CNN حلل الصورة ورجع النتيجة والـ Score، والـ Backend خزنها في SQL Server وعرضها على شاشة الدكتور عشان يراجعها ويكتب تقييمه النهائي.
```[cite: 5, 6]

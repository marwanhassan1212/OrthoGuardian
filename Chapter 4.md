# Chapter 4 – System Design (تصميم نظام OrthoGuardian AI)

## 4.1 مقدمة الشابتر (Introduction)
شابتر تصميم النظام هو المرحلة اللي بنحوّل فيها المتطلبات والرسومات التحليلية من شباتر التحليل إلى **معمار هندسي واضح ومرتب** يجاوب على أسئلة أساسية:
* المكونات متقسمة إزاي وبتكلم بعض إزاي؟
* البيانات بتتخزن إزاي وبتتربط ببعضها إزاي في قاعدة البيانات؟
* كل جزء في السيستم مسؤول عن إيه بالظبط؟
* الصلاحيات والأمان شغالين إزاي؟

> **قاعدة أساسية في التصميم:** الذكاء الاصطناعي في **OrthoGuardian AI** دوره **Clinical Decision Support** (دعم قرار سريري) فقط. السيستم بيساعد دكتور العظام بقراءة مبدئية ودرجة ثقة، لكن التشخيص النهائي وخطة العلاج دايماً في إيد الدكتور.

---

## 4.2 System Architecture (معمارية النظام)
النظام مبني على **Client-Server Architecture** مع فصل خدمة الذكاء الاصطناعي في خدمة مستقلة (`Microservice`) عشان معالجة الصور وتشغيل الموديل ما يثقّلش على الـ Web API الأساسي:

```mermaid
flowchart LR
    Client["Frontend<br/>(React + TypeScript)"] <-->|"HTTPS / REST API<br/>(JSON & Multipart)"| API["Backend<br/>(ASP.NET Core Web API)"]
    API <-->|"Entity Framework Core"| DB[("Database<br/>(Microsoft SQL Server)")]
    API <-->|"Internal HTTP / REST"| AI["AI Service<br/>(Python + FastAPI + CNN)"]
```

* **Frontend (`React + TypeScript`):** الواجهة اللي بيتعامل معاها المريض والدكتور والممرضة والريسبشن والأدمن. بتبعت طلبات للـ Backend عبر **HTTPS / REST API** بصيغة JSON، أو `multipart/form-data` لما يترفع صورة أشعة.
* **Backend (`ASP.NET Core Web API` + `C#`):** العقل المدبر للنظام. مسؤول عن الـ Business Logic، التحقق من صحة البيانات (`Validation`)، المصادقة والصلاحيات، منع تضارب المواعيد، إدارة الزيارات والروشتات، والتواصل مع قاعدة البيانات ومع خدمة الـ AI.
* **Database (`Microsoft SQL Server` + `Entity Framework Core`):** مخزن البيانات العلائقية. `EF Core` بيترجم الكيانات (`Entities`) لجداول وبيحافظ على العلاقات والقيود (`Constraints`).
* **AI Service (`Python + FastAPI` + `CNN Transfer Learning`):** خدمة مستقلة بتستقبل صورة الأشعة من الـ Backend، تعمل لها معالجة مبدئية (`Preprocessing` زي تغيير المقاس والتطبيع)، وتشغل موديل الـ CNN عشان ترجع نتيجة الفحص المبدئي.

### مثال عملي لتدفق طلب فحص الأشعة:
1. دكتور العظام يرفع صورة أشعة لزيارة معينة من الواجهة (`React + TypeScript`).
2. الـ Frontend يبعت الطلب لـ `ASP.NET Core Web API` بعد التأكد من صلاحية الدكتور.
3. الـ Backend يسجل الفحص والصورة في الجداول ويرسل الصورة لخدمة `Python + FastAPI` عبر HTTP.
4. خدمة `FastAPI` تشغل موديل الـ CNN وترجع:
   * تصنيف مبدئي (مثلاً: `Fracture-like pattern detected` أو `Fracture-like pattern not detected`).
   * نسبة الثقة (`ConfidenceScore`).
   * رقم إصدار الموديل (`ModelVersion`).
5. الـ Backend يحفظ النتيجة في جدول `AIScreeningResults` ويعرضها للدكتور للمراجعة والاعتماد.

---

## 4.3 Database Design (تصميم قاعدة البيانات والـ ERD)
قاعدة البيانات مبنية على **SQL Server** ومقسمة لمجموعات منطقية واضحة تربط كل أجزاء دورة العمل:

* **Identity & Access Management:** جداول **ASP.NET Core Identity** (زي `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`, `AspNetUserClaims`, `AspNetUserLogins`, `AspNetUserTokens`, `AspNetRoleClaims`) لإدارة الحسابات، تشفير كلمات المرور، وتوزيع الأدوار.
* **User Profiles & Scheduling:**
  * `Patients` و `Staff`: بتوسّع حساب المستخدم ببيانات متخصصة؛ مثلاً المريض ليه `MedicalRecordNumber`، والدكتور ليه `Specialization` و `LicenseNumber`.
  * `DoctorSchedules`: بتحدد المواعيد الدورية الأسبوعية للدكتور.
  * `ScheduleExceptions`: بتغطي الحالات الاستثنائية في تاريخ معين (زي إجازة طارئة أو تعديل ساعات العمل في يوم محدد) عشان الحجز ما يحصلش في وقت الدكتور مش متاح فيه.
* **Appointments, Queue & Clinical Visits:**
  * `Appointments`: بتسجل الحجوزات وحالتها وتمنع حجز نفس الموعد مرتين لنفس الدكتور.
  * `QueueEntries`: بتدير طابور الانتظار اليومي بمجرد ما المريض يعمل `Check-in` في العيادة.
  * `Visits`: بتمثل الزيارة الفعلية وبتتربط بـ `VitalSigns` (العلامات الحيوية)، `NursingAssessments` (تقييم التمريض)، `DoctorConsultations` (الكشف والتشخيص)، بالإضافة إلى `PatientMedicalHistory` (التاريخ المرضي).
* **Radiology & AI Screening:**
  * `RadiologyExaminations` و `RadiologyImages`: بتخزن بيانات الفحص الإشعاعي وملفات صور الأشعة المرتبطة بالزيارة.
  * `AIScreeningResults`: بتسجل نتيجة كل فحص AI: `ProcessingStatus`، `ScreeningResult`، `ConfidenceScore`، `ModelVersion`، التواريخ، بالإضافة إلى حالة مراجعة الدكتور (`ReviewStatus`) وملاحظاته (`ReviewNotes`)، وحقول متابعة الفشل زي `ErrorMessage` لو حصل خطأ.
* **Prescriptions & Notifications:**
  * `Prescriptions` و `PrescriptionItems`: بتسجل الروشتات وتفاصيل كل صنف دوائي (الجرعة `Dosage`، التكرار `Frequency`، المدة `Duration`، الكمية `Quantity`، والتعليمات `Instructions`).
  * `Notifications`: بتدير الإشعارات داخل النظام والمرتبطة بالمستخدمين والمواعيد.

### مثال عملي على منع تضارب المواعيد:
لو مريض حاول يحجز ميعاد يوم الثلاثاء الساعة 11:00 صباحاً مع دكتور معين:
1. السيستم يراجع `DoctorSchedules` يشوف الدكتور شغال في الوقت ده ولا لأ.
2. يراجع `ScheduleExceptions` يتأكد إن مفيش استثناء أو إجازة في اليوم ده.
3. يراجع `Appointments` يتأكد إن الميعاد لسه فاضي. لو محجوز، يرفض الحجز فوراً ويعرض مواعيد متاحة بديلة.

---

## 4.4 System Components Design (تصميم مكونات النظام)
النظام متقسم لوحدات واضحة عشان الصيانة والتطوير يبقوا سهلين:

1. **User and Access Management:** تسجيل المريض حسابه بنفسه، إنشاء وإدارة حسابات الطاقم من خلال `System Administrator`، وتطبيق الصلاحيات على كل Endpoint.
2. **Patient and Staff Management:** إدارة ملفات المرضى وتاريخهم المرضي، وإدارة بيانات الطاقم الطبي والإداري.
3. **Appointment and Queue Management:** عرض المواعيد المتاحة، حجز أو إلغاء أو تعديل المواعيد، تسجيل وصول المريض (`Check-in`)، وإدارة الطابور.
4. **Clinical Management:** إدخال العلامات الحيوية والتقييم التمريضي، تسجيل الكشف والتشخيص وخطة العلاج، ومتابعة التاريخ المرضي.
5. **Radiology and AI Screening:** رفع صور الأشعة، إرسالها لخدمة `FastAPI`، حفظ النتائج و`ErrorMessage` عند الفشل، وعرض النتيجة للدكتور للمراجعة.
6. **Prescription and Notification Management:** كتابة الروشتات وإضافة بنود الأدوية، وإرسال التنبيهات للمستخدمين عند الأحداث المهمة.

### مثال عملي لرحلة المريض من الحجز لحد الروشتة:
* المريض يحجز ميعاد عبر النظام (`Appointments`).
* يوم الزيارة، موظف الاستقبال يسجل وصوله (`Check-in`) فيظهر في الطابور (`QueueEntries`).
* الممرضة تسجل `VitalSigns` و `NursingAssessments`.
* دكتور العظام يفتح `Visits` و `DoctorConsultations`، ولو محتاج أشعة بيطلبها ويترفع ملفها (`RadiologyImages`) وتتحلل عبر الـ AI (`AIScreeningResults`).
* الدكتور يراجع الأشعة ونتيجة الـ AI، يكتب التشخيص النهائي، ويصدر الروشتة (`Prescriptions` + `PrescriptionItems`).

---

## 4.5 Security and Access Control Design (الأمان والتحكم في الصلاحيات)
النظام بيعتمد على **ASP.NET Core Identity** و **Role-Based Access Control (RBAC)** بحيث كل مستخدم يقدر يوصل بس للبيانات والعمليات المسموحة لدوره، مع **5 أدوار فقط** متطابقة في كل الشباتر والرسومات:

| الدور (Role) | الصلاحيات والمسؤوليات الأساسية |
| :--- | :--- |
| **Patient** | إدارة ملفه الشخصي، عرض المواعيد المتاحة، حجز وإدارة مواعيده الخاصة. |
| **System Administrator** | إنشاء وإدارة حسابات الطاقم، إدارة الأدوار والصلاحيات، وضبط إعدادات النظام. |
| **Orthopedic Doctor** | الاطلاع على ملفات المرضى والتاريخ المرضي، إدارة الكشوفات والتشخيص وخطط العلاج، إدارة فحوصات وصور الأشعة ومراجعة نتائج الـ AI، وكتابة الروشتات. |
| **Nurse** | تسجيل التقييم التمريضي الأولي، قياس العلامات الحيوية، تقييم الألم، وإضافة ملاحظات التمريض. |
| **Receptionist** | تسجيل بيانات المرضى، إدارة المواعيد، تسجيل الحضور (`Check-in`)، وتنظيم طابور الانتظار. |

### مثال عملي على الصلاحيات:
لو مستخدم معاه دور `Receptionist` حاول يبعت طلب مباشرة لـ Endpoint خاص بتعديل `AIScreeningResults` أو اعتماد تشخيص طبي، الـ Backend بيرفض الطلب فوراً بـ `403 Forbidden` لأن الصلاحية مخصصة لـ `Orthopedic Doctor` فقط.

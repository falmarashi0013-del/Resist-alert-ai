# RESIST ALERT AI — Interactive Prototype

نموذج أولي تفاعلي يوضّح فكرة مشروع **RESIST ALERT AI**: ربط نتائج المختبر بحركة المرضى والتعرّضات المشتركة لكشف تجمّعات العدوى المقاوِمة للمضادات الحيوية وتتبّع مصدرها.

An interactive prototype illustrating the idea behind **RESIST ALERT AI**: linking microbiology results with patient movement and shared exposures to detect clusters of antimicrobial-resistant infections and investigate possible sources.

> **كل البيانات محاكاة بالكامل. لا يوجد أي مريض حقيقي، وهذه ليست أداة طبية.**
> **All data is simulated. No real patient data is used. This is not a medical device.**

## التشغيل / How to run

افتح الملف `index.html` في أي متصفح. لا يحتاج إلى تثبيت أي شيء.
Open `index.html` in any browser. Nothing to install. (An internet connection is only needed for the web font.)

## ماذا يفعل / What it does

1. **كشف التجمّع**: لكل جرثومة في كل قسم، يُحسب عدد المرضى ذوي العزلات المقاوِمة خلال آخر 14 يوماً ويُقارَن بالمعدل المعتاد (توزيع بواسون، p < 0.01، وحدّ أدنى 3 حالات).
2. **تتبع المصدر**: تُقارَن الحالات بالمرضى الآخرين في القسم نفسه والفترة نفسها، وتُرتَّب التعرّضات المشتركة (غرف، كادر، معدّات) باختبار فيشر الدقيق.
3. **التنبيه**: بطاقة مختصرة فيها الجرثومة والقسم والحالات والاشتباه الأول وإجراءات مقترحة لفريق مكافحة العدوى.

1. **Cluster detection**: for each organism in each ward, count patients with resistant isolates in the last 14 days and compare with the baseline rate (Poisson tail, p < 0.01, minimum 3 cases).
2. **Source tracing**: compare cases with other patients in the same ward and period, and rank shared exposures (rooms, staff, equipment) with Fisher's exact test.
3. **Alert**: a short card with organism, ward, cases, top suspicion and suggested actions for the infection prevention and control team.

## الحدود / Limitations

- السيناريو مصمَّم لإظهار الفكرة، فالنتائج لا تدل على أداء سريري.
- الترتيب يدل على اشتباه وليس إثبات سبب، ويحتاج تحقّقاً ميدانياً ومخبرياً.
- الخطوات التالية: ربط بأنظمة المستشفى (مثل HL7 FHIR)، والتحقق على بيانات حقيقية بعد الموافقات المؤسسية والأخلاقية.

- The scenario is designed to show the idea; results say nothing about clinical performance.
- The ranking indicates suspicion, not proven cause, and needs field and laboratory confirmation.
- Next steps: integration with hospital systems (e.g. HL7 FHIR) and validation on real data after institutional and ethical approvals.

## السيناريوهات / Scenarios

- **تفشٍّ مزروع / Seeded outbreak**: سبعة مرضى في العناية المركزة أُصيبوا بـ *Klebsiella pneumoniae* مقاوِمة، وكلهم تعرّضوا للمنظار القصبي B.
- **بدون تفشٍّ / No outbreak**: عزلات متفرقة فقط، ولا ينبغي أن يصدر تنبيه.

Developed as part of the RESIST ALERT AI project, King Abdulaziz University.

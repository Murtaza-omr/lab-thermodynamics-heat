# LAB 12 — مختبر الديناميكا الحرارية وانتقال الحرارة | Thermodynamics & Heat Transfer Lab

**المطور مرتضى / Developer Mortada** · MURTAZA ENGINEERING & TECHNOLOGY LABS

🔗 المعاينة الحية / Live preview: https://murtaza-omr.github.io/lab-thermodynamics-heat/
📦 المستودع / Repository: https://github.com/Murtaza-omr/lab-thermodynamics-heat
🏛️ المنصة الموحدة / Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
🌐 منصة المطور مرتضى / Mortada Platform: https://murtaza-omr.github.io/

## الفكرة | Idea
مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL/إنجليزي) بحسابات حقيقية لحظية:
- **دورات قدرة هوائية قياسية** أوتو/ديزل/برايتون: حالات T/P/v الأربع، مخططا P-v وT-s مرسومان من مسارات العمليات الفعلية، q_in/q_out/w/η وحد كارنو وMEP أو BWR.
- **جدار متعدد الطبقات**: 3 طبقات بمواد حقيقية (k من جداول Incropera النموذجية)، حمل على الوجهين، إشعاع سطح رمادي يُحلّ تكرارياً بالتوازي مع الحمل الخارجي، درجات حرارة الواجهات، U، وزعنفة ألمنيوم مستقيمة بكفاءة tanh(mL)/(mL).
- **مبادل حراري** متعاكس/متوازٍ بطريقة ε-NTU مع فحص مستقل بطريقة LMTD.
- **عملية بوليتروبية** لغاز مثالي: T2/P2/w/Δu/Δh/Δs/q من القانون الأول.
- **استيراد CSV** لنقاط تشغيل دورات وحساب كفاءاتها وترتيبها، وتصدير CSV/JSON.
- لوحة تحكم حية بـ12 مؤشراً، ومساعدة **صابونة AI** (إجابات محلية من البيانات الحية، وأسئلة عامة عبر نقطة صابونة، بلا حقل مفتاح API أبداً).

An interactive bilingual university lab with real live calculations: air-standard Otto/Diesel/Brayton cycles with P-v/T-s diagrams drawn from actual process paths; a 3-layer wall with convection and iteratively-solved gray-surface radiation plus a straight aluminium fin; counter/parallel heat exchanger by ε-NTU cross-checked with LMTD; polytropic ideal-gas process; CSV operating-point import ranked by efficiency; CSV/JSON export; a 12-indicator live dashboard; and the Sabouna AI assistant (local answers from live data, general questions via the Sabouna endpoint, never an API-key field).

## طريقة الاستخدام | How to use
1. اختر الدورة وحرّك T1/P1/r/T3 (أو rc للديزل) — اللوحة والمخططات والحالات تتحدث فوراً.
2. في قسم الجدار اختر مواد الطبقات وسماكاتها ودرجات الحرارة — راقب q وU وملف الحرارة.
3. في المبادل حرّك Ch/Cc/UA وقارن المتعاكس بالمتوازي، وتحقق من تطابق LMTD.
4. الصق CSV بترويسة `name,cycle,T1,r,T3` لحساب نقاط تشغيل وترتيبها بالكفاءة.
5. صدّر النتائج CSV/JSON، واسأل صابونة AI من الكرة الحمراء.

1. Pick a cycle and move T1/P1/r/T3 (or rc for Diesel) — dashboard, diagrams and states update instantly.
2. In the wall section choose layer materials/thicknesses and temperatures — watch q, U and the temperature profile.
3. In the exchanger move Ch/Cc/UA, compare counter vs parallel, and verify the LMTD match.
4. Paste CSV with header `name,cycle,T1,r,T3` to compute operating points ranked by efficiency.
5. Export CSV/JSON, and ask Sabouna AI from the red ball.

## حدود النموذج | Model limits
دورات هوائية قياسية باردة بـcp/cv ثابتين، بلا احتراق حقيقي أو خسائر ضغط أو احتكاك أو كفاءات مكونات — الكفاءات تعليمية وأعلى من المحركات الحقيقية عادة. الجدار أحادي البعد مستقر بخواص ثابتة وإشعاع لمحيط كبير. المبادل بلا خسائر خارجية وUA ثابت. ليست أداة تصميم دون تحقق هندسي.

Cold air-standard cycles with constant cp/cv, no real combustion, pressure losses, friction or component efficiencies — efficiencies are educational and usually above real engines. 1-D steady wall, constant properties, radiation to large surroundings. Exchanger with no external losses and constant UA. Not a design tool without engineering verification.

## المراجع | References
Cengel & Boles, *Thermodynamics: An Engineering Approach* · Incropera et al., *Fundamentals of Heat and Mass Transfer*. See `docs/SCIENTIFIC_REFERENCES.md`.

## التواصل | Contact
Instagram: [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada — MIT License.

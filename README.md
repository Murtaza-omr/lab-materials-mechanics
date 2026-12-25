# LAB 15 — مختبر علم المواد وميكانيكا المواد | Materials Science & Mechanics of Materials Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) في ملف واحد `index.html` بلا مكتبات خارجية: اختبار شدّ مع تحليل CSV فعلي، دائرة مور والإجهادات الرئيسية، انحناء عوارض، التواء أعمدة، كلال Basquin وGoodman وMiner، واختيار مواد بمخطط Ashby — كلها محسوبة لحظياً من المدخلات مع حدود نموذج موثقة وقيم نموذجية موسومة وبلا أي ادعاء قياسات حقيقية.

A bilingual (Arabic RTL / English LTR) interactive university lab in a single `index.html` with no external libraries: tensile testing with genuine CSV analysis, Mohr's circle and principal stresses, beam bending, shaft torsion, Basquin/Goodman/Miner fatigue, and Ashby-chart materials selection — all computed live from inputs, with documented model limits, labelled typical values, and no claim of real measurements.

## الروابط | Links

- المعاينة | Preview: https://murtaza-omr.github.io/lab-materials-mechanics/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-materials-mechanics
- المنصة الموحدة للمختبرات | Unified Labs Platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## طريقة الاستخدام | How to use

### بالعربية

1. افتح `index.html` في المتصفح (أو رابط المعاينة). بدّل اللغة من زرّي العربية/English، أو استخدم `?lang=ar` و`?lang=en`.
2. لوحة التحكم في الصدارة تعرض 12 مؤشراً محسوباً حياً من مدخلات الوحدات الست.
3. **اختبار الشدّ:** اختر مادة بقيم نموذجية موسومة (فولاذ/ألمنيوم/نحاس/تيتانيوم) أو عدّل E وσy وUTS وεf، وراقب المنحنى (نموذج تعليمي ثنائي الخطية موسوم) وخضوع إزاحة 0.2% والمرونة والمتانة.
4. **استيراد منحنى CSV:** الصق أو اختر ملفاً بأعمدة `strain,stress` (انفعال كسر عشري، إجهاد MPa، حد 5000 صف) فيُحسب E بانحدار خطي مع R² والخضوع بالتقاطع الفعلي — أو جرّب العيّنة الاصطناعية الموسومة.
5. **دائرة مور:** عدّل σx وσy وτxy والخضوع وزاوية العنصر θ، وراقب σ1/σ2 وτmax وvon Mises وTresca وعوامل الأمان والرسمين.
6. **انحناء العوارض:** اختر الحالة (مسند بسيط/كابولي × نقطي/موزع) والبحر والحمل والمقطع، وراقب ردود الأفعال ومخططي القصّ والعزم والإجهاد والانحراف.
7. **التواء الأعمدة:** عدّل العزم والطول والقطرين وG والسرعة، وراقب τmax وزاوية الالتواء والقدرة وعامل الأمان.
8. **الكلال:** عدّل Sut وعاملي Marin المبسطين وSa وSm، وحرّر كتل Miner بصيغة `Sa,Sm,n` أو استوردها CSV، وراقب Se والعمر والضرر D.
9. **اختيار المواد:** رتّب وفلتر جدول القيم النموذجية الموسومة، وافحص مخطط Ashby، واستورد موادك بصيغة `name,E_GPa,density,yield_MPa,uts_MPa`.
10. صدّر النتائج CSV/JSON من أزرار اللوحة، واسأل صابونة AI (الكرة الحمراء) عن بيانات المختبر الحية، وراجع سجل الأحداث وقسم النظرية والحدود.

### In English

1. Open `index.html` in a browser (or the preview link). Switch language with the العربية/English buttons, or use `?lang=ar` / `?lang=en`.
2. The dashboard at the top shows 12 indicators computed live from the six module inputs.
3. **Tensile test:** pick a material with labelled typical values (steel/aluminium/copper/titanium) or edit E, σy, UTS and εf; watch the curve (labelled bilinear teaching model), 0.2% offset yield, resilience and toughness.
4. **Import a curve CSV:** paste or choose a file with `strain,stress` columns (strain as a decimal fraction, stress in MPa, 5000-row limit); E is computed by linear regression with R² and yield by actual intersection — or try the labelled synthetic sample.
5. **Mohr's circle:** edit σx, σy, τxy, yield and element angle θ; watch σ1/σ2, τmax, von Mises, Tresca, safety factors and both charts.
6. **Beam bending:** choose the case (simply supported/cantilever × point/uniform), span, load and section; watch reactions, shear/moment diagrams, stress and deflection.
7. **Shaft torsion:** edit torque, length, diameters, G and speed; watch τmax, twist angle, power and safety factor.
8. **Fatigue:** edit Sut, the simplified Marin factors, Sa and Sm; edit Miner blocks as `Sa,Sm,n` or import them as CSV; watch Se, life and damage D.
9. **Materials selection:** sort and filter the labelled typical-values table, inspect the Ashby chart, and import your own materials as `name,E_GPa,density,yield_MPa,uts_MPa`.
10. Export results as CSV/JSON from the dashboard buttons, ask Sabouna AI (the red ball) about live lab data, and check the event log and theory/limits section.

## المعادلات باختصار | Equations in brief

```text
Tensile:  σ = E·ε · offset yield: σ = E·(ε − 0.002) ∩ curve
          Ur = σy²/(2E) recovered elastic energy · Ut = ∫σ dε to fracture (trapezoidal) [MJ/m³]
Mohr:     σ1,2 = (σx+σy)/2 ± √(((σx−σy)/2)² + τxy²) · θp = ½·atan2(2τxy, σx−σy)
          σvm = √(σx² − σxσy + σy² + 3τxy²) · Tresca = max(|σ1−σ2|,|σ1|,|σ2|)
Beam:     σmax = |M|max·c/I · Irect = b·h³/12 · Icirc = π·d⁴/64
          SS+P: M=PL/4, δ=PL³/(48EI) · SS+w: M=wL²/8, δ=5wL⁴/(384EI)
          Cant+P: M=PL, δ=PL³/(3EI) · Cant+w: M=wL²/2, δ=wL⁴/(8EI)
Torsion:  J = π(D⁴−d⁴)/32 · τmax = T·(D/2)/J · φ = T·L/(G·J) · P = T·ω
Fatigue:  Se′ ≈ 0.5·Sut (≤700 MPa) · Se = ka·kb·Se′ (simplified Marin, labelled)
          Basquin: Sf = a·N^b, a=(0.9Sut)²/Se, b=−⅓·log10(0.9Sut/Se)
          Goodman: Sa,eq = Sa/(1 − Sm/Sut) · Miner: D = Σ nᵢ/Nᵢ
Ashby:    specific stiffness = E/ρ · specific strength = σy/ρ
```

## حدود النموذج | Model limits

- قيم المواد نموذجية تعليمية موسومة — تختلف فعلياً حسب السبيكة والمعالجة؛ تحقق من ورقة بيانات المورّد قبل أي تصميم. | Material values are labelled teaching-typical values — real alloys vary with composition and processing; verify against the supplier datasheet before any design.
- منحنى الشدّ النموذجي ثنائي الخطية تعليمي (مرن + تصلّد خطي + عنق خطي) — ليس قياساً ولا Ramberg–Osgood؛ منحنى CSV المستورد يُحلَّل كما هو، وE من انحدار الجزء الابتدائي (إجهاد ≤25% UTS على الجزء الصاعد). | The model tensile curve is a bilinear teaching model (elastic + linear hardening + linear necking) — not a measurement and not Ramberg–Osgood; an imported CSV curve is analysed as-is, with E from regression on the initial portion (stress ≤25% UTS on the rising part).
- دائرة مور لإجهاد مستوٍ فقط (σz=0)؛ Tresca المطلق يشمل σ3=0. | Mohr's circle is plane stress only (σz=0); absolute Tresca includes σ3=0.
- الانحناء: نظرية أويلر–برنولي، انحرافات صغيرة، مقطع ثابت، بلا قصّ عرضي ولا تركيز إجهاد. | Bending: Euler–Bernoulli theory, small deflections, prismatic section, no transverse shear or stress concentration.
- الالتواء: أعمدة دائرية فقط، مادة مرنة خطية، بلا تركيز إجهاد عند الأكتاف أو الخوابير. | Torsion: circular shafts only, linear-elastic material, no stress concentration at shoulders or keyways.
- الكلال: Basquin + Marin مبسط (سطح وحجم فقط، بلا حرارة/موثوقية/تركيز إجهاد)، Goodman (لا عقوبة لمتوسط ضاغط في هذا النموذج الموسوم)، وMiner خطي — تقديرات تقريبية، ليست تصميماً معتمداً. | Fatigue: Basquin + simplified Marin (surface and size only; no temperature/reliability/stress concentration), Goodman (no compressive-mean penalty in this labelled model), and linear Miner — approximate estimates, not a certified design.
- كل العيّنات الاصطناعية موسومة صراحة، ولا توجد قياسات حقيقية؛ بيانات CSV تبقى على جهاز المستخدم. | All synthetic samples are explicitly labelled; there are no real measurements, and CSV data stays on the user's device.

المراجع | References: Callister & Rethwisch, *Materials Science and Engineering*; Hibbeler, *Mechanics of Materials*; Shigley's *Mechanical Engineering Design*; Ashby, *Materials Selection in Mechanical Design*. التفاصيل في `docs/SCIENTIFIC_REFERENCES.md`.

## الاعتماد والتواصل | Credit & contact

- المطور مرتضى / Developer Mortada — Developer: MURTAZA
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see [LICENSE](LICENSE).

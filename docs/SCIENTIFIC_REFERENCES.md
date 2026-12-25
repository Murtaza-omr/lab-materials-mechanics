# Scientific References & Model Notes | المراجع العلمية وملاحظات النموذج

LAB 15 — Materials Science & Mechanics of Materials Lab · MURTAZA ENGINEERING & TECHNOLOGY LABS
Developer: MURTAZA · المطور مرتضى / Developer Mortada

## References | المراجع

1. Callister, W. D. & Rethwisch, D. G. *Materials Science and Engineering: An Introduction*. Wiley.
   — Tensile properties, offset yield, resilience/toughness, typical material property ranges.
2. Hibbeler, R. C. *Mechanics of Materials*. Pearson.
   — Stress transformation and Mohr's circle, beam bending and deflection formulas, torsion of circular shafts.
3. Budynas, R. G. & Nisbett, J. K. *Shigley's Mechanical Engineering Design*. McGraw-Hill.
   — Endurance limit, Marin modifying factors, Basquin S–N construction, Goodman criterion, Miner cumulative damage.
4. Ashby, M. F. *Materials Selection in Mechanical Design*. Butterworth-Heinemann.
   — Materials property charts (E vs density) and performance indices E/ρ, σy/ρ.

## Equations used | المعادلات المستخدمة

### 1. Tensile test

- Model curve (**labelled bilinear teaching model**, not a measurement): elastic
  `σ = E·ε` to `εy = σy/E`, linear hardening to `(εu = 0.6·εf, UTS)`, linear
  necking decline to `(εf, 0.8·UTS)`. Material preset values are labelled
  typical values (steel/aluminium/copper/titanium).
- Imported CSV (`strain,stress`, strain as decimal fraction, stress MPa) is
  analysed as-is with strict validation (numeric, strictly increasing strain,
  ranges, 5000-row limit).
- Young's modulus: least-squares regression (with intercept) on the initial
  contiguous rising portion while `σ ≤ 0.5·UTS` and the secant slope has not
  dropped below 85% of the first segment slope (stops before plastic points), reported with R² and point count.
- 0.2% offset yield: actual intersection of the curve with `σ = E·(ε − 0.002)`,
  found by sign change + linear interpolation; reported undefined when the
  offset line never intersects within the data.
- UTS = maximum stress; fracture = last point; ductility = fracture strain.
- Resilience `Ur = σy,off²/(2E)` (recovered elastic energy); toughness `Ut` =
  trapezoidal area to fracture [MPa = MJ/m³].

### 2. Mohr's circle (plane stress)

- `σ1,2 = (σx+σy)/2 ± √(((σx−σy)/2)² + τxy²)`, `τmax = √(((σx−σy)/2)² + τxy²)`.
- `θp = ½·atan2(2τxy, σx−σy)`; transformation at any θ by the standard equations.
- von Mises `σvm = √(σx² − σxσy + σy² + 3τxy²)`; absolute Tresca `max(|σ1−σ2|,|σ1|,|σ2|)` including out-of-plane σ3=0.
  Safety factors are yield divided by each equivalent stress. Plane stress
  only (`σz = 0`); the absolute maximum shear including the out-of-plane
  principal stress is not reported.

### 3. Beam bending (Euler–Bernoulli)

- Cases: simply supported / cantilever × central-or-end point load / uniform load.
  Reactions, `V(x)` and `M(x)` are analytic.
- `Irect = b·h³/12`, `Icirc = π·d⁴/64`, `σmax = |M|max·c/I`.
- Deflections: SS+P `PL³/(48EI)`, SS+w `5wL⁴/(384EI)`, Cant+P `PL³/(3EI)`,
  Cant+w `wL⁴/(8EI)`. Small deflections, prismatic section, no transverse
  shear deformation or stress concentration.

### 4. Shaft torsion (circular only)

- `J = π(D⁴ − d⁴)/32`, `τmax = T·(D/2)/J`, `φ = T·L/(G·J)`, `P = T·ω`,
  von Mises equivalent `√3·τmax`. Linear-elastic, no stress concentration.

### 5. Fatigue (labelled simplified model)

- `Se′ ≈ 0.5·Sut` capped at 700 MPa; `Se = ka·kb·Se′` with **simplified Marin**
  (surface and size factors only; temperature, reliability, stress
  concentration and miscellaneous factors are omitted — labelled in the UI).
- Basquin construction between `(10³, 0.9·Sut)` and `(10⁶, Se)`:
  `Sf = a·N^b`, `a = (0.9Sut)²/Se`, `b = −⅓·log10(0.9Sut/Se)`.
  Amplitudes at or below `Se` give infinite life in this model.
- Goodman: `Sa,eq = Sa/(1 − Sm/Sut)` for tensile mean stress; compressive mean
  stress carries no penalty in this simplified model (labelled); `Sm ≥ Sut`
  is invalid.
- Miner linear damage `D = Σ nᵢ/Nᵢ` over editable/CSV load blocks.
  Fatigue estimates are inherently approximate — not a certified design.

### 6. Materials selection

- Table of **labelled typical values** (E, density, yield, UTS) for ten common
  materials plus user-imported CSV materials (labelled imported).
- Specific stiffness `E/ρ`, specific strength `σy/ρ`, E-vs-density Ashby
  scatter, sorting and E/density filtering. Typical values are for teaching
  and first-pass comparison only; verify against supplier datasheets.

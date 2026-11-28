# Phademy expansion: Batch 2 (60 -> 67 calculators)

| Calculator | Page | Subject | Modes |
|---|---|---|---|
| Refraction (Snell's law) | refraction-calculator.html | Physics | Snell's law (4 unknowns), critical angle / total internal reflection, speed and wavelength, apparent depth, glass slab shift |
| Thermodynamics | thermodynamics-calculator.html | Physics | first law, 4 gas processes with P-V graph, Carnot / real engines / COP, entropy (4 types) |
| Mole | mole-calculator.html | Chemistry | moles / mass / particles / gas volume from any formula, composition table |
| Molarity | molarity-calculator.html | Chemistry | find molarity, amount to dissolve, or volume |
| Gas Laws | gas-laws-calculator.html | Chemistry | ideal, Boyle, Charles, Gay-Lussac, combined, Avogadro, Dalton, Graham, density; any pressure/volume/temperature unit |
| Stoichiometry | stoichiometry-calculator.html | Chemistry | automatic equation balancer + amounts of every substance from one known amount |
| Concentration | concentration-calculator.html | Chemistry | unit conversion (g/L, mol/L, % w/v, % w/w, ppm), percentage from amounts, molality and mole fraction |

New subject: **Chemistry** (chemistry.html), linked from the footer of every page, the Tools menu and the homepage filter chips.
Shared chemistry engine (source/ext/01-chem.js): 118 atomic masses, formula parser (brackets, hydrates), equation parser and balancer.
The same engine will power Molar Mass, Empirical Formula, Limiting Reagent, etc. in Batches 3 and 4.

Also fixed: hub pages and the homepage now get the new cache-version number (in Batch 1 they kept the old one).
Rebuild with `python3 source/build_ext.py`; tests in source/test/.

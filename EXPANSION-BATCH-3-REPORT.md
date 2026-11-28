# Phademy expansion: Batch 3 (67 -> 74 calculators)

All seven are in the Chemistry subject.

| Calculator | Page | Modes |
|---|---|---|
| Dilution | dilution-calculator.html | C1V1=C2V2 (any unknown, solvent to add), serial dilution table + tubes picture, mixing two solutions |
| pH | ph-calculator.html | pH/pOH/[H+]/[OH-] conversion, strong acid/base (water-exact), weak acid/base (exact quadratic, presets), buffers (Henderson-Hasselbalch), pH scale picture |
| Titration | titration-calculator.html | unknown concentration/volume (mean of concordant titres), percent purity (with aliquot scaling), titration curves (strong/strong, weak acid/strong base) with equivalence point and indicator |
| Empirical Formula | empirical-formula-calculator.html | percentage or mass, combustion analysis (CO2/H2O), optional molar mass -> molecular formula |
| Molecular Formula | molecular-formula-calculator.html | from empirical formula or composition, molar mass / vapour density / gas density |
| Limiting Reagent | limiting-reagent-calculator.html | auto-balances, limiting reagent, excess left, theoretical yield of all products |
| Percentage Yield | percentage-yield-calculator.html | simple (3 unknowns) and from a reaction equation (any unit incl. gas volume) |

New shared pieces: C.UNITS/toMol/findSp in 01-chem.js; X.PH (acid/base constants, exact pH solvers) in 31-ph.js.
Build: python3 source/build_ext.py   Tests: source/test/t_b3a.py, t_b3b.py, t_b3c.py (+ earlier t_*.py)

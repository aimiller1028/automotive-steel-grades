# What buyers actually order — designations seen on mill certificates

Observed designations across **1,491 mill test certificates (EN 10204 3.1)** handled by Shanghai Diban Industrial, sorted by frequency. Derived from the certificate files only: **no customer names, no heat numbers, no mill names, no prices**.

| File | Contents |
|---|---|
| [`data/mtc-grade-frequency.csv`](data/mtc-grade-frequency.csv) | 599 designations: certificate count, share of total, standard families where they appear |
| [`data/mtc-standard-families.csv`](data/mtc-standard-families.csv) | 20 standard families (VW, VDA 239-100, GMW, Mercedes-Benz MBN, BMW GS 93032, Stellantis, Toyota TSG, Honda, Nissan, Mitsubishi, Ford, JLR, Tesla, Hyundai, EN, JIS, ASTM, SAE, FIAT, VinFast) with counts |

## Most frequent designations

| Designation | Certificates | Share | Families |
|---|---|---|---|
| CR340LA | 76 | 5.10 % | GMW, VDA, Mercedes-Benz |
| CR440Y | 61 | 4.09 % | VW, Mercedes-Benz, VDA |
| CR240LA | 47 | 3.15 % | VW, VDA, Mercedes-Benz |
| CR300LA | 45 | 3.02 % | VW, VDA, Mercedes-Benz |
| CR420LA | 44 | 2.95 % | GMW, VDA, Mercedes-Benz |
| CR330Y | 41 | 2.75 % | Mercedes-Benz, VW, VDA |
| CR380LA | 29 | 1.95 % | VW, VDA, BMW |
| CR980T | 24 | 1.61 % | GMW |
| CR270LA | 22 | 1.48 % | VW, VDA, GMW |
| CR210LA | 22 | 1.48 % | VW |
| CR150 | 21 | 1.41 % | VW |
| DX56D+Z100 | 15 | 1.01 % | EN |

Reading note: **CR###LA (HSLA) dominates** — in real automotive orders the volume is not in the highest-strength grades but in the 240–440 MPa HSLA band, plus DP/TRIP above CR980T / CR330Y590T. Coatings appear as GI 50/50, 60/60, 40/40 and Z100, matching the OEM coating conventions.

## What this is and is not

- **Is**: a frequency distribution of designations as they appear on certificates we handled (2021–2024 window). Useful for "which grades do Chinese suppliers actually ship to automotive customers".
- **Is not**: tonnage, market share, or every certificate we ever handled — some files repeat the same grade across coils, and some orders carry one certificate per heat.

## Not published

Real certificates contain the customer, the order number, the heat number, prices and the mill's letterhead. Those stay private; only aggregate counts are published here. See [mtc-guide.md](mtc-guide.md) for what a 3.1 certificate contains.

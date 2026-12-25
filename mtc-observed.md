# What buyers actually order — designations seen on mill certificates

Observed designations across **1,491 mill test certificates (EN 10204 3.1)** handled by Shanghai Diban Industrial, sorted by frequency. Derived from the certificate files only: **no customer names, no heat numbers, no mill names, no prices**.

**Key finding:** CR340LA is the most frequent designation, with 76 of 1,491 EN 10204 3.1 certificates (5.1%), and the six HSLA grades from CR240LA to CR440Y together cover 314 certificates (21.1%). Counts come from 1,491 certificate files handled 2021–2024; each file counts once and tonnage is not measured.

| File | Contents |
|---|---|
| [`data/mtc-grade-frequency.csv`](data/mtc-grade-frequency.csv) | 599 designations: certificate count, share of total, standard families where they appear |
| [`data/mtc-standard-families.csv`](data/mtc-standard-families.csv) | 20 standard families (VW, VDA 239-100, GMW, Mercedes-Benz MBN, BMW GS 93032, Stellantis, Toyota TSG, Honda, Nissan, Mitsubishi, Ford, JLR, Tesla, Hyundai, EN, JIS, ASTM, SAE, FIAT, VinFast) with counts |

## HSLA leads the top band: CR340LA at 76 of 1,491 certificates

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

**Source and method:** Shanghai Diban Industrial certificate files, 2021–2024. 1,491 certificate files were counted by the designation printed on each file; one file equals one count, so repeated coils of the same designation appear more than once. Customer names, heat numbers, mill letterheads and prices were not used.

**What this means:** automotive cold-rolled demand in these files concentrates in the 240–440 MPa HSLA band plus dual-phase grades, not in the highest-strength grades. A buyer comparing Chinese suppliers should expect CR340LA, CR440Y and CR240LA to be the most readily available; grades above CR980T appear, but in small volume. Coatings show up as GI 50/50, 60/60, 40/40 and Z100, matching common OEM coating conventions.

## What this is and is not

- **Is**: a frequency distribution of designations as they appear on certificates we handled (2021–2024 window). Useful for "which grades do Chinese suppliers actually ship to automotive customers".
- **Is not**: tonnage, market share, or every certificate we ever handled — some files repeat the same grade across coils, and some orders carry one certificate per heat.

## Not published

Real certificates contain the customer, the order number, the heat number, prices and the mill's letterhead. Those stay private; only aggregate counts are published here. See [mtc-guide.md](mtc-guide.md) for what a 3.1 certificate contains.

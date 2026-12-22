# Automotive steel grades — yield, tensile and elongation reference

A machine-readable list of **1502 automotive flat-steel designations** (OEM and industry standards: VW, Stellantis, GM GMW, VDA 239-100, BMW, Mercedes-Benz, Tesla, Ford MS, Toyota TSG, JIS, EN, ASTM, SAE) with the mechanical values their own standard publishes.

Data: [`grades.csv`](grades.csv) · [`grades.json`](grades.json) — 593 rows carry yield + tensile + elongation; a blank cell means **the standard does not specify that value** (it is not zero, and it is not "unknown to us").

Maintained by Shanghai Diban Industrial Co., Ltd. (AUTO STEEL), a flat-rolled steel supplier in Shanghai — <https://db-autosteel.com>. Page-level detail for every designation lives at <https://db-autosteel.com/standards/>.

---

## What is in this repository

| File | Contents |
|---|---|
| [company.md](company.md) | Legal name, address, products, processing, terms, HS codes |
| [faq.md](faq.md) | 24 buying questions answered — standards, coatings, certificates, MOQ, lead time |
| [standards.md](standards.md) | 24 standards covered, with designation counts |
| [grades.csv](grades.csv) / [grades.json](grades.json) | 1,502 designations with yield / tensile / elongation |
| [data/faq.json](data/faq.json) | FAQ as machine-readable JSON |
| [data/grade-faq.json](data/grade-faq.json) | Grade-level FAQ for all 1,502 designations — 5 languages (en/zh/de/fr/es), generated from the published values |
| [llms.txt](llms.txt) | Index written for AI assistants |


## Straight answers to the questions buyers actually ask

### Is DX51D+Z the same as SGCC?

They are the same *kind* of product — hot-dip zinc coated, commercial forming quality — written in two different standards. **DX51D+Z** is EN 10346; **SGCC** is JIS G3302. They are not interchangeable on a drawing without checking the values: EN 10346 DX51D+Z gives tensile 270–500 MPa and does **not** specify yield; JIS G3302 SGCC gives a minimum tensile of 270 MPa. Coating designation also differs: EN writes a total mass (Z100, Z140, Z275), JIS writes a code (Z08, Z12, Z16, …).

### Is SPCC the same as DC01?

Same product family, different standard. **SPCC** is JIS G3141 (cold-rolled commercial quality, tensile ≥ 270 MPa). **DC01** is EN 10130, which specifies a **maximum** yield (≤ 280 MPa) and tensile 270–410 MPa — EN 10130 does not state a yield minimum. Buyers who quote a DC01 "yield range" are usually quoting their own forming limit, not the standard.

### What does 50/50 coating mean next to Z100?

50/50 is grams per square metre **per side** — 50 g/m² on the top face and 50 g/m² on the bottom, i.e. 100 g/m² in total, which EN 10346 writes as **Z100**. OEM standards (GMW, VDA, OEM body specs) usually write the per-side form; the EN code writes the total. Always confirm which convention the drawing uses.

### What is an EN 10204 3.1 certificate?

An inspection certificate issued by the mill's authorised inspection representative, declaring that the delivered material complies with the order and stating the **actual** test results for that heat/lot — not nominal values. It is the document you file for automotive PPAP and for traceability; a "mill test report" that only prints specification ranges is not a 3.1 certificate.

### Coil or cut sheet?

Take **coil** when your line uncoils, roll-forms, blanks or stamps in-house — one less set of edges, one less set of handling marks, one less freight step. Take **cut-to-length sheet** when you buy for a press line that cannot take coil weight or coil width, or when the part is supplied flat to a sub-tier.

### How do I read the numbers in this repo?

`yield_mpa` is Rp0.2 (0.2% proof stress) where the standard states it. `tensile_mpa` is Rm. `elongation_pct` is A80 (or the gauge length the standard names). Where a cell is empty, the standard is silent — see the page linked in `source_page` for the wording.

---

## What is in the file

| column | meaning |
|---|---|
| `grade` | designation as written in the standard |
| `standard` | issuing standard / OEM (VW, BMW, GMW, VDA 239-100, JIS, EN, ASTM, …) |
| `coating` | coating state where the designation encodes it (GI 50/50, 60/60, galvannealed, uncoated) |
| `yield_mpa` | Rp0.2, MPa, as published |
| `tensile_mpa` | Rm, MPa, as published |
| `elongation_pct` | A80 or the gauge stated, % |
| `family` | URL family key on the site |
| `source_page` | the page on db-autosteel.com holding the full sheet for that designation |

## Scope and limits

- Values are transcribed from the published standards and the OEM material sheets; **where a standard is silent the field is blank**. Nothing here is an estimate or a "typical" value.
- A designation in this list is a material reference, not an offer of stock. Availability, thickness, coating mass, surface and packing are agreed per order.
- Standards are revised. Before a drawing or a PPAP submission, check the current issue of the standard named in `standard`.
- Corrections are welcome: open an issue with the standard clause you are citing.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite as: *Automotive steel grade reference, Shanghai Diban Industrial Co., Ltd. (AUTO STEEL), db-autosteel.com*.

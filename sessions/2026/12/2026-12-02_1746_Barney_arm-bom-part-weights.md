---
type: session
date: 2026-12-02
time: 17:46 (UTC)
member: Barney
ai: Claude project thread
topics: [arms-and-model]
status: wip
pages_applied: yes
transcript: none
---
# Arm 1 BOM purchased-part weights

## Goal
Grams per unit and qty x unit for each purchased part on the arm BOM (set screws ignored), for the arm 1 mass model (6061 arm body ~92 g estimated separately).

## Findings
| Qty | Part | g each | g total | Source |
| --- | --- | --- | --- | --- |
| 1 | MT6701 module (AOICRIE) | ~1.0 | 1.0 | [?] computed (PCB ~15x15x1.6 mm FR4 + parts, no header); no listing gives a weight |
| 1 | Shaft McMaster 1272T38 (8 mm steel, 1 ft stock) cut 50 mm | 19.6 | 19.6 | [HW] scaled from Barney's 100 mm = 39.2 g (2026-10-29); steel calc 19.7 g |
| 2 | Collar McMaster 6058N16 (303 SS set-screw collar, DIN 705, 8 mm bore, 16 OD, 8 W, per Barney) | 9.2 | 18.3 | [?] computed: ring 1206 mm3 minus M5 tapped hole ~55 mm3, at 8.0 g/cm3; excludes its set screw |
| 2 | 608 bearing McMaster 5972K91 | 11.8 | 23.6 | [HW] Barney 2026-10-29; SKF 608-2Z catalog 12 g |
| 6 | SHCS M3x16 18-8 (91292A115) | 1.17 | 7.0 | ISO 4762 table 1.16 kg/1000 at 7.85 (fasten.it), scaled to 7.93 g/cm3 |
| 4 | SHCS M3x8 18-8 (91292A112) | 0.81 | 3.2 | same table, 0.80 kg/1000 |
| 4 | M2x8 PT thread-forming pan head 18-8 (99461A916) | ~0.22 | 0.9 | [?] computed; fastenersuperstore carton 2.19 lb / 3000 pcs gives <=0.33 g upper bound |
| 1 | XIAO ESP32-C3 (DigiKey 102010572) | 4 | 4 | Digitec spec "4 g" (coverage unstated). Conflicts a bit with Barney's ESP32 mount + XIAO = 4.8 g (would leave 0.8 g for the mount) |
| 1 | BetaFPV BT2.0 300 mAh 1S 30C | 8.28 | 8.28 | betafpv.com "8.28g(1pcs)" (getfpv's older PH2.0 version says 7.5 g) |
| 1 | Radial Magnets 8995 N35 6x2.5 mm diametric | 0.53 | 0.53 | radialmagnet.com 0.0187 oz; calc 0.530 g at 7.5 g/cm3 |
| 1 | BT2.0 female connector | 0.24 | 0.24 | betafpv.com "Female Connector - 0.24g/PCS" (male 0.34 g) |

Subtotal without collars 68.4 g; with the computed collars 86.7 g (set screws excluded).

## Dead ends
- McMaster product pages (and category pages) return no product text to Claude's fetcher, so no McMaster-listed weights; 1272T38 identified via a UT Austin materials list ("8-mm diameter steel shafts, 1-ft long").

## Open questions and next steps
- MT6701 board, XIAO and M2 screws: weigh if a 0.01 g scale is available.

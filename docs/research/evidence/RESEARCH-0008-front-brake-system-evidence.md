# RESEARCH-0008 evidence companion — Brake system sources and reference calculations

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR ROAD USE OR BRAKE SYSTEM RELEASE.**

[RESEARCH-0008](../RESEARCH-0008-front-brake-system-integration.md) governs
front integration. [RESEARCH-0011](../RESEARCH-0011-rear-brake-caliper-candidate-evaluation.md)
governs rear research. The records below identify which claims each source
supports. Physical identity, compatibility and functional evidence require
separate verification for the exact installed configuration.

## Acquisition and owner evidence

Acquisition is **Status: Confirmed** for the listed seller records. Seller
descriptions report what was sold or dispatched. The owner update is
**Status: Confirmed** for owner-reported work. The report date is not a work
date. Exact dates of installation and photographs tied to the work were not
recovered. Private procurement sources remain in the owner archive.

### BRK-EV-01 — Front caliper purchase and seller message

```text
Bildelsbasen order, 2026-07-14. Dispatch and seller identification message, 2026-07-20.
Right front seller identifier: 5JJ2580U0000 (repository spelling 5JJ-2580U-00-00).
Left front seller identifier: 5JJ25880T0000 (repository spelling 5JJ-25880T-00-00).
One used caliper per side, SEK 900 each.
```

The left seller string contains an extra `8` compared with the Yamaha
catalogue counterpart `5JJ-2580T-00`. Preserve the seller string and the
repository rendering. The corresponding right catalogue number is
`5JJ-2580U-00`. Exact donor production variant, casting/stamped markings
and per-side linkage to the installed units are **Status: Unverified**.
Original caliper photographs and an independently matched listing were not
recovered. [Yamaha 2000 R1 fiche, fig. 30](https://partsss.com/uploads/models_pdfs/22/yzf-r1-2000.pdf#page=49) ·
[Yamaha 2001 R1 fiche, fig. 30](https://www.recambios-motos.com/yamaha/pdf/YZF-R1%202001.pdf#page=49)

### BRK-EV-02 — Front pads and rebuild kits

```text
Motorradteilevertrieb Hamburg order, 2026-07-15. Invoice and dispatch messages, 2026-07-16.
EBC FA252HH front pads, sintered HH, two sets, EUR 57.98 total.
BCF-214 front caliper repair kits, two, EUR 77.98 total.
```

EBC lists `FA252HH` for the 1998–2001 R1 front application. Retailer evidence
identifies `BCF-214` as a TourMax kit for early R1 models. The Yamaha fiche
lists piston groups `4SV-W0057-00` and `4SV-W0057-10`, paired with seal kits
`3MA-W0047-10` and `3GM-W0047-10`. The two purchased kits' actual contents,
materials, per-caliper allocation and exact applicability remain **Status:
Unverified**. The installed pad markings, installed compound and pad
retention need physical verification. [EBC application catalogue](https://www.ebcbrakes.com/wp-content/uploads/2024/02/EBC_US_MC_CAT_WEB_304.pdf#page=186) ·
[TourMax retailer application](https://www.kawaschrauber.de/bcf-214) ·
[Yamaha front caliper fiche](https://partsss.com/uploads/models_pdfs/22/yzf-r1-2000.pdf#page=49)

### BRK-EV-03 — Wemoto order and dispatch

```text
Wemoto order, 2026-09-01. Dispatch, 2026-09-02.
AA5293 rear EBC sintered HH pads, dispatch FA088HH, one set, GBP 26.46.
SM-MVAA3733-BL-CA-61 HEL rear line, dispatch Multientry - Carbon-look Transparent, GBP 30.78.
PKAG7185 TRK stainless rear caliper piston and seal kit, GBP 49.06.
SM-MVAB3633-BL-CA-61 HEL front lines, order Race Set-Up, dispatch Standard Double Hydraulic Brake Line Multientry - Carbon-look Transparent, GBP 61.56.
PKAD5706 stainless double banjo bolt, dispatch M10 x 1.25 for two lines with three copper washers, GBP 3.02.
```

Wemoto's public `AA5293` listing and EBC's 2008 catalogue use `FA88HH`.
Retain the dispatch spelling `FA088HH` separately. Preserve both front
hose descriptions under the same ordered code. The actual front topology,
fittings, lengths, approval markings, hardware and the use of `PKAD5706`
remain **Status: Unverified**. The order attachment was retrieved during
the audit. The entries above derive from the order and dispatch messages.
[Wemoto pad cross-reference](https://www.wemoto.es/repuestos/aa5293) ·
[EBC 2008 application catalogue](https://shadowmann.com/wp-content/uploads/2011/11/ebc-2008.pdf#page=50)

### BRK-EV-04 — Owner installation and refurbishment reports

```text
Owner reports received 2026-12-30.
Front: Both Yamaha R1 Blue Spot calipers, both acquired rebuild kits, the MT-07 master cylinder, HEL hoses and EBC pads installed.
Rear: Original XJ900S rear caliper retained and refurbished using purchased TRK PKAG7185, including new pistons and seals. Purchased HEL rear hose and EBC rear pads installed. Rear master cylinder has not been refurbished or modified.
```

Exact fitted part markings, assembly records, measurement results, review and
acceptance remain open. The rear owner report ties `PKAG7185` to the
refurbishment. It establishes no engineering applicability or installation
condition.

### Procurement digest register

Each SHA-256 covers only the exact UTF-8 bytes of its fenced text block above,
including the final LF. These are secondary evidence records prepared from
reviewed messages or owner reports. Original message exports and the
retrieved invoice attachment do not have a recorded byte digest here.

| ID | Artifact type | SHA-256 |
| --- | --- | --- |
| BRK-EV-01 | Secondary evidence record | `726eb84eb343d30033216d2141483c7b3c69d8362e19f02eddf3da42ad43a661` |
| BRK-EV-02 | Secondary evidence record | `ff57b506d5f84fec417b8373e3dcaf09250303e4e124d8e48c5ba46ee36c53e3` |
| BRK-EV-03 | Secondary evidence record | `881606d7ca8515589ad2c1b956868fe57f1207463b0910d0de04955e9951e472` |
| BRK-EV-04 | Secondary evidence record | `ecc3ec8dc256e9c908efaf6e40c05f2846aabc672d75b0b4da53edaba4d4f1f6` |

## Yamaha and manufacturer references

| Evidence ID | Source and applicable scope | Artifact and SHA-256 |
| --- | --- | --- |
| BRK-SRC-01 | Yamaha XJ900S(G) service manual `4KM-28197-20`, 1995 4KM1, pp. 2-13–2-14. Reference front disc 320 × 4 mm, rear disc 267 × 5 mm. Front master bore 15.87 mm and front caliper bores 30.2 and 33.3 mm. Rear master bore 14 mm and rear caliper bore 42.85 mm. [Project copy](https://drive.google.com/file/d/1CuA2ohoYdb2L09hYATOlSnM1i05vPWjo/view) | Retained project manual PDF, local cache and New Volume byte match. `2013016646b61a865bcc0e0bb2fab443abf4755d17741461b9f6f30b8c3717b4` |
| BRK-SRC-02 | Yamaha MT-07 `LIT-11616-34-63` / `BAT-28197-10`. Cover identifies 2021 MT07M/MT07MC. Front master bore 15.00 mm. A separate 2022 BATD dealer fiche lists `1XB-2580A-00`, corresponding to the seller-reported `1XB-2580A-00-00`. Fiche identity alone does not establish the installed unit's bore, lever or switch. [Project manual](https://drive.google.com/file/d/18_AFmsFeIUgkkLnei5fJ7OdOBzPmD6zI/view) · [2022 BATD fiche](https://www.lellesmc.se/sprangskisser/yamaha/yamaha-mt-07-mtn690-2022-deep-purplish-blue-metallic-c-2608/front-master-cylinder-P108023) | Retained project manual PDF, local cache and New Volume byte match. Digest covers the manual only. `9a0db9454a4c8c412960aa2abc396f406b64779d6ec810030754f2365bac269d` |
| BRK-SRC-03 | 2000 YZF-R1 Yamaha service manual, p. 2-12, and 2000 Yamaha fiche, fig. 30. Reference front caliper bores 30.2 and 27.0 mm, front master bore 14 mm, front discs 298 × 5 mm. [Manual](https://yamaha.manymanuals-pt.com/motorcycles/yzf-r1-2000/service-manual-19140/31) · [Fiche](https://partsss.com/uploads/models_pdfs/22/yzf-r1-2000.pdf#page=49) | Public references checked 2026-12-30. No retained byte digest. |

## Fixed and floating front-disc research

**Status: Unverified** for applicability to the installed brake assembly.
All floating alternatives remain unselected.

| Evidence ID | Published reference or lead | Boundary |
| --- | --- | --- |
| BRK-DISC-01 | 1997 XJ900S fiche lists two `4KM-2582T-00` discs (full form `4KM-2582T-00-00`). BRK-SRC-01 gives 320 × 4 mm nominal. The AVDB fixed replacement listing gives a 198 mm centre opening, six 8.4 mm holes, 216 mm between opposite hole centres and describes zero offset. Yambits `BRD031` reports 320/198 mm and six holes. [1997 fiche](https://parts.carrbrothersmotorcycles.com.au/partFinder/fiche/yamaha/1997/xj900s-xj900-diversion/front-brake-caliper) · [AVDB](https://avdb-moto.fr/shop/en/road-front-disc/5070-pair-of-front-solid-brake-disc-320mm-many-yamaha-3701208808265.html) · [Yambits](https://yambits.co.uk/xj900s-diversion-brake-disc-front-p-138896.html) | Dimensions belong to the cited manual or supplier part. The 216 mm figure is a PCD lead for the supplier pattern. Audit price snapshots were €170 per AVDB pair and £79.99 per Yambits disc. Stock and delivered price remain open. |
| BRK-DISC-02 | R1 fiche revisions `5JJ-2581T-00` (2000) and `5JJ-2581T-10` (2001). Dealer reports `5JJ-2581T-11-00` supersedes `5JJ-2581T-10-00`. BRK-SRC-03 lists 298 × 5 mm. [2000 fiche](https://partsss.com/uploads/models_pdfs/22/yzf-r1-2000.pdf#page=49) · [2001 fiche](https://www.recambios-motos.com/yamaha/pdf/YZF-R1%202001.pdf#page=49) · [Dealer](https://www.revzilla.com/oem/yamaha/2001-yamaha-r1/front-brake-caliper?submodel=yzfr1sn) | Donor reference only. The diameter and thickness differ from the XJ900S fixed baseline. |
| BRK-DISC-03 | One supplier groups Yamaha `3GM-2581T-00`, `4FM-2581T-01/-02` and `4KG-2581T-10/-20` with its 320 mm FZR1000/related replacement. It lists 80 mm opposite-hole spacing. An archived exchange catalogue lists a 320 mm XJ900S entry `2881`. [Supplier comparison](https://avdb-moto.fr/shop/de/bremsscheibe-vorne-strasse/19434-paar-wave-bremsscheiben-320-mm-yamaha-fzr-1000-exup-genesis-1987-2006-3701208809293.html) · [Exchange catalogue](https://www.moto.kiev.ua/users/parus/brakediscs.pdf#page=11) | Donor revision mapping, exchange supplier attribution, construction and applicability remain open. Shared outer diameter does not establish mounting compatibility. |
| BRK-DISC-04 | ISR documents custom disc manufacture. Retain ISR, PFM, Brembo, Braking and MetalGear as research leads. [ISR custom service](https://www.isrbrakes.se/products/brakediscs/custom/) | Original project 320 mm floating study, drawings, quotations, historical prices, availability and project-specific manufacturing proposals were not recovered. |

Public disc references were reviewed on 2026-12-30. Record direct measurements
of the wheel register and bolt pattern, disc markings, PCD, bore, mounting
plane to friction-plane offset, diameter, thickness, runout and usable swept
annulus. Check carrier and floating-button clearance to pads, calipers, fork
and wheel across a reviewed movement envelope. Preserve each measurement's
datum, equipment, units, date, method, raw readings and photographs.

## Reference-only hydraulic calculation

**Status: Proposal**

Use (A = pi d^2/4) with (d) in mm and (A) in mm². The reference
configuration has two opposed four-piston front calipers. Each has two
30.2 mm and two 27.0 mm pistons. Across both calipers and both sides of
each disc, four pistons of each size give **5,155.48 mm²** total using
BRK-SRC-03. Both opposed sides count once. A one-side convention would
halve the numerator and cannot be compared directly to this convention.

| Reference master bore | Master area | Total opposed-piston area / master area |
| --- | --- | --- |
| 15.00 mm, MT-07 BRK-SRC-02 | 176.71 mm² | **29.17:1** |
| 14.00 mm, R1 BRK-SRC-03 | 153.94 mm² | **33.49:1** |

Divisions use unrounded areas. These are derived, dimensionless reference
ratios. The original project hydraulic workbook was not recovered. The exact
installed piston geometry, master bore and lever geometry remain unverified.
No acceptable ratio or compatibility conclusion is set. Lever travel depends
on lever geometry, displaced volume, pad clearance, available stroke and
compliance. Braking torque requires line pressure, the caliper reaction,
pad friction and effective contact radius. Braking balance additionally needs
rear hydraulic and pedal data, both loaded rolling radii, dynamic axle loads,
tire grip and controlled validation. The nominal outside radius is not the
effective swept radius.

## Installed evidence still required

- Capture per-side caliper markings, kit labels or retained work records,
  master-cylinder markings and bore, lever geometry through travel, piston
  population, pad markings and retention, fasteners, seating and engagement.
- Record actual disc alignment, pad sweep, piston movement, clearances and
  brake-light switch function. Resolve the hose descriptions with a routing
  record and physical fitting, sealing, routing and strain-relief evidence.
- Reconcile as-mounted evidence against the existing plan. Inspection,
  disassembly, corrective work and any static or dynamic verification require
  separately reviewed methods and the applicable progression gates.

[Front research](../RESEARCH-0008-front-brake-system-integration.md) |
[Rear research](../RESEARCH-0011-rear-brake-caliper-candidate-evaluation.md) |
[Source register](../../references/drive-source-files.md)

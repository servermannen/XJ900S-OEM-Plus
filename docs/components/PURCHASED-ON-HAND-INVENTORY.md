# Purchased / On-Hand Component Inventory

**Purpose:** Record components reported as purchased, acquired, delivered, installed, or physically available to the XJ900S OEM+ / Diversion 2027 project.

**Document status: Draft**

**Status: Unverified**

This is an acquisition and availability record, not a compatibility or
acceptance register. Acquisition evidence is not compatibility evidence;
seller identification is not authoritative Yamaha application evidence; and
physical possession does not establish health or completeness. Successful
connector fit does not establish electrical or functional compatibility.

Safety-critical components require technical review and validation before road
use.

| Component | Part number | Source | Purchase date | Physical identity | Status | Evidence | Acceptance state |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [COMP-0001: MT-07 front brake master cylinder and lever](COMP-0001-2022-mt07-front-brake-master-cylinder.md) | `1XB-2580A-00-00` seller-reported | Owner-provided purchase identification | Not recorded | Owner-reported MT-07 2022 assembly; 2022 catalogue application corroborated, physical identity Unverified | Acquired and owner-reported installed | COMP-0001 owner-reported provenance | Unverified; not accepted |
| [COMP-0002: MT-07 clutch lever and perch](COMP-0002-2022-mt07-clutch-lever-perch.md) | Unknown | Owner-provided purchase identification | Not recorded | Owner-reported MT-07 2022 assembly; official application and physical identity Unverified | Acquired candidate | COMP-0002 owner-reported provenance | Unverified; not accepted |
| [COMP-0003: FZS600 handlebar](COMP-0003-2003-fzs600-handlebar.md) | `5RT2611001` supplied seller/product number; candidate normalized form `5RT-26110-01` Unverified | Owner-provided purchase identification | Not recorded | Owner-reported 2003 FZS600 handlebar; physical identity Unverified | Purchased candidate | COMP-0003 owner-reported provenance | Unverified; not accepted |
| [COMP-0004: Tracer 9 right switch and DBW grip](COMP-0004-2023-2024-tracer9-right-switch-dbw-grip.md) | `BAP-8291R-10` currently supplied project identification | Owner-provided purchase identification | Not recorded | Owner-reported Tracer 9 assembly; exact Yamaha application, variant, and physical identity Unverified | Purchased candidate | COMP-0004 project-reported provenance | Unverified; not accepted; DBW not accepted |
| [COMP-0005: MT-10 throttle-body assembly](COMP-0005-2022-mt10-throttle-body-assembly.md) | Unknown | Owner-reported purchase identification | Not recorded | Owner-reported MT-10 RN781/B5Y assembly; physical identity Unverified | Purchased candidate | COMP-0005 owner-reported provenance | Unverified; not accepted |
| [COMP-0006: MT-10 RN781/B5Y main wiring harness](COMP-0006-mt10-b5y-main-wiring-harness.md) | Seller listing gives `B5Y-82590-00` and stock `000001631612` | Baboon.eu | 2026-08-19 | Exact-stock seller photos document listed condition, including cut conductor ends. Current physical identity, condition and completeness Unverified. | Invoice confirms purchase. Owner-reported delivery 2026-09-02. | [`DONOR-EV-INVOICE`](../references/drive-source-files.md#donor-harness-acquisition-evidence), secondary owner history and component source register | Unverified. Final acceptance open. |
| [COMP-0007: Tracer 9 GT BAP/MTT890 front/sub-harness](COMP-0007-tracer9-b5u-front-sub-harness.md) | `B5U-82509-00` project-supplied. Invoice stock `000001803649`. | Baboon.eu | 2026-08-19 | Public listing stock `000001814853` is a comparator. Current physical identity, condition and completeness Unverified. | Invoice confirms purchase. Owner-reported delivery 2026-09-02. | [`DONOR-EV-INVOICE`](../references/drive-source-files.md#donor-harness-acquisition-evidence), secondary owner history and component source register | Unverified. Final acceptance open. |
| [COMP-0008: Tracer 900 GT left handlebar switch](COMP-0008-tracer-900-gt-left-handlebar-switch.md) | `B1J-83954-11-00` current project-supplied identification; conflicting historic `B5U-83954-01` | Owner-provided purchase identification | Not recorded | Exact Yamaha application, market/model-year coverage, supersession relationship, and physical identity Unverified | Purchased / on hand candidate | COMP-0008 project-reported provenance and retained historic conflict | Unverified; not accepted |
| [COMP-0009: R1 Blue Spot front brake calipers](COMP-0009-r1-blue-spot-front-brake-calipers.md) | Seller right `5JJ2580U0000`, left `5JJ25880T0000`. Catalogue right `5JJ-2580U-00`, left `5JJ-2580T-00`. | Bildelsbasen | 2026-07-14 | Fitted casting marks, condition and exact donor variant Unverified | Purchase Confirmed, installation owner-reported | BRK-EV-01 and BRK-EV-04 | Unverified; not accepted; technical review required |
| [COMP-0010: B5Y-marked module candidate](COMP-0010-owner-observed-b5y-marked-module-candidate.md) | Unknown; seller item/stock ID `000001631688` is not a Yamaha part number | Baboon marketplace provenance; seller label `Snelheids Sensor` is seller terminology and does not establish Yamaha function | Not recorded | Owner-observed on-hand module with visible label `B5Y0`, visible marking/serial `B5Y000M33S205A`, four mounting holes with metal bushings, integrated 4-position connector with blue terminal inserts, and associated connector/harness wire colours observed as red/white, blue/black, blue/white, black/white from the wire-entry side in the project-shown orientation; exact Yamaha function, part number, source model/application, connector identity, terminal family, cavity numbering, pinout, protocol, project role, safety suitability, and compatibility Unverified | Acquired / on hand candidate | COMP-0010 owner-observed physical evidence, project-reported on-hand context, and Baboon invoice and recovered owner archive photographs | Unverified; not accepted; technical review required |
| [COMP-0011: Yamaha 1WS-82380-00-00 pressure-sensor candidate](COMP-0011-yamaha-1ws-82380-00-00-pressure-sensor-candidate.md) | `1WS-82380-00-00` project-supplied identifier; `1WS-82380` short form | Baboon stock `000001764526`, as recovered seller evidence | Not recorded | Separate loose pressure-sensor candidate; exact Yamaha application, MT-07 association, exact function, electrical characteristics, pressure range, transfer function, calibration, connector identity, and uaEFI compatibility Unverified | Acquired / on hand spare/reference/test candidate | Project discussion and COMP-0011 project-supplied identifier | Unverified; not accepted; technical review required |
| Existing donor O2 / lambda sensors, reported pair | Visible/project-observed markings reported as `2CR-10` and `270 0101722`; compact search form `2700101722` not separately established; candidate Yamaha identifier `2CR-8592A-20-00` project-supplied / Unverified | Baboon seller stocks `000001631593` and `000001631605` | Not recorded | Owner reports two purchased items and Denso association. Two seller-listed MT-10 lambda purchase lines are documented. Exact physical unit linkage, per-unit markings, maker, OEM application, sensor technology and controller/interface remain Unverified | Acquired / on hand candidate(s) | [Original report and recovered invoice/photo evidence](../research/evidence/RESEARCH-0007-engine-management-sensor-evidence.md#oxygen-sensing-and-wideband). September record originally reported one or more items without a verified count | Unverified; not accepted; technical review required |
| rusEFI uaEFI SUPER | Supplier SKU `SQ2035226`; order `#00012` | VERÉB ecu&more | 2026-08-25 | Delivered ECU physically on hand; observed board/revision marking consistent with Rev B / `mega-uaEFI 0.3`; optional IGBT positions `Q841`, `Q842`, `Q843`, `Q844`, `Q845`, and `Q846` observed unpopulated; exact hardware, schematic, BOM and build-option applicability remains Unverified | Delivered / physically on hand | Supplier/order provenance and historical marking and population observations. [Evidence companion](../research/evidence/RESEARCH-0007-delivered-unit-and-firmware-evidence.md). Exact ECU serial and original delivered-unit photos remain unverified | Unverified; not accepted; technical review required |
| Two front caliper repair kits | `BCF-214` | Motorradteilevertrieb Hamburg | 2026-07-15 | Contents and fitted applicability Unverified | Purchase Confirmed, installation owner-reported | BRK-EV-02 and BRK-EV-04 | Unverified; not accepted |
| Two EBC front pad sets | Purchased as `FA252HH` sintered HH | Motorradteilevertrieb Hamburg | 2026-07-15 | Fitted markings, compound and applicability Unverified | Purchase Confirmed, installation owner-reported | BRK-EV-02 and BRK-EV-04 | Unverified; not accepted |
| Original XJ900S passenger grab handles | Unknown | Owner-provided acquisition identification | Not recorded | Yamaha OEM/original XJ900S provenance owner-reported; exact part numbers and physical identity Unverified | Acquired / on hand | Owner-reported acquisition and provenance | Unverified; not accepted |
| Aftermarket mirrors | Unknown | Owner-provided purchase identification | Not recorded | Exact manufacturer, model, part number, specifications, and physical identity Unknown | Purchased / on hand | Owner-reported acquisition | Unverified; not accepted |
| T10/W5W instrument-cluster LED lamps | Unknown | Owner-provided installation and test evidence | Not recorded | Owner-observed installation in the XJ900S instrument cluster; retained package photograph reports `T10`, `W5W`, `194`, `COB LED`, `White`, `6000 K`, `10 pcs` as package markings only; exact manufacturer, model, part number, and electrical specifications Unknown | Installed and function-tested — 2026-09-28 | Owner-reported installation and successful functional test; retained package photograph | Not finally accepted; package claims Unverified; functional operation does not establish technical validation, regulatory compliance, or durability |
| XSTORM H4 LED headlight | Unknown | Owner-provided installation and test evidence | Not recorded | Owner-observed installation in the XJ900S; retained package photograph reports `XSTORM`, `H4 LED`, `100W`, `60000LM`, and `Canbus`; 100 W, 60000 lm, and Canbus are package/seller claims only, not independently verified technical specifications | Installed and function-tested — 2026-09-28 | Owner-reported installation and successful low-/high-beam functional test; retained package photograph | Not finally accepted; package/seller claims Unverified; see lighting evidence boundaries below |
| Mini LED turn indicators | Unknown | AliExpress | Not recorded | Four LED turn indicators installed, owner-observed; exact manufacturer, model, part number, and electrical specifications Unknown | Installed and function-tested — 2026-09-28 | Owner-reported installation and successful functional test: all four operate, with owner-observed normal flash rate; frequency not measured | Not finally accepted; see lighting evidence boundaries below |
| Ruiandsion rear brake/tail LED | Unknown | Owner-provided installation and test evidence | Not recorded | Owner-observed installation. The retained listing image reports `Ruiandsion`, `1157`, `12 V`, `BAY15D`, `2057 / 2357 / 7528`, `White`, `3014`, and `12 SMD` as listing claims only | Installed and tested 2026-09-28. Removed for testing 2026-10-03 and subsequently replaced | Tail/running light and brake light from both switches operated on 2026-09-28. The unwanted instrument illumination check failed. See [COMP-0012](COMP-0012-osram-7528dwp-rear-brake-tail-light.md#owner-reported-functional-tests) | Observed functional incompatibility in the current installation. Exact cause and listing claims Unverified. Review: Technical Review Required |
| [COMP-0012: OSRAM LEDriving SL rear brake/tail LED](COMP-0012-osram-7528dwp-rear-brake-tail-light.md) | `7528DWP` | Owner-reported procurement and installation | Not recorded | Owner identifies the installed bulb as OSRAM LEDriving SL P21/5W White. Manufacturer specifications are recorded in COMP-0012 | Purchased, received and installed. Installation reported 2026-12-13 | Owner-reported functional substitution PASS for the original unwanted instrument illumination symptom | Status: Proposal. Symptom elimination Confirmed. Functional compatibility: Partially validated. Full functional validation Pending. Final component acceptance: Not accepted. Review: Technical Review Required. See [road-use restriction and fallback](#osram-7528dwp-road-use-restriction-and-fallback). |
| Three-pin LED flasher relay | Unknown | AliExpress | Not recorded | Exact manufacturer and model Unknown; three electrical contacts reported; pinout and electrical specifications Unknown | Purchased, delivered, on hand | Owner-reported acquisition, delivery status, and physical description | Unverified; not accepted |

## YSS front-fork upgrade parts

- Supplier: Not recorded
- Purchase/order date: Not recorded
- Delivery state: Delivered / physically on hand — owner-reported / directly
  observed markings as listed below
- Delivery date: Not recorded
- Evidence basis: Owner-reported delivery/on-hand state and retained visible
  markings. These entries are acquisition and marking evidence only.

The markings below do not establish XJ900S compatibility, cap thread
compatibility, spring suitability, valve suitability, required damper-rod
modification, oil recommendation, oil level, preload, fork setup, or road
acceptance.

| Supplied / observed item | Supplied or observed identifier | Source | Purchase date | Physical identity | Status | Evidence | Acceptance state |
| --- | --- | --- | --- | --- | --- | --- | --- |
| YSS fork cap | Marking/model `FCM38-41-001-50`; marking `M38x1.0`; marking `tube 41 mm` | Not recorded | Not recorded | Owner-observed markings only; XJ900S cap-thread compatibility and installed geometry Unverified | Delivered / physically on hand | Owner-reported/on-hand state and observed markings | Unverified; not accepted; technical review required |
| YSS PD Fork Valve | Marking/model `PD335-D` | Not recorded | Not recorded | Owner-observed marking only; exact valve dimensions, intended fork architecture, setup data and XJ900S compatibility Unverified | Delivered / physically on hand | Owner-reported/on-hand state and observed marking | Unverified; not accepted; technical review required |
| YSS fork spring pair | Unknown | Not recorded | Not recorded | Delivered spring pair; exact part number, rate, free length, dimensions, application and suitability Unknown | Delivered / physically on hand | Owner-reported/on-hand state | Unverified; not accepted; technical review required |

See [RESEARCH-0010](../research/RESEARCH-0010-front-fork-upgrade-pre-installation-verification.md)
for the front-fork pre-installation evidence and modification gates. Recording
these parts here does not authorize installation or modification.

## Wemoto purchase and dispatch

- Supplier: Wemoto
- Purchase/order date: 2026-09-01
- Delivery state: Delivered / on hand — owner-reported
- Delivery date: Not recorded
- Evidence basis: Recovered purchase and dispatch messages (2026-09-01 and 2026-09-02), and the earlier owner-reported delivery of all seven items. See [BRK-EV-03](../research/evidence/RESEARCH-0008-front-brake-system-evidence.md#brk-ev-03--wemoto-order-and-dispatch).

The item numbers and descriptions below are supplied/order provenance, not verified physical identities, OEM specifications or manufacturer application claims. Brand names, material descriptions and the rear-pad "HH" designation are retained only as supplied in the order description. Quantity ordered does not establish delivered completeness.

| Supplied/order description | Supplied/order part number | Source | Purchase date | Physical identity | Status | Evidence | Acceptance state |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EBC sintered rear brake pads, HH | `AA5293`, dispatch `FA088HH`, catalogue `FA88HH` | Wemoto | 2026-09-01 | Unverified; supplied order description only | Purchase Confirmed, installation owner-reported | BRK-EV-03 and BRK-EV-04 | Unverified; not accepted |
| HEL rear hydraulic brake line | `SM-MVAA3733-BL-CA-61` | Wemoto | 2026-09-01 | Unverified; supplied order description only | Purchase Confirmed, installation owner-reported | BRK-EV-03 and BRK-EV-04 | Unverified; not accepted |
| Stainless double banjo bolt intended for the front master-cylinder / dual front brake-line arrangement | `PKAD5706` | Wemoto | 2026-09-01 | Unverified; supplied order description only | Purchase Confirmed, installation Unverified | BRK-EV-03 and earlier owner-reported delivery | Unverified; not accepted |
| TRK stainless rear brake piston and seal kit | `PKAG7185` | Wemoto | 2026-09-01 | Unverified; supplied order description only | Purchase Confirmed, installation owner-reported | BRK-EV-03 and BRK-EV-04 | Unverified; not accepted |
| HEL front hydraulic brake lines (order Race Set-Up, dispatch Standard Double Hydraulic Brake Line Multientry) | `SM-MVAB3633-BL-CA-61` | Wemoto | 2026-09-01 | Unverified; supplied order description only | Purchase Confirmed, installation owner-reported | BRK-EV-03 and BRK-EV-04 | Unverified; not accepted |
| Slinky Glide front-fork repair kit | `PKAA9870` | Wemoto | 2026-09-01 | Unverified; supplied order description only | Purchased, delivered / on hand; detailed inspection not recorded | BRK-EV-03 and earlier owner-reported delivery | Unverified; not accepted |
| Copper sealing washers for the front-fork damper retaining bolt; quantity ordered: 2 | `AB7343` | Wemoto | 2026-09-01 | Unverified; supplied order description only | Purchased, delivered / on hand; detailed inspection not recorded | BRK-EV-03 and earlier owner-reported delivery | Unverified; not accepted |

### Brake installation and refurbishment reported 2026-12-30

**Status: Confirmed — owner-reported work.**

- Front: Both R1 Blue Spot calipers, both acquired rebuild kits, the MT-07
  master cylinder, HEL hoses and EBC pads have been installed.
- Rear: The original XJ900S rear caliper was retained and refurbished using
  the purchased TRK `PKAG7185` kit, including new pistons and seals. The
  purchased HEL rear hose and EBC rear pads have been installed. The rear
  master cylinder has not been refurbished or modified.

Exact work dates, fitted markings, assembly condition, front hose topology
and use of `PKAD5706` remain Unverified. The owner report supplies no test
result. [BRK-EV-04](../research/evidence/RESEARCH-0008-front-brake-system-evidence.md#brk-ev-04--owner-installation-and-refurbishment-reports)

### Order evidence limitations

Delivery/on-hand status establishes owner-reported acquisition/delivery provenance only. It does not establish exact physical identity, completeness, condition, seller-description accuracy, manufacturer authenticity beyond the supplied description, Yamaha application, mechanical/physical fit, hydraulic, suspension, functional or electrical compatibility, service or safety suitability, successful installation, validation, completed technical review, component selection or final acceptance.

- The double banjo bolt's intended use does not establish fit with the MT-07 master cylinder, HEL hoses, Blue Spot calipers or XJ900S.
- The rear piston/seal kit is not established as applicable to the installed/original rear caliper. The rear pads' description and HH designation do not confirm compound or application beyond the supplied order provenance.
- The HEL line descriptions establish no hose dimensions, banjo angles, fitting specifications, homologation, routing suitability or installed compatibility.
- The fork kit and damper-bolt washers have no verified exact fork application, seal/washer dimensions or suitability. Material wording is only the supplied description; ordering under a vehicle selection does not establish compatibility with the 1997 XJ900S.
- These rear-brake items do not identify or resolve the separate front-caliper repair kits and EBC pads already recorded for COMP-0009.
- Recording the brake-related items closes no open requirement or validation gate in [RESEARCH-0008](../research/RESEARCH-0008-front-brake-system-integration.md) or [TEST-PLAN-0003](../testing/TEST-PLAN-0003-front-brake-system-validation.md).

**Review: Technical Review Required**

This label preserves the safety-review requirement; it records no completed technical review or permission to install or test the items.

## Inventory use and evidence boundary

The listed status records the reported acquisition, availability, installation,
or explicitly tested functional state. Successful functional operation confirms
only the tested functions. It does not independently verify seller/donor
identification, Yamaha application, part-number application, component
completeness, condition, connector identity, broader electrical or functional
compatibility, safety suitability, or final acceptance. Each of those matters
requires its own evidence and review.

### Lighting installation and functional-test evidence — 2026-09-28

**Status: Confirmed** — limited to the owner-reported installation and
functional observations from the 2026-09-28 configurations. These were
observational functional checks.

**Status: Unverified** — package/listing specifications. The retained package
photographs and product listing image document markings/claims only; they do
not establish confirmed manufacturer specifications. In particular, `10 pcs`
is a package marking, not an installed instrument-cluster lamp count.

- **Instrument-cluster LEDs:** Successful installed operation is recorded;
  electrical specifications are not inferred or independently verified from
  the package.
- **H4 LED headlight:** Successful low- and high-beam operation does not
  establish correct beam pattern, optical compatibility with the original
  reflector, glare performance, actual luminous flux, actual electrical
  power/current, thermal suitability, EMC performance, homologation / E-mark
  approval, regulatory or road-use compliance, or long-term reliability.
- **Mini LED turn indicators:** All four installed indicators operate.
  "Normal flash rate" is an owner-observed functional result, not a measured
  frequency. It does not establish exact flash frequency, luminous intensity,
  viewing angles, electrical current/power, homologation / E-mark approval,
  regulatory compliance, or long-term reliability.
- **Ruiandsion rear brake/tail LED** — The owner observed tail/running-light
  operation and brake-light activation by each brake switch. Braking with the
  lighting switch OFF illuminated the instruments. Current, power, luminous
  intensity, the brake/tail intensity ratio, internal polarity architecture,
  optical suitability, approval, regulatory compliance, and long-term
  reliability remain unverified. The dated substitution tests are recorded in
  [COMP-0012](COMP-0012-osram-7528dwp-rear-brake-tail-light.md#owner-reported-functional-tests).
  **Review: Technical Review Required** applies to the brake-light observations.

Installation and functional testing remain separate from technical validation,
regulatory compliance, durability evidence, and final acceptance. No final
acceptance is recorded for these lighting items. No additional electrical,
connector, relay pin-assignment, or load-range data is inferred from these
results.

### OSRAM 7528DWP road-use restriction and fallback

The manufacturer classifies 7528DWP as off-road only and states that it has no
ECE approval. Regulatory compliance for the intended installation is not
established. Successful symptom elimination does not override OSRAM's
restriction on use in exterior lighting on public roads. The conventional
P21/5W incandescent configuration tested on 2026-12-06 is the fallback pending
identification and validation of a compliant LED solution.
[COMP-0012 manufacturer specifications](COMP-0012-osram-7528dwp-rear-brake-tail-light.md#known-specifications)

## Required brake procurement

**Status: Confirmed** for the owner's procurement request.
**Review: Technical Review Required**

All four entries are required, not purchased or installed. Prefer used
genuine Yamaha where condition, suitability and total delivered cost justify
it. Fiche applications and dealer supersessions describe donor parts.
Confirm installed HEL mounting, guide diameter, retention, finish and
movement clearance before relying on either holder. Verify the actual rear
caliper and pad hardware before relying on either shim. Actual condition,
live stock, shipping and delivered cost are open for all four.

| Yamaha part | Qty | Required item | Catalogue and supersession evidence | Seller/availability lead |
| --- | --- | --- | --- | --- |
| `3EN-25875-20-00` | 1 | Brake hose holder | 2003 FZS600 fig. 34 position 23 and early YZF-R6. Dealer supersedes `3EN-25875-01-00`. [R6 fiche](https://www.revzilla.com/oem/yamaha/2001-yamaha-r6/front-master-cylinder?submodel=yzfr6nc) | Indexed used 2001 R6 bundle names this part. Inclusion and condition unverified. [Listing](https://www.ebay.com/itm/801031738259) |
| `2R8-25876-20-00` | 1 | Brake hose holder 2 | 2003 FZS600 fig. 34 position 24 and early YZF-R6. Dealer supersedes `2R8-25876-01-00`. [FZS600 catalogue](https://es.scribd.com/doc/11058616/FZS600-02-Parts-Catalog) · [R6 fiche](https://www.revzilla.com/oem/yamaha/2002-yamaha-r6/front-master-cylinder?submodel=yzfr6p) | Seller lists €11.40 before shipping. [Neubert](https://www.neubert-racing.com/article/104206) |
| `1FK-25827-01-00` | 1 | Rear caliper shim | XJ900S rear caliper position 12. Dealer supersedes `1FK-25827-00-00`. [Fiche](https://us.fowlersparts.co.uk/parts/6305874/xj900s-diversion-4kmd-2002-070-b/rear-brake-caliper) | Seller lists €15.40. [Neubert](https://www.neubert-racing.com/yamaha/2001/xj900diversionxj900s/hinterrad-bremssattel) |
| `1FK-25828-01-00` | 1 | Rear caliper shim | XJ900S rear caliper position 13. Dealer supersedes `1FK-25828-00-00`. [Fiche](https://us.fowlersparts.co.uk/parts/6305874/xj900s-diversion-4kmd-2002-070-b/rear-brake-caliper) | Seller lists €14.90. [Neubert](https://www.neubert-racing.com/yamaha/2001/xj900diversionxj900s/hinterrad-bremssattel) |

The adjacent-year XJ900S fiche lists holder 1 as `4KM-25875-20`.
The FZS600 and R6 references establish donor applications; compatibility
with the installed HEL lines remains Unverified.
[XJ900S fiche](https://www.recambios-motos.com/yamaha/pdf/XJ900S%20DIVERSION%201998.pdf#page=57)

## Change history

| Date | Change | Reason |
| --- | --- | --- |
| 2026-12-30 | Reconciled brake purchase and installation evidence, rear refurbishment scope and four required procurement items. | Preserve source conflicts and keep compatibility and acceptance open. |
| 2026-12-13 | Recorded the Ruiandsion removal and OSRAM LEDriving SL `7528DWP` purchase, receipt, installation and symptom-level PASS. Linked the component evaluation and substitution history. | Preserve the earlier Ruiandsion lamp and switch observations alongside the failed instrument illumination check. Record the OSRAM as a proposal with full validation pending. |
| 2026-09-28 | Updated instrument-cluster LEDs to installed/function-tested status; recorded H4 LED headlight installation and successful low/high-beam functional test; updated four mini LED turn indicators to installed/function-tested status with owner-observed normal flash rate; recorded LED tail/brake lamp installation, tail/running-light operation, and brake-light operation from both front and rear brake switches. | Preserve dated owner installation and functional-test evidence separately from package/listing specifications, which remain Unverified; functional testing does not establish photometric, regulatory, durability, or final acceptance. |
| 2026-09-17 | Added existing donor O2 / lambda sensor candidate inventory entry with reported `2CR-10`, `270 0101722`, search form `2700101722`, and project-supplied candidate `2CR-8592A-20-00` identifiers. | Preserve acquisition/observation evidence without accepting identity, Yamaha application, DENSO manufacturer identity, sensor technology, heater, pinout, signal type, uaEFI WBO compatibility, or final selection. |

## Navigation

[Component index](README.md) | [Documentation index](../INDEX.md)

# RESEARCH-0007 evidence — Engine-management sensors

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR HARNESS FABRICATION, POWERED TESTING OR ENGINE OPERATION.**

This companion reconciles donor specifications, physical and procurement
evidence, and proposed project resources as of 2026-12-30. The
[Stage 1 feasibility study](../RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md)
owns all allocations, pass criteria and release gates. Source descriptions
below retain applicability to their documented model, specimen or upstream
revision. No physical sensor interface has been accepted through this review.

## Pressure candidates

| Physical candidate | Recovered evidence | Limits and next evidence |
| --- | --- | --- |
| Separate loose pressure candidate, project ID `1WS-82380-00-00` | [COMP-0011](../../components/COMP-0011-yamaha-1ws-82380-00-00-pressure-sensor-candidate.md) preserves the supplied identification. Invoice and archived photo `IMG-E7A52492` corroborate Baboon stock `000001764526` sold as a 2023 MT-07 MAP sensor. The separately recovered MTT850D B1J8 fiche lists short form `1WS-82380-00` at intake fig. 9 item 10. | **Status: Unverified** for the purchased specimen's OEM identity or exact MT-07 application. Seller packaging, title and fiche establish distinct provenance claims. Obtain a positive part-to-specimen link and establish pressure port function, electrical characteristics, transfer function and installation constraints. |
| MT-10 throttle-body-associated candidate | [COMP-0005](../../components/COMP-0005-2022-mt10-throttle-body-assembly.md) records physical association from earlier project discussion. The separate MT-10 donor manual shows an intake pressure sensor, an atmospheric pressure sensor and corresponding diagnostics. The recovered MAP purchase line and loose candidate photo do not identify the assembly-associated sensor. | **Status: Unverified** for its markings, exact Yamaha part, whether it measures manifold pressure, port/hose routing and all electrical/calibration parameters. Capture the sensor in assembly context with labels, hose path, connector views and donor applicability. |

The MT-10 manual describes intake pressure circuit faults P0107/P0108 and
engine-off atmospheric plausibility for its own system. Its published
3.59–3.67 V at 101.3 kPa relates to the **atmospheric** sensor in that
manual. It supplies no calibration for either project candidate. Proposed
B26 MAP input, B16 5 V and B23 GNDA are ECU resources. The candidates' supply,
reference/return, output type and range, pressure units, absolute/gauge
behavior, response, ADC fit and rusEFI calibration are Unverified. Installation
work still needs vacuum-source choice, pulsation/leak/condensation and
environmental evidence, plus fault and plausibility behavior.

## Temperature sensing

| Function | Donor or project evidence | Proposed allocation and open interface |
| --- | --- | --- |
| Intake-air temperature | The invoice lists stock `000001631603` as a temperature sensor for the seller-described MT-10 RN781 B5Y application. Private archive photo `IMG-A60D3F32` shows the stock tag beside a sensor. The 2022 Yamaha MT-10 manual lists 5,400–6,600 Ω at 0 °C and 290–390 Ω at 80 °C for its IAT sensor, and P0112/P0113 circuit diagnostics. | A12/A26 is a proposed uaEFI IAT path. Exact part, stock-to-donor IAT linkage, connector/pins, full curve, ADC bias/pull-up matching, air placement, heat soak and bounded invalid-signal behavior remain Unverified. |
| Air-cooled engine temperature | [RESEARCH-0002](../RESEARCH-0002-level-1-io-and-trigger-requirements.md) records cylinder-head, oil or other validated temperature proxy paths. The 2022 MT-10 manual's coolant reference is 2,513–2,777 Ω at 20 °C and 210–221 Ω at 100 °C, with P0117/P0118 circuit faults. | A11/A25 is the proposed CLT-labelled analog path. Select and verify a representative air-cooled location, mechanical and thermal interface, bias/curve fit, lag, hot-restart behavior and fault response through later reviewed work. Donor coolant points are bounded donor data. |
| Supplemental oil temperature | [RESEARCH-0002](../RESEARCH-0002-level-1-io-and-trigger-requirements.md) AIN-009 records an optional path when oil temperature is not the selected engine proxy. No confirmed on-hand oil-temperature candidate was recovered. | Sender, location, sealing, clearance, supply, curve, range, connector, diagnostics and allocation remain open. The original XJ oil-level warning and donor MT-10 oil-pressure switch serve separate functions. |

## Oxygen sensing and wideband

The recovered invoice establishes two seller-listed oxygen-sensor purchase
lines. Photographs associate each seller tag with a pictured sensor, while
separate connector and marking close-ups lack a verified per-unit chain.

| Seller-stock evidence | What remains Unverified for the physical unit |
| --- | --- |
| `000001631593`, order line and package photo `IMG-E7077CCA` | Exact OEM part, current physical-unit linkage, per-unit markings, maker, sensor technology and controller compatibility. |
| `000001631605`, order line and package photo `IMG-FD10ED08` | Exact OEM part, current physical-unit linkage, per-unit markings, maker, sensor technology and controller compatibility. |

The seller describes both lines as MT-10 RN781 B5Y lambda sensors. The project's
reported pair, Denso association, `2CR-10`, `270 0101722` and possible
`2CR-8592A-20-00` are retained at their existing evidence level. The compact
`2700101722` is a search key. Keep the donor manual's separate O2 circuit
diagnostics and the unverified historic heated-narrowband interpretation
separate from physical identification. A four-position connector view cannot
establish whether a specimen is narrowband or wideband. Pin functions, heater
control, grounding, operating range and signal transfer remain open for both.

WBO1/WBO2 are upstream resources reserved in the feasibility record. Bosch
LSU 4.9 remains a discussed direction. An on-board or external wideband path
needs a confirmed sensor/controller pairing, exact hardware population,
reference and pump-cell requirements, calibration resistor and scaling,
heater supply/control and ground strategy, and verified fault outputs. Define
exhaust-bank assignment and leak/heat/condensation constraints, warm-up,
invalid/frozen input and loss response. Physical dual-bank behavior remains
unverified. [RESEARCH-0004](../RESEARCH-0004-rusefi-dual-bank-stft.md) is the
authority for the pinned rusEFI STFT software study and test boundary.

## Direct Level 1 fall sensing

**Status: Accepted** for independent Level 1 shutdown and deliberate reset or
restart after a valid event under [ADR-0002](../../decisions/ADR-0002-three-level-control-architecture.md)
and [SAF-008](../../requirements/system-requirements.md#saf-008).

**Status: Proposal** for a dedicated direct Level 1 fall sensor. Earlier
RESEARCH-0002/0003 and RESEARCH-0007 record the requirement and proposed
paths. No selected dedicated sensor or proven threshold was recovered.
Proposed A6/A27 belongs to the pinned static evaluation. HG-01 must confirm
the delivered A6/A15 implementation. HG-07 remains the authority for fall
verification. Candidate type and identity, connector/interface, mechanical
orientation, valid-event criteria and transient discrimination, disconnected,
short, stuck/frozen cases and safe restart behavior still need evidence.
Level 1 retains pump, injector, ignition and applicable throttle safe-state
authority with Level 2, CAN, host diagnostics or Level 3 absent.

[COMP-0010](../../components/COMP-0010-owner-observed-b5y-marked-module-candidate.md)
has the recovered module photo and seller evidence. The 2022 MT-10 manual
p. 9-235 relates donor P1600 lean-angle diagnosis to its IMU, with U0125
communication diagnosis referenced. The donor implementation establishes no
project module identification, CAN interface or accepted fall dependency.
Inertial sensing, derived lean and a validated fall-event safety function
require distinct evidence.

## ECU and connector boundaries

The [delivered-unit and firmware evidence](RESEARCH-0007-delivered-unit-and-firmware-evidence.md)
records the observed Rev B-type marking, limited build-population evidence,
static Rev C-linked sources and open physical match. The hardware pinout
study, historical TunerStudio signature, STFT revision and offline diagnostic
tool revision have distinct applicability. No installed firmware, INI or
calibration is inferred for this reconciliation.

Use the [connector template](../../templates/connector-identification-template.md)
for each candidate. Keep exact housing/mate, terminal family/type/size,
cavity numbering and viewing orientation, pinout, primary and secondary
locks, seals, removal tool and crimp/replacement data Unknown unless
supported by the applicable evidence. Evaluate mating, electrical and
functional behavior separately.

## Source and recovery register

The relevant Yamaha editions and invoice digest are in the
[source register](../../references/drive-source-files.md). Private Drive photo
names below identify retained originals. The filename's inferred function
carries no technical authority. These hashes are for the unmodified files
recovered on 2026-12-30.

| Local evidence locator in the private project archive | Scope | SHA-256 |
| --- | --- | --- |
| `IMG-E7A52492`, loose pressure candidate and package | Seller tag `000001764526` with pictured sensor | `91071224c670395730c2438e87edcf6d0eb50204e0dcb4c4954c2b8a1c0fcd4a` |
| `IMG-A60D3F32`, sensor and tag | Seller stock `000001631603`; Drive filename describes MAP while the invoice category is temperature sensor | `c39427abf84e05440e2417af307c5a619a830d9c8e3655c489dcc0e2f5e3ae15` |
| `IMG-E7077CCA`, lambda sensor and package | Seller stock photo for `000001631593` | `361f4c056ff6174c0d54758d73d3c564f416cd8126e7d2c55f33857ae3497659` |
| `IMG-FD10ED08`, lambda sensor and package | Seller stock photo for `000001631605` | `2d8b2acca59f0b0737af3427b424206eb552161292a86b6f9f600faafb085993` |
| `IMG-F7F78C2D`, connector close-up | Four-position connector view, physical stock/terminal mapping Unverified | `b6c5d540c44cad83f75cc83a0d40f51315de9bb28a91b0aa7ad842d144f4a4fd` |

Remaining recovery gaps include the assembly pressure sensor's positive
identity and context, verified temperature sensor calibration and part
cross-reference, a traceable marking and connector set per O2 unit, a
specific direct fall sensor, and applicable delivered-board and installation
evidence. The recovered archive photographs, receipts and manuals improve
provenance within their documented scope.

[Stage 1 feasibility](../RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md) · [Research index](../README.md)

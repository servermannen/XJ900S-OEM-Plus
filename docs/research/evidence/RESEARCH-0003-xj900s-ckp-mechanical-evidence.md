# RESEARCH-0003 evidence: XJ900S CKP mechanical studies

Document status: Draft

Review: Technical Review Required

This record supports the [trigger and synchronization strategy](../RESEARCH-0003-trigger-and-synchronization-strategy.md)
for the 1997 XJ900S project motorcycle. GitHub holds the project record.
The November 2026 work comprises owner-reported dimensions, three Fusion proxy
studies and a measurement plan. All applicable safety gates are OPEN. Physical
validation under the test plans has yet to be executed. This record grants no
fabrication, installation, powered testing or road-use authorization.

## Source records and Fusion baseline

### November study records and gaps

**Status: Confirmed** for the recovered artifacts and recorded study results.
On 2026-12-28 the Library handoff matched its recorded SHA-256, and all ten
manifest entries matched. The axial and B/C handoff reports, CSVs and F3Ds
also matched the retained November work products. The three historical F3D
exports matched the hashes in their respective verification records and passed
archive integrity checks. No Fusion model was opened during reconciliation.

The handoff's radial ZIP contains the feasibility note, DXF and study task.
The completed radial report and raw verification were recovered separately
from retained November 15 work products. The November 19 work products also
supply the axial save and verification records, geometry CSV, capture
inventory, protected-design checks, and B/C save, measurement, view and
preservation records. A separate radial CSV remains unavailable. The radial
case table and raw JSON preserve the reported case results.

The stable references below identify artifacts held in private project
evidence storage. Digests are SHA-256. The figures in this document describe
recorded CAD results or separately identified calculations. Keep the primary
files, including images and native archives, private.
[November project conversation and attachments](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

| Evidence reference | Retained artifact | SHA-256 |
| --- | --- | --- |
| CKP-HANDOFF | `XJ900S_CKP_Evidence_Handoff_20261129.zip` | `1fc60de38bcfa0b52a0a7588f17029ba92b45e85bee0c7caa02b5c0eaf2c8f89` |
| CKP-PHOTO | `IMG_5775.jpeg` | `1db1c9606570388c258f270669f78bd0ee1b43d1fe9e49b5ccb62b2091364be2` |
| CKP-RADIAL-PREP | `XJ900S_CKP_Fusion_Codex_underlag_2026-11-15.zip` | `b761f5e62e50fa6381d43220d27099194c2294a7830bfd93330f9f8216d90e80` |
| CKP-RADIAL-REPORT | `XJ900S_CKP_Fusion_Collision_Study_v01.md` | `6a5eb0fd0b944b4c8c7c514fbe39069c358529963a9b2f38630bf6abaf2b60b9` |
| CKP-RADIAL-READBACK | `Fusion_Study_Verification.json` | `05f20cc3af35651a101fd824a77459e3cf1a135836293fdfc81c3398fe8ba580` |
| CKP-RADIAL-F3D | `XJ900S_CKP_Bosch_Sensor_Clearance_Study_v01.f3d` | `dff71580038eba4cba44e90cf54fb9a5f012375b000622cc6b0e7d8d731b893c` |
| CKP-AXIAL-REPORT | `XJ900S_CKP_Axial_Window_Diameter_Study_v02_Report.md` | `bb5b7127b9d24f9d1e42618b53b1cdfe7be6931632cb412596a15e137d736e6a` |
| CKP-AXIAL-MATRIX | `Axial_Physical_Assessment_Matrix.csv` | `f825c81b492ade1b26b62b4219eab478b007276ce097651c792bd792ab4b2084` |
| CKP-AXIAL-SOURCE | `XJ900S_STRAT-03B_Axial_Study_v02.zip` | `21a264ed91d5d70201341e4100a5abd16f5d4a32712720787c403113918a74e4` |
| CKP-AXIAL-READBACK | `Fusion_Geometry_Comparison.csv` | `4b15440c4de28e51fcccfc14d6b7558ce668bdd6ea18e7a3dcfa0ea0973fc3d4` |
| CKP-AXIAL-VERIFY | `Completed_Study_Verification.json` | `7dce54021aa4d00fa960dabb297c1018f3300e01adf59a5609e05f69b7d5edb5` |
| CKP-AXIAL-F3D | `XJ900S_CKP_Axial_Window_Diameter_Study_v02.f3d` | `f500d70d0a78ca02b1badc3d486496de83db44f076155176f3096766c2ea4d4a` |
| CKP-BC-REPORT | `XJ900S_CKP_Axial_Window_Variants_BC_Comparison.md` | `1fe973b4870ed2e3b7fa4834240f0d952fd6b13cf1386019833c58cfd4513e2b` |
| CKP-BC-CSV | `Variant_BC_Comparison.csv` | `1801fb245e25f2697ec4eb5d58502b45ddf8587c6fdb9e8906f2bb6afbf19de6` |
| CKP-BC-READBACK | `Fusion_BC_Measurements.json` | `60c66b43bc2645f97d43bf0fc377f677482a5f42f071de3cc9b9ec463137df53` |
| CKP-BC-VERIFY | B/C `Verification_Summary.json` | `81d4067db272e03a68a7c3352fbcf0c12bf65f5da82e149db119a7c4bfd8b89c` |
| CKP-BC-F3D | `XJ900S_CKP_Axial_Window_Variants_BC_Study_v01.f3d` | `54766369376544e4defed93c81c729597f36798290ee04618ebc929faa2188ba` |
| CKP-ROTOR-PLAN | `XJ900S_4KM8167300_Measurement_Plan_and_Technical_Review.md` | `fed537c28e49c2aea5ced58038be0657fbf70f22fba6b2a9c433f0026d4a2ab5` |
| CKP-STEP-A | `XJ900S_OEM_Plus_CKP_Step_A_matprotokoll(1).pdf`, rev 01, 2026-12-14 | `8d348d3e760adef07c100395a0a0b0d20f23e4db14a6322b3b36d3789f434fee` |

### Historical Fusion save and discovery records

**Status: Confirmed** for the November save and export records. The
2026-11-29 read-only inventory listed all three in Recent and found both axial
studies in project search. No CKP study was open during those queries.

| Study | Fusion lineage | Historical saved version and evidence |
| --- | --- | --- |
| Radial Bosch clearance v01 | `urn:adsk.wipprod:dm.lineage:npzWVs_iRqO4PiBVBwaGbw` | v2. CKP-RADIAL-REPORT and CKP-RADIAL-READBACK record the save, export and historical archive reopen. |
| Axial diameter v02 | `urn:adsk.wipprod:dm.lineage:uLMx1OeGSxCHKQpYFqbxJQ` | v1. `Fusion_Saved_Study.json` and CKP-AXIAL-VERIFY record completed upload and the review archive. |
| Axial variants B/C v01 | `urn:adsk.wipprod:dm.lineage:cbhwsbIdTy-pkXUUewshjQ` | v1. `Fusion_BC_Saved.json`, CKP-BC-VERIFY and CKP-ROTOR-PLAN record the save, export and historical read-only property check. |

**Status: Unverified** for current saved cloud revisions and the radial
recovery state. The November 29 radial queries found a Recent entry only.
The [December MitCad evidence](RESEARCH-0003-ckp-mitcad-migration.md) tracks
separate export bytes and their own provenance.

## Owner-reported motorcycle measurements

**Status: Unverified** as independently checked dimensions. The owner-reported
measurements of the project motorcycle are dated 2026-11-14. The method,
uncertainty and datum registration were unavailable for review.

| Reported observation | Value |
| --- | --- |
| Original rotor outer diameter | 63 mm |
| Nominal housing opening diameter | 115 mm |
| Original pickup dimensions | Approximately 25 × 25 × 25 mm |
| Crank center to original pickup sensing face | 33.5–34 mm |
| Pickup radial depth | The entire 25 mm extends radially outward from its sensing face. |

**Status: Confirmed** for visible features in CKP-PHOTO. The photograph shows
the exposed rotor, central fastener, stationary plate, pickup body and
nearby fasteners. The visible `4KM-00` marking is on the stationary plate.
The photograph supports orientation and measurement planning. Dimensions,
actual air gap, hidden mounting and positive identification of the installed
rotor as Yamaha `4KM-81673-00` remain Unverified.

**Status: Unverified** for physical applicability. The following are derived
from nominal values.

| Derived quantity | Calculation and limit |
| --- | --- |
| Original rotor nominal radius | 63 ÷ 2 = 31.5 mm. |
| Original pickup nominal outer radius | (33.5–34) + 25 = 58.5–59 mm along the reported radial line. |
| Conditional original rotor-to-pickup gap | (33.5–34) − 31.5 = 2.0–2.5 mm if the stated OD describes the active target at the same axial station and radius reference. Actual gap and variation remain unmeasured in this evidence. |
| Ø110 candidate and Ø115 reference circle | Radii are 55 and 57.5 mm. The 2.5 mm difference is nominal circle arithmetic. |

The Ø115 opening describes a nominal opening only. The complete rotating
envelope and stationary case features, pickup plate, fasteners, cover
interior, gasket stack and usable axial depth require measurement. The owner
values supply no measured running clearances. [November project conversation](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

## Radial Bosch proxy study

**Status: Unverified** for sensor geometry, revision matching and physical fit.

The completed CAD study is reported under the parent Hall strategy STRAT-03.
It compared the Bosch Mini-HA-P (`F02U.V00.564-03`) and Mini-HA-P sealed
(`F02U.V03.778-01`) using historical or revision-unverified vendor proxy
geometry. Bosch's current listings corroborate both reported ordering
identifiers. Matching the historical proxy to dimensioned manufacturer data
for each exact sensor revision remains open. [November project conversation](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194) · [Bosch Mini-HA-P](https://www.bosch-motorsport.com/products/sensors/speed/speed-sensor-hall-effect-mini-ha-p/) · [Bosch Mini-HA-P sealed](https://www.bosch-motorsport.com/products/sensors/speed/speed-sensor-hall-effect-mini-ha-p-sealed/)

**Status: Confirmed** for the recorded CAD execution. CKP-RADIAL-REPORT and
CKP-RADIAL-READBACK record 24 proxy placements and 48 section sketches. The
historical archive reopen reproduced them. The modeled tip coordinates and
nominal OD gaps were checked in Fusion. The study did not import an exact
Bosch STEP or represent the motorcycle housing, cover or complete installation.

The 24 nominal combinations below are calculated from the reported study
inputs. Each cell gives the derived nominal sensing-face radius in mm for a
concentric wheel with the specified trial radial gap (`OD ÷ 2 + gap`). The
cells do not represent recorded CAD interference results or installed gaps.

| Sensor proxy | Wheel OD (mm) | 0.20 mm gap | 0.75 mm gap | 1.50 mm gap |
| --- | ---: | ---: | ---: | ---: |
| Mini-HA-P | 75 | 37.70 | 38.25 | 39.00 |
| Mini-HA-P | 80 | 40.20 | 40.75 | 41.50 |
| Mini-HA-P | 85 | 42.70 | 43.25 | 44.00 |
| Mini-HA-P | 90 | 45.20 | 45.75 | 46.50 |
| Mini-HA-P sealed | 75 | 37.70 | 38.25 | 39.00 |
| Mini-HA-P sealed | 80 | 40.20 | 40.75 | 41.50 |
| Mini-HA-P sealed | 85 | 42.70 | 43.25 | 44.00 |
| Mini-HA-P sealed | 90 | 45.20 | 45.75 | 46.50 |

Motorcycle interference validation remains incomplete for all 24 cases.
The installed sensor body, bracket, fasteners, cable exit and service
envelope remain unverified against the actual case and fitted cover.
Axial-window sensing capability is Unverified for both radial Bosch candidates.

## Axial-window proxy studies

**Status: Proposal** for STRAT-03B and all study dimensions.

The sensing axis is proposed to face the plate axially. The ferromagnetic
target has 36 nominal positions at 10° pitch. Joining two adjacent nominal
windows removes the intervening bridge, leaving 34 ordinary windows, one
elongated window and 35 ferromagnetic bridge regions. The earlier layout with
35 ordinary holes and one omitted hole is superseded as the proposed axial
magnetic target. This layout records the intended geometric 36-1 pattern.
The actual magnetic response to the bridges and elongated window remains
Unverified. The electrical edge count, order, polarity and spacing require
capture on a tested sensor and input path. The exact firmware and decoder
must then be shown to interpret that edge sequence as intended.

**Status: Confirmed** for the recorded proxy results. CKP-AXIAL-REPORT,
CKP-AXIAL-READBACK and CKP-AXIAL-VERIFY record six STEP proxy imports, each
one 2.5 mm solid, and 18 top, isometric and XZ section captures.
CKP-AXIAL-MATRIX supplies the modeled minima below in screening order.
Values retain the source precision.

| Candidate OD (mm) | Minimum planar proxy web (mm) | Minimum planar proxy rim (mm) |
| ---: | ---: | ---: |
| 110 | 2.539346906 | 2.653413254 |
| 105 | 2.316941407 | 2.674394429 |
| 100 | 2.094535908 | 2.695344435 |
| 95 | 1.87213041 | 2.71625801 |
| 90 | 1.649724911 | 2.737128634 |
| 85 | 1.427319412 | 2.757948133 |

**Status: Unverified** for installed fit, material, structural adequacy,
retention and sensing for every candidate. The views show proxy plates.
The physical case, cover, pickup plate and axial sensor assembly remain
unrepresented. The Ø110 proxy was the first review item. Diameter selection
remains open.

### Variants B and C

**Status: Proposal** for both variants. The B/C comparison uses an assumed
Ø110 mm OD and 2.5 mm thickness. Both have sector windows between R40 and
R52 mm, ordinary window centers from 20° to 350° at 10° pitch and an
elongated window centered at schematic 5°. The raw spans are 5° and 15°
respectively, with R0.75 mm corner rounds applied. B retains the solid inner
plate. C adds six symmetric inner reliefs spanning R25–R35 mm with a raw
48° span, centers at 30° plus multiples of 60° and R1 mm corner rounds.
These reach the assumed R25 central reserve with zero extra radial land.
Hub, pilot, locator, bore and retention are unmodeled. The 5° center
approximates merging the nominal windows at 0° and
10° in CAD. On the engine the proposed mechanical datum is the missing
nominal bridge position centered at 90.0° BTDC relative to true cylinder #1
compression TDC in normal rotation. The datum repeats each crankshaft
revolution and cannot independently identify the #1 compression phase.
Actual mounting clocking and viewing side remain Unverified. The electrical
transition, decoder synchronization event and firmware trigger offset each
require their own evidence. [B/C report and rotor interface plan](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

**Status: Confirmed** as modeled values cross-checked against CKP-BC-REPORT,
CKP-BC-CSV and CKP-BC-READBACK. Mass calculations use
uniform 7,850 kg/m³, the CAD comparison's generic steel density assumption.
The values apply to the bare plate proxies. Material selection, manufactured
geometry and assembly properties remain open.

| Modeled quantity | Variant B | Variant C |
| --- | ---: | ---: |
| Additional inner openings | 0 | 6 |
| Minimum trigger-window web (mm) | 3.552950 | 3.552950 |
| Minimum outer rim (mm) | 3.000000 | 3.000000 |
| Minimum inner-relief web (mm) | N/A | 5.420502 |
| Minimum inner-relief to trigger-window distance (mm) | N/A | 5.000000 |
| Volume (mm³) | 19,344.603913 | 15,587.489975 |
| Estimated mass (g) | 151.855141 | 122.361796 |
| Centroid X / Y / Z (mm) | −0.289663 / −0.025342 / 1.250000 | −0.359481 / −0.031451 / 1.250000 |
| Radial centroid offset from schematic crank axis (mm) | 0.290769 | 0.360855 |
| Full centroid distance from rear-face origin (mm) | 1.283373 | 1.301044 |
| Static first-moment magnitude about schematic crank axis (g·mm) | 44.154816 | 44.154816 |
| Centroid principal I1 / I2 / I3 (kg·cm²) | 1.048690389 / 1.028040156 / 2.075148720 | 0.912136473 / 0.891455294 / 1.802317164 |
| Origin Ixx / Iyy / Izz (kg·cm²) | 1.050907239 / 1.030697167 / 2.075277109 | 0.913892489 / 0.893682418 / 1.802476499 |
| Origin tensor Ixy / Iyz / Ixz (kg·cm²) | 0.001781790 / 0.000048104 / 0.000549835 | 0.001781790 / 0.000048104 / 0.000549835 |

The plate spans Z = 0–2.5 mm and the crank proxy axis is Z. Static first
moment is estimated mass times radial centroid offset. Origin Izz includes
the parallel-axis contribution. C reduces modeled mass by 29.493 g
(19.42%) and origin Izz by 13.15%. Its symmetric inner reliefs leave the
missing-bridge first moment uncompensated and increase the radial centroid
offset. The smallest modeled planar ligament in both variants is the outer
rim. The reported dimensions and mass properties apply only to the CAD
proxies. [B/C comparison report and CSV](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

**Status: Proposal** for B as the preferred evaluation baseline because it
preserves inner material and provides a simpler starting load path. C remains
an alternative. Its attachment-to-ring load path, stiffness, fatigue and
retention margins, and the possibility of a response to the inner reliefs
remain open. Both variants require measured interfaces, structural assessment
and balance evaluation of the complete retained assembly. [Rotor interface plan](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

## Original rotor interface measurement plan

**Status: Proposal**. Measurement execution: Not started.

### December 14 A0 source review and Step A status

**Status: Confirmed** for the contents of CKP-STEP-A, pages 1–6. The protocol
records a completed source review on 2026-12-14 and classifies A0 as partially
verified. Its access-release and reviewer fields are blank. The instrument,
photo log and measurement rows are blank. Step A execution is **Not started**.

| Protocol source | Recorded finding and applicability |
| --- | --- |
| S1, Yamaha XJ900S(G) service manual `4KM-28197-20`, pp. 3-19/3-20, 4-10 and 4-77 | The protocol found small timing-plate cover access described for the 1995 4KM1. The cited access steps do not specify an oil drain. The cited cover-fastener torque is a 1995 source value. Oil precautions and fastener specifications for the 1997 project motorcycle remain Unverified. |
| S2/S3, 1997 model and parts catalogues | The protocol identifies Swedish `4KM5` as a candidate and records cover `4KM-15416-00` and rotor `4KM-81673-00` listings. Actual submodel and installed-part continuity remain Unverified. |
| S4, Yamaha 1998 parts catalogue, figure 14 | The diagram lists the small cover separately and shows no separate gasket callout. The 1997 sealing method, gasket or sealant, gasket stack and oil handling remain Unverified. |
| S5, later Yamaha XJ900P supplement reference | Identifies XJ900S(J) supplement `4KM-AE3`. The original supplement was not reviewed for A0. |

Source locators recorded on page 6 include the
[1995 Yamaha manual copy](https://www.praxismerchel.de/Yamaha/manualxj900s.pdf#page=73),
[1997 Swedish model catalogue](https://www.cmsnl.com/yamaha-xj900s-1997-4km5-sweden-274km300e1_model38946/partslist/0011.html),
[1997 pickup and rotor catalogue](https://www.burdekinmotorcycles.com.au/partFinder/fiche/yamaha-motor-aus/1997/xj900s-xj900-diversion/pick-up-coil-governor),
[1998 parts catalogue](https://www.recambios-motos.com/yamaha/pdf/XJ900S%20DIVERSION%201998.pdf#page=25)
and [later supplement reference](https://www.scribd.com/document/910610386/XJ-900).

**Status: Unverified** for A0 release. Identify the exact motorcycle and
applicable Yamaha manual and supplement, and obtain a reviewed cover access,
isolation, sealing and reassembly method. Step A is proposed with the
original rotor, fastener and pickup undisturbed and the rotor stationary.

### Step A measurement references

CKP-STEP-A uses a view from the cover side with vehicle up at 12 o'clock
and viewer right at 3. Its provisional center C₀ is distinct from datum A.
Its fixed housing plane P and cover contact plane Q are distinct from rotor
seat Z. Cover observations are mapped back to the housing orientation using
the mounting references. A static cover distance requires registered
positions and a verified fitted P-to-Q separation, including the actual
sealing stack.

| Protocol rows | Planned evidence |
| --- | --- |
| M01–M07, page 2 | Accessible rotor OD, housing opening, bolt-head reference, pickup location and dimensions, and a static gap at the visible target if accessible. |
| M08–M17, page 3 | Eight clock positions and additional local obstacles at two accessible axial stations referenced to P. |
| M18–M25, page 4 | Heights of the rotor front, central fastener, pickup and pickup plate, plus local obstacles and any measurement-bridge offset. |
| M26–M30, page 5 | Cover depths, ribs and local obstacles relative to Q, plus seal condition and accessible raw thickness. |
| F01–F07 and closeout, page 6 | Setup and orientation photos, instrument and reference checks, three independently repositioned readings, uncertainty, inaccessible locations and restoration record. |

| Datum | Intended reference |
| --- | --- |
| A, rotational axis | Actual crank/pilot axis. Reconcile any provisional bolt-head center against the exposed interface later. |
| Z, axial | Actual rotor seat/contact plane once identifiable. The installed case reference and cover sealing plane must be registered separately. |
| T, angular | Locator/rotor-feature clocking relative to verified #1 compression TDC, normal rotation and the recorded viewing side. |

The later plan distinguishes fastener release while the rotor may remain
seated from full rotor removal. Those steps need separate authorization and
applicable Yamaha service information. Record both mating pilot/bore and seat
profiles, locator type and clocking, bolt/washer geometry, thread engagement,
actual bearing and clamping footprint, spacers and the hidden axial stack.
Use measured interface and joint-load evidence to establish the required
central material reserve. Runout, endfloat and fitted cover clearance require
independent evidence. Evaluate static first moment and dynamic/couple balance
separately for the complete retained assembly at its actual clocking. Structural
assessment requires traceable material, geometry, retention, load and speed
evidence. The plan provides no accepted tolerances or balance criteria.
[Rotor interface plan](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

## Open validation gates

**Status: Unverified** for all implementation conclusions below.

| Area | Evidence still required |
| --- | --- |
| Physical fit | Register the actual case, cover, gasket, fasteners, pickup location and mounting envelope. Check the complete rotating sweep and service access with a reviewed motion and tolerance budget. |
| Structural adequacy | Verify the hub, pilot, clamp and retained load path, material, runout, service loads and speed requirements. Review retention, stiffness, fatigue and complete-assembly static and dynamic balance. |
| Magnetic sensing | Confirm revision-specific active axis, sensing footprint and response to ordinary bridges and the elongated window at the intended sampling radius, gap and operating conditions. For C, investigate unintended response to inner reliefs. |
| Electrical compatibility | Match the exact sensor output/supply and delivered ECU revision, input protection, pull-up, grounding and conditioning. Any Hall input reassignment remains unverified. |
| Decoder and timing | Correlate physical features and true #1 TDC with raw and logical edges, exact firmware configuration, decoder synchronization and trigger offset. Demonstrate timing accuracy and defined loss-of-sync/fault behavior under the existing reviewed test gates. |

[TEST-PLAN-0001](../../testing/TEST-PLAN-0001-original-pickup-characterization.md)
governs original-pickup characterization. Step A supplies potential static
evidence, with formal recording and review still required.
[TEST-PLAN-0002](../../testing/TEST-PLAN-0002-trigger-decoder-and-timing-validation.md)
governs decoder/timing validation and its output-disable and execution
preconditions. The Stage 1 working proposal remains original CKP on D10/D11
through the MAX9924 VR path, with semi-sequential injection and wasted spark
using crank-only synchronization. HG-04 is OPEN. Stage 1 validation proceeds
independently of the future Hall and replacement-wheel studies. Cam checks
apply to future cam-equipped operation. [RESEARCH-0007 trigger allocation](../RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md#12-trigger-allocation)

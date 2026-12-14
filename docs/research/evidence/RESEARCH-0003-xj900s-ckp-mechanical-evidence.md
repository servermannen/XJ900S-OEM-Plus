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

**Status: Confirmed** for the availability and contents of the inspected records.

The 2026-11-19 `XJ900S_CKP_Axial_Window_Variants_BC_Comparison.md`, its
`Variant_BC_Comparison.csv`, and the complete
`XJ900S_4KM8167300_Measurement_Plan_and_Technical_Review.md` of the same date
were read in full from the project conversation attachments. The B/C Fusion
archive was available and left unopened in Fusion. The B/C report includes
native geometry and property readback and a historical before/after
preservation summary. Its
standalone saved metadata, measurements, view evidence, screenshots,
verification summary, protected-design inventories/comparison, and Git
verification record were unavailable. [November project conversation and attachments](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

### Read-only Fusion inventory on 2026-11-29

**Status: Confirmed** for the entries returned by LappiToppi's Fusion MCP
document queries. Recent listed all three names and lineage IDs in
`Default Project / XJ900S CKP Studies`. Project search returned both axial
studies. The same open-document inventory was returned before and after the
queries, and it contained no CKP study tabs.

| Fusion document | Lineage ID | Live result | Last reported saved version |
| --- | --- | --- | --- |
| `XJ900S_CKP_Bosch_Sensor_Clearance_Study_v01` | `urn:adsk.wipprod:dm.lineage:npzWVs_iRqO4PiBVBwaGbw` | Recent entry only. The exact-name search in Default Project and the shorter search across projects returned zero results. The current saved-file and recovery states are unresolved. | v2 |
| `XJ900S_CKP_Axial_Window_Diameter_Study_v02` | `urn:adsk.wipprod:dm.lineage:uLMx1OeGSxCHKQpYFqbxJQ` | Project search and Recent returned the same lineage. | v1 |
| `XJ900S_CKP_Axial_Window_Variants_BC_Study_v01` | `urn:adsk.wipprod:dm.lineage:cbhwsbIdTy-pkXUUewshjQ` | Project search and Recent returned the same lineage, which matches the B/C report and rotor plan. | v1 |

**Status: Unverified** for current saved versions, geometry, body properties
and Bosch recovery state. The enabled Fusion read tool can capture the active
view. Its document queries supplied names and lineage IDs. The enabled queries
could neither activate the closed studies nor retrieve their revision numbers,
dimensions or mass properties. The versions in the table are historical.

### November study records and gaps

The November B/C report records matching before/after inventory fingerprints
for the Bosch `(~recovered)` tab, the axial diameter study and `Throttlebody
adapters`. The rotor plan records a historical B/C read-only inspection that
matched the report's two solids, masses and centroids.

**Status: Unverified** for radial and diameter details available only from
historical summaries. The complete `XJ900S_CKP_Fusion_Collision_Study_v01.md`,
radial CSV and raw verification records remain unavailable. The complete
`XJ900S_CKP_Axial_Window_Diameter_Study_v02_Report.md`,
`Axial_Physical_Assessment_Matrix.csv` and its verification records also remain
unavailable. The current inventory does not resolve these gaps.
[November project conversation and attachments](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

The B/C report and CSV have the historical attachment provenance described
above. The missing standalone records and current native revision remain open
provenance items. As primary evidence is recovered and reviewed, retain the
available original reports, CSV exports and verification records in the
repository with their source, date, associated Fusion lineage and revision
where known, and review status. Keep unavailable records marked as such.
Keep derived calculations and transcriptions identified separately from
original measurements and study exports.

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

`IMG_5775.jpeg` is the referenced photograph for the owner observations.
The image was unavailable for review. The project records `4KM-81673-00`
as a Yamaha rotor reference. The installed part's identity and its concealed
mounting dimensions remain Unverified. [November project conversation and rotor interface plan](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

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

The completed diameter study is reported to have compared six axial-window
plate proxies. Evaluate them in this order: Ø110, Ø105, Ø100, Ø95, Ø90 and
Ø85 mm. The B/C report refers to the earlier Ø110 proxy with rectangular
windows and an assumed 2.5 mm thickness. The geometry at each study diameter
and proxy results could not be independently checked without the original
report and matrix. The evaluation order sets the sequence for packaging
review. Installed fit remains Unverified for all six diameters. [November project conversation and B/C report](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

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

**Status: Confirmed** as modeled properties transcribed from the comparison
report and checked against its CSV where recorded. Mass calculations use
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

**Next action is Step A with the original rotor installed and its original
clamp undisturbed.** Under a separately reviewed static access and measurement
method, record the as-found orientation, visible markings, rotor front face,
bolt and visible washer, pickup plate and nearby fasteners and bosses. Start
with radial obstacle observations at 12, 3, 6 and 9 o'clock and retain the axial
station and viewing side for each observation. Record accessible rotor face,
bolt head and pickup plate heights against an identified fixed case reference.
Register the cover's internal ribs and recesses to its sealing plane. Record
gasket condition, setup photographs, viewing orientation, instruments,
raw values and uncertainty. Establish the as-found envelope before disturbing
the clamp. [Rotor interface plan and owner's Step A direction](https://chatgpt.com/c/6ac40132-4360-83ed-9fd1-f8e1c53f1194)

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

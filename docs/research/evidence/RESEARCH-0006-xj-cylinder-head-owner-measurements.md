# RESEARCH-0006 evidence: XJ cylinder-head owner measurements and hybrid-intake exploration

**Document status: Draft**

**Status: Unverified**

**Review: Technical Review Required**

## Source and evidence boundary

Object: owner-reported XJ900S (1997, 4KM) cylinder head. Source: project conversation “Insuggsdesign TPU och aluminium”, particularly owner reports dated 2026-11-14 and the subsequent MT-10 coupling discussion. Original measurement images, tool identity, calibration, repeatability protocol, exact datum, object identification and uncertainty have not been independently reviewed. A later working Page dated 2026-11-29 consolidated the evidence and generated additional engineering proposals; these are not new physical measurements. Retain the source conversation and archive original evidence in the established Google Drive source folder when available; add exact source links or photo identifiers once located. No tolerance is inferred from displayed precision. See [RESEARCH-0006](../RESEARCH-0006-intake-and-throttle-body-interface.md), [MT-10 direct evidence](RESEARCH-0006-mt10-throttle-body-direct-measurements.md) and [COMP-0005](../../components/COMP-0005-2022-mt10-throttle-body-assembly.md).

## Owner-reported physical readings (mm)

| Feature | Earlier | Latest | Evidence boundary |
| --- | ---: | ---: | --- |
| P1–P2 centre distance | 72.48 | — | Earlier direct reading; verify |
| P2–P3 centre distance | 102.00 | — | Earlier direct reading; unresolved discrepancy |
| P3–P4 centre distance | 72.48 | — | Earlier direct reading; verify |
| G1 inner edge gap P1–P2 | 39.77 | — | Owner report |
| G2 inner edge gap P2–P3 | 72.20 | 72.40 | Repeat on 2026-11-14 |
| G3 inner edge gap P3–P4 | 39.40 | — | Owner report |
| Outer edge span P2–P3 | 138.08 | 138.03 | Repeat on 2026-11-14 |
| P1–P3 and P2–P4 inner wall gaps | 144.50 | — | Edge-to-edge, not centre spacing; datum unresolved |
| Port opening height | 41.09 | — | Owner sketch orientation; verify per port |
| Port opening width | 33.18 | — | Owner sketch orientation; verify per port |
| Diagonal mounting-hole centre distance | 61.45 | — | Hole identity, coordinates and datum unresolved |
| Nearest mounting-hole centre distance | 58.20 | — | Reported near P2–P3; verify identities and coordinates |

The original XJ intake-joint carburetor-side ID 39.80 mm, OD 53.19 mm and aluminium-section ID 33.80 mm are **owner-reported photographic readings**, as already recorded in RESEARCH-0006, not direct physical measurements established on XJ900S-01. The 33.80 mm bore is not the measured head port profile. A historical photogrammetric report dated 2026-10-16 estimated 76.3 / 108.7 / 76.3 mm; retain as an unverified historical estimate, not the current geometry basis. Original report and images still need source-location verification.

## Derived centre distances and discrepancies (mm)

Let G be the inner edge gap and O the outside span measured along the same centreline. For profiles with centres midway between the measured opposing edges, C = (G + O)/2. Where O is missing, C = G + (w1 + w2)/2, with each width measured along that axis. Using 33.18 mm for both adjacent widths is a **conditional assumption**; verify individual profiles and collinearity.

| Pair | Calculation | Derived C | Direct reported C | Derived minus direct |
| --- | --- | ---: | ---: | ---: |
| P1–P2 | 39.77 + 33.18 | 72.95 | 72.48 | +0.47 |
| P2–P3 earlier | (72.20 + 138.08)/2 | 105.140 | 102.00 | +3.140 |
| P2–P3 latest | (72.40 + 138.03)/2 | 105.215 | 102.00 | +3.215 |
| P3–P4 | 39.40 + 33.18 | 72.58 | 72.48 | +0.10 |

The repeat changed G2 by +0.20 mm and O by −0.05 mm, hence derived C by +0.075 mm. This is observed repeat difference, not uncertainty or absolute accuracy. Retain 102.00 mm in history; do not average it into the edge-derived estimate. Use 105.2 mm only as a rounded, provisional CAD exploration parameter. Reconcile all direct and derived values at a common datum before release.

## Conditional array geometry

Assume collinear centres, common P2/P3 midpoint and X positive towards P4; confirm physical orientation with marked photos and an X/Y/Z coordinate system referenced to the sealing face. The donor spacing is 84.00 mm each (existing direct evidence).

| Pair | XJ derived | MT-10 | XJ minus MT-10 |
| --- | ---: | ---: | ---: |
| 1–2 | 72.95 | 84.00 | −11.05 |
| 2–3 | 105.215 | 84.00 | +21.215 |
| 3–4 | 72.58 | 84.00 | −11.42 |
| Total 1–4 | 250.745 | 252.00 | −1.255 |

| Port | MT-10 X | XJ X | XJ minus MT-10 |
| --- | ---: | ---: | ---: |
| P1 | −126.0000 | −125.5575 | +0.4425 |
| P2 | −42.0000 | −52.6075 | −10.6075 |
| P3 | +42.0000 | +52.6075 | +10.6075 |
| P4 | +126.0000 | +125.1875 | −0.8125 |

These are mathematical coordinates, not physical measurements. Under the assumed geometry a concentric four-runner transition cannot align all ports; lateral transitions are needed. Real Y positions, axes, angles, axial length, seal planes and any rotation remain unresolved.

## Hybrid-intake evaluation (repository Proposal C; conversation “Concept B”)

**Status: Proposal**

The owner preferred evaluating a separate adapter spigot with nominal OD 52.00 mm and opening ID 42.80 mm, connected to the MT-10 by a replaceable elastomer coupling. The adapter must receive and retain the throttle-body assembly through a defined mating interface, not merely reproduce the bore opening. This preference is not an accepted production design. The existing CAD opening (42.80 mm, approximate outer rim 48.80 mm) has no verified cylindrical engagement, insertion stop, clamp area or retention. Compare the documented 2022 MT-10 OEM joint design (manual evidence already recorded in RESEARCH-0006) with this hybrid option; keep donor-joint Proposal B distinct.

Nominal radial wall for an ungrooved concentric 52.00/42.80 mm section = (52.00 − 42.80)/2 = 4.60 mm. If an equivalent 0.95 mm radial groove were proposed in that same section, remaining nominal wall would be 3.65 mm; neither the groove nor residual wall is approved. No axial-locking function is assigned to the groove. Design independent positive retention, clamp engagement, sealing and stops based on verified geometry and technical review.

Existing donor evidence: OD 52.00 mm, ID 42.80 mm, straight length 10.50 mm, groove start 4.50 mm from end face (corrected from 3.00 mm), width 3.00 mm, depth 0.95 mm. Conditional axial lands: 4.50 mm from end face to groove, then 3.00 mm beyond groove (10.50 − 4.50 − 3.00); verify physical tip/root orientation and usable clamp zones. Check any CAD groove-position discrepancy against the corrected measurement; do not confuse width with start position. The approximate 32 mm bearing reference and 8/7/11 mm P2/P3/P4 packaging observations already exist in MT-10 evidence and are not complete design constraints.

## Proposed Fusion parameters (not applied or released)

| Parameter | Working value (mm) | Evidence boundary |
| --- | ---: | --- |
| TB_Port_Pitch | 84.0 | Existing donor direct reading |
| XJ_Pitch_12 | 72.95 | Conditional calculated |
| XJ_Pitch_23 | 105.2 | Rounded from 105.215, provisional |
| XJ_Pitch_34 | 72.58 | Conditional calculated |
| TB_Spigot_OD | 52.0 | Donor direct reading; nominal adapter proposal |
| TB_Bore_ID | 42.8 | Donor direct reading |
| TB_Engagement_Length | 10.5 | Donor straight length, NOT validated usable engagement or adapter requirement |
| XJ_Original_Alu_Bore | 33.8 | Photographic reading, unverified |
| Adapter_Length / Port_Y / Port_Angle | TBD | Unresolved |

Existing Fusion exploration (revolved donor profile, four bodies, keep-outs, construction mid-plane 126 mm, circles and P2 loft 42.8→33.8 mm) is recorded in donor evidence. Preserve the earlier version; check the 126 mm datum and real head profiles before changing the model. No update to Fusion is asserted here.

## Material candidates and limitations

**Status: Proposal**

| Use | Candidate | Qualification boundary |
| --- | --- | --- |
| Rigid unpowered fit prototype | PETG or another dimensionally stable print | Geometry only |
| Flexible unpowered fit prototype | TPU, e.g. 95A | Hardness is not a chemical specification or qualification |
| Rigid adapter | CNC-machined EN AW-6082-T6 or 6061-T6 | Alloy, section, tolerances and structural/thermal suitability not selected |
| Replaceable coupling | OEM intake joint or qualified elastomer | Require fuel vapour/liquid exposure including E5/E10 as applicable, oil mist, temperature, vacuum, ageing, fatigue and retention evidence |
| Seals | OEM-like or media-qualified material | Verify sealing geometry, compression and temperature |

Generic FDM TPU is for unpowered trials only: formulation, layer adhesion, porosity, permeation, creep, clamping relaxation, vacuum collapse, pull-off, and heat cycling require qualification. Aluminium rigidity does not remove the need for vibration/thermal isolation, verified load paths and retention; do not rely solely on friction for safe retention. No material, manufacturing specification or operating limit is approved. Preserve injector targeting, airflow, serviceability and requirements in the parent research.

## Staged measurement and validation checklist (proposal)

### A — Measurements

- [x] Record donor dimensions and groove correction in existing donor evidence.
- [x] Repeat central XJ edge-gap readings (2026-11-14); datum and raw-image verification still open.
- [ ] Mark port numbering, axes and sealing datum on photos; retain original records.
- [ ] Measure individual X/Y port centres and profiles, preferably CMM or reproducible alternative; repeat from both directions.
- [ ] Verify height/width orientation and widths per port; measure inner/outer edges of all adjacent pairs, reconcile 102.00 mm central discrepancy and 144.50 mm non-adjacent edge gaps.
- [ ] Measure all fastener X/Y coordinates, identities, diameters, threads/depth, head/tool access; measure sealing face, width, radii, angles and original joint length.
- [ ] Verify donor spigot/groove, clamp lands, actual available engagement and assembled keep-outs; inspect OEM joint/part identity.
- [ ] Map frame, engine, tank, fuel rail, injectors, wiring, hoses and airbox envelopes.

Gate A: raw readings, dates, identified tools, photos, datums, repeated results and uncertainty documented; no release based on provisional numbers.

### B — CAD

- [ ] Preserve prior Fusion model and parameter history; define X/Y/Z, port numbering and assembly orientation.
- [ ] Explore 105.2 mm centre pitch and other conditional values only in a working version; update from Gate A before releasing geometry.
- [ ] Model real head profiles, fastener/seal geometry and four smooth lofts; assess thickness, inter-port clearance, area transitions, effective length and injector targeting.
- [ ] Model hybrid spigot, insertion, stops, clamps and independent retention; compare OEM joints.
- [ ] Verify throttle/servo, injector and tool clearance, assembly sequence, tolerance stack and thermal motion.
- [ ] Prepare reviewable drawings and functional tolerances; review against ADR-0004.

Gate B: documented geometry, clearance, retention and sealing review before final machining; technical review required.

### C — Unpowered prototype

- [ ] Produce a flange/centre template and rigid fit trial; produce flexible TPU sample with recorded material batch, print orientation and process settings.
- [ ] Measure prototype shrinkage, distortion and repeatability; verify assembly without forcing geometry with a flexible coupling.
- [ ] Select candidate alloy/elastomer for reviewed samples based on datasheets, process and validation requirements; prepare manufacturing/test documentation.

Gate C: documented unpowered fit only; generic printed parts not approved for engine operation.

### D — Functional validation planning

- [ ] Verify sealing-face seating, port matching, absence of flow intrusions, engagement, independent retention, clamp and fastener access, and no ingestible loose parts.
- [ ] Verify installed throttle motion and mechanical/electrical clearance under approved safety procedures; no powered test without applicable technical review.
- [ ] Define acceptance criteria and perform reviewed material compatibility, heat cycling, leak/vacuum, pull-off, vibration and structural tests with appropriate equipment; no improvised pressure tests.
- [ ] Verify mounted tank, fuel-rail/line/airbox envelope and assembly support; document service procedures, verified torque specification, inspection interval and replacement parts.
- [ ] Plan stationary engine testing only after mechanical, fuel and EFI safety review and approved tests; no road use before full validation.

Gate D: documented acceptance of fit, sealing, retention and material/structural suitability before operational testing. All open deviations retained and dispositioned. Prototype feasibility is distinct from final acceptance.

Next priority: common-datum port and fastener X/Y positions relative to the head sealing face. No accepted final geometry or architecture.

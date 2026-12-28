# RESEARCH-0006 evidence: Intake CAD history and recovery

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR MANUFACTURE OR ENGINE OPERATION**

This record covers the 1997 XJ900S project and the on-hand owner-reported
2022 MT-10 throttle-body candidate. See the [intake interface research](../RESEARCH-0006-intake-and-throttle-body-interface.md)
and [component record](../../components/COMP-0005-2022-mt10-throttle-body-assembly.md)
for physical evidence and identification limits. The exact Yamaha part number
of the purchased assembly remains unverified.

## Measurements, derivation and CAD inputs

| Evidence class | Finding | Information status and scope |
| --- | --- | --- |
| Direct physical measurement | The original on-hand MT-10 bank was recorded at 84.0 mm centre to centre for 1–2, 2–3 and 3–4. | Status: Confirmed for the owner-performed readings on this candidate. Tool, detailed method, calibration and uncertainty are incomplete. See the [MT-10 measurement record](RESEARCH-0006-mt10-throttle-body-direct-measurements.md). |
| Derived geometry | The repeated XJ P2–P3 inner edge gap (72.40 mm) and outer span (138.03 mm) give (72.40 + 138.03) / 2 = 105.215 mm if the edges share a centreline and centres lie midway between opposing edges. | Status: Confirmed for the conditional arithmetic. Status: Unverified as a physical centre distance. The earlier direct report of 102.00 mm differs by 3.215 mm. Resolve the discrepancy with common-datum port coordinates and retained raw evidence. See the [XJ measurement record](RESEARCH-0006-xj-cylinder-head-owner-measurements.md). |
| CAD working parameters | On the recovered model, the XJ-side P1–P2 / P2–P3 / P3–P4 working pitch is 72.80 / 105.215 / 72.80 mm. Both outer pitches use one input. The MT-10-side working pitch is 84.00 mm. | Status: Confirmed for the checkpoint's sketch and parameter readback. The pitch layout is provisional in the model's design frame. Physical acceptance tolerances are unset. |

**Status: Confirmed.** The 19 November correction report records a saved
change from v15's 72.48 / 102.00 / 72.48 mm to v16's shared outer-pitch
layout of 72.80 / 105.215 / 72.80 mm. The Fusion P2/P3 midpoint stayed at
Y = 126.00 mm. The 40 mm axial working datum is on a different axis.

**Status: Confirmed.** The v16 correction report, frozen v18 parameter
export and recovered MitCad readback distinguish the legacy CAD reference
parameters `XJ_Port_Pitch_12/23/34` at 90 / 104 / 90 mm from the working
`XJ_Head_Pitch_12/23/34_Provisional` layout. The legacy values are retained
for the original reference chain. Neither set establishes physical geometry
or manufacturing dimensions.

## Concept history and owner directions

| Date or sequence | Evidence and scope | Information status |
| --- | --- | --- |
| 2026-11-19, comparison using saved Fusion v15 | Concept B, repository Proposal C, used a custom runner spigot with replaceable elastomer couplings. Concept D, repository Proposal B, used a custom XJ transition and original MT-10 joints. The comparison proposed measuring both distinct OEM joints first and kept B as the fallback. It identified a possible donor-side sealing and retention benefit for D, with extra mounting and sealing constraints at the custom transition. | Status: Proposal for the historical recommendation. Physical fit and an overall safety or reliability ranking remained unverified. |
| 2026-11-19, Fusion v16 | The working head pitch was corrected and saved. The comparison's individual provisional values of 72.95 / 105.215 / 72.58 mm remain in the measurement history. | Status: Confirmed for the recorded CAD change. |
| 2026-11-27, Concept D preliminary Fusion study | The unsaved study component on saved v16 used two double-port joint proxies and two paired transitions. One nominal section recorded a 2 mm proxy web clash and sampled ligaments below 0.4 mm. Increasing the assumed seated stack from 15 to 20 mm at a 29.5 mm projected separation caused P2 and P3 wall and bore loft failures. | Status: Confirmed for the reported CAD observations. Status: Proposal for the concept. Proxy dimensions and joint pair assignments remained unverified. |
| 2026-12-22 post-migration review | Concept D and its separate STEP-derived geometry reference were archived and excluded from continued CAD development or incorporation. The private archive retains the source and migration evidence. | Status: Accepted for the archive disposition. |
| Intake recovery direction, reaffirmed 2026-12-27 | The owner directed the study back to the earlier XJ-like runners and directed that the throttle-body pair spacings 1–2 and 3–4 be preserved. | Status: Accepted as a CAD study direction. |
| Throttle-body bank arrangement | Separating the bank into two pairs remains a possible option. Separation feasibility, linkage and actuation, fuel delivery, mounting and serviceability remain unresolved. | Status: Proposal. |
| P3 experiment disposition, reaffirmed 2026-12-27 | Retain the recovered Shell construction and reject the P3 dual-loft alternative. | Status: Accepted for the retained CAD checkpoint. |

The comparison records Yamaha intake joints `2CR-13635-00-00` and
`2CR-13636-00-00` and clamp `90450-60004-00` for the donor application.
The preliminary study used joint numbers as proxy labels. Physical pair
assignment and compatibility with the purchased assembly remain **Status: Unverified**.
[2022 MT10NB B5Y2 parts fiche](https://www.partzilla.com/catalog/yamaha/motorcycle/2022/mt10-mt10nb-b5y2/intake) ·
[Neubert donor parts catalogue](https://www.neubert-racing.com/yamaha/2022/mt10mtn1000/einlass/)

The owner directions govern the retained study and checkpoint. Final intake
architecture, physical fit and operating approval remain open. Both November
reports and the archived Concept D models are historical evidence.

## Fusion reference and export identity

**Status: Accepted.** On 10 December 2026 the owner selected saved Fusion
version 18 of *Throttlebody adapters* as the reference for migration.

**Status: Confirmed for the frozen December 10 package.** The Windows
restoration and export report and manifest-listed `source-version.json`
identify the saved v18 source. All five listed files matched
`fusion-throttlebody-v18-frozen/SHA256SUMS`, and the separately retained
backup has the same manifest and passes the same check. The export report
records an F3D reopen with 48 user parameters, 88 timeline entries and
10 solids, and a STEP re-import with 10 solids. The saved source was opened
by revision and closed without saving. The report states that the frozen
package was kept separate from MitCad and the Linux handoff. Its v18
identification applies to the checksum-bound frozen files.

**Status: Unverified for the December migration inputs.** The December 10
Linux evidence index and Windows handoff do not connect the later transferred
files to saved v18. The 21–22 December intake inventory and
`SOURCE-SHA256SUMS` match all 12 recovered XJ900S source files. The transferred
STEP header is dated 21 December 2026. Both transferred intake files differ
in SHA-256 from the frozen files. Their saved Fusion revision remains
unverified. The migration and recovery comparisons below use the transferred
file identities.

| File and evidence set | SHA-256 |
| --- | --- |
| `Throttlebody-adapters-v18.f3d`, 10 December frozen v18 | `1f991f1a98ac6ace0f26081738c2b004dffa5f5190aaaf6d896a98323e88d972` |
| `Throttlebody-adapters-v18.step`, 10 December frozen v18 | `dabafdd49ee4331e1a3da5f281132ce30cf576f2ae381667bd1cf4003ebd9323` |
| `Throttlebody adapters.f3d`, 21–22 December transfer | `4f09c0ce74e217906350252bd95c833d8ee534ef407c649d2f3518906b762fe9` |
| `Throttlebody adapters.step`, 21–22 December transfer | `1ee0ebf54a7c6a8875e9bd86d46c35206f914e1ee3eadf33e0a121ddbb6b07d9` |

## CAD verification chronology

| Milestone | Observed CAD result |
| --- | --- |
| 2026-12-21 to 2026-12-22, MitCad 0.78.0 migration | **Status: Confirmed.** The four XJ900S designs regenerated 309 active features: 203 for Concept D, 86 for the intake adapter, 6 for CKP Diameter v02 and 14 for CKP Variants BC v01. The unrelated Cardo/LS2 design regenerated 33, making 342 across five designs. The intake import retained seven stored-body fallbacks, four Shells and three passage cuts. The separate `throttle.3mf` was supplemental mesh evidence. |
| 2026-12-22, MitCad 0.91.0 targeted recovery | **Status: Confirmed.** The intake re-import regenerated 86 active features and reduced seven fallbacks to four, all Shells. The subsequent P4 native Shell trial produced a valid Shell-stage solid, but the original post-join passage cut failed. The complete native runner set was still blocked at this milestone. |
| 2026-12-25, P4 passage recovery | **Status: Confirmed.** In the isolated P4 trial, running the original passage loft cut on its flange before the join restored nominal regeneration. Shell behaviour under changed inputs remained open. |
| 2026-12-25, four-runner recovery | **Status: Confirmed.** The nominal checkpoint reopened in MitCad 0.91.0 and force-regenerated 86 active features. The timeline retained one suppressed legacy test. Each runner uses a native outward Shell, passage loft cut on its flange, then join. The saved model retained all 226 original expressions and values and added two clock-angle bindings. There were zero static feature fallbacks. Independent OCCT 7.8.1 B-rep and STEP audits recorded four separate valid runner solids with zero mutual interference and ten valid assembly solids including interface and clearance references. |
| 2026-12-25, retained Shell edit trials | **Status: Confirmed.** 8 of 29 single-input trials regenerated four independently valid runner solids. Offset closure and invalid shapes blocked the other 21. P3 Shell F62 failed most often. Some centre links moved as intended even when downstream Shells failed. The limited sample does not establish a usable parameter range. |
| 2026-12-26, P3 dual-loft experiment | **Status: Confirmed.** In a separate model the P3 feature chain completed all 29 trials, and 16 of 29 full-model trials produced four valid runners. At a matched interior point, the experimental wall was 1.402 mm versus approximately 3.000 mm in both the retained Shell and STEP. Exterior shape and flange-junction geometry also changed. The 16-of-29 result applies to the rejected experiment. The recovered checkpoint remained byte-identical. |

**Status: Unverified.** Exact Fusion geometry equivalence remains open.
The largest sampled bidirectional separation across P1–P4 ranged from
0.005442 to 0.007813 mm against the STEP and from 0.044194 to 0.065207 mm
against the Fusion archive geometry. The two Fusion representations already
differ. The recovered solids have an additional face at each passage-to-flange
junction. These are CAD comparison results in millimetres. An approved
reference and acceptance tolerances have yet to be established. The bounded
December 27 review identified no later model or verification result that
supersedes the retained Shell checkpoint.

## Source inventory

Private originals remain in restricted storage. Dates identify the reported
milestone or named package. SHA-256 identifies the bytes read during
reconciliation. The private packages retain the ordered feature readbacks,
independent geometry audits, parameter trials and checksums.

| Evidence | Date and scope | SHA-256 |
| --- | --- | --- |
| `XJ900S-MT10-Concept-B-vs-D-engineering-evaluation.md` | 2026-11-19, v15 comparison | `916bcec248cd6af94616d118ce0b64363a0b082971343a5e6212fbb4216d369c` |
| `XJ900S-Fusion-port-layout-correction-72p80-2026-11-19.md` | 2026-11-19, v15 to v16 correction | `d3ee99a66bf0b0ef06481d5831ab6526496658a6a9c55b05a5d9f1e76b3168d1` |
| `Concept-D-preliminary-study.md` | 2026-11-27, unsaved study on v16 | `e728fa526024c22c00006b7065265b139232e471b6e9b24cd98f2f08d0df6384` |
| Windows restoration and export report | 2026-12-10, saved v18 export and re-import checks | `6b0a8d20739206a27c1b67fa8c399740df9110e58b8715299bada99d7d3da2c1` |
| `fusion-throttlebody-v18-frozen/SHA256SUMS` | 2026-12-10, five frozen export artifacts | `efa96d9237a7ddd4633427e7d2f9aa5b3b44447c89e09bfa48acbea1257efaa9` |
| `source-version.json` | 2026-12-10, manifest-listed saved v18 metadata | `4d4e12be1cd5920159fde898ad3540a178c5de86117f73b1a07ca9c73387bc9f` |
| Fusion host handoff note | 2026-12-10, handoff note | `2e0bc6cdd597a345bf3cd2d1cb56282d1674d6f77642d28679197b716bb9ae76` |
| `evidence-index.json` | 2026-12-10, synthetic verification evidence index | `cc3d55c67c2c14edae91af3ef4d71168dab617ebc3dd62654434466cf19dcb1d` |
| `windows-handoff.json` | 2026-12-10, synthetic package metadata | `598d00c4d53d9dacfba3c79003f891f4fab5e162d553b807850282f066d5f99e` |
| `MIGRATION-REPORT.md` | 2026-12-21–22, XJ900S | `8eec9a39b433209e6ba53a7c2ca8392b733a573c3f6669f3201da9594eb92117` |
| `MIGRATION-REPORT.md` | 2026-12-21–22, separate Cardo/LS2 package | `c87dd5a76ac503a7340135d0bcaaad95de0e3860c78f622966efb4d609a9f704` |
| `RECOVERY-REPORT.md` | 2026-12-22, 0.91.0 re-import | `ccb306f2f7b089c36f6e07b5b86cc65f2c9ca671311be36a27cf0bf832c63a93` |
| `RESTORATION-REPORT.md` | 2026-12-22 restoration package, P4 blocker | `6a59a4e9ee48719341d9d1678a17e008ccf93d2b82862f803cef758cc0169381` |
| `P4-PASSAGE-REPORT.md` | 2026-12-25, P4 cut order | `ed5e14676d109493ee205e79c4f0beb4f8e197b20a157627aca349c11f0536af` |
| `FOUR-RUNNER-RECOVERY.md` | 2026-12-25, nominal and edit results | `c2417d82297385c97f0fd4a147c9b8e62691c9f8994ec1bb38c2686bcd9d040e` |
| `Throttlebody adapters - native four runners.mitcad` | 2026-12-25, retained Shell checkpoint | `b6b2e777c9afc5d6122cf4305f65eec61d2851cc3cba64b4c854174504818c4f` |
| `P3-LOFT-EVALUATION.md` | 2026-12-26, dual-loft experiment | `6e6bc40a24b088b8f37959265105a523d3ce238eb797628d13f12c06d047534d` |
| `Throttlebody adapters - P3 dual loft experiment.mitcad` | 2026-12-26, rejected experimental copy | `aeeb23cdaa7e7c47c578e49bcf8befbb167e8151fc30e258037c0e2a08823ca3` |

The Concept D `ARCHIVE.md` records the owner-directed disposition on
22 December 2026 (SHA-256
`da7dc0fc00f8d41273c19a1cd006544462fb59568969ffe86c6342bf6c941941`). `MIGRATED-SHA256SUMS` identifies the archived native files.
`MIGRATED-SHA256SUMS-at-migration` preserves their original migration entries.

## Open engineering questions

**Status: Unverified.** Outstanding evidence includes common-datum XJ port
centres, profiles, axes and fastener coordinates, the physical identification
of the donor candidate, bank separation feasibility, engagement and retention,
sealing, injector targeting, packaging, airflow and service access. The native
Shell requires successful verification across a defined parameter range before
editability can be relied on. Physical fit and manufacturing suitability need
their own reviewed evidence. This draft carries no approval for fabrication,
powered testing, DBW integration, engine operation or road use.

[RESEARCH-0006](../RESEARCH-0006-intake-and-throttle-body-interface.md) ·
[RESEARCH-0014](../RESEARCH-0014-mitcad-pilot.md) ·
[Documentation index](../../INDEX.md)

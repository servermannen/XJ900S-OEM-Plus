# RESEARCH-0003 evidence: December CKP MitCad migration

Document status: Draft

Review: Technical Review Required

NOT FOR FABRICATION, POWERED TESTING OR ENGINE OPERATION.

This companion records the 2026-12-21 to 2026-12-22 MitCad 0.78.0 migration
of two CKP proxy studies. The preserved import, reopen, disposable-copy
rebuild and geometry records describe historical execution. This
reconciliation checked the retained evidence and file identity without
reopening or regenerating the models. Both imports remain **PARTIAL**.

## Source and native artifact provenance

**Status: Confirmed** for byte identity against the retained transfer and
native manifests. All 12 transfer originals and their read-only copies
matched the source manifest. All six entries in the native manifest matched.
The separate November Fusion archives match their own verification hashes
and differ byte-for-byte from both December F3D inputs.
[November provenance](RESEARCH-0003-xj900s-ckp-mechanical-evidence.md#historical-fusion-save-and-discovery-records)

**Status: Unverified** for the exact Fusion cloud revisions and their linkage
to the December F3D, STEP and 3MF exports. The STEP headers
are dated 2026-12-21. The transfer label `fusion-v18` and study-name suffixes
supply no revision-specific export evidence for these two designs.
[MitCad pilot chronology](../RESEARCH-0014-mitcad-pilot.md#2122-december-migration-and-targeted-recovery)

These references identify files in the private December migration evidence
bundle. Digests are SHA-256. Keep native CAD, transfers and detailed logs in
private storage.

| Evidence reference | Retained artifact | SHA-256 |
| --- | --- | --- |
| CKP-MIG-REPORT | `MIGRATION-REPORT.md` | `8eec9a39b433209e6ba53a7c2ca8392b733a573c3f6669f3201da9594eb92117` |
| CKP-MIG-SOURCE | `SOURCE-SHA256SUMS` | `cb5841696ef41a4124ed01d98e530432e493219266f92df223a8eb4d94834aa6` |
| CKP-MIG-NATIVE | `MIGRATED-SHA256SUMS` | `0d33408915f35b7f28f6c230504db0b72ee1f4b2b21194c8c2934a7beaaa5507` |
| CKP-MIG-D-F3D | Diameter study v02 transfer F3D | `2ac675f385789644c97bd168fbac230d1e15bf1973abc398e99ca616a4f511eb` |
| CKP-MIG-D-STEP | Diameter study v02 transfer STEP | `a7327092b8807d29364afb67100d3a76c12da00782064982e15523e1e2a82b67` |
| CKP-MIG-D-MODEL | Diameter study v02 retained MitCad model | `c4cce584b12e86b31f73db3f64d401c0d2de2eba782cf55cbce43038693fcc34` |
| CKP-MIG-BC-F3D | Variants B/C study v01 transfer F3D | `76cb599ddd2fbb167bbb8d528ed51650b3585b0faf6bec068996a33f5486e3c2` |
| CKP-MIG-BC-STEP | Variants B/C study v01 transfer STEP | `ed07fef16903c063356ee14b5144d277af75facae54ebab6f57dce04186019aa` |
| CKP-MIG-BC-3MF | Variants B/C study v01 transfer 3MF | `d1beaedccc58ee0dea23c11d38efb9cad05830bcd785435fc7b1e104ffecadb7` |
| CKP-MIG-BC-MODEL | Variants B/C study v01 retained MitCad model | `01a19ffed3e71c2c6aeb5b596939e4a24742be2279c063ddb993ad1abe4ce2b6` |

## Model-specific verification records

**Status: Confirmed** for the retained record bytes. The local filenames below
identify records within each model's private evidence set. The source STEP
audits are in the bundle's source-reference set.

| Evidence reference | Retained record | SHA-256 |
| --- | --- | --- |
| CKP-MIG-D-IMPORT | `fusion-import-report.json` | `073d352c75fa94b3363cdccf78866e9340af75b46d98aa073b949ec7ecbfc38e` |
| CKP-MIG-D-REOPEN | `reopened-state.json` | `e08d14d2f08aac24c5217ae553b7a479e7d4be5df67d64938ea9e20149d6cc6c` |
| CKP-MIG-D-REBUILD | `verification-summary.json` | `a62571d6bc5b3074e8d11c8d68328be7fa033ae9f70692599d4b1ab57f4aa5c6` |
| CKP-MIG-D-BREP | `all-brep-audit.json` | `2de5b7552079e41f07713de07e75973531cf6dc0c72fb184fea78aa25fe57e52` |
| CKP-MIG-D-STEP-SOURCE | `XJ900S_CKP_Axial_Window_Diameter_Study_v02.step-audit.json` | `ea3db08cd95d2b613bc1ba207d385b3e603dd6017be50ab326b44ce102c3d23c` |
| CKP-MIG-D-STEP-VISIBLE | `visible-step-audit.json` | `e72c1d1317464d882bd569214a484d6dd889ae2406ee3a30a5548cf14c332ba6` |
| CKP-MIG-D-STEP-SURFACES | `critical-surface-comparison.json` | `308894fa61c6901312c03f4945c923d6acc1b7f11e7e68ddb4c89d0479b636ca` |
| CKP-MIG-D-STEP-SAMPLED | `compare-source-step.stdout` | `4c78d772e5ba08324b7a9d1bba331ba96c49ea074c42445c1dfcd688496a8974` |
| CKP-MIG-BC-IMPORT | `fusion-import-report.json` | `cc5ebe488c082d029cd2c1cc3bc925c5e1adcbfa1ff08bffa8048610687e7cb4` |
| CKP-MIG-BC-REOPEN | `reopened-state.json` | `c6514e6b146824660980d1051f6ec6affed53a5c7a84c8f299002c9f9dbeacfe` |
| CKP-MIG-BC-REBUILD | `verification-summary.json` | `48fbc94bf52db43ed7593e59ad9097da1f44906c489681d26549abaef43bd2ae` |
| CKP-MIG-BC-BREP | `all-brep-audit.json` | `cf243087ac30f2c3f823ea38f6a25a65d64c3e115f0649b16014c97bf12109df` |
| CKP-MIG-BC-STEP-SOURCE | `XJ900S_CKP_Axial_Window_Variants_BC_Study_v01.step-audit.json` | `49c81be5a1c5bf68a4e118374a274864efcc9400504fd8f162ef0e9190669daf` |
| CKP-MIG-BC-STEP-VISIBLE | `visible-step-audit.json` | `c03a79a5329b9c0a021c01bfffa3191808e9ab38f049e3e2eb52f69cf04c1cc3` |
| CKP-MIG-BC-STEP-SURFACES | `critical-surface-comparison.json` | `2cad3dfc16ece6d723c23b6394d7f5010244693d9705126c8b50110f29c96f49` |
| CKP-MIG-BC-STEP-SAMPLED | `compare-source-step.stdout` | `ddbca39237e50b08aab2c20a7cbf92d3893b78b7f23552ff1beeaeaf11ba54e2` |

## Import disposition and dependency preservation

**Status: Confirmed** for the recorded imported models and rebuilds.
CKP-MIG-D-REBUILD and CKP-MIG-BC-REBUILD support the active feature counts
and recorded state comparisons. CKP-MIG-D-IMPORT and CKP-MIG-BC-IMPORT
record replay and dependency disposition. CKP-MIG-D-REOPEN and
CKP-MIG-BC-REOPEN retain the corresponding reopened model state.

| Study and disposition | Reopen and active rebuild | Source history and dependency evidence |
| --- | --- | --- |
| Diameter v02, PARTIAL | Reopened. A disposable copy regenerated 6/6 active features with zero failures and identical recorded state. | The importer decoded zero source timeline items and zero parameters. It reported no history replay. The six native base features retain the visible D110 and five hidden STEP-proxy bodies as stored geometry. Editable Fusion construction history was not established. |
| Variants B/C v01, PARTIAL | Reopened. A disposable copy regenerated 14/14 active features with zero failures and identical recorded state. | The importer recorded ten parameters, 12 parametric timeline items and two skipped occurrence-placement items. It inserted a stored-body base before the C inner-relief cut. Twelve linked curves in the B section sketch and 20 in the C section sketch became fixed references. The retained B and C bodies are distinct. Propagation across the stored base and original linked references remains Unverified. |

## Geometry verification scope

**Status: Confirmed** for the historical OCCT 7.8.1 B-rep audit, the
visible source STEP comparisons and the importer stored-geometry comparisons.
CKP-MIG-D-BREP and CKP-MIG-BC-BREP cover all native solids. The hidden-body
stored-geometry comparisons are recorded under the body results in CKP-MIG-D-IMPORT
and CKP-MIG-BC-IMPORT. For each model, the STEP-SOURCE and STEP-VISIBLE
records establish the comparison scope and solid properties. STEP-SURFACES
and STEP-SAMPLED record the respective analytic cylinder and sampled
deviation results for visible D110 and B.

| Study | Native B-rep and hidden-body evidence | Visible-body source STEP comparison |
| --- | --- | --- |
| Diameter v02 | Six valid solids with modeled widths of 110, 105, 100, 95, 90 and 85 mm and 2.5 mm thickness. Source F3D stored-body checks matched volumes and bounds for all six, including the five hidden bodies. | D110 only. One solid on each side, volume 19,308.122218 mm³ at reported precision, maximum bounding coordinate deviation about 0.0000001 mm, zero unmatched source analytic cylinders. Recorded sampled maximum deviation about 2.56 × 10⁻¹⁴ mm. |
| Variants B/C v01 | Two valid solids. Source F3D stored-body checks matched volumes and positions for B and hidden C. | B only, also the body represented by the supplementary source 3MF. One STEP solid on each side, volume 19,344.603913 mm³ at reported precision, zero reported bounding coordinate deviation and zero unmatched source analytic cylinders. Recorded sampled maximum deviation about 7.32 × 10⁻¹⁴ mm. |

The checks establish CAD fidelity for the compared properties and bodies.
Complete model equivalence, associative edit behavior and exact Fusion
revision provenance remain Unverified. Both studies remain proxies.
Physical fit, structure, retention, balance, magnetic and electrical
sensing, and decoder validation remain subject to the
[open CKP gates](RESEARCH-0003-xj900s-ckp-mechanical-evidence.md#open-validation-gates).

# RESEARCH-0007 evidence — Delivered unit and historical firmware

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR HARNESS RELEASE, POWERED TESTING OR ENGINE OPERATION.**

This companion supports [RESEARCH-0007](../RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md).
All seven hardware gates remain **OPEN**. Physical hardware acceptance,
harness release, and first-start release remain closed. Engine-critical
control and shutdown remain independent of optional systems under
[ADR-0002](../../decisions/ADR-0002-three-level-control-architecture.md).

## Delivered-unit observations

**Status: Confirmed** for the reported acquisition and physical observations
recorded in the [September 17 reconciliation](https://github.com/servermannen/XJ900S-OEM-Plus/commit/af1ef73).
The purchased Super uaEFI is on hand. The visible marking was reported as
consistent with `mega-uaEFI 0.3` / Rev B. Positions `Q841` through `Q846`
were reported unpopulated. Those observations support continued evaluation
of the upstream logic-output option.

**Status: Unverified** for the exact serial, PCB variant, complete population,
and applicable schematic, BOM, connector and build options. The original
order file and delivered-unit label, PCB and population photos were not
located in the reviewed local records. The population observation leaves
output voltage, current, polarity, default state, fault protection and
coil compatibility open. The [Rev B schematic PDF](https://github.com/rusefi/rusefi_documentation/blob/a7c3e7116502c70f1a69faae09e204c34fe04b3c/Hardware-files/Hellen/super-uaefi-b-schematic.pdf)
was retrieved and hashed. The original Rev C PDF remains unlocated. Its
pinned extraction describes a 28-page drawing dated 2026-04-29. HG-01
requires matching the delivered build and verifying the A6 and A15 paths.

## September 14 TunerStudio incident

**Status: Confirmed** for the events and comparison recorded in historical
command output and excerpts of `TunerStudioAppDebug.txt`.

1. TunerStudio MS Lite 3.3.01 detected
   `rusEFI master.2026.04.09.super-uaefi.3109453375`. It failed on line 149
   of cached `rusEFImaster.2026.04.09.super_uaefi.3109453375.ini`, at
   `maxAcClt` with `bitStringValue(unitsLabels, useMetricOnInterface)`.
   The error was `Invalid bitConstantName: unitsLabels not found`.
2. The retained byte-comparison output reports a 57,344-byte cache file,
   exactly the prefix of the 716,814-byte
   [full definition for that signature](https://rusefi.com/online/ini/rusefi/master/2026/04/09/super-uaefi/3109453375.ini).
   The truncated file ended mid-definition on line 683. In the complete
   definition, `[PcVariables]` and `unitsLabels` were at lines 4013 and
   4079. The original cache bytes were not independently recovered during
   reconciliation. The cause of the incomplete download is **Unverified**.
3. The historical session recorded removal of the truncated host cache
   and a restart of TunerStudio. The later log records successful parsing
   of the replacement signature INI and `mainController.ini` at about
   20:57–20:58 in the log's time. This was the observed host-side resolution
   of the parser error.
4. The log records controller page 1 being read and pages 2 and 3 being
   skipped after matching CRCs. It records `Set Write Blocks on = true`.
   No flash, burn, or calibration write is established by the retained
   evidence. An enforced read-only environment or technical write
   prevention was not demonstrated.

**Status: Unverified** for a complete calibration export, file identity
after the incident, present tooling or calibration suitability, and the
current installed firmware, INI, and calibration. Standalone copies of the
debug log, truncated and replacement INIs, project INI, calibration pages
or MSQ, and the historical firmware bundle were not located.

## Identity and revision boundaries

| Identity | Evidence and applicable scope |
| --- | --- |
| Observed ECU signature | `rusEFI master.2026.04.09.super-uaefi.3109453375`, returned during the September 14 historical inspection. |
| Reported bundle provenance | The September 17 record identifies `development` and target `super-uaefi`. No retained bundle manifest or bundle bytes link this report to the responding ECU image. |
| Static allocation | [rusEFI `bcf8b7e166f6a05ede58e9e1763407d15e2d4333`](https://github.com/rusefi/rusefi/commit/bcf8b7e166f6a05ede58e9e1763407d15e2d4333) and [public hardware documentation `a7c3e7116502c70f1a69faae09e204c34fe04b3c`](https://github.com/rusefi/rusefi_documentation/commit/a7c3e7116502c70f1a69faae09e204c34fe04b3c) underpin the August 26 static study. |
| September INI comparator | [Generated INI at `1d27c807c121f3e574606a27353dc1b042fd6643`](https://github.com/rusefi/rusefi/blob/1d27c807c121f3e574606a27353dc1b042fd6643/firmware/tunerstudio/generated/rusefi_super-uaefi.ini) carried `rusEFI master.2026.09.12.super-uaefi.1108754993`. Its role was limited to comparing definitions. |
| STFT software verification | [RESEARCH-0004](../RESEARCH-0004-rusefi-dual-bank-stft.md) applies to `942110a93c0cb8b3ca6caf77a0b56fba9c3065c2` and the retained test patch. |
| MCP host verification | [RESEARCH-0015 Phase A evidence](RESEARCH-0015-rusefi-mcp-phase-a-evidence.md) applies to host-tool pin `3215f07cd2583534560def496418101ebbfd536b` in the offline and simulated scope. Phase B0 remains a proposal and its tests are Not run. |
| Current installed baseline | **Status: Unverified** for ECU firmware, matching INI, and calibration. A separately authorized verification would need to record each with its provenance. |

## Artifact register

The rollout digests identify private archive files in the September Codex
migration backup. Their contents include historical command output and
log excerpts. Local paths, user data, and raw logs stay in the evidence
store. Upstream source digests apply to the pinned file contents retrieved
for the audit. UAEFI-SRC-001 through -008 resolve through
[RESEARCH-0007 §4](../RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md#4-evidence-baseline-and-pinned-revisions).

| Artifact or evidence ID | Provenance | SHA-256 |
| --- | --- | --- |
| August 26 rollout `01a03e26-f8fd-72c1-9715-b4a48f0a5711` | Historical static study source cache and readouts | `3776be5dd5fcd1fdde0e8651d271afc840218dd55617993a39ab50a3f0c9c3f4` |
| September 14 rollout `01a0a13b-c24d-7ce3-ab3c-55771e230c6a` | Historical TunerStudio investigation and logged readback | `10ff0cd69d66f76d464686f6702454ffcdfa9e472000cf6f8c491557a944846c` |
| September 14 rollout `01a0a13d-5e3c-7050-8aa3-5612ad516d62` | Historical companion session | `6a7298975402e425cf2e64d48d8756251f59d789ae69388082b73d71136b7ca6` |
| Truncated signature INI | Historical hash reported by the Windows inspection, original bytes unavailable in this review | `62cde345d763a2e5598593957661f9621dcbfcfc1f65b92fe4c2a85a937b9021` |
| Rev B `super-uaefi-b-schematic.pdf` | Pinned public drawing, 4,116,809 bytes | `fa516337b684442789616c303ecffafcc088f3e904b8333656e7c9de6a55b61e` |
| UAEFI-SRC-001, `60pin.yaml` | Pinned upstream | `dba3e91913dd61d8b5de3cf847e01b4f4eed3b247655811ae87ae54202e569df` |
| UAEFI-SRC-002, `C-34pins-4k.yaml` | Pinned upstream | `4e47c1f6c2962e31620cd381445fcd60b5371ae7d44dad4764e80eea12415802` |
| UAEFI-SRC-003, `26pin_4k.yaml` | Pinned upstream | `1ba8e7729552ec68bce77784f5431490bf4dfae4168fdd6997648d1fa61e90c1` |
| UAEFI-SRC-004, `generated_board_pin_names.h` | Pinned upstream | `14eb5a99caaaa687647dd728cdafe1be5f96cf3a7202b3e2e3b5eeac4cf3f3ed` |
| UAEFI-SRC-005, `board_configuration.cpp` | Pinned upstream | `a085c7f5362dded31d2e616b5f2cda22779d8a0621cc2ed6ef18725d1703d535` |
| UAEFI-SRC-006, `hellen_mm100_meta.h` | Pinned upstream | `36648eadb572ea4a968fb29274d3627b8145647043af2daf8185ef684cf4a8fc` |
| UAEFI-SRC-007, `schematic-notes.md` | Pinned Rev C extraction | `63a6169bb2608b4725cd56983ce1c5bf496e4854a390372bd4f7c1a6a6447d4e` |
| UAEFI-SRC-008, `super-uaEFI.md` | Pinned public hardware document | `a7e015ec5f08e36f782434a2c9cdf2911d75a39a6de8e32a1ba768a9fca7d915` |

## October Library archives

The October 16 session records a listing of
`DBW-FIRST-START-REQUIREMENTS-DRAFT.zip` with one 6,066-byte Markdown
member. The reviewed requirements survive in
[commit `6d1a7a1`](https://github.com/servermannen/XJ900S-OEM-Plus/commit/6d1a7a1).
The original requirements ZIP and the donor-calibration comparison archive
were unavailable for this reconciliation. If supplied, capture the archive
and member bytes, verify SHA-256 digests and provenance, and review the
contents and applicability before incorporating findings. Donor MSQs and
tables serve as analytical references under
[DBW-012 and the donor handling rules](../../requirements/dbw-first-start-requirements.md#calibration-donor-handling).

[Stage 1 feasibility](../RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md) · [Research index](../README.md) · [Documentation index](../../INDEX.md)

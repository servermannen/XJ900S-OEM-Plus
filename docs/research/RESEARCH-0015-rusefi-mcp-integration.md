# RESEARCH-0015: rusEFI MCP integration and staged diagnostic pilot

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR LIVE ECU ACCESS OR ENGINE OPERATION.**

## Purpose and authority

Evaluate an optional host-side diagnostic client under [ADR-0002](../decisions/ADR-0002-three-level-control-architecture.md). Level 1 retains engine control, including applicable throttle control, fuel, ignition, fuel pump and immediate shutdown. AI tooling and Level 2 or Level 3 have no direct or implicit authority over these functions. Basic operation and safe-state behavior must remain independent of the host and optional systems. Apply the safety, reliability and serviceability precedence in [ADR-0004](../decisions/ADR-0004-project-priority-order.md) and the [system requirements](../requirements/system-requirements.md).

## Phase A offline evidence

**Status: Confirmed.** The retained December 21, 2026 records support the completed host build, 108 ECU and six CAN unit tests, isolated raw inventory probes, and historical filtered discovery. The final gateway run matched 47 calls to 47 responses, with 46 denials and one permitted in-process fixture operation. See the [Phase A evidence summary](evidence/RESEARCH-0015-rusefi-mcp-phase-a-evidence.md).

**Status: Accepted.** On 2026-12-28, the project owner explicitly approved Phase A closure within its documented offline and simulated verification scope. This decision resolves Phase A closure acceptance. See the [dated owner decision and historical provenance](evidence/RESEARCH-0015-rusefi-mcp-phase-a-evidence.md#owner-closure-decision).

**Status: Unverified.** The original December 21 authorization and acceptance provenance remains unverified. Independent technical review remains outstanding.

## Phase B0 design and verification

**Status: Proposal.** The [B0 design companion](evidence/RESEARCH-0015-rusefi-mcp-b0-design.md) specifies a separate mock-only gateway and launcher. The [staged verification plan](../testing/TEST-PLAN-0004-rusefi-mcp-staged-pilot.md) defines fourteen cases, all **Not run**. B0 implementation and execution require separate authorization. The Phase A artifacts and registration serve as the preservation baseline. B0 proposes no new registration, real transport adapter or live wire operations.

## Decision impact and open gates

[RESEARCH-0001](RESEARCH-0001-engine-management-platform.md) records the platform evaluation. [RESEARCH-0004](RESEARCH-0004-rusefi-dual-bank-stft.md) covers reviewed fuel-trim software behavior at its own pinned revision. Neither establishes MCP hardware suitability. The Phase A host-tool revision is separate from the [RESEARCH-0007](RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md) hardware and pinout revision and from the delivered ECU firmware.

The [delivered-unit evidence companion](evidence/RESEARCH-0007-delivered-unit-and-firmware-evidence.md)
records the September 2026 TunerStudio signature and controller-read events.

**Status: Unverified.** Current installed firmware and applicable INI,
physical interface, live protocol behavior, calibration, and electrical
compatibility remain unresolved for this integration. HG-01 through HG-07 remain open, hardware acceptance remains closed, and the [first-start DBW requirements](../requirements/dbw-first-start-requirements.md) remain applicable. Live ECU access, CAN transmission, serial-device connection, firmware flashing, calibration changes, actuator tests, fuel control and ignition operation are outside the pilot scope.

## Change history

| Date | Change |
| --- | --- |
| 2026-12-28 | Reconciled the existing draft against the verified main baseline. Preserved historical Phase A evidence and linked the proposed B0 design and test plan. |
| 2026-12-28 | Recorded the owner’s explicit acceptance of Phase A closure within the documented offline and simulated scope. |

[Research index](README.md) · [Documentation index](../INDEX.md)

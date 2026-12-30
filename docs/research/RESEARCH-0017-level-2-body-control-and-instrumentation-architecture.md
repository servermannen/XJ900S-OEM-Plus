# RESEARCH-0017 — Level 2 body control and instrumentation architecture

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR HARNESS FABRICATION, POWERED TESTING OR ENGINE OPERATION.**

This record consolidates the body-control, rider-interface and instrumentation
evidence recovered on 2026-12-29 and 2026-12-30. It traces staged integration
options to [ADR-0002](../decisions/ADR-0002-three-level-control-architecture.md),
the [system requirements](../requirements/system-requirements.md) and the
[system architecture](../architecture/system-architecture.md). The functional
partition is **Status: Accepted**. Staging and implementation options below
are **Status: Proposal**. The project still needs a separate decision on
initial Level 2 scope under the [roadmap](../implementation/roadmap.md).
Controller, PDM, protocol, display and power-distribution architecture remain open.

## Functional allocation and legacy retention

| Function and direction | Authority and potential consumers | Staged option and evidence needed |
| --- | --- | --- |
| CKP, applicable cam, APS/TPS, load, temperature and lambda → Level 1 | Level 1 owns engine acquisition, plausibility, synchronization and combustion. Level 2 can display published engine state. | Follow the [Level 1 I/O study](RESEARCH-0002-level-1-io-and-trigger-requirements.md), [sensor evidence](evidence/RESEARCH-0007-engine-management-sensor-evidence.md) and existing hardware gates. |
| Rider start/stop, applicable clutch, neutral and sidestand → engine authority | Level 1 retains the engine-critical paths. A Level 2 display may consume state if the interface is isolated and reviewed. | Retain original switch and interlock functions during staged work. Confirm shared circuit behavior and loading, especially when using neutral for both indication and engine interlock. |
| Dedicated fall sensor → Level 1; fall state → display or Level 2 | Level 1 owns detection of a valid input, engine and fuel shutdown, and deliberate restart/reset. Optional display or distribution may report state. | Direct Level 1 interface remains under HG-01/HG-07. The [B5Y-marked candidate](../components/COMP-0010-owner-observed-b5y-marked-module-candidate.md) has no accepted safety role. |
| Level 1 → pump, injectors, ignition and ETB if later accepted | Level 1 retains direct control and safe-state authority, including when Level 2, CAN, host diagnostics or Level 3 is absent or failed. | Review power, key/start/stop and shared relay interactions against the [electrical baseline](RESEARCH-0005-1997-on-electrical-baseline.md) and [DBW requirements](../requirements/dbw-first-start-requirements.md). |
| Body switches → original circuits or Level 2 → loads | Permitted Level 2 functions include lighting, turn signals, hazards, brake lights, horn, heated grips, auxiliary relays and accessories. | Original headlight/dimmer/pass, turn, hazard, horn, tail and brake-switch paths can be retained as staged options. Verify actual protection, loading, isolation and failure behavior. |
| Original senders → instruments; Level 1 → instruments or Level 2 | Keep engine data, status and fault validity owned by Level 1. Level 2 may aggregate and present warnings under a reviewed interface. | Preserve original sender, speed indication, clock, illumination and telltale functions where their sources remain. The tachometer source and EFI warnings need explicit transition evidence. |
| Level 1 ↔ Level 2 service/state; host or Level 3 consumes authorized data | Level 2 may report or request state through a reviewed contract. Engine-critical authority and shutdown remain with Level 1. | Define scope, allowed direction, electrical conditions and fail states before integrating any transport. Existing host evidence is limited to the offline pilot. |
| Optional chassis or convenience inputs → Level 3 | Wheel-speed expansion, IMU/lean data, advanced modes, logging, connectivity, display features and centralized distribution are future options. | Preserve basic operation without these functions. Any safety-supporting interface requires separate technical review under the accepted architecture. |

**Review: Technical Review Required** for functions affecting shutdown, throttle,
brake signaling, power protection, shared safety inputs or warning availability.

## Rider controls

The [right-hand candidate](../components/COMP-0004-2023-2024-tracer9-right-switch-dbw-grip.md)
retains `BAP-8291R-10` as the current project identification and
`B5U-8291R-10` as historical. The recovered B5U 2021 workshop manual and the
MTT09DAR GT+ manual document their own dual APS reference systems. The
MTT890D BHX2 fiche establishes a catalogue application for `BAP-8291R-10`.
Purchased assembly identity, actual switch map, APS sweeps and exact service
connector identity remain unverified. Separate accelerator, engine stop and
any starter-authorization functions from body switch and grip-warmer functions.
Retain existing DBW-001–012 and the HG-02/HG-03 boundaries.

The [left-hand candidate](../components/COMP-0008-tracer-900-gt-left-handlebar-switch.md)
retains current `B1J-83954-11-00` and historical `B5U-83954-01`.
Catalogue listings for `B1J-83954-00` and `B5U-83954-01` are distinct
reference applications. Model-specific continuity charts in the recovered
MTT9K/GTK manual provide comparator switch functions only. Archive photographs
show housing, packaging and connector details, within the limits recorded in
COMP-0008. Exact physical identity, supersession, discrete/contact, resistive or
network behavior, and pin functions remain open. The
[mechanical study](RESEARCH-0013-handlebar-switchgear-bar-end-integration.md)
retains the owner-observed approximately 45° locating mismatch. Steering-lock
clearance, clamp position, locating structure, lever reach and harness routing
require separate evidence.

For each assembly use the
[connector identification template](../templates/connector-identification-template.md).
Record exact family, housing and mate, terminal family/type/size, cavity
numbering and viewing orientation, locks/retainers, seals, removal tool and
method, and crimp tooling and service terminal data. Evaluate mating, electrical
behavior and functional compatibility separately.

## Original instruments and warning availability

The [1997-on electrical baseline](RESEARCH-0005-1997-on-electrical-baseline.md#instrumentation-and-legacy-warnings)
separates the source-stated 1997-on scan, the Yamaha 1995 4KM1 comparator and
the project bike's observed behavior. It records the December 14 historical
tachometer report and the limits of its diagnostic interpretation.

| Function | Staged evidence and interface gap |
| --- | --- |
| Tachometer | Retain existing indication while the original source is present. If the ignitor is retired, establish the stock tachometer's source/load, polarity, voltage, pulses per revolution and startup behavior. Distinguish diagnostic indication, stopped engine and invalid replacement RPM data. |
| Speedometer | Yamaha 1995 4KM1 pp. 6-1–6-2 show a front-wheel gear and cable. Confirm the installed 1997 drive and the effects of any front-end change. A new source would require scaling, plausibility and missing-signal behavior. |
| Fuel indication and low fuel | The scan shows a sender, meter and separate warning indication. Retain the original loop where the tank and flange preserve it. Verify warning threshold, sender curve, gauge loading and faults separately. See [fuel baseline](evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md). |
| Oil-level warning | Preserve the level switch and indication as a candidate original circuit. Establish check and failure behavior. Oil pressure and oil temperature have separate meanings and need separate evidence. |
| Neutral, high beam, turn and hazard indications | Retain original inputs/outputs where possible. Verify circuit loading, side and hazard semantics, isolation and telltale behavior under load faults. |
| Clock and illumination | Retain supply and serviceability where possible. Confirm key-off clock retention, visibility, backfeed and brownout behavior. |
| Engine temperature, engine fault and DBW warnings | Level 1 owns meaning, validity and any engine-safe response. Define warning availability, self-check, severity, persistence, acknowledgment, lost/stale data, display failure and any independent indication needed. |

[RESEARCH-0012](RESEARCH-0012-led-turn-indicator-flasher-integration.md), the
[inventory](../components/PURCHASED-ON-HAND-INVENTORY.md) and
[COMP-0012](../components/COMP-0012-osram-7528dwp-rear-brake-tail-light.md)
bound the observations to the recorded lights and substitution. The OSRAM
`7528DWP` result addresses the observed instrument-illumination symptom.
Its existing partial compatibility, pending full validation and road-use
boundary still apply.

## Cross-level interfaces and diagnostics

[RESEARCH-0007](RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md) records
pinned upstream CAN resources D18/D19 and their proposed project purpose.
Delivered-unit applicability and the physical interface remain unverified.
The original electrical evidence establishes no legacy CAN path. Discrete,
analog, serial and vehicle-network options remain open under ADR-0002.

| Interface topic | Evidence needed before an implementation decision |
| --- | --- |
| Transport | Delivered hardware revision and transceiver evidence, verified connector and mates, voltage and common-mode limits, topology/stubs, termination, grounding and protection, behavior on unpowered node and electromagnetic disturbance. |
| Data or discrete signals | Versioned producer, consumers and direction, command or report authority, units, range, scaling, validity, update rate and timeout. Where applicable record message identifiers, framing and error semantics. Requests need defined limits and rejection/default behavior. |
| Startup, shutdown and failure | Define readiness, cold start, crank brownout, shutdown/wake, missing/stale/frozen data, invalid input, bus-off if applicable, isolation and recovery. Verify that optional nodes cannot defeat independent Level 1 operation, valid-fall shutdown or restart rules. |
| Warnings and service | Specify who detects, reports and displays each warning, how unavailable data or display failure is shown, and how required warnings remain available. Record service access and whether legacy indications can remain throughout staging. |

[RESEARCH-0015](RESEARCH-0015-rusefi-mcp-integration.md) governs Phase A's
accepted offline simulated scope. It establishes no physical interface or
vehicle failure behavior. Phase B0 and its separate worktree are outside this
reconciliation.

## Recovered study boundaries

The electrical baseline, flasher and lamp studies, switch records, original
cluster sources, donor manuals and static uaEFI allocation preserve prior
technical work. The roadmap and architecture record permitted functions and
categories for production body modules, microcontrollers, PDMs, relay modules,
network interfaces and optional displays. Searches in Git, unpublished
worktrees, local archives, Drive project drafts and images, and Outlook
procurement did not establish a model-specific Level 2 selection, a validated
CAN contract, replacement display installation, or a retained comparative
study sufficient to rank a controller, PDM or display. Donor clusters shown in
Yamaha manuals remain references. Review any subsequently recovered study
against its date, application, original observations and decision status.

Next evidence should bind candidate markings, documents and connector views,
then define the legacy retention and warning dependencies, interface validity
and missing/fault behavior. Any physical verification requires separate
authorization and an applicable reviewed method.

[Research index](README.md) · [Documentation index](../INDEX.md)

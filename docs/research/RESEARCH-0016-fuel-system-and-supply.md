# RESEARCH-0016: Fuel system and supply

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR FABRICATION, FUEL SYSTEM PRESSURIZATION OR ENGINE OPERATION.**

## Scope and authority

Reconcile the original fuel system of the project-recorded 1997 XJ900S
(`XJ900S-01`, 4KM family), the 2022 MT-10 donor reference and the fuel-supply
proposals. Use the
[XJ900S baseline](evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md) and
[MT-10 donor evidence](evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md)
for source-specific findings. Applicability to installed or delivered parts
requires independent identification.

**Status: Accepted.** EFI is a project objective under SYS-007. Level 1 retains
fuel-pump, injection and shutdown authority independently of Level 2, Level 3,
CAN and host diagnostic tooling. A valid fall event requires fuel-pump,
injector and ignition shutdown and deliberate reset or restart under SAF-001
and SAF-008. The project principles and priority order apply to all proposals.
See [ADR-0001](../decisions/ADR-0001-project-principles.md),
[ADR-0002](../decisions/ADR-0002-three-level-control-architecture.md),
[ADR-0004](../decisions/ADR-0004-project-priority-order.md) and the
[system requirements](../requirements/system-requirements.md).

## Research chronology and recovered history

| Date | Record | Evidence scope |
| --- | --- | --- |
| 2026-08-04 to 08-11 | Platform, Level 1 I/O, synchronization and dual-bank STFT studies | Output requirements, synchronization-loss proposals and pinned software-test behavior. STFT pulse durations are host-test results. |
| 2026-08-12 to 08-19 | XJ electrical extraction, MT-10 component and intake records, donor harness purchase | Schematic-derived circuits, seller provenance and owner-reported intake dimensions. The 2026-08-14 dimensions describe intake geometry. |
| 2026-08-26 to 09-23 | Super uaEFI allocation, delivered-ECU observations and project source transfer | Static output feasibility and historical controller evidence. The two manuals and wiring scan survive in the source transfer. |
| 2026-10-04/05 | Earlier discussion compared `B67-13907-10-00`, `B5U-13907-10-00` and historical `1RC-13907-10` / `1RC-13907-20` leads | Secondary conversation-history excerpt. Exact 1RC applications and physical units in that comparison remain Unverified. |
| 2026-10-05 | Owner reported an eBay cost of at least GBP 94 and asked for XJ900S sender dimensions | Historical owner report. Exact listing, unit identity, terms and stock status were not recovered. |
| 2026-10-05 | Owner requested a comparison of a complete Yamaha in-tank module and an external EFI pump with a bolt-on XJ sender replacement plate | Secondary excerpt of an owner research request. Both remain proposals. |
| 2026-10-18 | Owner requested assessment of the existing fuel tap as a possible external EFI pump supply | Secondary excerpt of an owner research request. Outlet identity and supply capability remain Unverified. |
| 2026-10 to 12 | DBW first-start draft, intake packaging studies and merged reconciliations | Fuel pressure and shutdown remain separate first-start checks. Intake studies retain rail envelope, injector targeting and service access as gaps. MCP Phase A acceptance is limited to offline and simulated evidence. |

**Status: Unverified.** The October entries above come from owner-supplied
secondary excerpts recovered through ChatGPT conversation-history retrieval.
The conversation export, original images, image scale and datums, dimensional
comparison, marketplace capture, any calculations, and exact external EFI
pump shortlist remain missing. Historical assistant image-based estimates were
54–56 × 46–49 mm for the sender flange, 36–38 × 31–33 mm for bolt spacing,
29–31 mm for the opening diameter and approximately 78–82 mm for the modern
module envelope. The last figure has no retained measurement axis. These are
unverified image estimates and shall not be used for fit, sealing, clearance
or fabrication. No pump, regulator, adapter plate or supply architecture was
accepted. The newly verified `1RC-13907-00` catalogue applications are separate
from the historical `-10` and `-20` leads. No interchangeability is established.

## Fuel-supply architecture comparison

**Status: Proposal.** All three concepts remain open. Establish comparable
evidence for the intended fuel and operating envelope before evaluating
suitability. The [donor and pump evidence](evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md)
records the model-specific part references and the limits of each comparison.

| Evidence category | Complete OEM in-tank module | External EFI pump supplied through existing outlet | External or in-tank pump with bolt-on sender replacement plate |
| --- | --- | --- | --- |
| Component identity | Identify exact module, suffix, donor variant, condition and markings | Recover the exact candidate pump and interfaces. Identify the installed tap and outlet. | Recover the original plate concept and distinguish the external- and in-tank-pump variants. Identify the original sender. |
| Pressure and flow | Obtain pressure, flow and voltage evidence over intended demand, fuel temperature and supply conditions | Obtain the same curves and inlet restriction and head limits | Obtain the same evidence for the candidate pump and pickup arrangement |
| Regulation and plumbing | Establish regulator reference, bypass path and external return/returnless arrangement | Establish the regulator and return/returnless arrangement and its interfaces | Establish regulation and any return/feed passages for each variant |
| Electrical demand and limits | Establish startup and operating current, duty and submergence limits | Establish startup and operating current, hot operation and installation limits | Establish current and duty limits and the electrical feedthrough requirements where applicable |
| Inlet, low fuel and filtration | Verify strainer, pickup position, internal clearance, submergence and slosh behavior | Establish tap restriction, inlet head, air ingress, hot starvation and pre-/post-pump filtration needs | Establish pickup and strainer position, usable low-fuel volume, sender interaction and filter access |
| Tank and sender | Establish opening, seal land, mount pattern, insertion depth, sender sweep and gauge function | Establish outlet and drain/vent identities and access with the sender retained | Establish flange and fastener geometry, the level-indication strategy and clearance at the sender interface |
| Materials, sealing and connections | Establish compatible materials, seals and connections for the exact module and tank | Establish compatible fuel hose, filter, connectors and protection of exposed joints | Establish fuel-compatible materials, gasket and pass-through evidence and connection retention |
| Vent and leak containment | Preserve verified vent/drain functions and assess leakage through the module interface | Assess vent behavior and leakage paths along the external pump and line route | Assess independent vent/drain paths and leakage around the plate and pass-throughs |
| Thermal, vibration and packaging | Verify clearance, heat exposure and vibration at the tank and pickup | Verify pump/line mounting, heat, vibration and clearance at the frame and engine | Verify flange loading, heat, vibration and tank/frame clearance for each variant |
| Service and reversibility | Check module withdrawal and sender access and compare reversibility of the tank interface | Check access to tap, pump and filters and the ability to restore the original supply path | Check sender and pump service access and ability to restore the original sender and seal |

The documented MT-10 pressure range is an idle service reference. A project
pressure, injector calibration, pump demand and installation remain
Unverified. The XJ carburetor pump and relay evidence establishes a baseline
for research. Reuse for EFI requires separate evidence.

## Level 1 interfaces, faults and traceability

**Status: Proposal.** In [RESEARCH-0007](RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md),
C31 (`MM100_OUT_PWM2` / LS4, upstream default `fuelPumpPin`) is the proposed
low-side relay command. B13/B12/B11/B10 (`MM100_INJ1–4`) are proposed
low-side injector outputs. Static allocation feasibility does not show
delivered-board applicability, power-interface adequacy or actual fuel
delivery. C29 remains reserved and C32 remains **CONFLICT / DO NOT USE**.
The [delivered-unit evidence](evidence/RESEARCH-0007-delivered-unit-and-firmware-evidence.md)
records the observed Rev B markings and historical firmware read. Current
firmware, INI, calibration and exact hardware implementation remain
Unverified.

| Existing requirement or gate | Evidence needed for the fuel interface |
| --- | --- |
| SYS-007/008/009, SAF-003/004/006/007 and HG-01 | Match the applicable ECU build, output paths and protected power interfaces. Define safe key-on, prime, engine stop, brownout, reset, watchdog and power-recovery behavior. Include open relay coil, welded contacts, shorted drive and backfeed. Check physical state independently of the commanded state. |
| SYS-013 and HG-04 | Define crank and run permission, loss or false synchronization, stall recognition, pump-off latency and restart inhibition. Preserve the staged evidence dependencies in TEST-PLAN-0001 and TEST-PLAN-0002. |
| SYS-007/008/009, SAF-004/006 and HG-06 | Establish delivered injector identity, electrical load, driver/flyback and thermal margin, injector behavior at pressure and supply protection. Consider unintended output, stuck drive or mechanically leaking injector and retained pressure after shutdown. |
| SAF-001/008 and HG-07 | Establish the direct Level 1 fall path, responses to sensor and power faults, verified pump/injector/ignition shutdown, and deliberate recovery with Level 2 and CAN absent. |
| DBW-007/010/011/012 and first-start steps 1 and 4–6 | Establish safe loss of drive or power, Level 1 output shutdown independent of CAN, configuration provenance and technical review. Fuel pressure control and actuation remain separate first-start checks. |
| SRV-006 and DEV-008 | Record packaging, service access, reversibility and the technical review of the proposed fuel and protection interfaces. |

[RESEARCH-0001](RESEARCH-0001-engine-management-platform.md) records output
capacity and evidence needs. [RESEARCH-0002](RESEARCH-0002-level-1-io-and-trigger-requirements.md)
records Level 1 authority and proposed monitoring. Fuel-pressure monitoring
remains a final target or strongly preferred. [RESEARCH-0003](RESEARCH-0003-trigger-and-synchronization-strategy.md)
records proposed loss-of-sync behavior and the accepted fall requirement.
The host results in [RESEARCH-0004](RESEARCH-0004-rusefi-dual-bank-stft.md) and
[RESEARCH-0015](RESEARCH-0015-rusefi-mcp-integration.md) do not validate
vehicle fuel actuation. [RESEARCH-0006](RESEARCH-0006-intake-and-throttle-body-interface.md)
owns installed injector targeting and rail packaging evidence.

All seven RESEARCH-0007 hardware gates remain **OPEN** under their existing
criteria. Hardware acceptance, harness release and first-start release retain
their existing classifications.

## Evidence recovery and future verification

1. Recover the October conversation export and original attachments. Record
   the date, artefact digest, source, model and market, exact part markings,
   dimensional method and uncertainty, and historical price and availability.
2. Establish the project motorcycle's production variant, installed parts and
   tank geometry using primary records and existing owner evidence. Recover
   original purchase evidence and positively identify the delivered donor parts.
3. Obtain applicable manufacturer data for regulator architecture, pump curves
   and electrical limits, and injector flow, dead time, spray and load. Record
   open interfaces against the [connector evidence template](../templates/connector-identification-template.md).
4. Consider a dedicated staged fuel verification plan after evidence review.
   Its proposed scope is documentation and passive identification, then
   separately authorized non-fuel load and fault verification, and later
   separately authorized containment and pressure/flow verification.
   Dependencies include applicable hardware, synchronization inputs,
   controlled configuration, isolation and stop conditions, and
   [first-start requirements](../requirements/dbw-first-start-requirements.md).
   Follow the [roadmap](../implementation/roadmap.md) and
   [test strategy](../testing/test-strategy.md). Proposed verification is
   **Not run**. No test plan is issued here.

[Research index](README.md) · [Documentation index](../INDEX.md)

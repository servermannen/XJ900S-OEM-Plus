# FDS-02 Fuel Delivery System Requirements

**Purpose:** Define proposed EFI fuel-delivery requirements for XJ900S OEM+ /
Diversion 2027, from the original tank interface to the injectors, including
Level 1 control, electrical supply, protection and validation evidence.

- **Revision:** 0.3
- **Document status: Review**
- **Status: Proposal**
- **Review: Technical Review Required**
- **Test execution: Not run**
- **Test result: Not available**

**NOT FOR FABRICATION, FUEL SYSTEM PRESSURIZATION OR ENGINE OPERATION.**

## Owner-accepted design basis

**Status: Accepted**

| Decision | Accepted scope |
| --- | --- |
| Design power | 66 kW at original engine performance. |
| Fuel compatibility target | E5 and E10. |
| Permanent fuel-rail pressure sensing | Strongly preferred, with no mandatory initial implementation dependency. |

Source is the owner's FDS-02 revision 0.2 brief. Acceptance is limited to
these design inputs and confers no component selection, architecture
acceptance, calibration acceptance, hardware acceptance or test authorization.
Independent validation instrumentation is covered by FDS-REQ-020. Permanent
sensor fault handling applies conditionally under FDS-REQ-021.

## Preliminary sizing basis

**Status: Proposal**

Use the owner-accepted 66 kW design power with the following preliminary
engineering assumptions: four injectors, a naturally aspirated
original-performance engine,
conservative brake-specific fuel consumption (BSFC) of 0.40 kg/kWh, reference
fuel density of 0.720 kg/L at 15 °C, a preliminary flow margin of 30%, and a
preliminary maximum injector duty cycle of 80%.

### Sizing provenance

The engineering discussion previously referenced Holley fuel-system sizing
guidance, the Preem E10 fuel specification and Aeromotive pump-selection
guidance. The exact editions used in that discussion are **Unverified**.
The published references below were independently checked for revision 0.3.
**Status: Confirmed** applies to the reported source content only.

| Proposed input | Published reference and applicability |
| --- | --- |
| BSFC of 0.40 kg/kWh | Holley uses BSFC to estimate fuel demand from engine power, and Aeromotive explains its dependence on the engine and fuel. The project engine's BSFC is **Unverified**. [Holley sizing guidance, sections 8.1–8.2](https://documents.holley.com/199r10510rev.pdf#page=5), [Aeromotive TB-501](https://help.aeromotiveinc.com/article/206/tb501--what-to-consider-when-selecting-a-fuel-pump) |
| Density of 0.720 kg/L at 15 °C | Preem lists 720–775 kg/m³ at 15 °C with 737 kg/m³ as typical analysis data. The screening value coincides with the published lower bound. Actual E5/E10 fuel density across the project temperature envelope is **Unverified**. [Preem Bensin 95 E10 product sheet, page 2](https://www.preem.se/globalassets/foretag/produkter--tjanster/drivmedel/bensin/bensin-95-e10.pdf#page=2) |
| Flow margin of 30% | Aeromotive describes conservative demand estimation and evaluating usable pump flow at actual pressure and loaded voltage. The 30% allowance is a project screening assumption. The required system margin is **Unverified**. [Aeromotive TB-501](https://help.aeromotiveinc.com/article/206/tb501--what-to-consider-when-selecting-a-fuel-pump) |
| Maximum injector duty cycle of 80% | Holley includes duty cycle in the injector sizing calculation and gives 80–90% as general sizing guidance. The allowable duty cycle for the project injectors and operating strategy is **Unverified**. [Holley sizing guidance, section 8.2](https://documents.holley.com/199r10510rev.pdf#page=6) |

### Calculations and screening criteria

**Status: Proposal**

| Calculation | Result |
| --- | --- |
| 66 kW × 0.40 kg/kWh | 26.4 kg/h estimated engine fuel demand |
| 26.4 kg/h × 1.30 | 34.32 kg/h delivery demand with preliminary margin |
| 34.32 kg/h ÷ 0.720 kg/L | 47.67 L/h at reference density |
| 26.4 kg/h ÷ (4 × 0.80) | 8.25 kg/h per injector |
| 8.25 kg/h × 1,000 g/kg ÷ 60 min/h | 137.5 g/min per injector |
| 137.5 g/min ÷ 0.720 g/cc | Approximately 191 cc/min per injector |

The rounded screening targets are **50 L/h usable system delivery at the
required operating pressure** at the reference conditions, and **200 cc/min
static flow per injector at the applicable injector differential pressure**
and reference fuel density. The delivery target includes the proposed flow
margin. The injector calculation uses the estimated engine demand and the
proposed duty-cycle ceiling. An unrestricted pump flow figure cannot
demonstrate usable delivery through the regulated system.

These derived values and rounded targets are for preliminary screening.
Component specifications and final design acceptance criteria require
separate evidence. Reconcile fuel properties and density across E5/E10 and
temperature, inlet and downstream pressure losses, electrical supply at the
pump under load, regulator reference and bypass behavior, and the actual
injector differential pressure before final sizing acceptance.

## Source and evidence

Sources below were checked in the repository on 2027-01-02. The owner brief
records the accepted design inputs and supplies the preliminary engineering
assumptions and screening criteria as proposals.

- [System requirements](system-requirements.md) and
  [first-start DBW requirements](dbw-first-start-requirements.md).
- [System architecture](../architecture/system-architecture.md) and accepted
  decisions [ADR-0001](../decisions/ADR-0001-project-principles.md) for project
  principles, [ADR-0002](../decisions/ADR-0002-three-level-control-architecture.md)
  for control authority, [ADR-0003](../decisions/ADR-0003-retain-original-field-regulated-charging-architecture.md)
  for retained charging architecture, and
  [ADR-0004](../decisions/ADR-0004-project-priority-order.md) for priority
  order. Safety, reliability and serviceability take precedence, followed by
  OEM-like integration, functional improvement and future expandability.
- [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md),
  the [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md)
  and [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md).
  The XJ record distinguishes source-model documentation from the
  owner-reported tap and unresolved installed interfaces.
- [RESEARCH-0001](../research/RESEARCH-0001-engine-management-platform.md),
  [RESEARCH-0002](../research/RESEARCH-0002-level-1-io-and-trigger-requirements.md),
  [RESEARCH-0003](../research/RESEARCH-0003-trigger-and-synchronization-strategy.md),
  [RESEARCH-0007](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md)
  and its [delivered-unit evidence](../research/evidence/RESEARCH-0007-delivered-unit-and-firmware-evidence.md)
  establish the Level 1 planning and evidence boundaries. Static output
  allocation and historical ECU observations leave delivered-build
  applicability, ECU configuration and physical output behavior open.
- [RESEARCH-0005](../research/RESEARCH-0005-1997-on-electrical-baseline.md)
  supplies electrical baseline evidence.
  [RESEARCH-0006](../research/RESEARCH-0006-intake-and-throttle-body-interface.md)
  tracks rail packaging and installed injector targeting.
- [RESEARCH-0004](../research/RESEARCH-0004-rusefi-dual-bank-stft.md) and
  [RESEARCH-0015](../research/RESEARCH-0015-rusefi-mcp-integration.md)
  record host evidence. MCP Phase A acceptance covers offline and simulated
  verification only.

**Status: Confirmed** for the referenced Yamaha donor service and catalogue
content. The 2022 MT-10 **300–390 kPa** idle fuel-line service reference applies
to the documented donor scope. The project fuel-pressure setpoint and
injector differential pressure remain **Unverified**. Yamaha
`B67-13907-10-00` is an OEM reference candidate only.

## Control authority and fault boundaries

**Status: Accepted**

Under ADR-0002, Level 1 owns fuel-pump, injector, ignition and engine shutdown
authority independently of Level 2, Level 3, CAN and host diagnostic tooling.
Level 2 owns body control and may handle documented requests, indications and
supervision. Level 3 remains optional future expansion. Neither auxiliary
level has direct engine authority. A valid fall or tip-over event requires
Level 1 fuel-pump, injector and ignition shutdown and a deliberate reset or
restart action under SAF-001 and SAF-008.

**Status: Unverified**

For each credible failure, the physical safe state, mechanism, detection
thresholds, response-time bounds and recovery conditions require technical
review. Verification must distinguish commanded output from actual pump,
injector and ignition states and account for retained pressure.

| Fault or transition | Outstanding safety question | Related requirements |
| --- | --- | --- |
| Welded pump-relay contacts, shorted relay driver or unintended pump activation, including backfeed | Establish how physical pump operation can be detected and stopped if the normal command path cannot remove pump power. | FDS-REQ-008, FDS-REQ-009, FDS-REQ-010, FDS-REQ-012 |
| Brownout, watchdog, ECU restart or power recovery | Establish output behavior through transitions, prime retrigger rules and restart inhibition. | FDS-REQ-008, FDS-REQ-009, FDS-REQ-010 |
| Loss of rotation, invalid/lost synchronization, engine stop or fall | Establish valid-state detection, physical shutdown timing, direct Level 1 fall-input behavior and deliberate fall recovery conditions. Any cam-loss fallback requires separate review if cam sensing is later used. | FDS-REQ-007, FDS-REQ-009 |
| Regulator failure or overpressure | Establish the protection mechanism and maximum safe pressure, including retained pressure. | FDS-REQ-002, FDS-REQ-004 |
| Permanent pressure-sensor fault, if fitted | Establish fault recognition, safe response, diagnostic coverage and any allowed degraded operation. | FDS-REQ-012, FDS-REQ-021 |
| Starvation, leakage or unintended injector flow | Establish prevention, practical detection and credible safe responses, including leakage with residual pressure or a mechanically leaking injector. | FDS-REQ-003, FDS-REQ-012, FDS-REQ-018, FDS-REQ-019 |

## Proposed requirements

Each entry uses the [requirement template](../templates/requirement-template.md).
The source register above applies to the evidence references below. Acceptance
criteria identify the evidence to be demonstrated and explicitly flag limits
and conditions awaiting definition. All 21 entries are proposals pending
technical review and acceptance.

### FDS-REQ-001 — Usable system delivery capacity

- **Requirement ID:** `FDS-REQ-001`
- **Requirement:** The fuel supply shall deliver usable flow sufficient for the accepted design power throughout the approved operating envelope.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Adequate regulated supply supports original engine performance without fuel starvation.

- **Source:** Owner design basis and fuel supply research.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Fuel demand and system loss analysis, followed by pressure and usable-flow measurement on a separately approved representative system.
- **Acceptance criteria:** Demonstrate usable delivery at the specified operating pressure with the installed restrictions, regulation and supply conditions represented. Unverified / TBD: final flow threshold, pressure and envelope. The 50 L/h figure is for screening.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-007](system-requirements.md#sys-007), [SYS-008](system-requirements.md#sys-008), [REL-001](system-requirements.md#rel-001).
- **Related requirements:** FDS-REQ-002, FDS-REQ-003, FDS-REQ-005, FDS-REQ-006, FDS-REQ-011, FDS-REQ-019.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-002 — Fuel pressure stability

- **Requirement ID:** `FDS-REQ-002`
- **Requirement:** The fuel system shall meet an approved pressure envelope for applicable starting and running conditions and transitions, defined for the regulation architecture and its operating conditions.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Rail pressure is the fuel-side pressure at the injector inlet.
Manifold pressure is the air-side pressure at the injector outlet. Injector
differential pressure is rail pressure minus manifold pressure, using a common
pressure datum. That differential affects injector metering. A fixed
rail-pressure architecture can allow the differential to vary with manifold
pressure. A manifold-referenced architecture can vary rail pressure to regulate
the differential. Both can be assessed against an architecture-specific envelope.

- **Source:** Regulation and donor service evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Review regulator behavior and pressure losses. In separately approved verification, use independent rail-pressure measurements and corresponding manifold-pressure evidence to evaluate injector differential pressure at applicable steady-state and transient conditions.
- **Acceptance criteria:** Demonstrate that rail pressure and the resulting injector differential pressure meet the approved envelope at each applicable operating condition, with the measurement references stated. Unverified / TBD: project pressure specification, regulation reference and architecture, setpoint or condition-dependent targets, allowed variation, transient excursion and recovery limits, and verification conditions.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-008](system-requirements.md#sys-008), [SYS-009](system-requirements.md#sys-009), [REL-001](system-requirements.md#rel-001).
- **Related requirements:** FDS-REQ-001, FDS-REQ-004, FDS-REQ-006, FDS-REQ-020.
- **Related ADRs:** ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-003 — Low-fuel and dynamic pickup performance

- **Requirement ID:** `FDS-REQ-003`
- **Requirement:** The pickup shall maintain adequate fuel supply at the approved minimum usable fuel level over the approved dynamic operating envelope.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Slosh, aeration and inlet restriction can interrupt delivery even when fuel remains in the tank.

- **Source:** Original tank and supply concept evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Pickup and tank geometry assessment, followed by separately approved dynamic pickup verification.
- **Acceptance criteria:** Demonstrate adequate delivered flow and pressure and assess aeration and starvation. Unverified / TBD: minimum usable fuel level, attitudes and motion, exposure duration and allowable interruptions.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-008](system-requirements.md#sys-008), [REL-001](system-requirements.md#rel-001), [SAF-003](system-requirements.md#saf-003).
- **Related requirements:** FDS-REQ-001, FDS-REQ-002, FDS-REQ-014, FDS-REQ-016.
- **Related ADRs:** ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-004 — Overpressure and regulation-failure protection

- **Requirement ID:** `FDS-REQ-004`
- **Requirement:** The fuel system shall limit pressure to the approved safe system maximum under foreseeable regulation and flow-path faults.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** A failed regulator, restricted path or retained pressure can compromise containment.

- **Source:** Regulation and failure evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Pressure-rating and failure-mode analysis, followed by separately approved fault verification with independent pressure measurement.
- **Acceptance criteria:** Demonstrate pressure containment within the supported system maximum in applicable fault states, including retained pressure. Unverified / TBD: pressure limit, fault cases, protection mechanism, conditions and response bounds.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SAF-003](system-requirements.md#saf-003), [SAF-004](system-requirements.md#saf-004), [REL-003](system-requirements.md#rel-003).
- **Related requirements:** FDS-REQ-002, FDS-REQ-012, FDS-REQ-013, FDS-REQ-018, FDS-REQ-020.
- **Related ADRs:** ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-005 — Fuel filtration and contamination protection

- **Requirement ID:** `FDS-REQ-005`
- **Requirement:** The fuel supply shall control contamination to the approved limits for the pump, regulator and injectors across the filter service interval.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Contamination can impair metering or regulation, and filter restriction can reduce usable delivery.

- **Source:** Filtration and pickup evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Review component cleanliness specifications and filter evidence, and assess restriction as filters load.
- **Acceptance criteria:** Demonstrate adequate filtration and usable supply through the approved interval. Unverified / TBD: filtration efficiency and particle criteria, clean and loaded restriction limits, capacity and service interval.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-008](system-requirements.md#sys-008), [REL-001](system-requirements.md#rel-001), [SRV-001](system-requirements.md#srv-001).
- **Related requirements:** FDS-REQ-001, FDS-REQ-003, FDS-REQ-015.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-006 — Cold-start, hot-start and thermal performance

- **Requirement ID:** `FDS-REQ-006`
- **Requirement:** The fuel supply shall support cold start, hot restart and operation across the approved fuel-temperature and thermal-exposure envelope.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Heat soak, vapor formation and cold conditions can impair delivery and pressure recovery.

- **Source:** Fuel-system thermal and pressure evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Thermal and fuel-property analysis with separately authorized cold, hot-soak and recovery verification.
- **Acceptance criteria:** Demonstrate delivery and pressure suitable for approved cold-start and hot-restart criteria. Unverified / TBD: fuel and ambient temperature envelope, soak conditions, start and recovery limits and vapor-related criteria.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-008](system-requirements.md#sys-008), [REL-001](system-requirements.md#rel-001), [REL-002](system-requirements.md#rel-002).
- **Related requirements:** FDS-REQ-001, FDS-REQ-002, FDS-REQ-011, FDS-REQ-013, FDS-REQ-020.
- **Related ADRs:** ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-007 — Exclusive Level 1 engine-critical authority

- **Requirement ID:** `FDS-REQ-007`
- **Requirement:** Level 1 shall exercise exclusive fuel-pump, injector, ignition and engine-shutdown authority independently of Level 2, Level 3, CAN and host diagnostic tooling.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Auxiliary interfaces and failures must preserve local engine-critical authority.

- **Source:** Accepted control partition and Level 1 I/O evidence.
- **Evidence:** [RESEARCH-0002](../research/RESEARCH-0002-level-1-io-and-trigger-requirements.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [First-start DBW requirements](dbw-first-start-requirements.md#first-start-release-gates).
- **Date checked:** 2027-01-02.
- **Verification method:** Architecture and interface review plus isolated functional and fault verification with representative loads.
- **Acceptance criteria:** Demonstrate independent Level 1 operation and actual output shutdown with auxiliary systems, CAN and host tools absent or faulted. Unverified / TBD: interface fault matrix and physical response-time limits.
- **Related test case:** Not yet defined.
- **Parent requirement:** [ARC-001](system-requirements.md#arc-001), [ARC-003](system-requirements.md#arc-003), [ARC-006](system-requirements.md#arc-006), [ARC-008](system-requirements.md#arc-008), [SAF-002](system-requirements.md#saf-002), [SAF-008](system-requirements.md#saf-008).
- **Related requirements:** FDS-REQ-008, FDS-REQ-009, FDS-REQ-010, FDS-REQ-012.
- **Related ADRs:** ADR-0002, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#level-1-engine-management-system).
- **Roadmap stage:** Not assigned.

### FDS-REQ-008 — Bounded pump priming

- **Requirement ID:** `FDS-REQ-008`
- **Requirement:** Level 1 shall limit any pre-rotation pump prime to approved entry, duration, termination and retrigger conditions, subject to shutdown and restart inhibition.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** A bounded prime provides initial fuel pressure while controlling delivery without engine rotation.
Level 1 may permit a transition from priming to cranking under FDS-REQ-009.
Cranking and synchronization acquisition have their own permissions and do not
extend or retrigger the pre-rotation prime.

- **Source:** Pump command and ECU state evidence.
- **Evidence:** [RESEARCH-0002](../research/RESEARCH-0002-level-1-io-and-trigger-requirements.md), [RESEARCH-0007](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md).
- **Date checked:** 2027-01-02.
- **Verification method:** State-transition review and separately approved isolated non-fuel load verification of prime, abort, cranking handover and restart transitions.
- **Acceptance criteria:** Demonstrate bounded physical pump operation before rotation, termination on timeout or abort, and continuation into cranking only with valid Level 1 permission. Demonstrate inhibition of unapproved reactivation after key transitions, reset or power recovery and while shutdown or fall-related restart inhibition is active. Unverified / TBD: allowed entry, abort, prime timeout, handover and retrigger conditions and timing.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-009](system-requirements.md#sys-009), [SAF-003](system-requirements.md#saf-003), [ARC-001](system-requirements.md#arc-001).
- **Related requirements:** FDS-REQ-007, FDS-REQ-009, FDS-REQ-010.
- **Related ADRs:** ADR-0002, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#level-1-engine-management-system).
- **Roadmap stage:** Not assigned.

### FDS-REQ-009 — Engine-stop, synchronization-related and tip-over shutdown behavior

- **Requirement ID:** `FDS-REQ-009`
- **Requirement:** Level 1 shall bring fuel-pump, injector and ignition outputs to their defined physical shutdown states on an engine-stop demand, loss of required rotation or previously acquired synchronization when required for operation, failure to acquire synchronization within approved cranking bounds, or a valid fall or tip-over event.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Timely shutdown limits unintended fuel delivery and ignition. SAF-001 and SAF-008 require deliberate recovery after a detected fall.
The expected interval before initial synchronization during permitted cranking
is a distinct acquisition state. Level 1 may permit pump operation in that
state within reviewed bounds. Injection and ignition remain subject to
approved rotation and synchronization prerequisites. A stop demand or valid
fall overrides prime, cranking, acquisition and running permissions.

- **Source:** Synchronization strategy and shutdown dependencies.
- **Evidence:** [RESEARCH-0003](../research/RESEARCH-0003-trigger-and-synchronization-strategy.md), [RESEARCH-0007](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md), [First-start DBW requirements](dbw-first-start-requirements.md#first-start-release-gates).
- **Date checked:** 2027-01-02.
- **Verification method:** State and fault analysis, followed by separately approved decoder and physical output-state verification with representative loads.
- **Acceptance criteria:** Demonstrate the transition from permitted cranking and acquisition to synchronized operation, with injection and ignition enabled only when their prerequisites are satisfied. Demonstrate physical shutdown for applicable stop, failed acquisition, invalid-trigger, lost synchronization, stall and fall cases. After a valid fall, demonstrate that restart and pump reactivation remain inhibited until the required deliberate reset or restart action. Unverified / TBD: cranking permissions, acquisition bounds, valid-rotation and synchronization thresholds, shutdown latency, restart interlocks and reset sequence.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-013](system-requirements.md#sys-013), [SAF-001](system-requirements.md#saf-001), [SAF-003](system-requirements.md#saf-003), [SAF-008](system-requirements.md#saf-008), [ARC-001](system-requirements.md#arc-001).
- **Related requirements:** FDS-REQ-007, FDS-REQ-008, FDS-REQ-010, FDS-REQ-012.
- **Related ADRs:** ADR-0002, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#level-1-engine-management-system).
- **Roadmap stage:** Not assigned.

### FDS-REQ-010 — Electrical protection and unintended activation prevention

- **Requirement ID:** `FDS-REQ-010`
- **Requirement:** The fuel actuation circuits shall provide electrical fault protection and prevent unintended pump and injector operation through foreseeable circuit faults and ECU power-state transitions.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Welded contacts, shorted drivers, backfeed or power disturbances can sustain or initiate fuel delivery independently of the intended command.

- **Source:** Electrical baseline and hardware feasibility.
- **Evidence:** [RESEARCH-0005](../research/RESEARCH-0005-1997-on-electrical-baseline.md), [RESEARCH-0007](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Circuit and failure-mode review plus separately approved fault verification with independent physical output observations.
- **Acceptance criteria:** Demonstrate protection and defined physical fault responses for welded contacts, open relay coil, shorted drivers, wiring faults, backfeed, brownout, watchdog, restart and power recovery. Unverified / TBD: protective ratings, cutoff mechanism, fault coverage and timing limits.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SAF-003](system-requirements.md#saf-003), [SAF-006](system-requirements.md#saf-006), [REL-003](system-requirements.md#rel-003), [ARC-008](system-requirements.md#arc-008).
- **Related requirements:** FDS-REQ-007, FDS-REQ-008, FDS-REQ-009, FDS-REQ-011, FDS-REQ-012.
- **Related ADRs:** ADR-0002, ADR-0003, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#level-1-engine-management-system).
- **Roadmap stage:** Not assigned.

### FDS-REQ-011 — Verified charging and electrical load budget

- **Requirement ID:** `FDS-REQ-011`
- **Requirement:** The fuel system shall fit within the verified electrical budget of the retained field-regulated charging architecture under approved supply and load conditions.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Pump and injector demand must be supported alongside other motorcycle loads, including charging and cranking constraints.

- **Source:** Accepted charging decision and electrical baseline evidence.
- **Evidence:** [RESEARCH-0005](../research/RESEARCH-0005-1997-on-electrical-baseline.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [RESEARCH-0007](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Measured charging and electrical load budget analysis, including supply at the loads, voltage drop and thermal evidence.
- **Acceptance criteria:** Demonstrate adequate budget for pump startup and running, injector demand and concurrent loads over the approved conditions. Unverified / TBD: charging capacity, current and voltage limits, margins and measurement conditions.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-010](system-requirements.md#sys-010), [SYS-014](system-requirements.md#sys-014), [SAF-006](system-requirements.md#saf-006), [REL-002](system-requirements.md#rel-002).
- **Related requirements:** FDS-REQ-001, FDS-REQ-006, FDS-REQ-010, FDS-REQ-019.
- **Related ADRs:** ADR-0003, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#charging-architecture-boundary).
- **Roadmap stage:** Not assigned.

### FDS-REQ-012 — Safety-related fault diagnostics

- **Requirement ID:** `FDS-REQ-012`
- **Requirement:** The Level 1 fuel system shall make safety-related faults diagnosable to the extent established by the reviewed fault analysis.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Practical fault evidence supports safe-state verification, troubleshooting and recovery without relying on a host to act.

- **Source:** Level 1 diagnostic and fault evidence.
- **Evidence:** [RESEARCH-0002](../research/RESEARCH-0002-level-1-io-and-trigger-requirements.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [RESEARCH-0007](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Fault-coverage analysis and separately approved fault injection with diagnostic and physical-state correlation.
- **Acceptance criteria:** Demonstrate the approved diagnostic coverage for actuation, supply, synchronization, fall path, regulation and pressure sensing if fitted. Assess practicable detection of starvation, overpressure and leakage. Unverified / TBD: detectability by configuration, thresholds, latencies, indication and evidence retention.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SAF-003](system-requirements.md#saf-003), [SAF-007](system-requirements.md#saf-007), [SRV-005](system-requirements.md#srv-005), [ARC-001](system-requirements.md#arc-001).
- **Related requirements:** FDS-REQ-004, FDS-REQ-007, FDS-REQ-009, FDS-REQ-010, FDS-REQ-018, FDS-REQ-021.
- **Related ADRs:** ADR-0002, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#level-1-engine-management-system).
- **Roadmap stage:** Not assigned.

### FDS-REQ-013 — Fuel, pressure and temperature compatibility

- **Requirement ID:** `FDS-REQ-013`
- **Requirement:** Fuel-wetted components shall be compatible with E5 and E10 across the approved pressure and temperature envelope.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Fuel composition, pressure and thermal exposure affect material compatibility and sealing.

- **Source:** Owner fuel target and component applicability evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Component and material evidence review, with qualification evidence where relevant to the installed interfaces.
- **Acceptance criteria:** Demonstrate applicable compatibility for the actual components, fittings, seals, hoses and tank interfaces. Unverified / TBD: pressure and temperature envelope, exposure conditions and qualification criteria.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SAF-004](system-requirements.md#saf-004), [REL-002](system-requirements.md#rel-002), [REL-004](system-requirements.md#rel-004), [REL-006](system-requirements.md#rel-006).
- **Related requirements:** FDS-REQ-004, FDS-REQ-006, FDS-REQ-016, FDS-REQ-018, FDS-REQ-019.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-014 — Tank ventilation and drainage

- **Requirement ID:** `FDS-REQ-014`
- **Requirement:** The tank installation shall preserve the verified functions of the tank breather, applicable rollover provisions and separate filler-area drain.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Correct venting and drainage support fuel supply, pressure control and containment.

- **Source:** Original tank vent and drain evidence.
- **Evidence:** [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Inspect and trace actual vent and drain routing, then substantiate function under reviewed conditions.
- **Acceptance criteria:** Demonstrate that routing preserves each verified function and handles applicable tank attitudes and drainage cases. Unverified / TBD: installed topology, allowable tank pressure/vacuum, drainage criteria and rollover behavior.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SAF-003](system-requirements.md#saf-003), [REL-001](system-requirements.md#rel-001), [REL-006](system-requirements.md#rel-006).
- **Related requirements:** FDS-REQ-003, FDS-REQ-016, FDS-REQ-017, FDS-REQ-018.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-015 — Serviceability of service items

- **Requirement ID:** `FDS-REQ-015`
- **Requirement:** Fuel delivery service items shall be accessible and replaceable using a documented service approach.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Routine work must support safe isolation, identification and service of parts such as filters, strainers and seals.

- **Source:** Supply concept service and access evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md), [RESEARCH-0006](../research/RESEARCH-0006-intake-and-throttle-body-interface.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Service access and documentation review against representative packaging and interfaces.
- **Acceptance criteria:** Demonstrate identification, access, safe isolation and replacement for the approved service-item list. Unverified / TBD: service intervals, access and extraction envelopes, tooling and final parts list.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SRV-001](system-requirements.md#srv-001), [SRV-002](system-requirements.md#srv-002), [SRV-003](system-requirements.md#srv-003), [SRV-004](system-requirements.md#srv-004), [SRV-007](system-requirements.md#srv-007).
- **Related requirements:** FDS-REQ-005, FDS-REQ-016, FDS-REQ-017, FDS-REQ-018.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-016 — Environmental and mechanical installation suitability

- **Requirement ID:** `FDS-REQ-016`
- **Requirement:** Fuel delivery components and their installed interfaces shall withstand the approved motorcycle mechanical and environmental loads.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Mounting, clearances and routing affect retention, chafing, heat exposure and long-term integrity.

- **Source:** Tank, rail and installation evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md), [RESEARCH-0006](../research/RESEARCH-0006-intake-and-throttle-body-interface.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Packaging, mechanical retention and routing inspection, supported by load and environmental qualification evidence.
- **Acceptance criteria:** Demonstrate suitable fit, clearance, retention and protection from vibration, moisture, heat and abrasion. Unverified / TBD: final geometry, load and exposure envelopes, and qualification limits.
- **Related test case:** Not yet defined.
- **Parent requirement:** [REL-002](system-requirements.md#rel-002), [REL-006](system-requirements.md#rel-006), [SAF-004](system-requirements.md#saf-004).
- **Related requirements:** FDS-REQ-006, FDS-REQ-013, FDS-REQ-014, FDS-REQ-015, FDS-REQ-017, FDS-REQ-018.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-017 — Original-tank preservation and practical reversibility

- **Requirement ID:** `FDS-REQ-017`
- **Requirement:** The fuel supply installation shall preserve the original tank and allow practical restoration of the original interfaces where reasonably achievable.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Preserving original parts and recording restoration supports serviceability and the OEM+ design intent.

- **Source:** Original tank baseline and concept comparison.
- **Evidence:** [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Inspect proposed tank interfaces and review the restoration and service evidence.
- **Acceptance criteria:** Demonstrate practical restoration and document any proposed irreversible change for explicit review under the accepted priority order. Unverified / TBD: actual geometry, affected interfaces and evidence of reversibility.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-002](system-requirements.md#sys-002), [SYS-003](system-requirements.md#sys-003), [SRV-006](system-requirements.md#srv-006).
- **Related requirements:** FDS-REQ-014, FDS-REQ-015, FDS-REQ-016, FDS-REQ-018.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-018 — Fuel containment and leak prevention

- **Requirement ID:** `FDS-REQ-018`
- **Requirement:** The fuel system shall contain fuel with no observable external liquid-fuel leakage under defined, reviewed verification conditions covering applicable operating and foreseeable fault states.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** External leaks may persist at joints and seals after shutdown
while residual pressure or fuel head remains. Internal leakage through a
closed injector can admit fuel to the intake and requires separate assessment
against applicable component-specific leakage limits.

- **Source:** Tank and donor containment evidence.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [XJ900S baseline](../research/evidence/RESEARCH-0016-xj900s-fuel-system-baseline.md), [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Review containment interfaces, component leakage specifications and failure modes. External containment and internal injector leakage verification require separately reviewed conditions and authorization.
- **Acceptance criteria:** Propose no observable external liquid-fuel leakage at tank interfaces, plumbing, feedthroughs, the rail or external injector interfaces under the reviewed conditions, including any applicable retained-pressure, thermal and mechanical conditions. Assess internal injector leakage separately against applicable component-specific criteria. Unverified / TBD: measurement method and sensitivity, verification pressures, duration, thermal and mechanical conditions, fault envelope and final acceptance limits, including applicable internal or other component-specific leakage limits.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SAF-003](system-requirements.md#saf-003), [SAF-004](system-requirements.md#saf-004), [REL-002](system-requirements.md#rel-002), [REL-006](system-requirements.md#rel-006).
- **Related requirements:** FDS-REQ-004, FDS-REQ-012, FDS-REQ-013, FDS-REQ-014, FDS-REQ-016, FDS-REQ-017, FDS-REQ-020.
- **Related ADRs:** ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-019 — Injector characterization

- **Requirement ID:** `FDS-REQ-019`
- **Requirement:** The injectors shall have a verified characterization sufficient for fuel metering, installation and Level 1 driver compatibility.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Delivered identity, fuel behavior and electrical loading are needed before relying on an injector calibration or driver interface.

- **Source:** Donor injector, targeting and hardware feasibility evidence.
- **Evidence:** [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md), [RESEARCH-0006](../research/RESEARCH-0006-intake-and-throttle-body-interface.md), [RESEARCH-0007](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Positive identification, supplier evidence review and separately approved electrical, hydraulic and installed-targeting characterization.
- **Acceptance criteria:** Document identity, static and dynamic flow versus differential pressure, dead time versus voltage and pressure, spray and installed targeting, electrical load, driver/flyback margin and calibration inputs. Unverified / TBD: final flow, allowable variation, targeting and electrical acceptance limits. The 200 cc/min figure is for screening.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-007](system-requirements.md#sys-007), [SYS-008](system-requirements.md#sys-008), [SYS-009](system-requirements.md#sys-009), [SAF-004](system-requirements.md#saf-004), [SAF-006](system-requirements.md#saf-006).
- **Related requirements:** FDS-REQ-001, FDS-REQ-002, FDS-REQ-010, FDS-REQ-011, FDS-REQ-013, FDS-REQ-018.
- **Related ADRs:** ADR-0001, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#system-context).
- **Roadmap stage:** Not assigned.

### FDS-REQ-020 — Fuel-pressure measurement during validation

- **Requirement ID:** `FDS-REQ-020`
- **Requirement:** Fuel-system validation shall use independently instrumented fuel-pressure measurement for applicable pressure-dependent verification.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Independent measurement supplies evidence for regulation, delivery and fault behavior with or without a permanent rail sensor.

- **Source:** Fuel verification evidence and first-start dependencies.
- **Evidence:** [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md), [MT-10 donor evidence](../research/evidence/RESEARCH-0016-mt10-injector-rail-and-pump-evidence.md), [First-start DBW requirements](dbw-first-start-requirements.md#first-start-release-gates).
- **Date checked:** 2027-01-02.
- **Verification method:** Review the instrument and traceability records and assess captured evidence against the approved validation scope.
- **Acceptance criteria:** Retain calibrated pressure evidence independent of any permanent sensor, with measurement location, reference and uncertainty recorded. Unverified / TBD: required locations, instrument range, uncertainty, sample rate and capture conditions.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SAF-004](system-requirements.md#saf-004), [DEV-004](system-requirements.md#dev-004), [DEV-005](system-requirements.md#dev-005).
- **Related requirements:** FDS-REQ-001, FDS-REQ-002, FDS-REQ-004, FDS-REQ-006, FDS-REQ-018, FDS-REQ-021.
- **Related ADRs:** ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#development-and-validation-boundaries).
- **Roadmap stage:** Not assigned.

### FDS-REQ-021 — Permanent fuel-pressure sensor fault handling, if implemented

- **Requirement ID:** `FDS-REQ-021`
- **Requirement:** If a permanent rail-pressure sensor is fitted, Level 1 shall implement reviewed fault handling for its pressure signal and interface.
- **Status: Proposal**
- **Review: Technical Review Required**

**Rationale:** Invalid or misleading pressure data can affect diagnostics and any pressure-dependent control.

- **Source:** Owner sensor preference and Level 1 monitoring evidence.
- **Evidence:** [RESEARCH-0002](../research/RESEARCH-0002-level-1-io-and-trigger-requirements.md), [RESEARCH-0016](../research/RESEARCH-0016-fuel-system-and-supply.md).
- **Date checked:** 2027-01-02.
- **Verification method:** Sensor interface and safety analysis followed by separately approved signal and electrical fault verification.
- **Acceptance criteria:** Demonstrate the defined response to missing, implausible, stuck or biased signal and circuit faults, including any permitted degraded behavior and recovery. Unverified / TBD: thresholds, diagnostic coverage, response times and safe-state strategy.
- **Related test case:** Not yet defined.
- **Parent requirement:** [SYS-009](system-requirements.md#sys-009), [SAF-003](system-requirements.md#saf-003), [SAF-007](system-requirements.md#saf-007), [ARC-005](system-requirements.md#arc-005), [ARC-006](system-requirements.md#arc-006).
- **Related requirements:** FDS-REQ-002, FDS-REQ-007, FDS-REQ-012, FDS-REQ-020.
- **Related ADRs:** ADR-0002, ADR-0004.
- **Architecture reference:** [System architecture](../architecture/system-architecture.md#level-1-engine-management-system).
- **Roadmap stage:** Not assigned.

## Open design parameters

**Status: Unverified**

- Project rail-pressure and injector differential-pressure envelopes across
  operating conditions, allowed steady-state and transient variation,
  regulator reference and architecture, and maximum safe system pressure.
- Pump voltage, current and flow curves, including startup load, supply
  voltage under load and usable delivery through installed restrictions.
- Fuel-temperature operating envelope, minimum usable fuel level and dynamic
  pickup behavior, and filter specification and restrictions.
- Prime, cranking/synchronization acquisition and shutdown timing limits,
  physical safe-state mechanisms, exact fall/reset behavior and restart
  interlocks.
- External leak detection sensitivity and conditions, and final containment
  criteria and applicable component-specific internal leakage limits.
- Delivered injector identity, flow, dead time, spray and installed targeting,
  and electrical compatibility.
- Connector and terminal identities and final mechanical interfaces, including
  original tank variant, tap and outlet, sender opening and seal land, rail
  and feed connection, pickup, vent and drain routing, and service clearances.
  Record housing and mate, terminals, cavity numbering and viewing orientation,
  locks, seals, depinning and crimp or replacement details using the
  [connector identification template](../templates/connector-identification-template.md)
  when evidence is available.

**Status: Proposal**

All three [RESEARCH-0016 concepts](../research/RESEARCH-0016-fuel-system-and-supply.md#fuel-supply-architecture-comparison)
remain open:

1. Complete OEM in-tank module.
2. External EFI pump supplied through the existing outlet.
3. External or in-tank pump with a bolt-on sender replacement plate.

## Validation and release boundary

All seven [RESEARCH-0007 hardware gates](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md#17-seven-remaining-hardwaresafety-gates)
remain **OPEN** under their existing criteria.

| Gate | Existing scope | State |
| --- | --- | --- |
| HG-01 | Physical uaEFI SUPER hardware revision and applicability | OPEN |
| HG-02 | MT-10 ETB electrical and thermal compatibility | OPEN |
| HG-03 | APS/TPS redundant DBW sensor interfaces | OPEN |
| HG-04 | XJ900S CKP electrical compatibility | OPEN |
| HG-05 | Ignition-driver compatibility | OPEN |
| HG-06 | Injector electrical compatibility | OPEN |
| HG-07 | Tip-over / fall-event Level 1 safety path | OPEN |

Hardware acceptance remains **NOT PASSED**. Harness release and first-start
release remain closed. The
[first-start DBW release gates](dbw-first-start-requirements.md#first-start-release-gates)
continue to apply, including independent synchronization and timing,
fuel-pressure control, injector/coil actuation and Level 1 emergency shutdown
evidence. The proposed DBW-007, DBW-010, DBW-011 and DBW-012 requirements
remain relevant to power-loss and reset behavior, Level 1 independence,
first-start review and configuration provenance. Preserve the staged
dependencies in
[TEST-PLAN-0001](../testing/TEST-PLAN-0001-original-pickup-characterization.md)
and [TEST-PLAN-0002](../testing/TEST-PLAN-0002-trigger-decoder-and-timing-validation.md)
for pickup and synchronization evidence. The mock-only B0 proposal under
[TEST-PLAN-0004](../testing/TEST-PLAN-0004-rusefi-mcp-staged-pilot.md) has its own
authorization boundary.

The verification methods above are proposals. Future execution requires
reviewed criteria, identified hardware and configuration, applicable
prerequisites and separate authorization under the
[test strategy](../testing/test-strategy.md) and
[implementation roadmap](../implementation/roadmap.md). This review package
issues no operational test procedure or authorization.

## Change history

| Date | Change | Reason |
| --- | --- | --- |
| 2027-01-02 | Prepared FDS-02 revision 0.2 for document review. | Record the owner-accepted design basis, proposed requirements and verification scope, and outstanding engineering evidence. |
| 2027-01-02 | Prepared FDS-02 revision 0.3 for focused document review. | Address R01–R04 on sizing provenance, pressure references, pump and engine-state transitions, and containment verification. |

## Navigation

[Documentation index](../INDEX.md) · [System requirements](system-requirements.md) ·
[Fuel system research](../research/RESEARCH-0016-fuel-system-and-supply.md)

# RESEARCH-0007: Super uaEFI Stage 1 Hardware Feasibility

**Purpose:** Record the evidence-bounded static hardware and physical-I/O
feasibility of the purchased rusEFI uaEFI SUPER as the primary Level 1 ECU
candidate for the proposed XJ900S Stage 1 allocation.

**Document status: Draft**

**Status: Proposal**

**Review: Technical Review Required**

**NOT FOR HARNESS RELEASE, POWERED TESTING OR ENGINE OPERATION.**

Reason for `Status: Proposal`: upstream Super uaEFI hardware capability and pin
definitions may be Confirmed individually at the pinned source revisions, but
the XJ900S Stage 1 allocation and hardware suitability remain project
proposals until the physical ECU revision and Yamaha-side electrical
interfaces are validated.

In this record, `PASS` means that a static allocation fits the reviewed
physical pin definition without an identified Stage 1 cavity conflict. It does
not mean electrical compatibility, functional validation, technical
acceptance, or permission to energize or install hardware.

## 1. Purpose

This record maps the proposed initial XJ900S Level 1 engine-management
functions to the physical 120-cavity Super uaEFI connector set. It preserves
the source revision, connector naming conflicts, reserved resources, safety
boundaries, and evidence gates that must be closed before hardware acceptance.

## 2. Scope and boundaries

### Included

- Static review of the Super uaEFI connector YAML, generated metadata, board
  defaults, and schematic-extraction notes at a pinned rusEFI revision.
- Proposed Stage 1 allocation for crank-only synchronization, semi-sequential
  injection, wasted-spark ignition, open-loop fueling, DBW, required engine
  sensors, safety inputs, relays, power, ground, diagnostics, and Level 2 CAN.
- A complete map of physical cavities A1-A34, B1-B26, C1-C34, and D1-D26.
- Static resource-conflict analysis and seven remaining hardware/safety gates.

### Excluded

- Acceptance of the ECU, its physical revision, the MT-10 throttle body, the
  Tracer 9 grip, DBW, injectors, ignition hardware, Yamaha sensors, tip-over
  implementation, wiring, protection, calibration, or road use.
- Electrical limits not stated by the pinned upstream sources or established
  by direct measurement.
- Firmware configuration release, harness design, powered testing, fault
  injection, motorcycle installation, an ADR, or modification of older
  research and accepted decisions.

## 3. Project status and procurement context

The following is procurement evidence only. Purchase does not establish
technical suitability or acceptance.

| Field | Recorded procurement evidence |
| --- | --- |
| Component | rusEFI uaEFI SUPER |
| Supplier | VERÉB ecu&more |
| Supplier SKU | `SQ2035226` |
| Order | `#00012` |
| Order date | 2026-08-25 |
| Quantity | 1 |
| Procurement status | Delivered / physically on hand |
| Intended project role | Primary Level 1 ECU candidate |
| Technical acceptance | Not accepted |

Physical possession is confirmed as project acquisition/delivery evidence
only. It does not establish technical suitability, electrical compatibility,
firmware suitability, calibration validity, harness compatibility, or final
acceptance.

### Delivered-unit reconciliation evidence

**Status: Unverified except where explicitly stated as direct project
observation**

Later project evidence records the purchased rusEFI uaEFI SUPER as delivered
and physically on hand. The original procurement provenance remains VERÉB
ecu&more, supplier SKU `SQ2035226`, order `#00012`, order date 2026-08-25,
quantity 1.

Physical possession / delivery status: `Status: Confirmed` as project
acquisition and direct possession evidence only.

Direct physical board/revision observation:

- Visible physical markings were observed consistent with the Super uaEFI /
  mega-uaEFI family, `mega-uaEFI 0.3`, Rev B.
- This is direct physical identification evidence for the delivered unit's
  visible board/revision marking.
- It does not prove that every Rev B schematic, BOM, pin definition, or build
  option applies exactly to the delivered unit.
- Rev C schematic notes remain part of the earlier upstream evidence baseline,
  so Rev B versus Rev C documentation applicability and build-option
  differences remain Unverified.

Direct component-population observation:

- Optional ignition IGBT positions `Q841`, `Q842`, `Q843`, `Q844`, `Q845`,
  and `Q846` were observed not populated on the delivered PCB.
- This observation establishes only the physical population state of those
  positions. It does not establish transistor type, output voltage/current,
  source/sink capability, polarity, default state, protection details, or
  coil compatibility.

### Historical controller and TunerStudio evidence

**Status: Confirmed** for the events recorded in the recovered September
2026 log and command-output excerpts. On 2026-09-14, TunerStudio detected
`rusEFI master.2026.04.09.super-uaefi.3109453375`. It initially failed to
parse a truncated cached INI. After host cache removal and restart, it
parsed the replacement and project INIs, read controller page 1, and
skipped reads of pages 2 and 3 after matching CRCs. The retained excerpts
establish those read operations. They establish no flash, burn, or
calibration write, and technical write prevention remains Unverified.

The September 17 reconciliation records a separate `development` bundle
context and `super-uaefi` target. The exact bundle and its relationship to the
responding firmware are Unverified. Current installed firmware, matching
INI, and calibration are also Unverified. The
[delivered-unit and firmware evidence companion](evidence/RESEARCH-0007-delivered-unit-and-firmware-evidence.md)
records the observed error, host-side resolution, revision boundaries,
source provenance, and missing originals.

## 4. Evidence baseline and pinned revisions

### rusEFI firmware and pinout

The allocation was reviewed at immutable rusEFI revision
[`bcf8b7e166f6a05ede58e9e1763407d15e2d4333`](https://github.com/rusefi/rusefi/commit/bcf8b7e166f6a05ede58e9e1763407d15e2d4333).

| Evidence ID | Pinned upstream source | Use in this record |
| --- | --- | --- |
| UAEFI-SRC-001 | [`connectors/60pin.yaml`](https://github.com/rusefi/rusefi/blob/bcf8b7e166f6a05ede58e9e1763407d15e2d4333/firmware/config/boards/hellen/super-uaefi/connectors/60pin.yaml) | Physical A/B connector functions, types, and firmware metadata. |
| UAEFI-SRC-002 | [`connectors/C-34pins-4k.yaml`](https://github.com/rusefi/rusefi/blob/bcf8b7e166f6a05ede58e9e1763407d15e2d4333/firmware/config/boards/hellen/super-uaefi/connectors/C-34pins-4k.yaml) | Physical C connector functions, power, USB, and low-side outputs. |
| UAEFI-SRC-003 | [`connectors/26pin_4k.yaml`](https://github.com/rusefi/rusefi/blob/bcf8b7e166f6a05ede58e9e1763407d15e2d4333/firmware/config/boards/hellen/super-uaefi/connectors/26pin_4k.yaml) | Physical D connector functions, ETB, VR, CAN, grounds, and buttons. |
| UAEFI-SRC-004 | [`connectors/generated_board_pin_names.h`](https://github.com/rusefi/rusefi/blob/bcf8b7e166f6a05ede58e9e1763407d15e2d4333/firmware/config/boards/hellen/super-uaefi/connectors/generated_board_pin_names.h) | Generated connector-to-platform-symbol associations, including D24-D26. |
| UAEFI-SRC-005 | [`board_configuration.cpp`](https://github.com/rusefi/rusefi/blob/bcf8b7e166f6a05ede58e9e1763407d15e2d4333/firmware/config/boards/hellen/super-uaefi/board_configuration.cpp) | Default sensor, trigger, ETB, main-relay, and fuel-pump assignments. |
| UAEFI-SRC-006 | [`hellen_mm100_meta.h`](https://github.com/rusefi/rusefi/blob/bcf8b7e166f6a05ede58e9e1763407d15e2d4333/firmware/config/boards/hellen_mm100_meta.h) | Platform-symbol resolution to MCU pins and ADC channels. |
| UAEFI-SRC-007 | [`docs/schematic-notes.md`](https://github.com/rusefi/rusefi/blob/bcf8b7e166f6a05ede58e9e1763407d15e2d4333/firmware/config/boards/hellen/super-uaefi/docs/schematic-notes.md) | Rev C schematic extraction, cross-check notes, driver options, C32 discrepancy, and A6/A15 summary inconsistency. |

UAEFI-SRC-007 records `docs/super-uaefi-c-schematic.pdf` as a 28-page,
KiCad-generated schematic, Rev C, dated 2026-04-29. It states that the
connector mapping was cross-checked against the YAML and firmware sources.

### Public hardware documentation

| Evidence ID | Pinned upstream source | Use and limitation |
| --- | --- | --- |
| UAEFI-SRC-008 | [`super-uaEFI.md`](https://github.com/rusefi/rusefi_documentation/blob/a7c3e7116502c70f1a69faae09e204c34fe04b3c/super-uaEFI.md) at [`a7c3e7116502c70f1a69faae09e204c34fe04b3c`](https://github.com/rusefi/rusefi_documentation/commit/a7c3e7116502c70f1a69faae09e204c34fe04b3c) | Public capability summary and hardware-documentation context. It links schematic Rev B and does not identify the project unit's revision. |

Sources were accessed on 2026-08-26. The firmware/pinout revision is the
controlling static source for this allocation. Public feature summaries do not
override cavity-level YAML or firmware evidence.

## 5. Hardware-revision discrepancy

**Status: Unverified**

The firmware repository's pinned schematic notes describe Super uaEFI
schematic Rev C, dated 2026-04-29, with 28 pages and a connector/pin mapping
cross-check. The pinned public hardware document links the
[Rev B schematic PDF](https://github.com/rusefi/rusefi_documentation/blob/a7c3e7116502c70f1a69faae09e204c34fe04b3c/Hardware-files/Hellen/super-uaefi-b-schematic.pdf).
The PDF was retrieved during reconciliation. The original Rev C PDF remains
unlocated. Neither source has been matched to the delivered build.

The delivered uaEFI SUPER has since been inspected sufficiently to observe
visible physical markings consistent with the Super uaEFI / mega-uaEFI
family, `mega-uaEFI 0.3`, Rev B. This narrows the physical identity evidence
from completely unknown to observed board/revision marking evidence.

The observed Rev B / `mega-uaEFI 0.3` marking does not by itself prove that
every Rev B schematic, BOM, pin definition, or build option applies exactly to
the delivered unit, nor does it silently resolve differences against the
pinned Rev C schematic notes. Applicable schematic/pinout/build-option
matching remains Unverified. This discrepancy remains part of HG-01 and
continues to block hardware acceptance.

### A6/A15 platform-symbol and summary inconsistency

**Status: Confirmed**

Classification: Upstream documentation inconsistency.

The pinned sources preserve the following distinct definitions:

- `connectors/60pin.yaml` defines A6 as
  `MM100_IN_O2S2_ANALOG` and A15 as `MM100_IN_AUX1_ANALOG` / TPS2.
- `hellen_mm100_meta.h` defines `MM100_IN_O2S2` as PA1,
  `MM100_IN_O2S2_ANALOG` as `EFI_ADC_1`, `MM100_IN_AUX1` as PB0, and
  `MM100_IN_AUX1_ANALOG` as `EFI_ADC_8`.
- `board_configuration.cpp` assigns TPS2 using
  `MM100_IN_AUX1_ANALOG`.

The summary table in pinned `schematic-notes.md` is inconsistent with that
chain: it shows A15/TPS2 as PA1 while also showing A6 as PA1 and notes shared
metadata history. Later in the same file, the input mapping records `IN_O2S2`
as PA1 and `IN_AUX1` as PB0.

This is classified as an upstream documentation inconsistency, not a physical
Stage 1 allocation conflict. The project allocation follows the pinned
connector YAML, `hellen_mm100_meta.h`, and board firmware:

- A6 = independent auxiliary analog path / `MM100_IN_O2S2_ANALOG`;
- A15 = TPS2 / `MM100_IN_AUX1_ANALOG`.

The proposed simultaneous use of A6 and A15 therefore does not currently
create an identified static resource conflict. Because A15 is a DBW feedback
channel and A6 is proposed for a safety input, the physical delivered ECU must
still be checked under HG-01 before either channel is accepted. Neither cavity
is assigned `CONFLICT`; C32 remains the only cavity explicitly marked
`CONFLICT` / `DO NOT USE`.

## 6. Stage 1 working definition

The accepted later project direction used by this feasibility record requires:

- DBW from the first engine-control implementation;
- crank-only synchronization initially;
- semi-sequential injection initially;
- wasted-spark ignition initially;
- open-loop fueling initially;
- no dependency on cam synchronization;
- no dependency on closed-loop lambda; and
- no dependency on knock control.

The owner-reported 2022 MT-10 throttle-body assembly remains the working
baseline and primary integration candidate, so Stage 1 must provide APS1,
APS2, TPS1, TPS2, ETB motor positive/negative control, DBW plausibility, and a
defined safe-state path. [COMP-0005](../components/COMP-0005-2022-mt10-throttle-body-assembly.md)
remains `Status: Unverified`; this record does not accept it or DBW.

### Historical traceability

[RESEARCH-0001](RESEARCH-0001-engine-management-platform.md) and
[RESEARCH-0002](RESEARCH-0002-level-1-io-and-trigger-requirements.md) contain
historical text that permits cable throttle initially or treats DBW as a
future option. The [August 26 feasibility record](https://github.com/servermannen/XJ900S-OEM-Plus/commit/d028b4b)
describes the later Stage 1 direction as accepted and requires DBW because
the MT-10 electronic throttle-body assembly is the working integration baseline. That recorded
direction and its status are preserved. **Status: Unverified** for the
original approval artifact, date, and scope of the Stage 1 direction.
The [first-start DBW requirements](../requirements/dbw-first-start-requirements.md)
remain a Proposal. Component, interface, implementation, and first-start
acceptance require their own evidence and review.

## 7. Super uaEFI connector architecture

The allocation accounts for 120 physical cavities. The pinned YAML defines
108 unique numbered cavity entries. Eleven omitted cavities are unallocated
in the project table, and the remaining omission is C32, recorded as
`CONFLICT` / `DO NOT USE`. C15 is defined in YAML and reserved for
programming or service.

| Connector | Physical range | Count | Principal reviewed roles |
| --- | --- | ---: | --- |
| A | A1-A34 | 34 | Analog/event inputs, +5 V references, and GNDA returns. |
| B | B1-B26 | 26 | Ignition, injector and low-side outputs, +5 V, GNDA, power ground, digital/FLEX, and MAP. |
| C | C1-C34 | 34 | Key-voltage sense, switched/permanent power, WBO2, USB, EGT, grounds, hot low-sides, blanks, and C32 discrepancy. |
| D | D1-D26 | 26 | WBO1, two DC bridges, knock, two VR paths, grounds, CAN, high side, switched power, and buttons. |
| **Total** | **A-D** | **120** | **Complete physical connector set reviewed in this record.** |

`Allocation status: PASS` below means only that the proposed use occupies a
reviewed physical cavity with no identified static Stage 1 collision.

## 8. Stage 1 functional I/O allocation

Expected electrical values remain Unverified unless the upstream physical
function itself states a supply category. Safe states in this table are
proposals requiring technical review and fault-injection evidence.

| Function | Source component | Signal type | Expected voltage/current | Safe state | Super uaEFI connector | Physical cavity | Firmware/hardware name | Required pull-up/pull-down/conditioning | Failure behavior | Stage 1 required / future reserved | Allocation status | Evidence status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CKP | XJ900S original pickup | Passive VR candidate | Yamaha waveform, polarity and amplitude Unverified | Stop injection and ignition; de-energize pump after validated timeout | D | D10/D11 | `VR_9924-` / `VR_9924+`; positive path to `MM100_UART8_TX` | MAX9924 conditioning; polarity and any optional damping Unverified | Loss/invalid sequence must not command fuel or ignition | Stage 1 Required | PASS | Upstream path Confirmed; Yamaha compatibility Unverified; allocation Proposal |
| APS1 | Tracer 9 DBW grip candidate | Analog position | Candidate transfer curve and electrical limits Unverified | Remove ETB drive for implausible/invalid redundant demand | A | A13 | `MM100_IN_PPS_ANALOG` / PPS1 | Candidate-specific interface Unverified | Redundant-pair plausibility and fault response required | Stage 1 Required | PASS | Upstream pin Confirmed; candidate interface Unverified; allocation Proposal |
| APS2 | Tracer 9 DBW grip candidate | Analog position | Candidate transfer curve and electrical limits Unverified | Remove ETB drive for implausible/invalid redundant demand | A | A7 | `MM100_IN_AUX2_ANALOG` / PPS2 | Candidate-specific interface Unverified | Redundant-pair plausibility and fault response required | Stage 1 Required | PASS | Upstream pin Confirmed; candidate interface Unverified; allocation Proposal |
| TPS1 | 2022 MT-10 throttle-body candidate | Analog position | Candidate transfer curve and electrical limits Unverified | Remove ETB drive for implausible/invalid redundant feedback | A | A5 | `MM100_IN_TPS_ANALOG` / TPS1 | Candidate-specific interface Unverified | Redundant-pair plausibility and fault response required | Stage 1 Required | PASS | Upstream pin Confirmed; candidate interface Unverified; allocation Proposal |
| TPS2 | 2022 MT-10 throttle-body candidate | Analog position | Candidate transfer curve and electrical limits Unverified | Remove ETB drive for implausible/invalid redundant feedback | A | A15 | `MM100_IN_AUX1_ANALOG` / TPS2 | Candidate-specific interface Unverified | Redundant-pair plausibility and fault response required | Stage 1 Required | PASS | Upstream pin Confirmed; candidate interface Unverified; allocation Proposal |
| ETB | 2022 MT-10 throttle-body servo candidate | Bidirectional DC motor | Motor running, transient and stall current Unverified | De-energize bridge; throttle returns to validated mechanical safe position | D | D6/D7 | `DC1-` / `DC1+`; TLE9201SG H-bridge; default `etbFunctions[0] = DC_Throttle1` | H-bridge is upstream-conditioned; fuse/current/thermal strategy open | Fault must remove unsafe drive and enter defined DBW safe state | Stage 1 Required | PASS | Upstream bridge/default Confirmed; motor/thermal suitability Unverified; allocation Proposal |
| MAP | Two separate pressure-sensor candidates: MT-10 throttle-body-associated pressure-sensor candidate and loose Yamaha `1WS-82380-00-00` candidate | ECU-side analog MAP/load input capability; candidate sensor identity, electrical interface, and calibration all unresolved | ECU B26 input capability identified upstream; candidate sensor supply, output range, pressure range, and transfer function Unverified | Defined degraded response; no value invented | B | B26 | `MM100_IN_MAP1_ANALOG` / MAP | B16 +5 V and B23 GNDA exist as proposed uaEFI resources only; no Yamaha sensor compatibility inferred | Missing/invalid response and substitution policy Unverified | Stage 1 Required | PASS | Upstream MAP input path Confirmed; candidate identities/interfaces/calibrations Unverified; allocation Proposal |
| IAT | Purchased Yamaha B5Y temperature-sensor candidate | Resistive/analog temperature candidate | Exact identity and calibration Unverified | Defined bounded fault response; no value invented | A | A12 | `MM100_IN_IAT_ANALOG` / IAT | Upstream default analog-temperature pull-up path; candidate calibration Unverified | Open/short/plausibility handling required | Stage 1 Required | PASS | Upstream pin Confirmed; sensor identity/calibration Unverified; allocation Proposal |
| Engine temperature | Sensor not selected | Analog temperature candidate | Sensor and range Unverified | Defined bounded fault response; no value invented | A | A11 | `MM100_IN_CLT_ANALOG` / CLT-labelled input | Upstream default analog-temperature pull-up path; air-cooled sensor/location open | Open/short/plausibility handling required | Stage 1 Required | PASS | Upstream pin Confirmed; sensor/location Proposal and Unverified |
| Injector 1 | Injector not selected | Low-side injector output | Impedance, current and dead time Unverified | Command disabled for shutdown/critical fault | B | B13 | `MM100_INJ1` | Driver compatibility, flyback, fuse and power architecture Unverified | No unintended fuel command; diagnostic response required | Stage 1 Required | PASS | Upstream output Confirmed; injector compatibility Unverified; allocation Proposal |
| Injector 2 | Injector not selected | Low-side injector output | Impedance, current and dead time Unverified | Command disabled for shutdown/critical fault | B | B12 | `MM100_INJ2` | Driver compatibility, flyback, fuse and power architecture Unverified | No unintended fuel command; diagnostic response required | Stage 1 Required | PASS | Upstream output Confirmed; injector compatibility Unverified; allocation Proposal |
| Injector 3 | Injector not selected | Low-side injector output | Impedance, current and dead time Unverified | Command disabled for shutdown/critical fault | B | B11 | `MM100_INJ3` | Driver compatibility, flyback, fuse and power architecture Unverified | No unintended fuel command; diagnostic response required | Stage 1 Required | PASS | Upstream output Confirmed; injector compatibility Unverified; allocation Proposal |
| Injector 4 | Injector not selected | Low-side injector output | Impedance, current and dead time Unverified | Command disabled for shutdown/critical fault | B | B10 | `MM100_INJ4` | Driver compatibility, flyback, fuse and power architecture Unverified | No unintended fuel command; diagnostic response required | Stage 1 Required | PASS | Upstream output Confirmed; injector compatibility Unverified; allocation Proposal |
| Wasted-spark bank 1 | Ignition architecture not selected | Logic/smart-coil output by default | Coil/igniter current and dwell Unverified | No-spark command state | B | B2 | `MM100_IGN1` | Default logic output; onboard IGBT option or external igniter remains open | No unintended spark; loss and driver fault handling required | Stage 1 Required | PASS | Upstream default Confirmed; XJ coil compatibility Unverified; allocation Proposal |
| Wasted-spark bank 2 | Ignition architecture not selected | Logic/smart-coil output by default | Coil/igniter current and dwell Unverified | No-spark command state | B | B3 | `MM100_IGN2` | Default logic output; onboard IGBT option or external igniter remains open | No unintended spark; loss and driver fault handling required | Stage 1 Required | PASS | Upstream default Confirmed; XJ coil compatibility Unverified; allocation Proposal |
| Fuel-pump relay | Relay/interface not selected | Low-side relay control | Relay current/interface Unverified | Relay de-energized where shutdown is required | C | C31 | `MM100_OUT_PWM2` / LS4; default `fuelPumpPin` | External relay, flyback, protection and fuse design Unverified | Prime/run/stall/fault timeout behavior requires validation | Stage 1 Required | PASS | Upstream pin/default Confirmed; vehicle interface Unverified; allocation Proposal |
| Main-relay control | Relay/interface not selected | Always-hot-capable low-side relay control | Relay current/interface Unverified | Defined power-down sequence; no unintended maintained actuation | C | C30 | `MM100_IGN7` / LS5_HOT; default `mainRelayPin` | External relay, flyback, protection and fuse design Unverified | Startup, shutdown and controller-reset behavior requires validation | Stage 1 Required | PASS | Upstream pin/default Confirmed; vehicle interface Unverified; allocation Proposal |
| Ignition/key voltage sense | XJ900S key circuit | Analog battery-voltage sense | Upstream 12 V input category; XJ circuit behavior Unverified | Defined key-off shutdown and brownout handling | C | C1 | `MM100_IN_VBATT` | Board input conditioning upstream-defined; XJ interface/protection requires validation | Missing/implausible state must not create unsafe output | Stage 1 Required | PASS | Upstream input Confirmed; XJ interface Unverified; allocation Proposal |
| Permanent battery supply | Protected battery feed not designed | Permanent +12 V supply | Upstream `+12v Bat+`; load and transients Unverified | External protection isolates foreseeable faults | C | C26 | `+12v Bat+ (Hot all times)` | External fusing, reverse-polarity/transient protection and wiring design open | Loss/brownout/recovery behavior requires validation | Stage 1 Required | PASS | Upstream cavity Confirmed; protection design Proposal/Unverified |
| ETB/H-bridge switched supply | Main-relay-fed supply not designed | Switched +12 V input | Upstream switched +12 V category; current/thermal demand Unverified | Supply removed on critical shutdown | C | C10 | `+12v from main relay (ecu input to feed h-bridges)` | Fuse, conductor, relay and current strategy open | Loss or fault must remove unsafe ETB drive | Stage 1 Required | PASS | Upstream cavity Confirmed; fuse/current strategy Proposal/Unverified |
| Engine stop | XJ900S engine-stop switch | Switched input candidate | Switch voltage/interface Unverified | Stop or inhibit engine operation under validated logic | D | D24 | `BUTTON1`; metadata `MM100_IN_CRANK` | External interface, active state, pull and protection Unverified | Open/short/stuck and startup-state behavior required | Stage 1 Required | PASS | Physical BUTTON1 Confirmed; project use Proposal; XJ interface Unverified |
| Sidestand | XJ900S sidestand switch | Switched input candidate | Electrical interface Unverified | Defined safety response under accepted interlock logic | D | D25 | `BUTTON2`; metadata `MM100_IN_CAM` | External interface, active state, pull and protection Unverified | Open/short/stuck behavior and running/start distinction required | Stage 1 Required | PASS | Physical BUTTON2 Confirmed; project use Proposal; XJ interface Unverified |
| Neutral | XJ900S neutral switch | Switched input candidate | Electrical interface Unverified | Defined state/diagnostic response | D | D26 | `BUTTON3` / `MM100_IN_D4` | External interface, active state, pull and protection Unverified | Open/short/stuck behavior and interlock interaction required | Stage 1 Required | PASS | Physical BUTTON3 Confirmed; project use Proposal; XJ interface Unverified |
| Clutch | XJ900S clutch switch | Analog/digital input candidate | Electrical interface Unverified | Defined state/diagnostic response | A | A16 | `MM100_IN_AUX3`; analog/digital, no pull | External pull/conditioning and protection open | Open/short/stuck behavior and interlock interaction required | Stage 1 Required | PASS | Upstream no-pull input Confirmed; project use Proposal; XJ interface Unverified |
| Tip-over | Sensor not selected | Independent direct analog safety input candidate | Sensor voltage/interface Unverified | Level 1 shutdown of ETB, injectors, ignition and fuel pump; deliberate recovery | A | A6 | `MM100_IN_O2S2_ANALOG`; AIN2 with 500K pulldown | Sensor selection, interface, thresholds and diagnostics open | Disconnected/short/stuck/frozen behavior must be validated | Stage 1 Required safety function | PASS | Upstream input/pulldown Confirmed; sensor and project implementation Proposal/Unverified |
| CAN to Level 2 | Level 2 not selected | Differential CAN | Physical layer is upstream-defined; project network details Unverified | Level 1 remains autonomous if CAN is lost | D | D18/D19 | CAN Low / CAN High | Termination, topology, protection, protocol and timeouts open | Loss/invalid/stale data must not transfer Level 1 authority | Stage 1 interface | PASS | Upstream CAN cavities Confirmed; project interface Proposal |

The on-hand B5Y module candidate gains no Level 1 shutdown authority in this
record. Its interface, protocol, startup diagnostics, stale-data behavior,
failure handling, and functional suitability have not been validated.

## 9. Full 120-pin cavity map

Every row below is one physical cavity. Blank cavities remain blank; no
function is invented. `RESERVED` preserves a resource without accepting a
future use.

### Connector A — 34 cavities

| Cavity | Upstream physical function | Current XJ900S project allocation | Allocation state |
| --- | --- | --- | --- |
| A1 | +5 V HALL1 sensor | Future active-sensor supply reserve | RESERVED |
| A2 | +5 V HALL2 sensor | Future cam sensor supply reserve | RESERVED |
| A3 | +5 V HALL3 sensor | Future active-sensor supply reserve | RESERVED |
| A4 | +5 V DIN sensor | Candidate direct safety-sensor supply | PASS |
| A5 | Universal analog input; suggested TPS1 | MT-10 TPS1 | PASS |
| A6 | Auxiliary analog input 2; 500K pulldown | Proposed independent direct tip-over input | PASS |
| A7 | Universal analog input; suggested PPS2 | APS2 | PASS |
| A8 | VSS / HALL1 sensor | Future event-input reserve | RESERVED |
| A9 | CAM sensor exhaust / HALL3 | Future event/SENT reserve | RESERVED |
| A10 | +5 V | TPS/reference supply | PASS |
| A11 | ECT/CLT temperature input | Proposed air-cooled-engine temperature input | PASS |
| A12 | IAT sensor input | IAT candidate | PASS |
| A13 | Universal analog input; suggested PPS1 | APS1 | PASS |
| A14 | Auxiliary analog input 1; 500K pulldown | Future analog-input reserve | RESERVED |
| A15 | Universal analog input; suggested TPS2 | MT-10 TPS2 | PASS |
| A16 | Analog/digital input; no pull | Proposed clutch input | PASS |
| A17 | CAM sensor intake / HALL2 | Future cam input reserve | RESERVED |
| A18 | +5 V | APS/reference supply | PASS |
| A19 | +5 V | Future sensor-supply reserve | RESERVED |
| A20 | +5 V | Future sensor-supply reserve | RESERVED |
| A21 | +5 V | Future sensor-supply reserve | RESERVED |
| A22 | +5 V | Future sensor-supply reserve | RESERVED |
| A23 | GNDA analog/sensor ground | TPS return | PASS |
| A24 | GNDA analog/sensor ground | APS return | PASS |
| A25 | GNDA analog/sensor ground | Engine-temperature return | PASS |
| A26 | GNDA analog/sensor ground | IAT return | PASS |
| A27 | GNDA analog/sensor ground | Tip-over return | PASS |
| A28 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| A29 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| A30 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| A31 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| A32 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| A33 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| A34 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |

### Connector B — 26 cavities

| Cavity | Upstream physical function | Current XJ900S project allocation | Allocation state |
| --- | --- | --- | --- |
| B1 | Coil 7 unused | None | UNALLOCATED |
| B2 | Smart ignition coil 1 / IGN1 | Wasted-spark ignition bank 1 | PASS |
| B3 | Smart ignition coil 2 / IGN2 | Wasted-spark ignition bank 2 | PASS |
| B4 | Smart ignition coil 3 / IGN3 | Future sequential-ignition reserve | RESERVED |
| B5 | Smart ignition coil 4 / IGN4 | Future sequential-ignition reserve | RESERVED |
| B6 | Smart ignition coil 5 / IGN5 | Future sequential-ignition reserve | RESERVED |
| B7 | Smart ignition coil 6 / IGN6 | Future sequential-ignition reserve | RESERVED |
| B8 | Injector 6 / INJ6 | Future injector-output reserve | RESERVED |
| B9 | Injector 5 / INJ5 | Future injector-output reserve | RESERVED |
| B10 | Injector 4 / INJ4 | Injector 4 | PASS |
| B11 | Injector 3 / INJ3 | Injector 3 | PASS |
| B12 | Injector 2 / INJ2 | Injector 2 | PASS |
| B13 | Injector 1 / INJ1 | Injector 1 | PASS |
| B14 | Coil 8 unused | None | UNALLOCATED |
| B15 | Power/chassis ground | ECU power/chassis ground | PASS |
| B16 | +5 V | Proposed MAP supply resource only; candidate sensor supply requirement Unverified | PASS |
| B17 | +5 V | Future sensor-supply reserve | RESERVED |
| B18 | Injector 8 / SPI2_SCK-backed output | Future injector-output reserve | RESERVED |
| B19 | Injector 7 / SPI2_CS-backed output | Future injector-output reserve | RESERVED |
| B20 | Low-Side 1 output | Future low-side reserve | RESERVED |
| B21 | Low-Side 2 output | Future low-side reserve | RESERVED |
| B22 | Low-Side 3 output | Future low-side reserve | RESERVED |
| B23 | GNDA analog/sensor ground | Proposed MAP return resource only; candidate sensor ground/reference Unverified | PASS |
| B24 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| B25 | Digital input / FLEX fuel sensor | Future digital/event-input reserve | RESERVED |
| B26 | MAP signal / MAP1 analog | ECU-side MAP analog input capability; candidate sensor signal compatibility Unverified | PASS |

### Connector C — 34 cavities

| Cavity | Upstream physical function | Current XJ900S project allocation | Allocation state |
| --- | --- | --- | --- |
| C1 | Ignition switch / battery-voltage analog input | Ignition/key voltage sense | PASS |
| C2 | +12 V from main-relay output | Future switched-supply reserve | RESERVED |
| C3 | WBO2 SWD programming access | WBO2 reserve | RESERVED |
| C4 | WBO2 SWC programming access | WBO2 reserve | RESERVED |
| C5 | WBO2 Vs (Un) | WBO2 reserve | RESERVED |
| C6 | WBO2 CalR | WBO2 reserve | RESERVED |
| C7 | WBO2 Ip | WBO2 reserve | RESERVED |
| C8 | WBO2 Vs/Ip (Vm) | WBO2 reserve | RESERVED |
| C9 | WBO2 heater negative | WBO2 reserve | RESERVED |
| C10 | +12 V from main relay; H-bridge feed input | ETB/H-bridge switched supply | PASS |
| C11 | Fused +12 V from main-relay output / auxiliary daisy chain | Future switched-supply reserve | RESERVED |
| C12 | USB VBUS | Service/diagnostics | PASS |
| C13 | USB D- | Service/diagnostics | PASS |
| C14 | USB D+ | Service/diagnostics | PASS |
| C15 | PROG button | Programming/service reserve | RESERVED |
| C16 | Blank; no YAML function | None | UNALLOCATED |
| C17 | Blank; no YAML function | None | UNALLOCATED |
| C18 | Fused +12 V from main-relay output / auxiliary daisy chain | Future switched-supply reserve | RESERVED |
| C19 | Blank; no YAML function | None | UNALLOCATED |
| C20 | Blank; no YAML function | None | UNALLOCATED |
| C21 | Power/chassis ground | ECU power/chassis ground | PASS |
| C22 | Power/chassis ground | ECU power/chassis ground | PASS |
| C23 | Blank; no YAML function | None | UNALLOCATED |
| C24 | Blank; no YAML function | None | UNALLOCATED |
| C25 | Blank; no YAML function | None | UNALLOCATED |
| C26 | +12 V Bat+, hot at all times | Permanent protected battery supply | PASS |
| C27 | EGT positive input | Future EGT reserve | RESERVED |
| C28 | EGT negative input | Future EGT reserve | RESERVED |
| C29 | Low-Side 6 HOT / IGN8; YAML describes fuel-relay-capable output | Future hot low-side reserve | RESERVED |
| C30 | Low-Side 5 HOT / IGN7; main-relay control output | Main-relay control | PASS |
| C31 | Low-Side 4 / PWM2; firmware default fuel-pump pin | Fuel-pump relay control | PASS |
| C32 | No YAML function; schematic extraction reports `IN_KNOCK2` | DO NOT USE until upstream discrepancy is resolved | CONFLICT |
| C33 | Blank; no YAML function | None | UNALLOCATED |
| C34 | Blank; no YAML function | None | UNALLOCATED |

### Connector D — 26 cavities

| Cavity | Upstream physical function | Current XJ900S project allocation | Allocation state |
| --- | --- | --- | --- |
| D1 | WBO1 Vs (Un) | WBO1 reserve | RESERVED |
| D2 | WBO1 Vs/Ip (Vm) | WBO1 reserve | RESERVED |
| D3 | WBO1 heater negative | WBO1 reserve | RESERVED |
| D4 | DC2- output | Future DC2 reserve | RESERVED |
| D5 | DC2+ output | Future DC2 reserve | RESERVED |
| D6 | DC1- output | MT-10 ETB motor negative | PASS |
| D7 | DC1+ output | MT-10 ETB motor positive | PASS |
| D8 | WBO1 CalR | WBO1 reserve | RESERVED |
| D9 | Knock-sensor input | Future knock reserve | RESERVED |
| D10 | VR_9924 negative input | XJ CKP negative candidate | PASS |
| D11 | VR_9924 positive input / `MM100_UART8_TX` | XJ CKP positive candidate | PASS |
| D12 | VR_DISCRETE negative input | Future trigger/phase reserve | RESERVED |
| D13 | VR_DISCRETE positive input / `MM100_UART8_RX` | Future trigger/phase reserve | RESERVED |
| D14 | WBO1 SWC programming access | WBO1 reserve | RESERVED |
| D15 | WBO1 Ip | WBO1 reserve | RESERVED |
| D16 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| D17 | Power/chassis ground | ECU power/chassis ground | PASS |
| D18 | CAN bus Low | Level 2 CAN Low | PASS |
| D19 | CAN bus High | Level 2 CAN High | PASS |
| D20 | High-side high-current output | Future high-side reserve | RESERVED |
| D21 | WBO1 SWD programming access | WBO1 service reserve | RESERVED |
| D22 | +12 V from main-relay output | Future switched-supply reserve | RESERVED |
| D23 | GNDA analog/sensor ground | Future sensor-return reserve | RESERVED |
| D24 | BUTTON1 sensor; metadata `MM100_IN_CRANK` | Proposed engine-stop input | PASS |
| D25 | BUTTON2 sensor; metadata `MM100_IN_CAM` | Proposed sidestand input | PASS |
| D26 | BUTTON3 input / `MM100_IN_D4` | Proposed neutral input | PASS |

## 10. Power, ground and 5 V reference allocation

**Status: Proposal**

| Class | Proposed Stage 1 cavities | Boundary |
| --- | --- | --- |
| Permanent battery supply | C26 | Upstream function is hot-at-all-times +12 V. External fusing, wire sizing, transient/reverse-polarity protection, and isolation are not designed or accepted. |
| Key/ignition sense | C1 | Upstream function is an ignition-switch/battery-voltage analog input. The XJ interface remains Unverified. |
| ETB/H-bridge switched supply | C10 | Upstream function feeds the H-bridges from main-relay +12 V. Fuse, relay, current and thermal strategy remain open. |
| +5 V references | A4 direct safety-sensor candidate; A10 TPS; A18 APS; B16 proposed MAP resource | Each named cavity is identified as +5 V in the pinned YAML. This does not establish sensor compatibility, supply requirement, supply grouping, current budget, independence, or fault containment. |
| GNDA sensor returns | A23 TPS; A24 APS; A25 engine temperature; A26 IAT; A27 tip-over; B23 proposed MAP resource | Each named cavity is identified as GNDA in the pinned YAML. Final reference routing, candidate sensor ground/reference architecture, shared-fault analysis, and shielding remain open. |
| Power/chassis grounds | B15, C21, C22, D17 | These are upstream power/chassis grounds and are not relabelled as sensor grounds. Final conductor sizing, topology, bonding, and voltage-drop criteria remain open. |

The static mapping separates GNDA from power/chassis ground. It does not
accept a grounding, protection, or harness architecture.

The [engine-management sensor evidence](evidence/RESEARCH-0007-engine-management-sensor-evidence.md)
register separates candidate acquisition, donor specifications, unidentified
sensor interfaces and delivered-unit verification.

### MAP candidate reconciliation

**Status: Unverified**

Recent project discussion identifies two physically separate pressure-sensor
candidates relevant to the proposed MAP function:

- the MT-10 throttle-body-associated pressure-sensor candidate recorded in
  [COMP-0005](../components/COMP-0005-2022-mt10-throttle-body-assembly.md);
  and
- the separate loose Yamaha `1WS-82380-00-00` pressure-sensor candidate
  recorded in
  [COMP-0011](../components/COMP-0011-yamaha-1ws-82380-00-00-pressure-sensor-candidate.md).

This record does not select either candidate. Evidence about one candidate
shall not be propagated to the other. Identical-looking housings, physical
fit, or a plausible sensor voltage do not establish electrical equivalence,
pressure range, transfer function, calibration, or uaEFI compatibility.

B26 / `MM100_IN_MAP1_ANALOG` remains an ECU-side MAP analog input capability
and proposed allocation. B16 +5 V and B23 GNDA remain proposed uaEFI resources
only. They do not establish that either Yamaha candidate requires 5 V, uses
that ground/reference architecture, has a compatible output range, or has a
known transfer function.

MAP acceptance remains blocked until exact sensor identity, connector
identity, pinout, supply/reference requirement, ground/reference architecture,
output voltage range, pressure units/range, absolute-versus-gauge behavior,
atmospheric behavior, fault behavior, plausibility, ECU ADC/input range,
rusEFI calibration implementation, power-up behavior, wiring protection, and
retained validation evidence are established under a technically reviewed
method. No powered sensor test is authorized from generic three-pin automotive
sensor assumptions.

The December 30 recovery of archive photos and procurement evidence is
recorded in the [sensor evidence companion](evidence/RESEARCH-0007-engine-management-sensor-evidence.md#oxygen-sensing-and-wideband).
The earlier discussion below preserves the original technical boundaries.

### O2 / lambda candidate reconciliation

**Status: Unverified**

**Review: Technical Review Required**

Recent project discussion identifies one or more existing donor O2 / lambda
sensor candidates reported as physically/project-observed. The retained
identifiers are:

- visible/project-observed marking `2CR-10`;
- visible/project-observed marking `270 0101722`;
- candidate Yamaha identifier `2CR-8592A-20-00`, retained here as
  project-supplied / Unverified rather than authoritative Yamaha evidence.

The compact form `2700101722` is retained only as a search/normalization key
for the spaced marking `270 0101722`; it is not separately established as a
visible marking.

The repository search for this reconciliation found no earlier retained
authoritative Yamaha application evidence for `2CR-8592A-20-00`, no retained
source that confirms an official donor application for the observed markings,
and no retained direct `DENSO` marking or manufacturer document. Therefore
DENSO manufacturer identity remains Unverified in this record. The `2CR-10`
and `270 0101722` markings are preserved only as reported physical/project
observations; they do not establish Yamaha application, manufacturer, sensor
technology, heater architecture, wire count, pinout, connector identity,
signal type, switching behavior, or controller compatibility.

Recent project discussion has treated the existing donor sensor candidate(s)
as likely conventional heated narrowband oxygen sensors. That remains an
Unverified project interpretation: the retained evidence in this record does
not confirm exact sensor technology, heater architecture, wire count,
switching behavior, four-wire architecture, heater resistance/current,
switching-voltage range, stoichiometric switching behavior, exhaust
application, or any electrical pinout for the donor O2 sensor candidate(s),
and it does not establish LSU/wideband architecture.

The Super uaEFI WBO1 and WBO2 cavity resources documented in this record are
wideband-controller resources. Availability of those resources does not make
the existing donor O2 sensor candidate(s) compatible with WBO1/WBO2. A
conventional heated narrowband sensor cannot be treated as an LSU 4.9 sensor
merely because it has a heater or multiple wires. Wideband controller
compatibility is separate from narrowband sensor input compatibility, and no
existing donor O2 sensor is accepted for uaEFI WBO use by this task.

**Status: Proposal**

If true wideband lambda is required for calibration, monitoring, or later
closed-loop fuel control, a sensor/controller architecture compatible with
the Super uaEFI WBO implementation must be established. Bosch LSU 4.9 remains
a project-discussed candidate direction only. Exact LSU 4.9 sensor variant,
Bosch part number, connector, calibration resistor details, heater
resistance/current, pump-cell calibration, controller calibration, exhaust
bung geometry, installation location, and final acceptance remain open.

Stage 1 remains open-loop initially and has no closed-loop lambda dependency.
Future wideband implementation shall not become a hidden prerequisite for
initial reliable Level 1 operation unless a later accepted decision changes
that architecture.

No powered O2/lambda sensor testing is authorized until sensor technology,
pinout, heater requirements, signal/controller interface, current-limited and
protected method, stop conditions, and technical review are documented.

## 11. DBW allocation

**Status: Proposal**

APS1/APS2 use A13/A7, TPS1/TPS2 use A5/A15, and DC1 uses D6/D7. The board
default assigns the same four analog functions and
`etbFunctions[0] = DC_Throttle1`. The pinned schematic notes identify two
TLE9201SG H-bridges and logic/PWM control.

Static pin availability does not establish candidate pinout, reference
voltage, channel independence, transfer direction, correlation, plausibility
thresholds, servo current, fuse margin, PCB thermal margin, mechanical safe
position, or safe-state behavior. HG-02 and HG-03 remain OPEN. Direct throttle
authority remains Level 1; Level 2 CAN cannot command or become required for
basic DBW operation.

## 12. Trigger allocation

**Status: Proposal**

D24 is **not** the Stage 1 physical crank VR input. The generated metadata
associates D24 with the platform symbol `MM100_IN_CRANK`, but the physical
connector definition identifies D24 as `BUTTON1`. That naming discrepancy is
preserved rather than silently normalized.

The Super uaEFI default crank path is the MAX9924-conditioned input:

- D10 = `VR_9924-`;
- D11 = `VR_9924+`, mapped to `MM100_UART8_TX`; and
- `board_configuration.cpp` assigns
  `triggerInputPins[0] = Gpio::MM100_UART8_TX` with the source comment
  `VR2 max9924 is the safer default`.

D10/D11 are therefore the current physical Stage 1 CKP candidate for the
original XJ900S pickup. This is a proposed allocation, not evidence that the
pickup is a compatible VR source. Yamaha waveform, polarity, amplitude, air
gap, noise, decoder stability, and loss-of-sync behavior remain Unverified
under HG-04. D12/D13 and the HALL resources remain reserved for later trigger
or phase evaluation.

## 13. Injection and ignition allocation

**Status: Proposal**

B13/B12/B11/B10 provide four separate injector outputs for the proposed
semi-sequential Stage 1 configuration. Static output count is sufficient, but
injector identity, impedance, current, flow, pressure, dead time, power,
fusing, flyback and thermal compatibility remain Unverified under HG-06.
The [fuel-system research record](RESEARCH-0016-fuel-system-and-supply.md#level-1-interfaces-faults-and-traceability)
links donor and delivered injector evidence, the C31 relay command and the
separate original XJ fuel-pump circuit to the existing Level 1 requirements
and hardware gates.

B2/B3 provide two ignition commands for the proposed wasted-spark Stage 1
configuration. The pinned schematic notes state that the outputs are
logic-level/smart-coil outputs by default, with an onboard IGBT populate option.
Later direct inspection of the delivered PCB observed optional ignition IGBT
positions `Q841` through `Q846` not populated. Direct drive of the original XJ
coils is not confirmed. The unpopulated optional IGBT positions support
continued evaluation of the default logic-level/smart-coil output path, but do
not establish output electrical characteristics or accept any coil. Onboard
IGBT population for those positions is not present on the delivered board;
external igniters and smart coils remain open alternatives under HG-05.
Candidate smart-coil evidence gaps are tracked separately in
[RESEARCH-0009](RESEARCH-0009-smart-ignition-coil-candidate-evaluation.md).
B4-B7 remain reserved for later sequential-ignition capability.

## 14. Safety and supervisory inputs

**Status: Proposal**

- D24/BUTTON1 is proposed for engine stop, D25/BUTTON2 for sidestand,
  D26/BUTTON3 for neutral, and A16/no-pull analog/digital input for clutch.
- A6/AIN2 with its documented 500K pulldown is proposed for an independent
  direct Level 1 tip-over input.
- Actual XJ switch voltage, active states, contacts, shared circuitry, pulls,
  protection, failure states, and running-engine versus starter-permission
  behavior remain Unverified.
- A valid fall event must retain Level 1 authority over ETB, injectors,
  ignition, and fuel pump and require deliberate recovery. The direct sensor
  strategy remains open under HG-07.
- The on-hand B5Y module candidate has no shutdown authority in this
  allocation. The on-hand B5Y-marked module candidate is tracked separately in
  [COMP-0010](../components/COMP-0010-owner-observed-b5y-marked-module-candidate.md).

See the [independent fall-sensor evidence](evidence/RESEARCH-0007-engine-management-sensor-evidence.md#direct-level-1-fall-sensing)
and [Level 2 cross-level interface study](RESEARCH-0017-level-2-body-control-and-instrumentation-architecture.md#cross-level-interfaces-and-diagnostics)
for the scope of the proposed interfaces and remaining independent-shutdown
and warning verification questions.

## 15. Future reserved resources

The static allocation preserves:

- HALL/event resources and +5 V supply for future cam/phase sensing;
- B4-B7 for future sequential ignition;
- B8/B9 and B18/B19 as additional injector-capable outputs;
- both WBO interfaces;
- D9 knock input;
- A14 and other unused/reserved analog/digital resources;
- B20-B22 additional low-side outputs;
- D4/D5 DC2;
- D20 high-side output;
- EGT, switched-supply and service resources; and
- D18/D19 CAN for the Level 2 interface without transferring Level 1
  authority.

Reservation is not acceptance of a future feature or evidence that all
simultaneous electrical, thermal, firmware, or fault-containment constraints
can be satisfied.

## 16. Resource-conflict analysis

**Status: Confirmed for the static allocation only**

- No Stage 1 cavity shortage was identified.
- No Stage 1 project function is intentionally double-allocated. Differential
  pairs, motor pairs, and CAN pairs intentionally consume their two distinct
  complementary cavities.
- Sufficient physical resources remain reserved for future cam/phase.
- Sufficient ignition outputs remain reserved for future sequential ignition.
- Both WBO interfaces and the knock input remain reserved.
- Additional analog/digital inputs, low-side outputs, DC2, and a high-side
  output remain physically available or reserved.
- CAN remains available and allocated for Level 2, while Level 1 remains
  autonomous if CAN is lost.
- The A6/A15 upstream documentation inconsistency does not currently create a
  static resource conflict: the pinned YAML, platform metadata, and board
  default resolve A6 and A15 to distinct analog paths.
- C32 is an isolated upstream documentation conflict and is not used by Stage
  1. It remains `CONFLICT` / `DO NOT USE`.

| Classification | Result | Boundary |
| --- | --- | --- |
| I/O capacity | PASS | Static physical capacity only. |
| Physical pin allocation feasibility | PASS | Static cavity assignment only. |
| Resource-conflict check | PASS except unresolved upstream C32 discrepancy | C32 is excluded from project use. |
| Hardware acceptance | NOT PASSED | HG-01 through HG-07 and subsequent bench validation remain required. Harness release and first-start release remain closed. |

## 17. Seven remaining hardware/safety gates

All gates are `Status: OPEN`. Documentation review may establish a starting
point but cannot pass a gate whose criterion requires physical measurement,
controlled energization, fault injection, or bench validation.

- **Preparatory evidence:** Recover source files, compare candidate
  identities, and draft reviewed methods across all seven gates in parallel.
  Another gate's closure is unnecessary for collecting this evidence.
- **Controlled test execution:** Requires separate authorization and the
  reviewed preconditions for the specific test, including the applicable
  hardware paths, interfaces, loads, isolation, and stop conditions.
  For example, a standalone APS characterization does not require the
  whole ECU to pass HG-01. An ECU-connected test using A15 does require
  evidence for that path and its references. A test involving ETB motion
  needs verified feedback and safety controls for that setup. Integrated
  shutdown testing uses the applicable actuator and signal evidence.
- **Gate closure:** Evaluate independently against the existing pass
  criterion and retain the result and technical review. A shared
  prerequisite or combined test does not make two gates prerequisites for
  closing each other. Integrated release uses all applicable gate evidence.

| Gate | Safety relevance | Current evidence | Missing evidence | Required test/document | Pass criterion | Current result | Next action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HG-01 — Physical uaEFI SUPER hardware revision | Pinout, driver, protection and build-option applicability, including safety-relevant A6 and DBW-feedback A15 | Pinned Rev C firmware/schematic notes, connector YAML, platform metadata, board defaults, public Rev B documentation, and delivered-unit physical marking observed as `mega-uaEFI 0.3` / Rev B; the A6/A15 summary inconsistency is recorded | Applicable schematic/BOM/build-option matching, full build population, and physical confirmation that the applicable A6/A15 paths match the pinned allocation | Preserve delivered-unit photos/transcription; compare observed Rev B / `mega-uaEFI 0.3` marking with applicable immutable schematic, BOM, pinout and build-option evidence; resolve Rev B/Rev C applicability; check A6 and A15 before either is accepted | Physical unit revision and applicable schematic/pinout are positively matched, including the A6/A15 paths used by this allocation | OPEN | Keep the allocation quarantined from harness release and do not accept A6 or A15 until applicable paths are recorded |
| HG-02 — MT-10 ETB electrical and thermal compatibility | Direct throttle actuation and uncontrolled-motion risk | D6/D7 DC1 and TLE9201SG path exist upstream; donor assembly is a candidate only | Exact motor connector/pinout, meaningful resistance, running/transient/stall current, bridge/PCB/fuse/thermal margins, spring-return safe position | Create a technically reviewed, current-limited ETB characterization method; record running, transient and safe stall characterization plus thermal-margin analysis | Validated current and thermal margins plus defined safe de-energized behavior | OPEN | Positively identify servo terminals and define the reviewed method before energization |
| HG-03 — APS/TPS redundant DBW sensor interfaces | Incorrect demand/feedback could command unsafe throttle | Four upstream analog cavities and firmware defaults are statically available; donor manuals describe redundant reference architectures | Candidate APS1/APS2 and TPS1/TPS2 pinouts, references, returns, full-travel curves, directions/correlation, normal ranges, thresholds, and electrical-fault behavior | Characterize both pairs independently; test disconnected, short-to-ground and short-to-reference conditions under a reviewed method; define DBW safe-state logic | Both redundant pairs can be independently acquired and reliably checked for plausibility with defined DBW safe-state behavior | OPEN | Complete positive connector identification before defining powered tests |
| HG-04 — XJ900S CKP electrical compatibility | Loss/false synchronization can cause mistimed fuel or ignition | D10/D11 MAX9924 path and firmware default are confirmed upstream; original pickup remains an Unverified passive-VR candidate | Direct 1997 resistance, polarity, cranking waveform, amplitude versus RPM where practical, air gap, noise, conditioner behavior and decoder stability | Use the reviewed pickup-characterization and later decoder-validation plans; validate D10/D11 conditioning, cranking/run synchronization and loss-of-sync response | Reliable crank synchronization over cranking and operating range with defined loss-of-sync behavior | OPEN | Satisfy TEST-PLAN-0001 safety prerequisites before waveform work |
| HG-05 — Ignition-driver compatibility | Incorrect dwell/driver selection can damage hardware or create unintended/no spark | B2/B3 exist; upstream outputs are logic/smart-coil by default with optional onboard IGBTs; delivered PCB positions `Q841`, `Q842`, `Q843`, `Q844`, `Q845`, and `Q846` were observed unpopulated | Exact ignition-output voltage/current/source/sink/polarity/default-state behavior; XJ coil primary resistance, inductance, current and dwell; comparison of default logic-level/smart-coil path, external igniter and any documented build options | Retain physical population evidence; collect coil evidence; establish applicable hardware/schematic evidence and/or controlled verification with bench-safe loads before any coil energization | Selected ignition architecture has adequate electrical/thermal margin and a defined no-spark safe state | OPEN | Continue default logic-level/smart-coil output evaluation while retaining external igniter alternatives; do not select or energize a coil until evidence supports it |
| HG-06 — Injector electrical compatibility | Incorrect driver/load/fuel delivery can cause overheating, leakage or uncontrolled fueling | Four required low-side outputs are statically available | Selected injector identity, impedance, current, flow, pressure, dead time versus voltage, driver/thermal margin, fuse and power architecture | Establish authoritative injector data and a technically reviewed safe-load/driver validation plan before fuel testing | Selected injectors are electrically compatible and have sufficient controlled operating margin | OPEN | Identify injectors and obtain authoritative electrical/fuel data before sizing or energization |
| HG-07 — Tip-over / fall-event Level 1 safety path | A failed fall path can leave throttle, fuel or ignition active | A6 is statically available as a direct Level 1 input; accepted requirements retain Level 1 shutdown authority | Direct sensor strategy, interface, orientation, threshold, transient behavior, disconnected/short/stuck/frozen behavior, complete shutdown and deliberate restart behavior | Select only a test candidate; define reviewed bench and fault-injection tests covering ETB, injectors, ignition, pump, reset and Level 2 independence | A validated Level 1 fall-event path produces the defined safe state without Level 2 or an unvalidated B5Y module-candidate communication path | OPEN | Develop a dedicated direct-sensor safety requirement and test method; do not grant the B5Y module candidate authority |

### Gate evidence added during reconciliation

- **HG-01:** The pinned Rev B PDF is retained by source and digest. The
  historical marking and population report and the Rev C extraction have
  separate provenance. A unit-specific build match and physical A6/A15
  verification remain outstanding.
- **HG-02 and HG-03:** The donor references and proposed allocation link
  to the [first-start DBW requirements](../requirements/dbw-first-start-requirements.md).
  No powered ETB characterization, candidate sensor sweep, or fault-test
  result was recovered.
- **HG-04:** [RESEARCH-0003](RESEARCH-0003-trigger-and-synchronization-strategy.md)
  and its [mechanical companion](evidence/RESEARCH-0003-xj900s-ckp-mechanical-evidence.md)
  retain CAD studies and partial A0 source review. Step A has not started.
  [TEST-PLAN-0001](../testing/TEST-PLAN-0001-original-pickup-characterization.md)
  and [TEST-PLAN-0002](../testing/TEST-PLAN-0002-trigger-decoder-and-timing-validation.md)
  remain Not started. Installed pickup, conditioned waveform, decoder and
  fixed-timing evidence are still required.
- **HG-05 and HG-06:** The upstream outputs and historical population
  observation establish starting points for driver/load evidence. No
  project ignition-output margin, coil or injector characterization,
  or fuel-system result was recovered.
- **HG-07:** [COMP-0010](../components/COMP-0010-owner-observed-b5y-marked-module-candidate.md)
  retains a B5Y-marked donor candidate with unverified function and
  interface. A direct Level 1 fall-input strategy and integrated shutdown
  evidence are still required.

## 18. Safe-state proposal

**Status: Proposal**

**Review: Technical Review Required**

For critical loss or fault events where engine shutdown is required, the
current Stage 1 safe-state proposal is:

- remove ETB drive and require the throttle to return to its validated
  mechanical safe position;
- disable injector commands;
- disable ignition commands;
- de-energize the fuel-pump relay;
- retain Level 1 shutdown authority independently of Level 2; and
- require a deliberate, validated recovery/reset condition before restart
  after a fall or shutdown event.

This is not an Accepted safety strategy. Exact detection, timing, sequencing,
diagnostics, power behavior, reset conditions, and handling of every credible
fault remain Unverified and require technical review and physical validation.

## 19. Confirmed findings

**Status: Confirmed**

Confirmed here is limited to the reviewed upstream sources and the static
allocation calculation:

- The pinned connector sources define 34 A, 26 B, 34 C, and 26 D physical
  cavities, totalling 120.
- A5/A15 and A13/A7 provide the upstream TPS1/TPS2 and PPS1/PPS2 analog paths;
  D6/D7 provide DC1 through an upstream TLE9201SG H-bridge path.
- D10/D11 are the physical MAX9924 VR input pair, and the firmware default uses
  `MM100_UART8_TX` from D11 as its first trigger input.
- D24 is physically BUTTON1 even though generated metadata associates it with
  the platform symbol `MM100_IN_CRANK`.
- Pinned connector YAML, platform metadata, and board defaults resolve A6 to
  `MM100_IN_O2S2_ANALOG` / `EFI_ADC_1` / PA1 and A15 to TPS2 /
  `MM100_IN_AUX1_ANALOG` / `EFI_ADC_8` / PB0; the contrary A15/PA1 summary in
  `schematic-notes.md` is an upstream documentation inconsistency.
- C30/`MM100_IGN7` is the firmware-default main-relay output and
  C31/`MM100_OUT_PWM2` is the firmware-default fuel-pump output.
  C29 is fuel-relay-capable in YAML, defaults to fan in the pinned source,
  and remains reserved in this project.
- The reviewed static allocation has capacity for every proposed Stage 1
  function and no blocking physical conflict other than the unused C32
  documentation discrepancy.

These upstream/static findings do not confirm delivered-unit
schematic/BOM/build-option applicability or any Yamaha component interface.

## 20. Proposals

**Status: Proposal**

- Use the documented 120-cavity allocation as the working Super uaEFI Stage 1
  hardware baseline.
- Use D10/D11 as the working physical CKP candidate path.
- Use the stated APS, TPS, ETB, sensor, injector, ignition, relay, power,
  interlock, tip-over and CAN cavities for subsequent evidence production.
- Keep Level 1 autonomous from Level 2 CAN and retain all direct throttle,
  fuel, ignition, synchronization, pump and shutdown authority in Level 1.

## 21. Unverified items

**Status: Unverified**

- Delivered ECU visible board/revision marking is observed as `mega-uaEFI 0.3`
  / Rev B, but exact schematic/BOM/build-option applicability, condition,
  waterproofing, connector fit, and correspondence to Rev B or Rev C evidence
  remain Unverified.
- Delivered PCB optional ignition IGBT positions `Q841` through `Q846` were
  observed unpopulated, but exact ignition-output electrical characteristics
  and coil compatibility remain Unverified.
- Firmware signature
  `rusEFI master.2026.04.09.super-uaefi.3109453375` and calibration-page reads
  are historical observations. Current installed firmware, INI and
  calibration, technical write prevention in the historical environment,
  and firmware suitability remain Unverified.
- All Yamaha-side connector identities, pinouts, voltages, currents, transfer
  functions, grounding, protection, polarity and compatibility.
- ETB current/thermal margin, APS/TPS plausibility, CKP signal compatibility,
  ignition-driver choice, injector compatibility, and direct tip-over path.
- Main-relay, pump-relay, key, engine-stop, sidestand, neutral and clutch
  electrical interfaces and complete safe-state logic.
- Existing donor O2 / lambda sensor candidate identity, Yamaha application,
  DENSO manufacturer identity, narrowband/wideband technology, heater
  architecture, wire count, pinout, signal type, controller requirements,
  uaEFI WBO1/WBO2 compatibility, and final acceptance.
- Harness, fuse, power, ground, thermal, EMC, environmental, diagnostic,
  startup, shutdown, recovery and road-use suitability.

## 22. Risks

**Review: Technical Review Required**

- Treating static cavity availability as electrical or safety acceptance.
- Building a harness against the wrong physical hardware revision.
- Energizing unknown ETB, APS/TPS, injector, ignition or Yamaha switch pins.
- Depending on D24 naming rather than its physical BUTTON1 definition and
  thereby misrouting the crank signal.
- Using C32 before its upstream discrepancy is resolved.
- Direct-driving original coils from default logic outputs without verified
  driver architecture.
- Underestimating ETB/injector/relay current, fuse, flyback or thermal demand.
- Treating existing donor O2 sensor markings, heater presence, connector fit,
  or possible wire count as evidence of LSU-style wideband compatibility.
- Interpreting a narrowband O2 signal as a wideband lambda / AFR value, using
  an incompatible wideband controller/sensor pairing, or basing closed-loop
  fuel control on invalid lambda data.
- Energizing an unidentified sensor heater without known pinout, current,
  control requirements, grounding, protection, stop conditions, and technical
  review.
- Allowing exhaust leaks, sensor placement, calibration mismatch, or invalid
  ground reference to produce false lambda evidence during calibration or
  closed-loop evaluation.
- Giving an unvalidated B5Y module candidate or Level 2 CAN hidden shutdown
  or throttle authority.
- Defining recovery, degraded operation or limp-home behavior without a
  reviewed safety analysis and fault-injection evidence.

## 23. Next evidence-producing actions

1. Continue HG-01 by matching the observed delivered-unit `mega-uaEFI 0.3` /
   Rev B marking and build population to applicable immutable documentation.
2. Photograph and positively identify every candidate connector before any
   powered characterization.
3. Produce technically reviewed methods for HG-02 and HG-03, including
   current-limited ETB work and redundant-sensor fault testing.
4. Complete the existing original-pickup safety prerequisites and evidence
   path before testing D10/D11 under HG-04.
5. Gather original-coil evidence and complete applicable ignition-output
   documentation or controlled verification for HG-05, preserving the direct
   observation that delivered PCB positions `Q841` through `Q846` are
   unpopulated.
6. Identify the selected injectors and authoritative electrical/fuel data for
   HG-06.
7. Define the independent direct Level 1 fall-sensor requirements and fault
   tests for HG-07 without granting authority to the unvalidated B5Y module
   candidate.
8. Preserve the existing donor O2 / lambda sensor candidate(s) as
   evidence-bounded inventory/research items until exact identity, Yamaha
   application, manufacturer, technology, heater, pinout, signal type and
   controller/interface requirements are established.
9. If true wideband lambda becomes required for calibration or later
   closed-loop work, evaluate a Super uaEFI-compatible wideband
   sensor/controller architecture separately; keep Bosch LSU 4.9 as Proposal
   only until an exact variant and controller path are evidenced and reviewed.
10. Design power, grounding, protection, fusing and relay interfaces only after
   the relevant current and fault evidence exists.
11. Create subsequent bench-test records with explicit preconditions, safe
   loads, stop/recovery criteria, execution status and results. Do not mark a
   gate passed from documentation or power-on evidence alone.

## 24. Conclusion

### Confirmed

The reviewed Super uaEFI source/pinout provides sufficient physical I/O
resources for the proposed XJ900S Stage 1 allocation, and no blocking physical
pin conflict has been identified apart from the isolated C32 upstream
documentation discrepancy, which is not used by Stage 1.

### Proposal

Use the documented cavity allocation as the working Super uaEFI Stage 1
hardware baseline.

### Not accepted

Super uaEFI remains the primary Level 1 ECU candidate and is now delivered /
physically on hand. Final hardware acceptance remains closed until HG-01
through HG-07 and subsequent bench validation satisfy their pass criteria. No
ECU, throttle body, DBW implementation, ignition system, injector, sensor,
wiring strategy, safe state, firmware suitability, calibration workflow, or
road-use configuration is accepted by this record.

No existing donor O2 / lambda sensor candidate is accepted for uaEFI WBO1 or
WBO2 use. Bosch LSU 4.9 is not selected; it remains only a proposed future
wideband direction if true wideband lambda is required.

No ADR is created or superseded.

## 25. Change history

| Date | Change | Reason |
| --- | --- | --- |
| 2026-12-28 | Reconciled the retained delivered-unit, TunerStudio, and static pinout evidence and linked the updated CKP and DBW records. | Preserve the historical direction and distinguish the firmware identities, controller-read evidence, and prerequisites for the seven unchanged hardware gates. |
| 2026-08-26 | Created the Super uaEFI Stage 1 static hardware-feasibility and 120-cavity allocation record. | Preserve pinned upstream evidence, proposed project allocation, resource analysis, discrepancies, and remaining hardware/safety gates without accepting hardware. |
| 2026-09-17 | Reconciled delivered-unit evidence for the purchased Super uaEFI. | Preserve delivered/on-hand status, observed `mega-uaEFI 0.3` / Rev B marking, unpopulated `Q841`-`Q846` IGBT positions, read-only signature/calibration evidence, and open compatibility gates without accepting the ECU or ignition architecture. |
| 2026-09-17 | Reconciled MAP candidate evidence and separated the MT-10 throttle-body-associated pressure-sensor candidate from the loose `1WS-82380-00-00` candidate. | Preserve ECU-side B26 capability while keeping Yamaha sensor identity, interface, transfer function, calibration, and uaEFI compatibility unverified. |
| 2026-09-17 | Reconciled existing donor O2 / lambda sensor candidate evidence against Super uaEFI WBO1/WBO2 resources and future LSU 4.9 direction. | Preserve reported `2CR-10`, `270 0101722`, and project-supplied candidate `2CR-8592A-20-00` identifiers while keeping donor identity, DENSO identification, narrowband/wideband technology, heater, pinout, uaEFI compatibility, LSU 4.9 selection, and closed-loop lambda dependency unaccepted. |

## 26. Navigation

[Research index](README.md) | [RESEARCH-0001](RESEARCH-0001-engine-management-platform.md) | [RESEARCH-0002](RESEARCH-0002-level-1-io-and-trigger-requirements.md) | [RESEARCH-0003](RESEARCH-0003-trigger-and-synchronization-strategy.md) | [RESEARCH-0005](RESEARCH-0005-1997-on-electrical-baseline.md) | [RESEARCH-0006](RESEARCH-0006-intake-and-throttle-body-interface.md) | [COMP-0004](../components/COMP-0004-2023-2024-tracer9-right-switch-dbw-grip.md) | [COMP-0005](../components/COMP-0005-2022-mt10-throttle-body-assembly.md) | [System requirements](../requirements/system-requirements.md) | [System architecture](../architecture/system-architecture.md) | [ADR-0002](../decisions/ADR-0002-three-level-control-architecture.md) | [Test strategy](../testing/test-strategy.md) | [Documentation index](../INDEX.md)

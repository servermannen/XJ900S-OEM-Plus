# COMP-0012: OSRAM LEDriving SL 7528DWP rear brake/tail light

**Purpose:** Record the rear-lamp troubleshooting and evaluate the OSRAM
7528DWP in the original Yamaha lamp assembly.

**Document status: Draft**

## Candidate identification and intended function

**Status: Confirmed** — owner-reported vehicle and installation context.

The motorcycle is a 1997 Yamaha XJ900S Diversion (4KM). In the current
configuration, LEDs have replaced all conventional lighting bulbs except the
front position light. The retained rear lamp assembly uses the P21/5W BAY15d
bulb type for the combined tail light, brake light and license plate
illumination functions. The assembly requires a white replacement light source
to illuminate the license plate.

## Evaluation status

**Status: Proposal**

**Review: Technical Review Required**

| Item | State |
| --- | --- |
| Procurement | Purchased, received and installed, as reported by the owner. Installation recorded on 2026-12-13. |
| Backfeeding symptom elimination | Confirmed by owner observation. |
| Functional substitution test | PASS for the original unwanted instrument illumination symptom. |
| Functional compatibility | Partially validated by the symptom substitution check. |
| Full functional validation | Pending. |
| Manufacturer road-use classification | Off-road only. |
| ECE approval | None, according to the OSRAM datasheet. |
| Regulatory compliance for the intended installation | Not established. |
| Final component acceptance | Not accepted. |

Successful symptom elimination does not override OSRAM's restriction on use
in exterior lighting on public roads. The conventional P21/5W incandescent
configuration tested on 2026-12-06 is the fallback pending identification and
validation of a compliant LED solution.

## Known specifications

**Status: Confirmed** — manufacturer specifications for the bulb.

Verified on 2026-12-13 against the manufacturer's datasheet, pp. 1–2 and 4.
[OSRAM LEDriving SL P21/5W WHITE product datasheet](https://www.osram.com/appsj/pdc/pdf.do?cid=GPS01_3381040&lid=EN&mpid=ZMP_4062032&vid=PP_EUROPE_Europe_eCat)

| Attribute | Value |
| --- | --- |
| Manufacturer | OSRAM |
| Product family | LEDriving SL |
| Part number | `7528DWP` |
| Replacement type | P21/5W |
| Lamp base | BAY15d |
| Nominal voltage | 12 V |
| Light colour | Cool white |
| Colour temperature | 6000 K |
| Nominal brake light luminous flux (high output) | 145 lm |
| Nominal tail light luminous flux (low output) | 30 lm |

OSRAM lists the nominal flux as `145/30 lm`. The higher and lower outputs
correspond to the brake and tail functions, respectively, in conventional
P21/5W use. The nominal brake-to-tail luminous flux ratio is approximately
4.83:1 (145 ÷ 30). Output through the Yamaha lamp assembly remains unverified.

## Owner-reported functional tests

**Status: Confirmed** — limited to the owner's functional observations. No
electrical measurements were recorded. The check looked for unwanted
instrument illumination when braking with the lighting switch OFF.

| Date | Test configuration | Execution status | Observation | Result |
| --- | --- | --- | --- | --- |
| 2026-09-28 | Ruiandsion BAY15d LED installed | Completed | Instrument illumination activates during braking with the lighting switch OFF. | FAIL |
| 2026-10-03 | Ruiandsion LED removed | Completed | Instrument illumination remains OFF during braking. | PASS |
| 2026-12-06 | Conventional P21/5W incandescent bulb installed | Completed | Instrument illumination remains OFF during braking. | PASS |
| 2026-12-13 | OSRAM LEDriving SL `7528DWP` installed | Completed | The original unwanted instrument illumination symptom is eliminated. | PASS |

The symptom occurred with the Ruiandsion LED fitted and disappeared when the
bulb was removed or replaced by either the incandescent bulb or the OSRAM LED.
The failed check establishes functional incompatibility and makes the tested
Ruiandsion LED unsuitable for the current installation. The earlier reports of
Ruiandsion tail light and brake light operation from both switches remain in
the [inventory](PURCHASED-ON-HAND-INVENTORY.md#lighting-installation-and-functional-test-evidence--2026-09-28).

## Engineering inference and evidence gaps

**Status: Unverified**

The most probable explanation is internal electrical backfeeding between the
brake and tail inputs of the Ruiandsion LED. The substitution sequence makes
a general motorcycle wiring or ground fault less likely.

- Exact internal cause of the Ruiandsion symptom.
- Internal circuit topology of the OSRAM LED.
- Reverse leakage current and voltage.
- Electrical isolation between brake and tail inputs.
- Quantified photometric performance in the original Yamaha lamp assembly.

## Alternative mitigation

**Status: Proposal**

An external reverse-current blocking diode adapter was considered. It was
never implemented and is unnecessary for the observed symptom because the
OSRAM substitution eliminated it. No wiring harness modifications are
required to resolve that symptom.

## Remaining validation

**Review: Technical Review Required**

Pending indicates that completion for the installed OSRAM bulb has yet to be
documented. The earlier switch checks apply to the Ruiandsion configuration.

| Validation item | Execution status | Result |
| --- | --- | --- |
| Brake/tail intensity differentiation | Pending | No result recorded |
| Simultaneous brake and tail operation | Pending | No result recorded |
| Front brake switch operation | Pending | No result recorded |
| Rear brake switch operation | Pending | No result recorded |
| License plate illumination | Pending | No result recorded |
| Light distribution through the original red lens | Pending | No result recorded |
| Operation with the engine running at normal charging voltage | Pending | No result recorded |
| Ground integrity and voltage-drop measurements, if required | Pending if required | No result recorded |
| Applicable road-use approval and regulatory compliance | Pending | Suitability not established. OSRAM states that the bulb lacks ECE approval and excludes its use in exterior lighting on public roads. |

The substitution PASS closes the observed symptom check. Component selection
remains a proposal, and technical review and full validation remain pending.

## Traceability

- [ADR-0002 — Three-Level Control Architecture](../decisions/ADR-0002-three-level-control-architecture.md#level-2-separate-body-control-or-supervisory-unit)
- [ADR-0004 — Project Priority Order](../decisions/ADR-0004-project-priority-order.md)
- [Level 2 test strategy](../testing/test-strategy.md#level-2)

## Change history

| Date | Change | Reason |
| --- | --- | --- |
| 2026-12-13 | Created the rear brake/tail light evaluation and recorded the substitution results. | Preserve the owner-observed symptom resolution, manufacturer evidence and pending validation. |

## Navigation

[Component index](README.md) · [Purchased / on-hand inventory](PURCHASED-ON-HAND-INVENTORY.md) · [Documentation index](../INDEX.md)

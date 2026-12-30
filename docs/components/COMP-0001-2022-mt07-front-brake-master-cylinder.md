# COMP-0001: 2022 Yamaha MT-07 Front Brake Master Cylinder and Lever

**Purpose:** Evaluate the acquired front brake master-cylinder and lever
assembly as a candidate component without establishing compatibility,
acceptance, or validation.

**Document status: Draft**

Identification, evidence, compatibility status, safety, and recommendation are
mandatory.

**NOT FOR ROAD USE OR BRAKE SYSTEM RELEASE.**

## Candidate identification

- Component: Front brake master-cylinder and lever assembly
- Manufacturer: Yamaha
- Source model: MT-07 — owner-provided identification. A 2022 BATD dealer fiche corroborates the reported catalogue application.
- Model year or range: 2022 — owner-provided donor year. The physical unit and market remain unverified.
- OEM part number: 1XB-2580A-00-00 — seller-reported. The 2022 BATD fiche lists `1XB-2580A-00`.
- Variant identifiers: Unknown
- Source or listing: Owner-provided purchase identification; original listing
  URL is not currently recorded in the repository
- Evaluation date: 2026-08-06

## Evaluation status

**Status: Unverified**

**Review: Technical Review Required**

## Intended function

The intended project function is front-brake actuation on the XJ900S OEM+
motorcycle. The assembly is intended for evaluation with the project's Yamaha
R1 Blue Spot front brake calipers. This intended use does not establish
hydraulic or physical compatibility.

### Confirmed project-provenance information

- The owner identifies the acquired assembly as originating from a 2022 Yamaha
  MT-07.
- The project has acquired the assembly.
- The intended project function is front-brake actuation on the XJ900S OEM+
  motorcycle.

The owner-provided source-model identification records the project's
acquisition history. It is not independent Yamaha catalogue verification.

### Owner installation update

**Status: Confirmed — owner report received 2026-12-30.** The MT-07 front
master cylinder has been installed. Exact installation date, part
markings, condition, fitting configuration and functional verification
remain Unverified. The [source comparison](../research/evidence/RESEARCH-0008-front-brake-system-evidence.md#yamaha-and-manufacturer-references)
preserves the 2022 parts fiche and the 2021 MT07M/MT07MC service manual
as separate sources. The manual's 15.00 mm bore is a reference value.
Actual bore and lever geometry require unit-specific evidence.

## Applicable requirements

- [SYS-003](../requirements/system-requirements.md#sys-003)
- [SYS-006](../requirements/system-requirements.md#sys-006)
- [SAF-004](../requirements/system-requirements.md#saf-004)
- [SAF-005](../requirements/system-requirements.md#saf-005)
- [REL-002](../requirements/system-requirements.md#rel-002)
- [REL-004](../requirements/system-requirements.md#rel-004)
- [SRV-001](../requirements/system-requirements.md#srv-001)
- [SRV-002](../requirements/system-requirements.md#srv-002)
- [SRV-004](../requirements/system-requirements.md#srv-004)
- [DEV-002](../requirements/system-requirements.md#dev-002)
- [DEV-003](../requirements/system-requirements.md#dev-003)
- [DEV-008](../requirements/system-requirements.md#dev-008)
- [DOC-002](../requirements/system-requirements.md#doc-002)
- [DOC-003](../requirements/system-requirements.md#doc-003)
- [DOC-006](../requirements/system-requirements.md#doc-006)
- [DOC-008](../requirements/system-requirements.md#doc-008)

## Known specifications

| Attribute | Value | Unit | Source | Status |
| --- | --- | --- | --- | --- |
| Owner-reported source model | MT-07 | Not applicable | Owner-provided identification | Confirmed |
| Owner-reported source model year | 2022 | Year | Owner-provided identification | Confirmed |
| Reported OEM part number | 1XB-2580A-00-00 | Not applicable | Seller identification | Unverified |
| Master-cylinder piston diameter | Unknown | Unknown | 15.00 mm manual reference for 2021 MT07M/MT07MC. No direct measurement of installed unit. | Unverified |
| Lever dimensions and ratio | Unknown | Unknown | No authoritative documentation or documented direct measurement recorded | Unverified |
| Handlebar clamp specification | Unknown | Unknown | No authoritative documentation or documented direct measurement recorded | Unverified |
| Brake-light switch configuration | Unknown | Unknown | No authoritative documentation or documented inspection recorded | Unverified |

## Physical compatibility

- Dimensions: Unknown
- Mounting: Compatibility with the XJ900S handlebar and mounting arrangement is
  Unknown.
- Clearances: Lever reach, switchgear clearance, throttle clearance, reservoir
  clearance, and full-steering-lock clearance are Unknown.
- Connectors and routing: Brake-light-switch connection, brake-hose routing,
  and banjo orientation are Unknown.
- Environmental suitability: Condition and suitability for the project
  environment have not been evaluated.
- Required modifications: Unknown

Placement on a handlebar, appearance, source model, or an apparent clamp fit
does not establish physical compatibility.

## Electrical or functional compatibility

- Supply and signals: Brake-light-switch configuration and electrical interface
  requirements are Unknown.
- Inputs and outputs: Hydraulic output characteristics and compatibility with
  the Yamaha R1 Blue Spot front brake calipers are Unknown.
- Communication and diagnostics: No communication or diagnostic interface is
  established by the current evidence.
- Control authority and failure behavior: The assembly is intended to actuate
  the front brake; its installed behavior and failure response have not been
  evaluated.
- Required interface hardware: Brake-hose, banjo, sealing, and brake-light
  interface requirements are Unknown.

Connector appearance alone is not compatibility evidence.

## Integration assessment

### Benefits

- The acquired assembly is available for documented inspection, measurement,
  and bench evaluation.

### Risks and constraints

- The catalogue application is corroborated. The fitted unit still requires
  physical identification.
- Hydraulic compatibility with the Yamaha R1 Blue Spot front brake calipers is
  Unknown.
- Physical compatibility with the XJ900S, selected switchgear, handlebar,
  brake hoses, and mirror arrangement is Unknown.
- Condition, wear, sealing performance, and pressure retention have not been
  evaluated.

### Required adaptations

- Unknown; no adaptation is defined or approved by this record.

### Missing evidence

- Authoritative Yamaha identification and application evidence.
- Master-cylinder piston diameter and lever geometry.
- Yamaha R1 Blue Spot caliper piston configuration.
- Hydraulic-ratio assessment.
- Used-component inspection findings.
- Installation, clearance, hose, banjo, pressure-hold, leak, release, and
  residual-pressure evidence.
- Defined acceptance criteria and completed technical review.

## Safety assessment

This candidate would directly affect front-brake actuation. Incorrect hydraulic
matching, component condition, installation, routing, clearance, or adjustment
could reduce braking capability or controllability. No braking compatibility,
installation safety, road readiness, or validation is established by this
record.

Review: Technical Review Required

## Serviceability and availability

- Replaceability and availability: Unknown
- Documentation and connector availability: Official application,
  specification, parts-catalogue, and brake-light-switch documentation have not
  been recorded.
- Long-term support and alternatives: Unknown

## Decision recommendation

**Recommendation: Reconcile the as-mounted configuration under TEST-PLAN-0003**

**Rationale:** The acquired assembly can be inspected and measured, but its
identity, condition, specifications, hydraulic relationship to the intended
calipers, physical integration, and safety remain unverified. Acquisition does
not constitute component acceptance.

Do not use `Accept` while material compatibility questions remain unresolved.

## Required validation

- Verify the exact Yamaha OEM part number and 2022 MT-07 application using an
  official Yamaha parts catalogue or other authoritative Yamaha documentation.
- Establish the master-cylinder piston diameter through authoritative
  documentation or documented direct measurement.
- Record the R1 Blue Spot caliper piston configuration from authoritative
  evidence or documented measurement.
- Perform a documented hydraulic-ratio assessment before road use.
- Inspect the used master cylinder, lever, pivot, seals, reservoir, cap,
  diaphragm, clamp, threads, and brake-light-switch arrangement.
- Verify handlebar fit, reservoir orientation, lever travel, lever reach,
  switchgear clearance, throttle clearance, hose routing, banjo orientation,
  and full-steering-lock clearance.
- Define the required brake hose and banjo configuration.
- Perform a static pressure-hold and leak test after installation.
- Verify that the wheel releases correctly and that no residual brake pressure
  remains.
- Define acceptance criteria before controlled dynamic testing.
- Require technical review and prerequisite safety validation before any road
  test.
- Record successful installation, lever movement, or initial brake pressure as
  preliminary observations only; none constitutes validation.

## Traceability

- Related research: [RESEARCH-0008: Front brake system integration](../research/RESEARCH-0008-front-brake-system-integration.md)
- Related ADRs: None; no final component-selection decision is recorded
- Related tests: [TEST-PLAN-0003: Front brake system validation](../testing/TEST-PLAN-0003-front-brake-system-validation.md)
- Roadmap stage: [Stage 2 — requirements and measurement
  capture](../implementation/roadmap.md#stage-2--requirements-and-measurement-capture);
  [Stage 8 — reliability and safety
  validation](../implementation/roadmap.md#stage-8--reliability-and-safety-validation);
  [Stage 9 — OEM+ refinement](../implementation/roadmap.md#stage-9--oem-refinement),
  only after technical validation

System-level evaluation and staged validation planning are now defined in the linked research and test plan. No new specifications, measurements, compatibility, acceptance or completed tests are established by these links.

## Change history

| Date | Change | Reason |
| --- | --- | --- |
| 2026-12-30 | Recorded owner installation report and bounded Yamaha references. | Keep identity, as-mounted interfaces, hydraulic verification and acceptance open. |
| 2026-09-15 | Linked system-level front-brake research and staged validation plan. | Define integration evaluation and safety gates without changing candidate status. |
| 2026-08-06 | Created initial component evaluation record. | Record the acquired candidate and unresolved evidence needs without accepting or validating it. |

## Guidance

Similarity and purchase do not establish fit or acceptance. Keep availability,
specification, physical/electrical compatibility, and acceptance separate.
Record exact variants and model years. Safety-critical candidates need review
and test evidence.

## Navigation

[Component index](README.md) | [Documentation index](../INDEX.md) | [Component evaluation template](../templates/component-evaluation-template.md)

# TEST-PLAN-0006: Rear brake system validation

**Document status: Draft**

**Execution status: Not started**

**Test result: Not available**

**Review: Technical Review Required**

**NOT FOR ROAD USE OR BRAKE SYSTEM RELEASE.**

## Scope and reported configuration

**Status: Confirmed** for the owner report received 2026-12-30. The original
XJ900S rear caliper was retained and refurbished using the purchased TRK
`PKAG7185` kit, including new pistons and seals. The purchased HEL rear
hose and EBC rear pads were installed. The rear master cylinder has not been
refurbished or modified. See [BRK-EV-03 and BRK-EV-04](../research/evidence/RESEARCH-0008-front-brake-system-evidence.md#acquisition-and-owner-evidence)
for purchase data and report provenance.

The baseline for verification is this reported configuration. Actual fitted
identifiers, condition, assembly quality and compatibility remain
**Status: Unverified**. Keep candidate rear calipers in
[RESEARCH-0011](../research/RESEARCH-0011-rear-brake-caliper-candidate-evaluation.md).
A configuration change requires review of the affected gates and evidence.

## Staged verification

This draft defines evidence and dependencies. Each activity, including
inspection, disassembly or corrective work, requires a separately reviewed
method before execution. Establish criteria, safe support and isolation,
responsible operator and reviewer, stop conditions and recovery method
before authorizing an activity. The plan supplies no numerical pass limits.

| Gate | Execution | Test result | Required evidence and progression |
| --- | --- | --- | --- |
| A — Identity and refurbishment record | Not started | Not available | Record exact motorcycle configuration, caliper and carrier markings, pads, pins/clips, TRK kit labels and applicability, rear hose, disc, master, pedal and stop switch. Reconcile retained invoices, photographs and service records with the as-mounted arrangement. Record which parts were renewed, reused or unresolved. Under a reviewed method, verify the untouched rear master cylinder’s condition, including its body, reservoir, pushrod, boot and accessible sealing interfaces. Evidence needed to establish internal condition that cannot be verified in place requires a separately reviewed service method. |
| B — Mechanical and hydraulic review | Not started | Not available | Establish applicable OEM/manufacturer references and preliminary criteria. Review load path through the holder and torque reaction, fastener interfaces and service specifications, pad retention, disc centre plane, thickness and swept annulus. Use verified piston counts and sizes, master bore, pedal ratio, usable stroke, fluid/seal compatibility and documented area/displacement conventions. Complete B with C evidence before progression. |
| C — As-mounted clearance and mechanical verification | Blocked | Not available | After A and preliminary B review, document support, fasteners, actual alignment, pad sweep and retention, free movement and service access using the reviewed method. Verify combined wheel rotation and swingarm travel envelope, banjo orientation, exhaust/tire/wheel clearance and hose protection, bend and strain relief. Review evidence with B. A dry fit or further disassembly requires a separately reviewed method. |
| D — Assembly and bleed record verification | Blocked | Not available | A–C require review and passage before progression. Reconcile actual parts, refurbishment, assembly and bleeding records with the reviewed configuration and service sources. Verify seating and engagement, pad hardware, bleed orientation, fluid evidence, fittings and sealing interfaces. Resolve missing or conflicting records through separately reviewed inspection or corrective work. Owner-reported assembly gives no gate result. |
| E — Static integrity, release and brake light | Blocked | Not available | After D, use a separately reviewed static method with criteria for containment, pressure retention, pedal free/usable/reserve travel, repeatability, piston movement, release, residual pressure, drag and inspection after loading. Verify the untouched rear master cylinder’s function, including pressure generation and retention, return and pressure release, and check it for leakage. Verify rear stop-switch activation, lamp response and release, and check interaction with the front switch and lighting states. Retain the observations for the exact lamp and circuit configuration. |
| F — Controlled rear and combined braking | Blocked | Not available | Require A–E and the applicable front prerequisites of [TEST-PLAN-0003](TEST-PLAN-0003-front-brake-system-validation.md), with explicit technical review of the proposed dynamic scope. Use a reviewed closed/private test environment with controlled low-speed progression. No public-road testing is included in Phase F. Record rear brake response, modulation, stability, lock tendency, repeated response, post-stop condition and combined braking behavior. The method must define an independent recovery provision. |
| G — Higher-load evaluation and final release review | Blocked | Not available | Require F and corresponding front-plan verification. Define any higher-load or thermal evaluation separately. Review front and rear performance together for the exact configuration, resolve deviations, and establish applicable road-use and inspection requirements. Record a separate release decision for the identified system and scope. |

An unresolved identity, service-part question, loose or damaged hardware,
interference, leakage, unexpected travel, poor release, drag, hose strain,
abnormal heat, weak response, lock tendency or electrical anomaly blocks
progression until the affected evidence is reviewed and any correction is
verified. Preserve failed observations. Execution is subject to the reviewed
safe-state and recovery method for the relevant stage.

## Road-use evidence

For the registered configuration, establish applicable Swedish brake and
inspection requirements and whether the changes require registration
inspection. Record the applicable revision and determination. See
[TSFS 2021:11](https://www.transportstyrelsen.se/TSFS/TSFS%202021_11k.pdf)
and [TSFS 2010:87](https://www.transportstyrelsen.se/TSFS/TSFS%202010_87k.pdf#page=14).
Separate release review remains required.

## Evidence and traceability

Record exact configuration and revision, source and date, applicable service
limits, findings, raw values with units and datums, equipment and method,
photographs, unresolved discrepancies and any corrective work. Record
execution status, result classification and reviewer decision independently.
For this draft no stage has a test result. Use the
[test strategy](test-strategy.md#test-result-classification) for later executed
evidence. The accepted requirements govern safety and review, including
[SAF-004](../requirements/system-requirements.md#saf-004),
[SAF-005](../requirements/system-requirements.md#saf-005) and
[DEV-008](../requirements/system-requirements.md#dev-008).

[Testing index](README.md) |
[Rear research](../research/RESEARCH-0011-rear-brake-caliper-candidate-evaluation.md) |
[Front validation plan](TEST-PLAN-0003-front-brake-system-validation.md)

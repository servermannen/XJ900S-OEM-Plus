# Stage A.2 — Non-invasive brake evidence-capture method

**Project:** XJ900S OEM+ / Diversion 2027  
**Test object:** 1997 Yamaha XJ900S Diversion (4KM; project-reported identity)  
**Baseline:** `d6d5575419c3e23591f4aa524ff1454447fee626`  
**Proposed method revision:** 0.2 — 2026-12-30

**Status: Proposal**  
**Document status: Draft**  
**Review: Technical Review Required**  
**Execution status: Not started**  
**Test result: Not available**

**NOT AUTHORIZED FOR EXECUTION. NOT FOR ROAD USE OR BRAKE SYSTEM RELEASE.**

Revision 0.2 addresses document-review findings R-01 through R-04 from
the separate review of revision 0.1. The revision is a proposal only;
neither documentary closure nor owner acceptance of the document constitutes
competent technical approval or a physical-session release.

## 1. Purpose and authority

Capture traceable photographs and descriptive visual observations of the
as-mounted front and rear brake systems without changing the motorcycle's
configuration or mechanical/hydraulic state. The method supplies a limited
subset of front Phase A and rear Gate A identity/condition evidence under
TEST-PLAN-0003 and TEST-PLAN-0006. Visible interfaces may inform later B/C
planning; historical assembly records may inform later D review. Neither
constitutes execution of those phases.

Stage A.2 is a proposed local activity name shared by the two brake plans,
not an existing repository gate, a new project-wide stage or a change in
the sequencing or criteria of either plan. No prerequisite gate is passed,
no candidate is selected, no hardware gate is closed and no road use is
authorized. No existing document, accepted requirement, ADR or test result
is superseded.

### Permitted scope

- Observations and photographs from safe, accessible external positions.
- Reading already-visible markings without cleaning or touching components.
- Photographing detached packaging and retained records away from the
  motorcycle; reviewing pre-existing invoices, workshop images and notes.
- Digital image review, indexing and recording of missing evidence.

### Explicit exclusions

No operation of any control (including front lever, rear pedal, steering,
switches, ignition or throttle); no wheel rotation or translation, rocking,
loading, suspension movement or repositioning of motorcycle or stands.
No removal of covers, reservoir caps, bleeder caps, boots, pads, wheels,
fasteners, hoses or electrical connectors; no disassembly, probing,
contact measurement, torque check, cleaning or adjustment. No fluid
sampling, filling, bleeding, flushing, draining or other hydraulic
servicing; no application of hydraulic pressure, pressure test,
application/release or drag assessment, brake-light activation or other
functional/electrical test. No engine operation or riding.

Nothing shall be moved to improve an image. If a view needs an excluded
action, record the gap instead. Use no numerical acceptance limits in
this method.

## 2. Input configuration and evidence boundary

The following are owner reports or recovered acquisition/catalogue leads,
not verified fitted hardware specifications. Preserve their source classes.

| Item | Starting information | Boundary |
| --- | --- | --- |
| Support | New owner report: motorcycle supported by separate motorcycle stands. | Stand types, attachment, ratings, combined suitability and actual stability Unverified. |
| Front hydraulics | New owner report: front hydraulic system filled and bled. | Actual fluid identity, fill/bleed quality, residual pressure, containment and function Unverified. Do not treat it as depressurized or safe. |
| Rear hydraulics | New owner report: rear hydraulic system not fully filled and bled. | Exact rear fluid content remains Unverified. Do not label empty, dry, drained, air-free, or safe for actuation. |
| Front master cylinder | Owner-reported fitted MT-07 assembly; acquired as 2022 donor, seller reference 1XB-2580A-00-00. | Installed identity, bore, lever geometry and condition Unverified. |
| Front calipers | Owner-reported fitted R1 Blue Spot pair, both acquired rebuild kits used; seller right 5JJ2580U0000, left 5JJ25880T0000; catalogue left 5JJ-2580T-00. | Preserve literal identifier conflict; per-side identity, piston/seal configuration and kit applicability Unverified. |
| Front repair kits | Owner reports both acquired rebuild kits used; BRK-EV-02 records two BCF-214 front caliper repair kits, BRK-EV-04 reports installation. | Exact fitted kit identity, contents, per-side assignment and applicability Unverified. |
| Front pads | Owner reports fitted EBC pads; BRK-EV-02 records two FA252HH front pad sets, BRK-EV-04 reports installation. | Fitted markings, per-side assignment, compound and applicability Unverified. |
| Front HEL hoses | Owner reports installed HEL hoses (BRK-EV-04). BRK-EV-03 records SM-MVAB3633-BL-CA-61: order description "Race Set-Up"; dispatch description "Standard Double Hydraulic Brake Line Multientry - Carbon-look Transparent". | Both literal descriptions retained; actual topology, routing, fitted identity, lengths, fittings, approval markings and suitability Unverified. Do not select one description as the fitted configuration. |
| Front banjo hardware | BRK-EV-03 records purchased double banjo bolt PKAD5706. | Use, installed identity, location, hardware, sealing interfaces and compatibility Unverified; purchase is not installation evidence. |
| Rear caliper/carrier | Owner-reported retained original XJ900S caliper, refurbished with TRK PKAG7185, new pistons and seals. Catalogue leads 3GM-2580W-A0 and 1AE-25819-52. | Fitted caliper/carrier and internal condition, service-part applicability and work dates Unverified. No alternative caliper selected. |
| Rear pads/line | Owner-reported fitted EBC pads and HEL hose; purchase leads AA5293 and SM-MVAA3733-BL-CA-61; dispatch FA088HH versus catalogue FA88HH. | Preserve both spellings; fitted identity, compound and applicability Unverified. |
| Rear master cylinder | Owner reports not refurbished or modified. | Exact identity, condition, internal state and function Unverified. |
| Related hardware | Actual forks, wheels, tires, discs, controls, switches, hardware and routing as found. | Identify independently; do not assume original or unchanged configuration. |

Record the new reports verbatim, with source (owner), report date
(2026-12-30), and the distinction between report date and actual work date
(unknown unless evidenced). The report of a condition is established; the
condition itself still requires independent evidence as applicable.

Front procurement and installation source references: [RESEARCH-0008
evidence companion — BRK-EV-02, BRK-EV-03 and BRK-EV-04](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/research/evidence/RESEARCH-0008-front-brake-system-evidence.md).
Reconcile these source classes separately in A2-F06, A2-F07 and A2-F09.
The procurement leads are not verified fitted hardware.

## 3. Session identification and authorization

### Separate decisions

1. **Documentary acceptance:** the owner may accept this document for
   repository inclusion as a proposed method. That decision does not
   change its technical-review status or authorize a physical session.
2. **Technical method review:** a competent reviewer must assess and
   document the applicable method revision and its restrictions, including
   support, isolation, safe access, stop/recovery and collection criteria.
3. **Physical session release:** before any A.2 physical approach,
   observation or photographic capture, the competent reviewer must
   authorize the exact as-found configuration and session in writing
   following the independent preflight in section 4. An approval of the
   document or method alone is insufficient.

The preflight evidence basis must consist of already-available records
and, where additional physical verification is needed, evidence obtained
under a separately reviewed and authorized safe method. A.2 must not be
used to obtain its own missing critical prerequisite evidence; in
particular, A2-G02/G03/G04 are recordings of an already authorized setup,
not the means of establishing initial stand suitability, support
engagement or safe access. Do not approach the motorcycle or perform A.2
capture to establish an unknown critical prerequisite. If critical
evidence is incomplete or cannot safely be obtained separately, no-go.

### Session identification (blank execution template)

Complete the following fields in a separate execution record before release.
All physical-session fields remain unpopulated in this proposal.

| Field | Entry before execution |
| --- | --- |
| Method revision / baseline commit | 0.2 / baseline above; identify subsequently technically reviewed revision |
| Session ID | Unique proposed format BRK-A2-YYYYMMDD-NN |
| Physical configuration ID / revision | Unique identifier for this as-found motorcycle configuration, including both stands |
| Motorcycle identity | Model/year, frame/model marking or already-available vehicle record; private VIN reference where needed |
| Date/time and time zone / location | Record actual session details |
| Operator | Name, relevant practical competence and contact/reference |
| Technical reviewer | Name, relevant motorcycle brake and support competence, independence/role and review reference |
| Safety observer / assistance | Name and role if required by reviewed risk assessment or stand instructions; otherwise record reviewer rationale |
| Support | Front/rear stand make/model, adapter/attachment, applicable instructions, capacity and combined suitability |
| Equipment | Camera/phone ID, lighting and any non-contact viewing equipment; limitations |
| Isolation and access | Evidenced actual isolation state, residual hazards, exclusion area, recovery arrangements |
| Preflight reference | Completed section 4 record and evidence references for the exact configuration |
| Technical method review | Reviewer, date, method revision and documented review reference |
| Session release | Separate reviewer signature/date/time, Go decision, exact session/configuration, permitted scope and conditions; operator acknowledgment |
| Evidence destination | Approved private storage location and manifest location |

The proposed preference is a reviewer separate from the operator; if
independence cannot be achieved, record the gap and seek explicit
technical-review resolution before starting. The reviewer must confirm
the method and setup independently of any A.2 capture. Unknown critical
support data, missing sign-off, inadequate recovery arrangements or
unresolved global safety uncertainty block the session. Do not assume a
previous review is transferable.

## 4. Safe-state and access prerequisites

The intended safe state is a stationary, securely supported motorcycle
with engine stopped, ignition already off and key removed or equivalent
starting-control isolation already established; no energy input to the
motorcycle, operation of controls, deliberate wheel or suspension
movement, or reliance on either brake for immobilization. Record the
evidenced actual isolation state and residual hazards. Do not claim full
electrical de-energization, zero hydraulic pressure, absence of stored
mechanical energy or impossibility of accidental starting. No isolation
intervention is permitted under A.2.

### Independent preflight requirements

Establish the following from the authorized pre-session evidence basis
defined in section 3. Any physical verification required to establish
these prerequisites belongs to a separately reviewed method, not A.2.

1. Both stands and adapters are intended for the actual motorcycle and
   support interfaces. Applicable instructions and review evidence
   establish combined use, each relevant load capacity and actual
   load/engagement basis, support points and required retention.
   The owner report of separate stands or a photograph alone does not
   establish suitability.
2. Support is already on a firm, level, load-bearing, unobstructed
   surface; safe verification establishes that the actual engagement,
   accessible support contact points, ground contact and required
   retention/locking arrangements are suitable and show no indication
   of displacement, incorrect seating, damage or instability. Do not
   handle, tighten, adjust or load-test stands under A.2.
3. Motorcycle is already immobilized independently of brake performance.
   Actual starting-control isolation and remaining energy hazards are
   documented and acceptable for the passive scope. Prevent inadvertent
   operation and unauthorized access; exclude other workshop work.
4. Engine/exhaust are cool, illumination and dry walking surfaces are
   adequate, approach/exit paths are clear and safe working positions
   outside fall, crush and pinch zones are defined. Keep people, leads,
   tripods and equipment clear of supports and controls.
5. No observed or suspected brake-fluid leakage or unresolved hazard
   from unidentified wetness, contamination, exposed energy sources or
   other conditions is permitted. Treat both hydraulic systems as
   potentially containing fluid; never expose or contact fluid.
6. Each attempted view must be obtainable from a reviewer-authorized safe
   position outside the fall envelope. No sitting on, leaning against,
   reaching under, placing body parts beneath the motorcycle or inserting
   equipment into inaccessible gaps. No contact with the motorcycle,
   wheels, stands, hoses or controls. Use optical zoom or omit the view.
   It is not necessary that every scheduled view be safely obtainable;
   a purely local visibility/access gap may be recorded only when all
   global prerequisites remain established and no safety concern exists
   (see View Omitted in section 7).
7. The operator knows the safe exit route and approved recovery contacts
   and arrangements. Any required assistant is identified and present
   before release; otherwise the reviewer records why assistance is not
   required.

### Preflight decision record (blank execution template)

Use this form in the independent pre-session review; every row is a
critical prerequisite. Enter actual evidence references, exact physical
configuration ID/revision, reviewer and date/time for each decision.
Permitted prerequisite decisions: Satisfied / Not satisfied / Unknown.
An unfilled row is Unknown for the purpose of the release decision.
For an applicable conditional item (such as assistance), Satisfied
requires evidence that its condition is met or a documented reviewer
rationale that assistance is not required. No prerequisite is marked
Satisfied in this proposal.

| ID | Critical prerequisite | Evidence reference / rationale | Configuration ID/revision | Reviewer / date/time | Decision (blank) |
| --- | --- | --- | --- | --- | --- |
| PF-01 | Both stands, adapters, support points, combined suitability and rated capacity/load basis | | | | |
| PF-02 | Actual engagement, retention/locking, stand condition, ground contact and stable load-bearing surface | | | | |
| PF-03 | Stationary and immobilized without relying on brakes; documented starting-control isolation and acceptable residual hazards; access controlled | | | | |
| PF-04 | Cool surfaces, lighting, floor, safe approach/exit and exclusion positions | | | | |
| PF-05 | No observed/suspected leak or unresolved fluid, contamination, energy or other hazard | | | | |
| PF-06 | Passive-only scope, safe positions for attempted views, local omission rule and suitable equipment | | | | |
| PF-07 | Recovery plan/contact, operator competence and required assistance | | | | |

Record the overall preflight **Go / No-Go** decision, session/configuration,
technically reviewed method revision, reviewer signature and date/time,
any conditions and the supporting preflight reference in the section 3
session record. The preflight decision is Go only when every critical
item is Satisfied and technical method review is documented; otherwise
it is No-Go. This is a prerequisite decision, not session authorization.
After a documented Go, the technical reviewer may separately release the
specific physical session in writing and obtain the operator's
acknowledgment. If any critical item is Not satisfied, Unknown or blank,
the decision is missing, or written session release/sign-off is absent,
do not start any A.2 physical activity.

These are prerequisites, not observations already made or completed
tests. The proposed form is blank and no actual Go/No-Go determination
has been made; execution is not authorized. Any necessary isolation,
support installation/adjustment, stabilization or recovery work is
outside Stage A.2 and requires its own safe reviewed method.

The operator must confirm the preflight basis and released setup
remain applicable before capture and throughout the session.
If setup/configuration changes, any requirement ceases to be satisfied,
or its status becomes uncertain, invoke Session Stop (section 7).
Reassess and repeat affected preflight decisions with new evidence
and obtain explicit session release before further A.2 activity.

General safety rationale: [HSE — Working under vehicles](https://www.hse.gov.uk/MVR/mechanical-repair/under-vehicles.htm)
and [HSE — Working safely under motor vehicles being repaired](https://www.hse.gov.uk/pubns/indg434.pdf),
accessed 2026-12-30, emphasize appropriate support equipment, capacity,
stability and prevention of movement. These are general safety references,
not approval of the actual motorcycle, stands, adapters or local legal
compliance.

## 5. Equipment and capture protocol

Use a camera or phone, independent lighting, and a digital observation
sheet. Keep equipment outside hazardous zones. No contact measuring tool
is required; photogrammetric estimates and dimensions from unscaled
images are not acceptable. Record equipment identification and state
that dimensional calibration is not applicable to this photographic-only
method, not that the equipment is certified.

Only after the documented technical method review, independent preflight
Go decision and written release for the exact session (sections 3–4),
and while the global prerequisites remain satisfied:

1. Use the already assigned and released session and physical-configuration
   IDs; open the blank evidence manifest and account for each required
   sub-item under its parent evidence ID. Record the as-found steering,
   suspension/wheel position and stand references descriptively without
   changing them.
2. Capture overview/support images first from a safe position within the
   already authorized setup; do not use them to substitute for preflight
   evidence. If they reveal a safety concern, invoke Session Stop
   rather than proceeding to detail.
3. Capture front detail views followed by rear detail views, subject to
   access and stop conditions. Use an overview, contextual view and
   close-up where necessary to link a marking to its physical location.
   Front left/right are always from the seated rider's perspective.
4. Record any already-existing assembly/purchase evidence separately,
   with provenance and explicit limits. Do not recreate, stage or imply
   historical assembly photographs represent current visible condition.
5. On normal completion, capture the final accessible overview only if
   safe and authorized; record any observed change or deviation. On
   Session Stop, withdraw and omit any closing photograph or observation
   that would require continued physical capture or presence in the
   hazard area. Record the reason and last safely established state instead.
   Finish without modifying the motorcycle.
6. Review image quality and manifest completeness away from the
   motorcycle. Complete the session closure record in section 9,
   including any stop or omitted views. A repeat view is permitted only
   during an active, unchanged, authorized safe session; otherwise mark
   it missing and follow the reauthorization rules in section 7.

No steps in this sequence have been executed in preparing this proposal.

## 6. Evidence capture schedule

IDs below are proposed parent evidence items, not formal test-case IDs.
Granularity is mandatory: create a manifest entry for every distinct
requested component, side, interface and sub-view, using the parent ID
plus a unique descriptive suffix (e.g. A2-F03-L-marking,
A2-F03-R-mount, A2-F07-M-banjo). Each sub-item may reference one or more
files or must retain an explicit missing/partial/not-assessed entry.
A single image may support multiple entries if the exact visible
sub-items are identified; it does not account for unobserved sub-items.
Where routes or interfaces are partly obscured, account separately for
the observed and unobserved portions; do not assume hidden geometry.
Capture only what is externally visible without contact or movement.
Do not enumerate unsupported hardware as present: if applicability or
identity is unknown, record the open verification question instead.

### General and support

| ID | Requested evidence |
| --- | --- |
| A2-G01 | Motorcycle left/right overview, model identification if visible, as-found configuration and posture. |
| A2-G02 | Front stand overall, markings/rating where visible, adapter, reachable visual engagement, ground contact and nearby clearance. |
| A2-G03 | Rear stand equivalent evidence, independent of front stand. |
| A2-G04 | Combined stands/support arrangement, floor condition, access space and visible wheel/contact state. |
| A2-G05 | Already-available identity and configuration records, changed/retained/unresolved component list and owner fluid-state reports. |
| A2-G06 | Closing overview only on safe, authorized access; observed session changes. No deliberate movement; omit closing capture following Session Stop and record the reason/last safely established state. |

### Front brake system

| ID | Requested evidence |
| --- | --- |
| A2-F01 | Master-cylinder body and casting/labels, clamp and handlebar context, lever and pivot visible condition, switchgear/throttle relationship at current position. |
| A2-F02 | Reservoir orientation, exterior, cap, sight glass if present and externally visible; record indication only in as-found orientation. No opening or inference of fluid specification. |
| A2-F03-L/R | Both calipers individually: literal markings, body, external apparent condition, mounting to fork, visible fastener heads/seating context. |
| A2-F04-L/R | Visible pad markings/edges, retaining pins, clips and springs if exposed; caliper/disc relationship and localized visible swept surface. |
| A2-F05-L/R | Both discs, visible markings, fasteners/carrier, visible surface condition, possible contamination, static relationship to caliper, wheel and fork. |
| A2-F06 | Hose topology as externally visible from master to each caliper, junctions if present, routing and support points; explicitly mark obscured segments. Reconcile BRK-EV-03 line code SM-MVAB3633-BL-CA-61 and both order/dispatch descriptions without inferring which is fitted. |
| A2-F07-L/R/M | External banjos/fittings, bleed screw/cap orientation where applicable, each accessible sealing interface, visible hose condition/strain or suspected unintended contact. M denotes master-side fittings as separate sub-items. Reconcile PKAD5706 purchase lead with visible actual markings/configuration, without asserting use or compatibility. |
| A2-F08 | Stationary contextual clearance and access to switchgear, lever, fork, tire, wheel/rim/spokes and potential hose rubbing points at current position only. |
| A2-F09 | Existing records for two BCF-214 front repair kits and two FA252HH front pad sets (BRK-EV-02), SM-MVAB3633-BL-CA-61 front lines with both literal descriptions and PKAD5706 purchased double banjo bolt (BRK-EV-03), owner installation report (BRK-EV-04), fluid, assembly and bleeding evidence. Correlate each item to a side only where supported; preserve conflicts and missing kit-use/application evidence. |

### Rear brake system

| ID | Requested evidence |
| --- | --- |
| A2-R01 | Retained caliper body, literal markings and external visible condition; carrier/holder and mounting fastener context. |
| A2-R02 | Visible torque-reaction/anti-rotation interface, carrier and swingarm/axle relationship where exposed; no load-path verification. |
| A2-R03 | Visible pad edges/markings, pins, clips, spring/retention hardware and localized pad/disc relationship. |
| A2-R04 | Disc visible markings, carrier/fastener context, surface and stationary relationship to wheel, caliper and holder. |
| A2-R05 | Rear hose routing and labels, accessible clips/supports, external banjo and bleeder position, sealing areas, proximity to swingarm, tire, wheel and exhaust. |
| A2-R06 | Untouched rear master-cylinder exterior, markings, mounts, visible reservoir/cap, feed hose if present, pushrod/boot and accessible sealing interfaces. Describe visible condition only. |
| A2-R07 | Pedal and pivot, accessible linkage and stop-switch attachment/wiring as found; no movement, adjustment, continuity or lamp check. |
| A2-R08 | Static service-access views and possible nearby interference points at present wheel/suspension position. |
| A2-R09 | Existing TRK PKAG7185, HEL SM-MVAA3733-BL-CA-61 and EBC/Wemoto records, refurbishment/assembly history and rear fill/bleed report; preserve AA5293, FA088HH and FA88HH separately. |

## 7. Hazards, limits, stop conditions and recovery

### Stop-action definitions

**Session Stop:** Stop the entire physical evidence-capture session
immediately; withdraw to safety. Do not continue with unrelated views,
approach the motorcycle again, or take an additional photograph to
document the reason for stopping. Preserve evidence already obtained
and complete the stop/closure record from a safe location. The stop
applies to any global safety uncertainty or loss of a preflight
prerequisite, irrespective of how much evidence has been collected.

**View Omitted:** Skip a particular view/sub-item and record the reason,
remaining uncertainty and follow-up. Unrelated safe views may continue
only if every global prerequisite remains satisfied, the session release
remains applicable, and there is no suspected safety-critical defect or
other global hazard. A purely local visibility or access limitation is
not itself evidence of a defect. If the distinction is uncertain, use
Session Stop.

| Hazard or condition | Preventive control / required response | Action |
| --- | --- | --- |
| Tipping, support displacement, wheel movement, crush/pinch injury | No load or contact; stay clear of fall/crush envelope. Any indicated movement, settlement, unstable/incompatible support or uncertain retention requires withdrawal. | Session Stop |
| Unexpected engine start or electrical activity | Already established starting-control isolation; no actuations or electrical intervention. Unexpected energization, heat, smoke or noise requires withdrawal. | Session Stop |
| Observed or suspected brake-fluid leakage | Stop irrespective of whether access remains physically possible; no touching, wiping, diagnosis, pressurization or corrective work. | Session Stop |
| Unknown wetness, spill, contamination or other unresolved hazard | Treat unknown contents as potentially hazardous; no hydraulic access or contact. Do not approach or investigate under this method. | Session Stop |
| Loss or uncertainty of global prerequisite, access control or overall environmental safety | Do not continue with any physical capture; reassess separately. | Session Stop |
| Suspected damaged, loose, displaced or apparently absent expected safety-critical hardware, observed/suspected unintended interference/contact or misalignment | Stop on suspected defect; normal intended contact is not itself a defect. Merely obscured hardware is not evidence that it is absent. Do not manipulate or correct parts. | Session Stop |
| Configuration change, accidental actuation, motion or method deviation | Withdraw; record change and quarantine affected configuration linkage; no attempt to restore state under this procedure. | Session Stop |
| Sharp/hot surfaces, constrained approach or trip risk presenting only a local view limitation | Omit view only if global prerequisites remain established and the issue is purely local with no unresolved hazard in the authorized working area; otherwise stop session. | View Omitted or Session Stop as defined above |
| Hidden marking, obscured route or hardware, unreadable image or unavailable historical record, with no safety concern | Record the gap; unrelated views allowed only within the unchanged authorized safe scope. Never escalate to invasive work. | View Omitted |

Visual observations are limited to the exposed surfaces at one position.
An image cannot establish hidden damage, internal seal/piston or bore
condition, fastener engagement/thread/torque, pad thickness, disc
dimensions/offset/full sweep, hydraulic area, fluid type/compatibility,
bleeding completeness, leakage under pressure, pressure retention,
specified clearances, full steering/suspension/rotation envelope, release,
drag, brake light operation or braking capability. An apparently dry
exterior does not demonstrate hydraulic integrity.

**Recovery:** Stop, withdraw to a safe position, warn nearby persons,
restrict access from outside the hazard area and preserve existing records.
Do not catch a falling motorcycle, enter its fall zone, rely on either
brake, manipulate controls or reposition supports to recover it. If there
is immediate danger or injury, obtain appropriate emergency assistance.
Any necessary physical isolation, stabilization, spill response or
corrective activity is performed separately by competent persons using
an applicable safe method, including relevant product safety information
where identifiable.

Document Session Stop in the section 9 closure record: reason, date/time
and time zone, last safely established configuration/state, retained
evidence, open hazards, exclusion/recovery referral, and required future
review/reauthorization. If an observation cannot safely be made, use
Unverified or Not assessed and document the limitation. No closing
photograph or additional capture is required or permitted when it would
extend an unsafe session.

Following interruption, do not resume physical capture under the prior
release. A competent reviewer must document closure of the relevant
hazard, reassess configuration, repeat affected preflight decisions,
and explicitly authorize a new linked session before further capture.
Use a new configuration revision if configuration changed, and identify
affected earlier evidence. Do not overwrite any interrupted record.

## 8. Missing evidence and traceability

For each required schedule sub-item (component, side, interface and
viewpoint), record exactly what was seen, not seen or reported. Use
collection dispositions distinct from source class, evidence review and
test results: Captured; Partial; Not visible; Unreadable; Unsafe to
access; Record unavailable; Conflicting evidence; Not assessed (e.g.
Session Stop or No-Go); Not applicable (reviewed justification).
Do not use Not applicable to hide inaccessible, unknown or unattempted
evidence. Retain contradictory source claims as separate entries with
their original source classes, dispositions and conflict reference;
a conflict is not a resolved observation. If nothing was captured,
record that fact and do not assign an evidentiary source class to an
unmade observation.

For each missing/partial/conflicting item record the reason, what remains
Unverified, impact on A/B/C/D or subsequent work, proposed next
evidence-producing action and responsible person. A separately reviewed
method is required if later evidence needs movement, measurement,
disassembly, service or functional activity. Unknowns do not become
specifications, and deficiencies do not become passing results.

Specifically record as deferred/Unverified, unless independently
supported by appropriately scoped records: front and rear reservoir
diaphragms and inaccessible reservoir internals; internal pistons,
bores and seals; hidden threads, seating and sealing surfaces; unseen
pad/retaining hardware; unobserved kit contents, exact fitted identities
and kit/pad applicability; and any other required front Phase A/rear
Gate A evidence outside this non-invasive scope. Historic records must
not be relabeled as direct observations of current internal condition.
No disassembly or additional physical activity is requested to close
these gaps under A.2.

### Evidence manifest fields (blank execution template)

| Field | Required content |
| --- | --- |
| Session / configuration / method | Unique IDs, revisions and baseline commit |
| Parent / sub-item ID / evidence file IDs | Parent schedule ID, distinct component/side/interface/view suffix, unique image/record IDs or explicit missing/partial/not-assessed entry |
| Date/time/time zone / operator | Actual acquisition metadata; disclose clock or metadata limitations |
| Source class | Direct visual/photographic observation; owner report; document/packaging; inference/proposal; none — no evidence captured. Keep separate from disposition and retain contradictory source records separately. |
| Object / side / location / viewpoint | Unambiguous link to overview and actual component |
| Literal markings / observation | Exact spelling and objective description; separate interpretation |
| Source or file | Original filename, storage reference, source title/date/page and relevant link |
| Integrity | SHA-256 for retained original files where practicable; record unavailable hashes explicitly |
| Disposition / limitations | Collection disposition for this exact sub-item, hidden area, lighting or viewpoint limitation; note omitted or not-assessed reason and Session Stop reference if applicable |
| Discrepancy / follow-up | Open issue ID, relevance, next evidence needed and owner |
| Traceability | Parent plan phase/gate and related requirement IDs |
| Review | Reviewer, date, evidence-quality disposition, rationale and limitations |

Proposed file convention: BRK-A2-YYYYMMDD-NN_A2-F03-L-marking_001.jpg
(or original extension). Preserve camera originals and metadata unchanged.
If copies are renamed or annotated, retain the original name and map
derivatives to originals; mark cropping/annotation and preserve all
adverse views and repeats. Store full identifying records privately and
avoid unnecessary disclosure of VIN or registration; redacted copies
must remain traceable to the restricted original. No fabricated or
retrospectively inferred provenance. Keep records separated by physical
configuration revision.

## 9. Review and exit criteria

### Before execution

Technical reviewer documents the technically reviewed method revision,
identity of operator, stand instructions and setup, access restrictions,
actual isolation state/residual hazards, equipment, scope, risks,
stop/recovery arrangements and criteria for collecting/rejecting evidence.
A documentary acceptance is not technical approval. No A.2 physical
activity starts until the independent preflight is complete, every
critical prerequisite is Satisfied, the Go decision and specific
physical-session release are documented per sections 3–4. This release
may authorize only the defined passive scope.

### After execution (future only)

Assess the collection against these proposed, non-performance criteria:

- Session, actual configuration, operator, reviewer and method revision
  are identifiable; prerequisites and deviations are recorded.
- Every required scheduled sub-item is accounted for by traceable
  evidence or explicit gap/not-assessed entry with reason, impact and
  follow-up; no substitution across components, interfaces, sides or
  front/rear circuits. Unattempted items after a stop must remain
  accounted for as not assessed.
- Originals are available, legible where claimed, linked to contextual
  images, with provenance preserved; reports, catalogue leads,
  observations and inferences remain separate.
- Any concern, missing evidence and interrupted activity is retained.
  Review the Session Stop record and affected configuration evidence;
  an unsafe interruption never requires a closing photograph or unsafe
  final accessible-state observation.
  No hidden surface, dimension, fluid property or operating function is
  claimed verified from appearance. Both fluid-state reports retain their
  distinct uncertainty boundaries.
- Scope compliance is documented; any breach is reviewed and prevents
  acceptance of affected evidence until resolved.
- Unresolved safety issues and dependent evidence gaps are explicitly
  identified; their affected gates remain unpassed.

Proposed evidence-review dispositions: usable within stated scope;
additional evidence required; reject affected evidence; suspended for
safety review. These are evidence-quality decisions, not brake
test-result classifications or authorization for the next phase. An
accounted-for missing item is not a verified item. A complete manifest
may coexist with insufficient Gate A evidence.

### Session closure record (blank execution template)

Complete after an attempted session, or record the preflight decision, release status and Not started if
the planned session was not released. Complete in a safe location; do
not attempt new physical observations to fill the form after an unsafe
interruption. All actual session fields below remain blank in this
unexecuted proposal.

| Field | Actual entry (blank) |
| --- | --- |
| Session ID / method revision / baseline | |
| Physical configuration ID/revision and last safely established state | |
| Operator / actual session date/time and time zone | |
| Preflight reference / Go or No-Go decision | |
| Written physical-session release reference / authorization status | |
| Actual execution status (Not started, Interrupted, Completed — capture only; explain) | |
| Session Stop or deviation (reason, date/time, affected items, last safely established configuration) | |
| Final accessible-state observation / closing overview reference, only if safe; otherwise omission reason | |
| Retained evidence / manifest revision and location | |
| Open hazards, access restriction and recovery referral/contact | |
| Affected unresolved/omitted/not-assessed evidence gaps and action owner | |
| Evidence-review disposition, rationale and scope limitations | |
| Reviewer, date/time, review reference | |
| Separate test result (not a formal test; this proposal has Test result: Not available) | |
| Explicit progression decision and rationale (no gate progression or physical release under A.2) | |
| Required future preflight/review/reauthorization and linked session/configuration record, if needed | |

Record execution status independently from evidence-review disposition,
test result and progression decision. If a separately defined formal
test is later executed, use the test-strategy result classifications
(Pass, Fail, Inconclusive, Blocked, Not run) as applicable to that test;
this proposal assigns none. No one may infer a Pass from a completed
photo session. Front Phase A and rear Gate A remain incomplete unless
their full evidence and review criteria are met under the controlling
plans. B/C and D–G progression remains governed by those plans.
SAF-004 and SAF-005 are not verified by this method.

**Current record:** Status: Proposal; Document status: Draft;
Review: Technical Review Required; Execution status: Not started;
Test result: Not available. No method approval, operator/reviewer
assignment, executed evidence or gate progression is recorded.

## 10. Source and requirement traceability

All six controlling repository documents were read at the pinned baseline.
The links identify that exact revision, not a moving main branch.

- [TEST-PLAN-0003 — front brake system validation](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/testing/TEST-PLAN-0003-front-brake-system-validation.md): as-mounted reconciliation, Phase A identity/inspection, gate preparation, stop/recovery and result boundaries.
- [TEST-PLAN-0006 — rear brake system validation](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/testing/TEST-PLAN-0006-rear-brake-system-validation.md): retained caliper, refurbishment record, untouched master cylinder and Gate A.
- [Test strategy](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/testing/test-strategy.md): inspection, technical review, safety-critical preconditions, interruption, evidence and result classification.
- [System requirements](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/requirements/system-requirements.md): accepted requirements and unchanged verification methods.
- [RESEARCH-0008 — front brake system integration](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/research/RESEARCH-0008-front-brake-system-integration.md): front configuration, evidence boundaries and interfaces.
- [RESEARCH-0008 evidence companion — BRK-EV-02/03/04](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/research/evidence/RESEARCH-0008-front-brake-system-evidence.md): procurement and owner-report distinctions; literal codes and order/dispatch description conflict.
- [RESEARCH-0011 — rear brake caliper candidate evaluation](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6d5575419c3e23591f4aa524ff1454447fee626/docs/research/RESEARCH-0011-rear-brake-caliper-candidate-evaluation.md): rear baseline vs candidates, source conflicts, refurbishment and mechanical/hydraulic evidence gaps.

| Requirement(s) | Contribution of A.2 (not requirement verification) |
| --- | --- |
| SYS-004/005/006; DEV-001/002/008; SAF-004/005 | Controlled staging and review, safety priority, non-release boundary. |
| REL-002/006; SRV-001/002/005 | Visible environmental exposure, installation/access context for subsequent assessment. |
| DEV-004/005/006/007 | Evidence mapping, retention, anomaly records and limits on validation claims. |
| DOC-001/002/003/006/008/009 | Traceability, English documentation, literal identifiers and unresolved items. |

Proposed repository destination, only after owner review and a separate
authorized Codex documentation task:

`docs/testing/methods/stage-a2-brake-evidence-capture-method.md`

Revision history (outside the tracked repository):

| Revision | Status | Change |
| --- | --- | --- |
| 0.1 | Draft proposal, retained | Initial method, reviewed with findings R-01–R-04. |
| 0.2 | Draft proposal | Addressed R-01–R-04: independent preflight/session release, stop semantics, front procurement provenance and granular evidence/closure records. No technical approval or execution. |

The shared methods location keeps this procedure subordinate to both test
plans rather than duplicating it or assigning a new test-plan number.
The testing index at the baseline lists plans and strategy; the proposed
methods subdirectory and filename are recommendations, not established
repository conventions. A future index link or parent-plan reference
would require separate authorization. No repository changes, commits,
pushes, execution or formal test records have been made.

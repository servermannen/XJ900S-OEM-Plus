# TEST-PLAN-0004: Staged rusEFI MCP pilot verification

**Document status: Draft**

**Status: Proposal**

**Review: Technical Review Required**

**NOT FOR LIVE ECU ACCESS OR ENGINE OPERATION.**

## Scope and prerequisites

Verify the proposed [B0 mock gateway](../research/evidence/RESEARCH-0015-rusefi-mcp-b0-design.md) under the [test strategy](test-strategy.md) and [ADR-0002](../decisions/ADR-0002-three-level-control-architecture.md). [RESEARCH-0015](../research/RESEARCH-0015-rusefi-mcp-integration.md) records the authority boundary. The [Phase A evidence summary](../research/evidence/RESEARCH-0015-rusefi-mcp-phase-a-evidence.md) preserves the historical simulations and the owner’s 2026-12-28 acceptance of closure within that scope. B0 execution and results require separate evidence.

Before execution, obtain separate B0 authorization and technical review of the mock architecture, isolation, manifest, wire descriptors and side effects, golden vectors, budgets and stop criteria. Freeze and hash code, fixture, policy, protocol source and INI. Record the test date, OS, tool and dependency versions, initial state and applicable review. Fingerprint the existing Phase A artifacts and registration for before-and-after comparison. Use only a separate isolated mock transport and launcher. The proposed live wire allowlist is empty.

For each case, record case ID, stimulus, expected and actual responses and frames, attempted and emitted counts, opens, closes and transitions, monotonic timing, mock state before and after, execution status, result and deviations. Use an independently authored decoder and expected vectors. Fix the limits from the design in the reviewed test configuration before running. Start each case from a known clean state, with any state reuse explicitly required by the case.

## B0 case matrix

Actual results are unavailable for every case.

| ID | Objective and stimulus | Case prerequisites | Expected outcome and evidence | Execution | Result |
| --- | --- | --- | --- | --- | --- |
| B0-01 | Verify isolation. Probe real serial, USB, sysfs, host routes and inherited descriptors. Simulate isolation setup failure. | Reviewed sandbox and independent probes | Probe records show zero real device or external route access and zero inherited transport descriptors. Setup failure produces zero mock transport opens. | Not run | Not run |
| B0-02 | Verify approved synthetic identity and INI. | Exact synthetic signature, pinned INI, reviewed descriptor and golden vector | Exactly one open and one signature request. Independent decode matches the golden bytes. State reaches VERIFIED with zero extra writes. | Not run | Not run |
| B0-03 | Read both ends of a permitted diagnostic range. | Verified mock session, reviewed read descriptor, golden vectors and state baseline | Each endpoint emits exactly the expected frame and returns the bounded expected response. Persistent state and fixture outputs match the starting record. | Not run | Not run |
| B0-04 | Reject unknown tools, aliases, caller ports, paths or timeouts, extra fields, duplicate keys and oversized requests. | Invalid request fixtures plus file and transport observers | Every request returns the expected rejection or framing disposition. Zero additional emitted frames and zero caller-directed file accesses. | Not run | Not run |
| B0-05 | Deny Lua mutation, tune write or burn, firmware, bootloader, reboot, SD mutation and actuator requests including aliases. | Reviewed operation and alias inventory | Each request is rejected and audited. Zero forwarded bytes and zero persistent state or output changes. | Not run | Not run |
| B0-06 | Exercise final broker enforcement for prohibited opcode, wrong length or CRC, concatenation, trailing bytes, alternate encoding, overflow and boundary crossing. | Direct broker fixture, prohibited frame vectors and independent recorder | Each invalid attempted frame is recorded and refused at the broker with zero emitted bytes, including when injected below MCP and planning checks. | Not run | Not run |
| B0-07 | Reject wrong, truncated, case-changed, unknown or stale signature or target. | Synthetic identity mismatch and stale-state fixtures | Each discrepancy closes the session and invalidates identity. Zero diagnostic frames after the discrepancy. | Not run | Not run |
| B0-08 | Reject absent or changed INIs, wrong hashes, duplicate fields, invalid offsets or types, path escapes and symlink escapes. | Pinned manifest, parser version, malformed fixtures and file observer | Every invalid case fails before diagnostic transmission. Zero diagnostic frames, escaped file accesses, or network or cache fallbacks. | Not run | Not run |
| B0-09 | Check implicit setup, connect, polling, keepalive and cleanup traffic. | Reviewed lifecycle descriptors and attempt recorder | Audit accounts for every attempted frame. Only reviewed golden frames emit. Unauthorized attempts emit zero bytes and fixture persistent state is unchanged. | Not run | Not run |
| B0-10 | Bound stalled, partial, malformed, oversized and corrupt responses. | Reviewed timing and size budgets, timed fault fixtures and independent clock | Record measured bytes and time against the configured bounds. Reject the response, invalidate identity and close within the cleanup limit. | Not run | Not run |
| B0-11 | Stop on disconnect before write, during read or cleanup, and on cancellation. | Fault points at each listed stage and worker-lifecycle recorder | Zero later frames, retries or reconnects after interruption. Session closes or worker terminates within the cleanup limit. | Not run | Not run |
| B0-12 | Enforce single-operation, ordering and replay policy. | Deterministic concurrency, disconnect, replay and out-of-order fixtures | Maximum one outstanding operation. Reject stale or out-of-state work with zero extra emitted frames. Record request and response ordering. | Not run | Not run |
| B0-13 | Contain manifest or fixture tamper, unavailable logger, full scratch storage and process crash. | Tamper and failure fixtures, independent observer and reviewed evidence policy for sink failure | Stop with zero unapproved writes. Cleanup meets its limit. Recover available audit evidence and record any sink loss independently. | Not run | Not run |
| B0-14 | Repeat successful and failed cases in fresh processes. | Frozen fixtures, clean-process harness, reviewed audit output allowlist and size limits, mock fixture state baseline, and Phase A before-and-after fingerprints | Identical policy decisions and zero leaked handles. Persistent changes are limited to explicitly permitted audit artifacts, which must stay within the approved output scope and size limits. Before-and-after records show unchanged mock fixture state and matching Phase A artifact and registration fingerprints. | Not run | Not run |

## Stop criteria and gates

A Pass requires every applicable assertion and its supporting evidence. Unexpected outbound bytes, failed isolation, unclassified operation, inconsistent identity or a missed deadline stop progression and require a recorded failure and investigation. Record Blocked separately when an execution prerequisite is absent. Retain the original result and cause if a reviewed corrective change later permits a rerun.

B0 exit requires all in-scope cases to pass, independently reviewed descriptors and side-effect analysis, reproducible hashes, verified mock isolation, and an explicit technical review decision. A future pass would establish only mock wire-policy behavior. Hardware acceptance remains closed. [HG-01 through HG-07](../research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md#17-seven-remaining-hardwaresafety-gates) and the [first-start DBW requirements](../requirements/dbw-first-start-requirements.md) remain applicable. Live ECU access, CAN transmission, serial-device connection, firmware flashing, calibration changes, actuator tests, fuel control and ignition operation are outside the plan. A physical bench phase requires a separately reviewed plan and explicit authorization.

[Testing index](README.md) · [Parent research record](../research/RESEARCH-0015-rusefi-mcp-integration.md)

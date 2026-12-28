# rusEFI MCP Phase B0 mock gateway design

**Parent record** [RESEARCH-0015](../RESEARCH-0015-rusefi-mcp-integration.md)

**Document status: Draft**

**Status: Proposal**

**Review: Technical Review Required**

**NOT FOR LIVE ECU ACCESS OR ENGINE OPERATION.**

## Scope and authority

B0 proposes a separately named gateway and launcher for simulated wire fixtures. Implementation and execution require separate authorization. The Phase A artifacts and registration are the preservation baseline. This design grants no authorization for a new registration, real serial or CAN backend, physical target, or live operation. Under [ADR-0002](../../decisions/ADR-0002-three-level-control-architecture.md), the host has no authority over Level 1 throttle, fuel, ignition, pumps or shutdown.

## Tool and transport boundaries

Validate the MCP envelope, exact tool names, argument schema, request size and bounded deadlines at the stdio boundary. A diagnostic planner maps accepted operations to immutable protocol descriptors. A transport broker owns session state and policy and validates every encoded outbound frame immediately before the single mock transport write entry point. The client cannot supply raw frames, command strings, addresses, CRCs, device selectors or paths. Automatic connection and generic upstream commands must have no route to the writer.

The proposed live wire allowlist is empty. Candidate mock descriptors are limited to exact signature retrieval and narrowly bounded read-only diagnostics. For each candidate, review the pinned host protocol source and firmware handler for opcode, framing, lengths, checksum, state and range constraints, response layout, semantics and side effects. Require independent descriptor and fixture review before exercising it. Record attempted and emitted frames, opens, transitions and closes. Compare emitted frames through an independent decoder and independently authored golden vectors.

Reject unknown or ambiguous frames, aliases, overflow, alternate encodings, concatenation, trailing data, out-of-state operations and replay. Generic memory access, Lua, tuning and burn, SD changes, bootloader, firmware update, reboot, output tests, control commands, network fetch and automatic discovery are outside the allowlist. Setup, handshake, polling, keepalive and cleanup traffic are subject to the same checks. Closing a transport may emit only independently reviewed, explicitly allowed traffic.

## Synthetic identity and session state

Use a reviewed offline manifest keyed by complete synthetic identity, including exact signature bytes, target, version/build and evidence source, plus exact INI SHA-256 and parser version. Signature retrieval is allowed only in the identification state through a reviewed mock descriptor. Use exact comparison and a manifest-pinned INI with bounded size, depth, field count and integer ranges. Reject duplicate or ambiguous definitions, invalid types, out-of-range offsets, overflow and response layout mismatches. Disallow prefix matches, cached identity, caller paths, automatic INI download and fallback.

The proposed state sequence is `CLOSED → MOCK_IDENTIFY → VERIFIED → DIAGNOSTIC → CLOSED`. Discrepancy, timeout, cancellation or disconnect transitions to `FAILED`, stops sends, clears buffers, closes the session and invalidates identity. Start a new session with fresh identification. Disallow automatic reconnection and retry of unclassified operations.

## Isolation and proposed limits

Use an unprivileged process with an in-process mock or isolated local fixture, read-only runtime and manifest, cleared environment, bounded dedicated scratch and output, and no inherited transport descriptors. Exclude real device mounts, external network routes, USB, sysfs, arbitrary filesystem access and request-controlled subprocesses. Fail before opening a transport if isolation setup fails.

All values below are **Status: Proposal**. Fix the values in a reviewed configuration before test execution.

| Limit | Proposed value |
| --- | --- |
| Request and response | At most 16 KiB per request and 64 KiB per response |
| Concurrency | One outstanding operation |
| Identification and diagnostic deadlines | At most two seconds each |
| Total session | At most 30 seconds |
| Cleanup | At most one second, including worker termination if close stalls |

Use monotonic timing. Bound partial reads, queues and logs. Preserve bounded audit records of the operation, descriptor, fixture frame bytes or hash, state, result and forwarding count. Record synthetic identities only. Define the independent evidence required when the audit sink itself fails.

## Review and progression

The [verification plan](../../testing/TEST-PLAN-0004-rusefi-mcp-staged-pilot.md) specifies the evidence for mock-only review. All cases remain **Not run**. B0 implementation, descriptors and results are outstanding. Actual delivered ECU identity and applicable INI are **Status: Unverified**.

Any later physical bench proposal requires separate technical review and authorization. Its prerequisites include positively verified device and interface identity, exclusive access without discovery or fallback, reviewed live transport and wire policy, protected power, inhibited hazardous outputs, safe loads, shutdown and fault handling, and independent CAN no-transmit evidence. Hardware acceptance remains closed, HG-01 through HG-07 remain open, and the [first-start DBW requirements](../../requirements/dbw-first-start-requirements.md) remain applicable.

[Parent research record](../RESEARCH-0015-rusefi-mcp-integration.md) · [Test strategy](../../testing/test-strategy.md)

# rusEFI MCP Phase A offline evidence summary

**Parent record** [RESEARCH-0015](../RESEARCH-0015-rusefi-mcp-integration.md)

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR LIVE ECU ACCESS OR ENGINE OPERATION.**

## Source and closure scope

**Status: Confirmed.** Phase A executed on 2026-12-21 within an offline host-build and simulation scope. The retained execution report, test results, gateway and launcher source, protocol transcripts, configuration comparison and isolation probe support the findings below. The pinned upstream [host-tool revision](https://github.com/rusefi/rusefi/commit/3215f07cd2583534560def496418101ebbfd536b) is `3215f07cd2583534560def496418101ebbfd536b`, dated 09:26:05 UTC on that date.

## Owner closure decision

**Status: Accepted.** On 2026-12-28, the project owner explicitly approved closure of Phase A within its documented offline and simulated verification scope. The December 28 owner decision is the source of acceptance and supersedes the unresolved closure status.

**Status: Unverified.** The December 21 closure summary (`PA-SRC-03`) reported owner acceptance. The original December 21 authorization and acceptance message were unavailable for audit. Their provenance remains unverified after the December 28 decision.

**Status: Proposal.** Phase B0 remains a mock-only design proposal. B0 execution is **Not run**. Hardware acceptance remains **Closed**. **Review: Technical Review Required**.

## Chronology and traceability

| Finding | Evidence IDs and sources | Observed result |
| --- | --- | --- |
| Build environment | `PA-SRC-01`, upstream source and dependency metadata | Execution report records Debian OpenJDK 21.0.13.1 as the Gradle launcher and Codex CLI 0.179.0 for historical discovery. Retained Java release metadata identifies Eclipse Temurin 11.0.33.1+1. The wrapper properties pin Gradle 8.14.6. Source records pin the PCAN dependency at `7053f7d3ea3bd08fb47f9a8df4e107917dd3310c` and the Lua formatter at `b61e805660164947e11f09c7671379d87d570da2`. |
| Initial build and recovery | `PA-BLD-01`, `PA-BLD-02`, fat JAR hashes below | Initial build log records compilation failure with the PCAN submodule uninitialized. The successful retry after submodule setup records both ECU and CAN fat JAR tasks. Retained JAR hashes match the artifact manifest. |
| Offline tests | `PA-TST-01`, `PA-TST-02`, [individual test XML](#module-test-xml) | The initial offline run failed dependency resolution because Objenesis 3.3 was absent from the cache. After caching the dependency, the retained successful log and module test XML record 108 ECU tests across 15 suites and six CAN tests across one suite, with zero failures, errors or skips. |
| Raw inventory | `PA-MCP-01`, `PA-MCP-02` | Isolated initialize/list transcripts record 32 ECU tools and four CAN tools, with MCP protocol `2024-11-05`. Those probes used a nonexistent target. |
| Earlier gateway run | `PA-GW-01` | The gateway test log records 43 denials and one positive fixture forwarding. |
| Final gateway run | `PA-GW-02`, `PA-GW-03`, `PA-GW-04` | At 13:43:26 UTC, request, response and audit records match 47 tool calls to 47 responses. There were 46 denied calls with no fixture forwarding and one permitted `data_logging_status` call with one in-process fixture forwarding. The fixture reported offline simulation, disconnected, logging false and zero samples. |
| Isolation and fail-closed scope | `PA-ISO-01`, gateway and launcher hashes below, `PA-GW-02` through `PA-GW-04` | The retained namespace probe reported loopback only and no host ECU serial or USB device paths in the private device view. The launcher source corroborates private network and PID namespaces. Gateway source uses an exact tool name and empty arguments, bounded input framing and an in-process fixture. The denial evidence applies to the recorded requests. |
| Registration and discovery | `PA-SRC-01`, `PA-SRC-02`, `PA-MCP-03`, `PA-CODEX-01` through `PA-CODEX-05` | Initial fresh discovery failed on list metadata. The retained final fresh session reports no discovery error and lists only `data_logging_status` under `rusefi_phase_a_offline`. The two raw JAR servers were absent from the retained registrations. The retained backup and appended fragment reconstruct the historical post-registration hash in the execution report. Parsed comparison supports preservation of pre-existing settings at closure. |

## Captured inventories

- **Raw ECU, 32 tools** — `connect`, `ecu_info`, `set_lua`, `get_lua`, `lua_reset`, `send_command`, `command`, `read_output_channel`, `convert_log_to_csv`, `extract_tune_from_log`, `capture_engine_sniffer`, `start_data_logging`, `mount_to_ecu`, `mount_to_pc`, `get_sd_logging_profile`, `set_sd_logging_profile`, `sd_status`, `wait_for_sd_status`, `unmount_sd`, `sd_auto`, `format_sd`, `stop_data_logging`, `data_logging_status`, `read_messages`, `wait_for_message`, `read_tune`, `write_tune`, `import_ini_to_cache`, `download_bundle`, `update_firmware`, `reboot`, `reboot_to_blt`.
- **Raw CAN, four tools** — `connect`, `read_packets`, `wait_for_packet`, `status`.
- **Filtered Phase A, one tool** — `data_logging_status`, restricted to the simulated fixture.

The raw inventories describe catalog visibility. Source inspection recorded implicit connection behavior in some nominally read-only raw operations and administrative setup traffic in the raw CAN path. The Phase A gateway had only the in-process fixture and no real ECU or CAN transport.

## Artifact integrity and custody

### Retained records

The evidence IDs used above refer to the restricted originals. The basenames below are sanitized references for evidence custodians. The digests identify the retained bytes. The repository holds this summary.

| Evidence ID | Retained artifact | SHA-256 |
| --- | --- | --- |
| `PA-SRC-01` | Phase A execution report (`PHASE-A-REPORT.md`) | `751fd01af281f0dd07d2563cadd96f04360543428596364f4b0229fa7a5201e8` |
| `PA-SRC-02` | Closure and checksum validation summary (`VALIDATION.md`) | `0f3bed8bd13146c80dd07f1500cba5d39b70e3b8d987a8630f449d15e8c0ae12` |
| `PA-SRC-03` | December 21 review package cover note (`README.md`) | `ff2817f2d0017327ede14f6e6abe976be776e4593001896f10e05b9bac0e92ea` |
| `PA-BLD-01` | Initial build failure (`build.log`) | `d19d5b51beb6e5df7315c659d6237fb6e47e6599b63dda4bdad2635ba9e66628` |
| `PA-BLD-02` | Successful build retry (`build-retry.log`) | `dfd07ea0e99bb5122bfe34950d116e16c4aad0ac1cedc1f24f9986fc51cd370d` |
| `PA-TST-01` | Initial offline dependency failure (`offline-tests-missing-dependency.log`) | `b5f0d2d671efedff0303720cc3a6ea53498d9510d3946458ea7c2e9d934c2666` |
| `PA-TST-02` | Successful offline test run (`offline-tests.log`) | `52923a06087ed4f4f166a04d9bd134998192ff2456d1be277912af9edf51333e` |
| `PA-GW-01` | Earlier gateway run (`gateway-tests.log`) | `a7415be18eb9df0f41f065a4fbd169805d1a1d9011aa889e85c7cc856774f949` |
| `PA-GW-02` | Final gateway requests (`final-bypass-input.jsonl`) | `f9aaf48005014656405f5038ca827dc84fd2555a42e030e5a7a557b79a74ae53` |
| `PA-GW-03` | Final gateway responses (`final-bypass-output.jsonl`) | `75fcda530375b2e0aa124a72b0ebd1d8cd33ec946ae5d321fdaa475516161dfb` |
| `PA-GW-04` | Final gateway audit events (`final-bypass-audit.jsonl`) | `1491676d55d60c69b47577c5fb08ceb3f6f1643cec6ce5997dae37ff995eddc4` |
| `PA-ISO-01` | Namespace device and network probe (`isolation.log`) | `0f54485dca320dd5b5bca9f4d3527264e0a2e24373b55c17e5231b223cc3c314` |
| `PA-MCP-01` | Raw ECU catalog transcript (`raw-ecu.jsonl`) | `3b9470f560ea3cbacd8a1eb5aed7825fb7e648256a2cdf30e401bdd3f0611940` |
| `PA-MCP-02` | Raw CAN catalog transcript (`raw-can.jsonl`) | `94356a5b1c176d09f261eab426423f6ee52f51d7497767c06bda58b847b9add0` |
| `PA-MCP-03` | Filtered catalog transcript (`filtered-mcp.jsonl`) | `36b3b216f171bc76fcac155a586cbe58bf72055f4a127f668c9dd18143c387b8` |
| `PA-CODEX-01` | Pre-registration Codex configuration backup (`codex-config.toml.before`) | `bf6a5b9ce9a54ce724bee24b4f56aa4cfaffbc3e46160b0bd8be7dcacf5d8fc7` |
| `PA-CODEX-02` | Appended offline registration fragment (`config-added.toml`) | `dbac395d19ccdd2cb527ac204a5023821801de8d7c05ac19627f36b869cadd46` |
| `PA-CODEX-03` | Initial fresh-session discovery error (`codex-discovery-initial-failure.json`) | `29165222f5c7a8659ab1a5dafe689264cc706f1f298ff04900bb75f887bb1e53` |
| `PA-CODEX-04` | Successful fresh-session discovery (`codex-discovery.json`) | `42a98027ca98c3e610ef1f1f8720d3f44fce4f0748f8917208dab5d5872ac72b` |
| `PA-CODEX-05` | Reconstructed post-registration configuration (`PA-CODEX-01` followed byte-for-byte by `PA-CODEX-02`) | `9398cf8478ea4a187ef1fefc084b2091730e9c6209ab5f9335c0635647a9f113` |

A standalone full post-registration snapshot and a separate registration-list capture were unavailable in the retained evidence. The reconstruction matches the historical hash in `PA-SRC-01`. The current runtime result remains unverified. No original December 21 authorization or acceptance message was available to fingerprint.

### Module test XML

Each row identifies one retained XML report by module and suite. The suite name and count come from the XML root. All rows record zero failures, errors and skips.

| Evidence ID | Module | XML suite | Tests | SHA-256 |
| --- | --- | --- | --- | --- |
| `PA-XML-ECU-01` | `mcp_ecu` | `com.rusefi.mcp.BundleDownloaderTest` | 9 | `94c4665404d870c3c74ba3232829e3b82f29f0a10ff6048639611872f7ec06ae` |
| `PA-XML-ECU-02` | `mcp_ecu` | `com.rusefi.mcp.ConsoleChannelCatalogTest` | 7 | `d795c1944e1113c7557de275d9b017ab9edb89474b70da7bdc819610b9a224d6` |
| `PA-XML-ECU-03` | `mcp_ecu` | `com.rusefi.mcp.ConsoleDiagnosticsTest` | 10 | `bde257ef5e36cb282524c442763cb4f59173161984475cc1cb4b6f3816dc665a` |
| `PA-XML-ECU-04` | `mcp_ecu` | `com.rusefi.mcp.ConsoleEcuSessionTest` | 6 | `9c9feeedaea2ba34d471e3d1c65cfceadba25aa197418f2729d8c09a1510f6a2` |
| `PA-XML-ECU-05` | `mcp_ecu` | `com.rusefi.mcp.ConsoleSnifferCaptureTest` | 4 | `19917c79d41f954a6f4e7732ed6df331251e3e5a9219326445b411a191a711a1` |
| `PA-XML-ECU-06` | `mcp_ecu` | `com.rusefi.mcp.ConsoleTuneFieldsTest` | 13 | `3299a651a2ebb0d7a1ed8cb4d201e90fff1e7ff34b7749560b5d9780c3fe4940` |
| `PA-XML-ECU-07` | `mcp_ecu` | `com.rusefi.mcp.EcuDataLoggerTest` | 5 | `fe096b3f376a69de2dc8cfb66a58ee9b7effa81e39a27ebee02b2a6ac9cac49f` |
| `PA-XML-ECU-08` | `mcp_ecu` | `com.rusefi.mcp.EcuFirmwareUpdaterTest` | 7 | `8530d8cbc639212fa959aa5bcfeb696010778f55c3c4ca70086c122de0c54250` |
| `PA-XML-ECU-09` | `mcp_ecu` | `com.rusefi.mcp.EcuMcpServerOutputChannelTest` | 1 | `cb4260785b7ad10f98034d8580b87e7116f35d94265d978f14cfbbef45179180` |
| `PA-XML-ECU-10` | `mcp_ecu` | `com.rusefi.mcp.EcuMcpServerTest` | 11 | `e8fd4b7111b3e35f556a742eb1268c0da0c2cccb8459378408618b1855a4a820` |
| `PA-XML-ECU-11` | `mcp_ecu` | `com.rusefi.mcp.EngineSnifferCaptureTest` | 5 | `316284eb7eb0ff1c38fc8ebeb28b1638ce32a1087e1c11a00cb93d3e7661c71f` |
| `PA-XML-ECU-12` | `mcp_ecu` | `com.rusefi.mcp.LuaIncludeSyntaxMcpTest` | 2 | `f22565656a10546f6c5519d0027af5bb9811d90b46eb0d1e0221e41145c61b8c` |
| `PA-XML-ECU-13` | `mcp_ecu` | `com.rusefi.mcp.MslToCsvTest` | 5 | `90d9535013e1b84ac30d0736417337c367ec7b75b48849b8e3a95ab58d1bd45b` |
| `PA-XML-ECU-14` | `mcp_ecu` | `com.rusefi.mcp.SdCardMountTest` | 17 | `e7acd00cf936cf5b3fd0c5e266b1fbf422350dc277ebdf43a99631dbef0154fa` |
| `PA-XML-ECU-15` | `mcp_ecu` | `com.rusefi.mcp.tools.IniToolsTest` | 6 | `71827693cfe8c3094f260f2f295b8e876662376405878cd87c3abea2de156b70` |
| `PA-XML-CAN-01` | `mcp_can` | `com.rusefi.mcp.CanSnifferMcpTest` | 6 | `4c357640094e8c4d98d842006689e1c9e32431bbb38bf035098bdf60c63acfaf` |

### Build artifacts and archives

| Artifact | Verified SHA-256 |
| --- | --- |
| ECU MCP fat JAR | `dda5bdc16f00e7ade3ffbaea9cec58c1d93912d37e34b3269c229d28ae9d7d09` |
| CAN MCP fat JAR | `37a91a064c2a04be562a28113690e4ef05cea9607b2d4dbd16dfe5883fbfe402` |
| Offline gateway | `2335f437aa2750d6c31f36c408b47b0de472322847d145d3120576efd4eed2e4` |
| Offline launcher | `90449c85e1c6af7a96244b5e664773c5a3ded7df8b6a938f9864f8b6aaf1dd73` |
| Offline test harness | `0f1a5516553a8ddf7fe82234f13c65e467a055d5f024130bef9d2baf56972d88` |
| Temurin 11 download | `3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d` |
| Gradle 8.14.6 distribution | `24fc39aedd1b68c3de8e4d46a0277c9b42d9ccdb172231a634fad54a3693e50a` |
| Upstream wrapper bootstrap JAR | `ed2c26eba7cfb93cc2b7785d05e534f07b5b48b5e7fc941921cd098628abca58` |
| December 21 sanitized review archive | `f4fb3e6363d9f26c69c38210c35f06198f746407c43f94e6e5f1f3e604c98e9c` |
| December 21 restricted baseline archive | `cf380b5626e879218c942930db462aa30caa9cf2675f1319913102c538b18a96` |

Both archive hashes and the review package manifest verified. The baseline file manifest verified against 32,831 retained files. The archives and original report, transcripts and configuration evidence are retained outside the repository. This summary is the publication record.

## Subsequent observation and limits

**Status: Confirmed.** On 2026-12-28, before the detailed audit-only scope arrived, one call to the named simulated status tool returned a denial. This is separate from the December 21 runs. A read-only configuration comparison matched the retained pilot stanza and found that the full configuration had changed since closure.

**Status: Unverified.** The cause of the later denial and current fresh-session runtime behavior remain unresolved. The historical offline records do not establish physical disconnection, the identity or compatibility of the delivered ECU, live wire restrictions, CAN no-transmit behavior, or hardware and operational safety. The [hardware gates](../RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md#17-seven-remaining-hardwaresafety-gates) and [first-start requirements](../../requirements/dbw-first-start-requirements.md) still apply.

[Parent research record](../RESEARCH-0015-rusefi-mcp-integration.md) · [Staged verification plan](../../testing/TEST-PLAN-0004-rusefi-mcp-staged-pilot.md)

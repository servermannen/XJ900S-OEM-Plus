# RESEARCH-0014: MitCad pilot and installation plan

**Document status: Draft**

**Review: Technical Review Required**

**Initial inventory date:** 2026-12-01

**Reconciliation date:** 2026-12-28

Recovered from the existing draft, SHA-256
`633e18cce161d8b95c6b1805d578c515ec34097b7eee45d9e62f01cbfa4114ed`.
The full draft and operational evidence are retained in restricted storage.

**Status: Accepted** — The project owner prioritized MitCad v0.78.0 for evaluation as a potential Fusion replacement. A migration decision follows the pilot. The work follows the staged approach in [ADR-0001](../decisions/ADR-0001-project-principles.md), the system ownership in [ADR-0002](../decisions/ADR-0002-three-level-control-architecture.md) and the priority order in [ADR-0004](../decisions/ADR-0004-project-priority-order.md).

**Status: Accepted.** The owner authorized the verified user-local installation on the Linux test host, FUSE-free extraction, temporary Codex MCP settings, synthetic read-only and write-refusal tests, and GUI tests when a graphical session is available. The pilot excludes existing designs, GitHub and Fusion credentials, and permanent Codex changes. It preserves the Fusion integration. Windows installation, SMB activation, repository creation, commits, pushes and merges are outside this approval. Report the results, deviations and blockers before starting the next phase.

**Status: Accepted.** The owner later authorized a staged functional pilot with synthetic model writes, Windows preparation and testing in an isolated standard-user environment, preparation of the shared workflow, and automatic commits and restore in a temporary local test repository with no remote. The approval includes phase reports before proceeding. Existing designs, the Fusion integration, permanent Codex settings, SMB activation and Git writes in the project repository remain outside this authorization.

## Environment inventory

| Item | Finding on 2026-12-01 | Status |
| --- | --- | --- |
| Host | Linux, Debian 13.8 (Trixie), amd64, kernel `6.12.118+deb13-amd64`, glibc `2.41`. Host `libstdc++` exposes `GLIBCXX_3.4.33` and `CXXABI_1.3.15`. | Confirmed |
| AppImage support | FUSE 3 is installed. `libfuse2`/`libfuse2t64` was absent from the installed package list, and `/dev/fuse` was unavailable in the inventory shell. The host desktop's access to the device is unverified. | Confirmed for inventory shell |
| Desktop | The command shell had no display variables. Session metadata and a connection probe confirmed an active local Wayland desktop with Xwayland. | Confirmed |
| Codex | Standalone `codex-cli 0.172.0`. The user configuration trusts the project and has an enabled Fusion MCP entry with tool filtering. No MitCad MCP entry or project `.codex/config.toml` was found. The inventory listed configuration metadata without connecting to Fusion. | Confirmed |
| MitCad | The pinned AppImage is installed in the Linux test user's private, version-specific application directory. | Confirmed |
| Project checkout | Local `main` was at `6d1a7a1`, with unrelated CKP work in progress. GitHub `main` was two commits ahead at `d6228b8` and includes the merged intake measurements cited below. | Confirmed |

## Release pin and verification

**Status: Confirmed.** The official Linux x86-64 asset `Mitcad-0.78.0-x86_64.AppImage` (asset ID `812163921`, 326,203,896 bytes) was downloaded to owner-only temporary staging with file mode `0600`. The downloaded bytes matched the SHA-256 below. The outer update manifest and the `linux-x64` asset statement both passed Ed25519 verification with OpenSSL using the release key independently retrieved from the pinned upstream source. The signed version, asset URL, size and digest matched. The manifest is valid through 2027-02-28. [Release assets](https://github.com/mitcad/Mitcad/releases/expanded_assets/v0.78.0), [release API metadata](https://api.github.com/repos/mitcad/Mitcad/releases/tags/v0.78.0), [pinned release key](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/packaging/update-key.txt), [signature format and verifier](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/updates.md#signing-a-release)

| Verification input | Pinned value |
| --- | --- |
| AppImage SHA-256 | `b4b62fb99b8a2f8f00724546f4690b2e205fb96ff795d3ce94078a225816ae42` |
| Observed manifest SHA-256 | `eef9cee47482b9ef51de2a62e3e31507bbc2bd3833f9ba21a7b5ab4963b6e9d1` |
| Ed25519 release public key | `32747b4657788add18c157ff5db1010f5882d5f056fd05b829e7041c102c7aa9` |

**Status: Confirmed.** The AppImage's embedded `.sha256_sig` and `.sig_key` sections are empty. The release asset list contains no detached signature file. GitHub reports that the release is mutable and the annotated tag is unsigned. The queried GitHub artifact attestation endpoint returned HTTP 404. The release identifies both Linux and Windows packages as rc2 from `d2aebcf70964`. The public `v0.78.0` tag targets `6aedd22ba5d8c5356930aebc26690010764bb711`. Anonymous API requests returned HTTP 422 for the rc2 commit lookup and HTTP 404 for the comparison with the tag target. The pinned development guide describes separate release branches and one public snapshot commit for each release tag, which explains how candidate and tag commit IDs can differ. The signed manifest authenticates the release asset against the upstream key. [Release notes](https://github.com/mitcad/Mitcad/releases/tag/v0.78.0), [annotated tag metadata](https://api.github.com/repos/mitcad/Mitcad/git/tags/b9bfb159bed1c2a8d974cb3f52e5a1d3bfe77e24), [pinned branch and release workflow](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/development.md#branches)

**Status: Unverified.** The rc2 tree, ancestry, differences from the tagged tree and source-to-binary reproducibility remain unknown. Resolving them requires the full rc2 commit and reachable source or a source archive, plus verifiable build inputs or an attestation tied to the signed binary digest. The public tag supplied the pilot documentation and synthetic fixture.

The upstream source is MIT licensed, with a notice-retention condition on redistribution of software copies or substantial portions. Upstream describes a local desktop modeler with Linux support, parametric history, file import and Git integration. Application limits, the practical offline workflow and import fidelity for the project model remain pilot questions. [Pinned license](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/LICENSE), [tagged README](https://github.com/mitcad/Mitcad/blob/v0.78.0/README.md)

## Installation plan

**Status: Confirmed.** The Linux installation and CLI smoke test followed the owner's approval. OpenSSL reverified the manifest and Linux asset statements immediately before installation. The installed bytes matched the pinned SHA-256 and the AppImage is owner-readable and executable with mode `0500`. The pilot extracted it with `--appimage-extract` and ran the extracted `AppRun` from private temporary storage. `cli --version` returned `mitcad-cli 0.78.0`, and `cli --help` and `cli mcp --help` exited successfully.

**Status: Proposal.** Use the following procedure to repeat the Linux installation and launch.

1. Recheck the staged artifact's hash immediately before installation. If it needs downloading again, use the [exact release asset](https://github.com/mitcad/Mitcad/releases/download/v0.78.0/Mitcad-0.78.0-x86_64.AppImage) and repeat the hash and signature checks. A renewed manifest can have a new digest. Verify its signature, version, validity and unchanged pinned asset digest before use.
2. Install per user in a version-specific directory. Keep the absolute executable path pinned and the install read-only where practical. Set `MITCAD_NO_UPDATE_CHECK=1` in the pilot launch environment. Keep the optional browser component and Git remote actions outside the pilot. [Tagged updater documentation](https://github.com/mitcad/Mitcad/blob/v0.78.0/docs/updates.md)
3. Use a private filesystem view, process and network namespaces, a clean launch environment and private XDG directories. First GUI launch can write desktop and MIME registration under `XDG_DATA_HOME`. Run `--appimage-extract` in a private directory and invoke the extracted `AppRun`. Begin with `cli --version`, `cli --help` and `cli mcp --help`, then open only a synthetic fixture in the isolated GUI. [Tagged Linux packaging](https://github.com/mitcad/Mitcad/blob/v0.78.0/docs/development.md#linux-appimage), [AppImage FUSE fallback](https://docs.appimage.org/user-guide/troubleshooting/fuse.html)
4. Record the version, help, loader errors, launch mode and GUI result. Stop on a pin or version mismatch. To roll back, stop the pilot processes and remove the version-specific app file and the private temporary pilot state.

## Local CLI and MCP verification plan

**Status: Proposal.** Repeat the tests against the runtime results below. [Tagged CLI source](https://github.com/mitcad/Mitcad/blob/v0.78.0/tools/cli/main.cpp), [tagged MCP guide](https://github.com/mitcad/Mitcad/blob/v0.78.0/docs/mcp.md), [Codex MCP configuration](https://developers.openai.com/codex/mcp)

| Pilot | Proposed command and boundary |
| --- | --- |
| Headless | Run the pinned AppImage's extracted `AppRun cli mcp --workspace /absolute/pilot/fixtures --read-only`. The workspace must exist. MCP uses stdio. The guide documents up to 64 open handles and an optional `--memory-limit` in MiB. Restrict filesystem access to the pilot paths with OS isolation. |
| GUI | Use the pinned AppImage with `cli mcp --list-instances`, then `cli mcp --connect --instance ID` from the bridge. Set the same private `MITCAD_MCP_DISCOVERY_DIR` for GUI and bridge. The bridge uses a token-authenticated local listener. Use a single synthetic document in an isolated GUI profile. Omit `--mcp-folder` and avoid the GUI's automatic Codex setup. The built-in headless `--read-only` switch does not apply to a GUI connection. |
| Codex | Start with session-scoped `-c` overrides and one pilot MCP entry at a time. Set the absolute command, arguments and `enabled_tools` explicitly. Allow headless `document_open`, `document_list`, `model_query`, `model_reference` and `document_close`. For GUI allow only `document_list`, `model_query`, `model_reference` and `ui_state`. Pass `MITCAD_MCP_DISCOVERY_DIR` explicitly in the GUI MCP server's `env` and connect through a stdio filter that rejects every other tool call. Restrict the raw bridge and discovery records to the private test environment. The Codex allowlist governs tool visibility. The raw GUI server exposes a broader interface. |

- [x] Use a copy of the upstream synthetic `v1_boss.mitcad` fixture and a local MCP harness to initialize and capture `tools/list`. Open, list, query `parameters`, `bodies` with properties and `timeline`, and close in headless mode. Compare expected fixture values and confirm unchanged file hashes and directory contents. [Tagged fixture](https://github.com/mitcad/Mitcad/blob/v0.78.0/tools/cli/tests/v1_boss.mitcad), [upstream read-only tests](https://github.com/mitcad/Mitcad/blob/v0.78.0/tools/cli/mcp-test.py#L863-L890)
- [x] In headless mode, verify rejection of create, mutation, save, STEP export, render-to-file and absolute, traversal and symlink reads outside the workspace. Use only disposable test files. Treat any unexpected write, open or model-state change as a failure. Compare both the input hashes and before/after model state.
- [x] In the isolated GUI, compare Codex's exposed catalog to the GUI allowlist. Verify a query against the intended instance. Send mutation, UI action, save and export requests directly to the filter with a test harness and verify rejection before forwarding, unchanged on-disk hashes and unchanged document state. Record GUI read-only access as unverified if the boundary cannot be enforced. Retain the selected instance and results without retaining credentials or raw MCP traffic in the engineering repository.
- [x] Record the runtime catalog, expected and actual results, and reproducible failures from the synthetic pilot.
- [ ] Obtain separate approval for model-writing tools and any pilot involving project designs.

## Windows installation preparation

**Status: Confirmed.** The Windows x64 v0.78.0 installer `mitcad-0.78.0-windows-x64.exe` (asset ID `812162492`, 226,143,783 bytes) was staged privately on the Linux test host. Its SHA-256 is `c3ec7a32428c2ea6a071239db3e6da5b89caddfd33610d442cfdca26842ed53b`. The release manifest and its installer asset statement passed Ed25519 verification, and the staged file matched the signed size and digest. The installer PE has no Authenticode signature. The portable ZIP has a GitHub-listed digest and is outside the signed manifest. Transfer and runtime checks on the Windows test host are **Status: Unverified**. [Release assets](https://github.com/mitcad/Mitcad/releases/expanded_assets/v0.78.0), [signed update verification](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/updates.md#signing-a-release)

**Status: Proposal.** Use a clean x64 Windows environment with OpenGL 2.1 or later and a standard user profile isolated from host CAD files and credentials. After transfer, recheck byte length and SHA-256 with `Get-Item` and `Get-FileHash -Algorithm SHA256`, verify the manifest and asset statement against the pinned Ed25519 key, and record `Get-AuthenticodeSignature`. The expected Windows code-signing status for these verified bytes is `NotSigned`. Use **Just for me** in the clean profile. Its default path is `%LOCALAPPDATA%\Programs\Mitcad`, and the installer registers file associations and an uninstall entry for that user. An existing installation in the same scope can be removed by the installer, so verify the profile is clean first. Pause for separate approval if elevation is required. Launch with the process-scoped `MITCAD_NO_UPDATE_CHECK=1`. Repeat the version, CLI and synthetic GUI edit and reopen checks, then record the user installation scope and uninstaller. Keep the optional browser and automatic assistant setup outside the test. [Pinned Windows installer instructions](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/development.md#windows-installer), [PowerShell file hash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

## Read-only SMB and Git evaluation

**Status: Confirmed.** On the Linux test host, `smbd`, `nmbd` and `samba-ad-dc` were inactive and their systemd units were absent. No TCP listener was present on port 139 or 445 at the time of inspection. The live share and Windows behavior are **Status: Unverified**.

**Status: Proposal.** After separate SMB activation approval, expose only revision-named snapshots from a dedicated directory outside home directories, worktrees and the active design folder. Require an authenticated reader, read-only Samba access and read/traverse-only filesystem permissions. Keep the write list empty, disable guest access and symlink following, and require SMB 3 encryption on the trusted LAN. Use a single-file v2 viewing copy for imported bodies and verify any linked designs separately. A v3 project can store imported bodies in `.mitcad/brep/`. [Debian Samba configuration](https://manpages.debian.org/trixie/samba-common-bin/smb.conf.5.en.html), [pinned CAD file format](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/architecture.md#L4884-L4917)

From the Windows test host, record the negotiated dialect and encryption with `Get-SmbConnection`, list and copy a synthetic snapshot to a private local folder, then compare its SHA-256 and open and measure it locally. Verify that SMB refuses create, overwrite, rename and delete on disposable files and that the server-side hashes and directory listing are unchanged. Test direct UNC viewing separately. [Windows SMB connection details](https://learn.microsoft.com/en-us/powershell/module/smbshare/get-smbconnection)

**Status: Confirmed.** In the pinned source a MitCad project with a Git root records changed saves as commits. Its normal autosave records no version. Opening an older version reads its committed tree without a checkout. Restore creates a new commit. Cloud projects use system Git, can send changed saves automatically, and can take remote edit locks. Divergent design files require an explicit conflict choice. Cloud sharing includes the repository history and its recorded author identities. It excludes linked designs outside the project. [Pinned versioning implementation](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/core/vcs/src/lib.rs#L2-L44), [pinned save behavior](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/user-guide.md#L16549-L16563), [pinned Cloud project guide](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/user-guide.md#L16938-L17114)

**Status: Proposal.** Use SMB snapshots for observation and keep the current pilot fixtures in an unversioned directory. After separate approval for a private Git pilot and its write operations, use two independent working copies with one editor per design. Check changed saves, no-op saves, historical opens, Restore, linked dependencies and conflict copies with synthetic files before enabling a remote workflow. In an approved Cloud pilot, **Open Read-Only** is documented to skip the edit lock. Validate that behavior and use read-only transport credentials for the viewer. Cross-device behavior is **Status: Unverified**. [Pinned edit-lock guide](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/user-guide.md#L17176-L17227)

## CAD work after the read-only pilot

### Prior CAD integration patch

**Status: Unverified.** At the initial inventory the earlier patch was unavailable in the working tree, reachable local history and stashes, or the surveyed GitHub branches and pull requests. The existing merged intake evidence PR is a separate documentation change. The 9 December continuation records its later recovery and limited verification. Compare its CAD-independent requirements, evidence schema and privacy conventions with the existing records, then reuse still-applicable changes with provenance. [Merged intake evidence PR](https://github.com/servermannen/XJ900S-OEM-Plus/pull/1)

### Intake adapter import and checks

**Status: Accepted.** Use saved Fusion version 18 as the intake adapter migration reference, by owner instruction on 10 December 2026. The revision-specific Windows export record and frozen manifest identify the December 10 v18 package. The saved revision of the December migration inputs remains **Status: Unverified**.

**Status: Proposal.** **Review: Technical Review Required.** For future revision-linked checks, use the frozen export and a separate working copy under the applicable authorization. Record the source revision, hashes, dependency inventory and matching reference STEP in restricted storage. The December 1 pilot used synthetic inputs.

Run the documented `cli import-f3d COPY --save NATIVE --report REPORT --json` against the working copy after approval. Keep the importer's default verification and comparison enabled. Review the report for parametric, partial, fallback and skipped results and inspect missing or unresolved references. The raw archive import uses the direct CLI or GUI. The MCP pilot reads the resulting native document. [Tagged CLI source](https://github.com/mitcad/Mitcad/blob/v0.78.0/tools/cli/main.cpp), [tagged MCP guide](https://github.com/mitcad/Mitcad/blob/v0.78.0/docs/mcp.md#tools-and-results)

| Check | Proposed evidence |
| --- | --- |
| Parameters and dimensions | Compare names, units, expressions, values and evaluated dimensions against the frozen baseline. Measure the interface and construction datums using declared units and source tolerances. |
| History and editability | Check sketches, constraints, ordered features, references and recompute failures. On a disposable native copy, vary and restore one approved parameter and verify the expected dependent geometry after both recomputes. Reviewing a timeline alone does not demonstrate editability. |
| Geometry | Check units, origin, axis orientation and datums. Check body and solid counts, kernel validity, mass properties, key dimensions and clearance geometry. Check independent reference geometry where available. Treat shape fallback separately from parametric coverage. |
| STEP | Export to a new private path with a recorded schema. Reopen or compare against the matching reference using the documented `cli export` and `cli compare-step` interfaces with reviewed thresholds. Record units, body counts, dimensions, deviation, and reference revision. |

Use the revolve, port bodies, named pitch parameter, keep-outs and exploratory loft identified in [RESEARCH-0006](RESEARCH-0006-intake-and-throttle-body-interface.md) as feature-level checks. Use the exact source copy for the expected values. The [merged cylinder-head evidence](https://github.com/servermannen/XJ900S-OEM-Plus/blob/d6228b8e003986068cff9f924dfdef39fcfe5f4c/docs/research/evidence/RESEARCH-0006-xj-cylinder-head-owner-measurements.md) records provisional adapter references with their evidence limits. Keep import, CAD comparison and physical acceptance results distinct.

### First native design

**Status: Proposal.** **Review: Technical Review Required.** Prepare the trigger wheel as a separate MitCad prototype after the pilot. Derive named parameters, units and reference datums from [RESEARCH-0003](RESEARCH-0003-trigger-and-synchronization-strategy.md) and [TEST-PLAN-0002](../testing/TEST-PLAN-0002-trigger-decoder-and-timing-validation.md). Carry unknown mechanical dimensions as unresolved inputs. Apply the same geometry, history, recompute and STEP checks. Hardware fit, fabrication release and ignition validation require the existing review and test evidence.

## Private CAD storage and reporting

**Status: Proposal.** Use access-controlled local storage outside the public worktree for source archives, native CAD and linked resources, STEP, screenshots and unredacted logs. Use the existing restricted source storage for retained copies. Gate any permanent or networked Git pilot on separate approval. Keep general pilot fixtures unversioned and use the explicitly approved temporary repository for the local Git tests. Confirm how MitCad stores linked resources before adopting its versioning. Keep engineering decisions and sanitized results in the existing GitHub documentation. Reference private evidence by stable artifact ID, approved revision label and verification outcome. Use an offline local CLI or test harness for confidential model data until the permitted data flows are agreed. A local MCP listener can still return model data to its client. [Existing project source storage](../references/drive-source-files.md), [tagged MCP guide](https://github.com/mitcad/Mitcad/blob/v0.78.0/docs/mcp.md#live-tools)

## Linux pilot results

**Status: Confirmed.** The app and Codex ran as the local user within a Bubblewrap filesystem and PID namespace, with separate home and XDG directories, a clean launch environment and a private network namespace with no external interface or route. The host project, host home contents and session services were outside the pilot filesystem view. The isolated Codex process discovered only the configured MitCad pilot server. The real Codex/Fusion configuration was outside the test and the pilot made no request to Fusion.

| Test | Result on 2026-12-01 |
| --- | --- |
| Headless MCP read | Negotiated MCP `2025-11-25` over stdio. Open, list, parameter, body and timeline queries, reference lookup and close worked. The tagged synthetic model had nine matching parameter values, six successful timeline features and one body. The kernel reported `48403.451453 mm³` and returned a PNG in memory. |
| Headless MCP refusal | The server explicitly refused create, mutation, save, STEP export and render-to-file. It also refused absolute paths outside the workspace, paths containing `..` and a symlink to a valid synthetic file outside the workspace. Model queries, fixture and control-file hashes, directory paths and the symlink target matched before and after the attempts. |
| Headless catalog | The server advertised `document_create`, `document_open`, `document_list`, `document_close`, `model_query`, `model_command`, `document_save`, `model_export`, `model_reference` and `model_render`. Read-only enforcement was at call time. |
| Codex headless | Standalone Codex 0.172.0 exposed exactly the five configured headless tools through the local app-server. In an ephemeral thread it opened the synthetic model, queried its six-feature timeline and closed it over MCP. The test did not require a sign-in or a model turn. |
| Graphical launch | MitCad displayed the synthetic design in a separate Xephyr window on the active desktop, using software rendering. The app saw the nested display only. Private discovery returned one instance and the test selected it explicitly. |
| GUI MCP | The raw bridge advertised 16 tools. The stdio filter exposed only `document_list`, `model_query`, `model_reference` and `ui_state`. Direct filter tests refused document creation, model mutation, a UI command, save, STEP export and a resource read. Model and UI queries, fixture hashes and directory contents matched before and after the attempts. |
| Codex GUI | The local app-server exposed exactly the four filtered tools. In an ephemeral thread Codex listed the test document and queried its timeline through the explicitly selected GUI instance. |

The fixture SHA-256 was `36362d5edd14a0df0698d6eafed649db723a4af1d34c992a2868641f9458dc71`. [Pinned synthetic fixture](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/tools/cli/tests/v1_boss.mitcad)

The managed shell blocked TCP socket creation. The GUI pass used a local namespace with loopback enabled and no external network. The first Codex GUI attempt timed out when the bridge did not receive the private discovery path. Passing `MITCAD_MCP_DISCOVERY_DIR` explicitly in the temporary MCP environment resolved it. The bridge and filter were verified for this isolated synthetic pilot. Hardware-accelerated rendering and a direct Wayland launch remain **Status: Unverified**.

## Phase 1 functional CAD verification

**Status: Confirmed.** The Linux v0.78.0 AppImage hash was rechecked before running. The tests used synthetic workspaces, private process and network namespaces and isolated XDG state. The headless server used `AppRun cli mcp --workspace /pilot/models` with write support. The GUI ran in a nested Xephyr window and used `AppRun --mcp-folder /pilot/models` and `AppRun cli mcp --connect --instance ID`. The bridge used private loopback and an explicit discovery directory. Codex used an ephemeral thread and session-scoped MCP settings.

| Headless test | MCP operations and observed result |
| --- | --- |
| Parameters, constraints and regeneration | `model_command` with `add_parameter`, `sketch.create`, `sketch.add_rectangle`, `sketch.add_line`, `sketch.add_constraint`, `add_feature`, `set_parameter` and `recompute`. Changing `BlockLen` from 40 to 60 mm drove `BlockWidth = BlockLen / 2` from 20 to 30 mm and changed the 5 mm thick block from 4,000 to 9,000 mm³. `model_query` checked `evaluate`, `parameters`, `sketch`, `bodies` and `timeline`. A horizontal constraint moved the test line endpoints to the same height and reduced its degrees of freedom from four to three. The dimensioned profile was fully constrained. |
| Extrude, revolve, loft and sweep | `model_command` with `add_feature` and `def.type` set to `extrude`, `revolve`, `loft` or `sweep`. The 30 × 20 × 10 mm extrusion measured 6,000 mm³, the full revolve 4,712.388980 mm³, the ruled loft 3,665.191429 mm³ and the curved sweep 22,658.388236 mm³. Boundary dimensions matched the analytic fixtures. |
| Fillet, chamfer and shell | `add_feature` with `fillet` radius 2 mm, `chamfer` equal distance 2 mm or `shell` inward 2 mm with the top face removed. The resulting volumes were 5,991.415927, 5,980 and 2,672 mm³. All seven feature cases produced a single solid and successful timeline features. Independently decoded STL meshes were closed and consistently oriented. Independent Debian OCCT 7.8.1 accepted all seven BRep exports with `BRepCheck_Analyzer` and reproduced their analytic volumes within 0.0001 mm³. |
| Booleans | `add_feature` with `def.type: combine`, `keep_tools: false` and `operation: join\|cut\|intersect` on overlapping 10 mm cubes. The single-solid results measured 1,500, 500 and 500 mm³ with the expected bounding boxes. |
| Save, close and reopen | `document_save`, `document_close` and `document_open` preserved the 60 mm model's parameters, constraint, bodies, feature history and file hash. Closing after an unsaved change was refused. `document_close` with `discard: true` then reopening restored the saved state. Headless `document_save` returned a path and state. Live `document_save` returned `saved`. |
| STEP, STL and 3MF | `model_export` with `format: step\|stl\|3mf` on the calibration block. MitCad's STEP comparison with 1,178 samples per direction reported zero volume, bounding box and maximum surface deviation. A separate OCCT 7.8.1 STEP reader found one valid 30 × 20 × 10 mm solid with a 6,000 mm³ volume. Independent decoding of binary STL and 3MF found closed, oriented 12-triangle meshes of the same dimensions and volume. Overwriting an existing STL without explicit permission was refused and its hash stayed unchanged. |
| Dimensioned drawings | `model_command` with `add_drawing`, and `model_query` with `drawings` after saving and reopening. `model_export` with `drawing: {drawing: "Workshop sheet"}` produced PDF and SVG. The A3 first-angle drawing retained four views, seven dimensions and an Ø6 through-hole at X15/Y10 with a matching hole-table row. A separate third-angle sheet for the plain block had six dimensions. Visual inspection found the two PDF sheets legible and unclipped. |
| Errors and recovery | An array adding the same parameter twice rolled back its first entry. A disjoint cut or intersection could return `isError` with `applied: true` and insert a failed timeline feature. The cut blocked export until `undo` restored the geometry and history. Treat either `isError` or a populated `failed_features` as a failed operation, then query the current timeline before continuing. |

**Status: Confirmed.** The live MCP catalog supported `document_new`, `model_command`, `model_query`, `ui_state`, `document_save`, `document_open` and `model_export` in the checks. The GUI created a synthetic 6,000 mm³ solid, undid and redid the feature, saved and reopened the native design, and exported STEP. Invalid commands and file paths outside the authorized GUI folder were refused. Through the temporary Codex MCP entry, `model_command` added a second 1,000 mm³ solid and `document_save` saved it. The live catalog lacks the headless `document_close` tool. The broad feature and drawing suite ran headless. [Pinned MCP guide](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/mcp.md), [pinned model commands](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/core/model-api/src/commands.md)

**Status: Unverified.** Production tolerancing, GD&T, production drawing templates and rendering with hardware acceleration were outside the exercised cases.

## Phase 2 Windows preparation and portability

**Status: Confirmed.** On the Linux test host, the EXE's pinned length and SHA-256 and both Ed25519 statements passed a fresh verification. The handoff archive contains the EXE, signed manifest, pinned public key, verification and portability scripts, and two synthetic models. Its SHA-256 is `9582531afd1fa6048a692aa059dc4778cde887b34a68e8faea72df1d62b1f0c8`. The existing Fusion access is excluded from the pilot. An independent isolated Windows session and transfer route are still needed. Transfer, Windows signature verification, Windows script execution and installation scope are **Status: Unverified**.

**Status: Confirmed.** The Linux portability fixture contains `Assembly.mitcad` and `parts/Block.mitcad`. Its ZIP SHA-256 is `aa064941476e2ca888643a7d378bfd85be9627fdc859502e07634718785bff0a`. Native `cli run` with `insert_component`, `link:true` and `path:"parts/Block.mitcad"` saved a relative link. The copied assembly opened from a different root with body volumes of 125 and 9,000 mm³. Changing `BlockLen` from 60 to 80 mm via `cli run` with `set_parameter` preserved the Sketch → Extrude history and changed the source to 80 × 40 × 5 mm. A fresh `cli info Assembly.mitcad --json` then returned the linked volume of 16,000 mm³. Native `update_links` and save persisted the updated assembly.

**Status: Confirmed.** Headless MCP `document_open` returned the geometry cached in the saved assembly and rejected `model_command` calls to `insert_component` and `update_links` as file I/O. With the linked source removed, `cli info` and MCP still opened the updated assembly with cached geometry and no failed feature in the exercised case. Require the linked file to exist and verify its version or hash before accepting a linked design. Repeat the relocation, edit, refresh, missing-file and reopen cases in the isolated Windows environment. [Pinned MCP guide](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/mcp.md), [pinned model commands](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/core/model-api/src/commands.md)

## Phase 3 shared workflow preparation and local tests

| Area | Result and boundary |
| --- | --- |
| Saved checkpoints | **Status: Confirmed.** In an isolated synthetic GUI, `document_save` saved two revision-named copies separately from the active model. The JSON index recorded each UTC timestamp, SHA-256 and body volumes. A reader downloaded both copies and verified the hashes while the writer continued. The first copy kept its original hash after publication of the second. |
| Live GUI preview | **Status: Confirmed.** In the same private network namespace, `ui_screenshot` supplied PNGs from the nested test window. A loopback-only read-only HTTP prototype and a polling client delivered both frames while the model changed. The two observed delays were 0.285 s and 0.328 s from atomic publication. GET and HEAD exposed only the preview and explicitly published checkpoints. Write methods and working-directory requests were rejected. Viewing this stream from the Windows test host is **Status: Unverified**. |
| SMB | **Status: Confirmed.** An isolated Debian Samba 4.22.11 `testparm` check accepted a loopback-only sample. The simulated authorized host passed the access check and the control host failed it. The parser confirmed SMB 3, required encryption, a dedicated reader, no guest or write list, and disabled symlink following. No Samba daemon was started. Live access, backing ACL enforcement, negotiated encryption and actual SMB write denials remain **Status: Unverified**. |
| Automatic Git commits | **Status: Confirmed.** `AppRun cli project create /pilot/repo --author … --json` created a disposable repository with no remote. In the isolated GUI, `model_command` changed `BlockLen` to 70 mm then 80 mm, and an ordinary `document_save {document}` created one local commit per changed save. Repeating an unchanged save created none. Saving an unversioned control changed the model file only. |
| Git history and restore | **Status: Confirmed.** `AppRun cli version show <design> <version> --json` opened a historical revision without modifying HEAD, the index or the working file. `AppRun cli version restore <design> <version> --author … --json` then added a new commit. The resulting Git blob and file hash matched the selected saved version exactly, and the 70 × 35 × 5 mm geometry, 12,250 mm³ volume and Sketch → Extrude history were restored. The four-commit test repository ended clean with no remote or tracking refs. |

**Status: Proposal.** For a future approved shared pilot, publish frozen copies to a separate directory using a publisher account. Give the observer read and traverse permissions only. Keep the active models, `.git`, home directories and raw logs outside the share. Use a single authorized client on an approved network with SMB 3 encryption. From the Windows test host, verify the reader identity, SMB dialect and encryption, then list, copy and hash a synthetic checkpoint. Check denied create, overwrite, rename and delete against disposable targets and verify unchanged server hashes. For a live preview, use an authenticated read-only transport to the published images and checkpoint index and keep the MCP bridge and desktop control separate. [Debian Samba configuration](https://manpages.debian.org/trixie/samba-common-bin/smb.conf.5.en.html), [Windows SMB connection details](https://learn.microsoft.com/en-us/powershell/module/smbshare/get-smbconnection)

**Status: Proposal.** For a future approved private CAD repository, use one local working copy per operating system, one editor per design and an explicit handover at a verified revision. Include relative references and tracked geometry resources and test completeness before checking out the model on the second host. Keep automatic sends disabled until transport and conflict handling are approved. Preserve both conflicting native files, record their base and hashes, choose the authoritative version, reapply the other intended edit and rerun the model checks. Exercise simultaneous edits, stale locks, disconnected saves, rollback and a clean checkout on both systems with synthetic data before adding commercial files. [Pinned Git implementation](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/core/vcs/src/lib.rs#L2-L44), [pinned Cloud project and conflict workflow](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/docs/user-guide.md#L16938-L17227)

## Phase 4 provenance and permanent integration criteria

**Status: Confirmed.** The signed Linux AppImage contained ELF build IDs `fd9964f703d6bd95c27e452408f01d3042503956` for `mitcad` and `9c6ad9c0b56b20a62e7933600ab1eb104b23ce6b` for `mitcad-cli`. Both report GCC 13.3.0 and rustc 1.99.0 in their ELF compiler comments. The Rust version agrees with the public tag's toolchain pin. Targeted string checks of those executables found no examined rc2 commit, tag commit or release-candidate path marker. The tagged packaging script builds the final AppImage from installed and bundled contents, and the published application version supplies the semantic version. [Pinned Rust toolchain](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/rust-toolchain.toml), [pinned AppImage packaging](https://github.com/mitcad/Mitcad/blob/6aedd22ba5d8c5356930aebc26690010764bb711/packaging/linux/make-appimage.sh)

**Status: Confirmed.** The public tag target has tree `ea1977c93242ae43e3f6156e93c33a4f9be63c54` and the public v0.77.0 snapshot as its single parent. Anonymous GitHub checks returned no public `release/0.78.0` branch, corresponding workflow runs, accessible rc2 patch or digest attestation. The public asset API returned the pinned AppImage digest and size. The observed ELF IDs and toolchain identify aspects of the executable builds. Mapping them to the reported rc2 tree remains **Status: Unverified**. Resolving the gap requires the full rc2 commit or a hash-pinned source archive, exact build inputs and a signed digest-linked attestation or a matching independent rebuild. [Git commit and tree](https://api.github.com/repos/mitcad/Mitcad/git/commits/6aedd22ba5d8c5356930aebc26690010764bb711), [public workflow run query](https://api.github.com/repos/mitcad/Mitcad/actions/runs?branch=release%2F0.78.0), [Linux release asset metadata](https://api.github.com/repos/mitcad/Mitcad/releases/assets/812163921)

**Status: Proposal.** Use these acceptance criteria before any permanent integration.

| Criterion | Required evidence |
| --- | --- |
| Release identity and provenance | Retain verified asset and manifest digests, signing-key provenance and the reported build revision. Obtain the rc2 source or a verifiable source-to-artifact mapping and compare it with the public tag. Record any explicit owner decision on unresolved provenance before deployment. |
| Installation and isolation | Verify user-local installation on both hosts. After transfer, recheck Windows size, SHA-256, both Ed25519 signatures and the recorded `NotSigned` Authenticode status. Confirm isolation from production CAD files, GitHub and Fusion credentials, and unapproved network flows. Keep update checks and optional components explicit in the deployment and rollback plan. |
| Least-privilege MCP | Default to documented read-only tools. Keep the raw GUI bridge private. Scope the client's tool allowlist, write approval, paths, instance and lifetime to a specified synthetic or approved working copy. Verify refusal of out-of-scope paths and calls and revocation when the session stops. Treat `isError` and `failed_features` as stop conditions until the timeline is reviewed and recovered. Expose sanitized command evidence only. |
| Model portability and integrity | Pass the same edit, recompute, save, reopen, body validity, dimensions, volume and export checks on both systems. Verify external file presence and pinned hashes separately from cached assembly geometry, and round-trip a Windows-edited synthetic model back to Linux. Review production drawing requirements separately. |
| Shared observation and versioning | After separate approval for a synthetic share, verify actual SMB reads and write denials from the Windows test host before sharing project work. Verify that a Windows observer can watch approved frames without controlling the writer. Demonstrate private Git history, dependency closure, conflict preservation, handover, backup and a verified restore on both hosts. |
| Rollback and Fusion continuity | Demonstrate that isolated settings, viewer endpoints and temporary state can be withdrawn independently. Preserve the existing Fusion process and configuration. Require separate owner authorization for any permanent Codex entry, real design access, transport activation or project repository write. |

## Open verification results

**Status: Confirmed.** Upstream issue reports describe incomplete Fusion feature conversion with matching final solid volume on the v0.78.0 Linux AppImage, and an orientation mismatch on an `.f3d` import for which the reported version is unspecified. Reproduction on the project adapter is **Status: Unverified**. [Feature conversion report](https://github.com/mitcad/Mitcad/issues/930), [orientation report](https://github.com/mitcad/Mitcad/issues/932)

**Status: Unverified.** At the initial pilot closeout, the upstream rc2 source mapping, isolated Windows installation, live SMB, remote GUI observation, cross-device Git and tests on project CAD were unresolved. Later observations are dated below.

## 9–14 December continuation

**Status: Confirmed.** The 9 December archival work retained the earlier CAD
integration patch and indexed the evidence by file hash, origin, size and
source time where available. The recovered patch passed all eight manifest
tests. A probe found that the validator could accept a nonexistent source
path and an unresolved evidence citation on a passing check. Treat its
result as a metadata-structure check. The original patch and raw evidence
remain in restricted storage.

### CAD Engineering Skill and 9 December evidence

**Status: Confirmed.** The project CAD Engineering Skill incorporates claim scope, source provenance and review labels from the [pinned Engineering Evidence draft](https://github.com/servermannen/XJ900S-OEM-Plus/blob/5c4b924d0b38053e921dde782f98d090bb2f8363/skills/xj900s-engineering-evidence/SKILL.md). Its workflow covers parametric intent, checkpoints, mutations that report errors after applying, reference hashes, independent geometry, STEP and Git review. The deliverable is versionable skill source in the project.

**Status: Confirmed.** Archived evidence from the 9 December inventory records Codex CLI 0.175.0 and MitCad CLI 0.78.0. The ephemeral headless Codex test exposed five allowlisted tools and queried the synthetic file. The isolated GUI test exposed four allowlisted tools, refused five write or UI calls and a resource read, and observed unchanged state and hashes. The force-rebuild probe recorded two features rebuilt with `recompute all=true` versus zero on ordinary recompute before and after. Parameters, timeline, bodies and the source file hash were unchanged. Private archive records include `headless-summary.log`, `gui-summary.log` and `rebuild/summary.log` under the 9 December pilot directory.

### Reusable verifier results

**Status: Confirmed.** The local CAD verification runner was exercised on the pinned MitCad v0.78.0 release with isolated synthetic inputs and a separate Debian OCCT 7.8.1 reader. All 14 Python regression tests passed. The runner wrote structured JSON reports with the plan and model digests, checkpoint, history and geometry read-back, operation outcomes, regeneration counts, independent export results and recovery status. Write runs used unversioned workspaces outside the repository. The checks found no Git metadata in the run outputs.

| Synthetic check | Observed result |
| --- | --- |
| Parametric change | A 60 × 30 × 5 mm block at 9,000 mm³ became 80 × 40 × 5 mm at 16,000 mm³. Full recompute rebuilt both features. The saved model reopened with the same verified parameters and history. Separate B-rep and STEP reads agreed on the body count, dimensions and volume. |
| Failed applied cut | The disjoint cut returned `isError: true`, `applied: true` and failed feature `F3`. The runner captured the failed timeline, reopened a copy of the pre-write checkpoint and verified its SHA-256, history and geometry with a fresh process and independent B-rep and STEP reads. The edit failed and recovery passed. |
| Stale linked geometry | An explicit native refresh updated a direct link beyond the embedded 9,000 mm³ cache to the hash-pinned 16,000 mm³ source. The reopened assembly had two solids and 16,125 mm³ in both independent readers. Expecting the old cached volume caused verification to fail with the same correct source hash. |
| Missing or changed link | A missing source and a source with a mismatched SHA-256 both stopped the run before MitCad was started. |

**Status: Unverified.** This runner's refresh coverage is direct linked native v1/v2 fixtures. Nested refreshes and native resource-backed formats are blocked. Independent checks in the exercised cases establish topology validity, measured extents, solid count and volume. Feature-specific shape equivalence, manufacturing suitability and technical review require their own evidence.

### Windows handoff and read-only access

**Status: Accepted.** On 10 December the owner accepted the CAD Engineering
Skill, verifier, 18 unit tests and four local acceptance cases. The owner
approved offline transfer of the verified synthetic package via removable
media and directed a pause in general development during the Windows pilot.

**Status: Confirmed.** A locally generated synthetic return passed the
receiver's independent checks. The archived Windows test bundle and the
two staged synthetic checkpoints matched their recorded hashes. The local
rehearsal verified write denials and tool filtering. The reviewed 19-file
integration was applied in a separate worktree based on `d6228b8`, where
all 18 Python unit tests passed.

**Status: Confirmed.** On 13 December the operator reported encrypted SMB
3.1.1 access and independently checked all eight published file hashes.
The read-only client was denied file creation, overwrite, rename and
deletion. The Linux host corroborated the connected Windows source. The
operator reported that access without supplied credentials was refused.
Independent server attribution of that refusal remains
**Status: Unverified**. The owner rechecked the eight hashes and stopped
the transient share on 14 December.

**Status: Unverified.** Windows MitCad installation was reported paused at
elevation and no actual Windows MitCad return ZIP was recorded in this
pilot. A local synthetic return and a read-only share check cover different
tests. Cross-device MitCad and Git behaviour still require their own evidence.

### Fusion discovery and version record

**Status: Confirmed.** The December 10 handoff reported the saved intake
adapter version as 18 on the Fusion host. After separate connection checks,
read-only Fusion MCP discovery initialized and found *Throttlebody adapters*
in the project's recent-document inventory on 13 December. The discovery
response supplied identity and project metadata without a saved revision.

**Status: Confirmed.** The recovered Windows restoration and export report,
saved-version metadata and frozen manifest supply the revision-to-hash
linkage for the separate 10 December F3D and STEP exports. All five listed
items match the frozen manifest.

**Status: Unverified.** The later migration inputs have different hashes
from the frozen exports. Their exact saved Fusion revision remains open.
The separate export identities are recorded in the
[intake CAD evidence](evidence/RESEARCH-0006-intake-cad-history.md#fusion-reference-and-export-identity).

## 21–22 December migration and targeted recovery

**Status: Confirmed.** The separately authorized real-file migration used
MitCad CLI 0.78.0. Four XJ900S designs regenerated 309 active features.
A separate Cardo/LS2 design regenerated 33, for 342 across five designs.
The intake import regenerated 86 active features with seven stored-body
fallbacks. The 22 December MitCad 0.91.0 re-import retained four Shell
fallbacks. A subsequent P4 trial recovered a native Shell at nominal
settings, but the original post-join passage cut stopped that restoration.
See the [migration and recovery chronology](evidence/RESEARCH-0006-intake-cad-history.md#cad-verification-chronology)
for file identity, model scope and retained evidence. The
[CKP migration companion](evidence/RESEARCH-0003-ckp-mitcad-migration.md)
records the diameter and B/C imports, which regenerated 6 and 14 active
features respectively. Both remain PARTIAL. The companion records the
visible STEP and hidden stored-body evidence and the unresolved Fusion
revision linkage separately.

**Status: Accepted.** Concept D was archived on 22 December by owner
instruction and excluded from continued CAD development or incorporation.

## 25–27 December native four-runner recovery and P3 evaluation

**Status: Confirmed.** The retained MitCad 0.91.0 checkpoint reopened and
force-regenerated 86 active features at nominal settings. It retained 226
original expressions and values plus two new clock-angle bindings. The
assembly had four separate valid runner solids and zero static feature
fallbacks. The retained Shell model completed **8 of 29** single-input edit
trials with four valid runners. Shell offset failures and invalid shapes
blocked the other trials.

**Status: Confirmed.** The separate P3 dual-loft experiment completed
**16 of 29** full-model edit trials, but changed the outer geometry, the
flange junction and the wall profile. At a matched interior point, the
experiment measured 1.402 mm versus approximately 3.000 mm in the reference
STEP. The experiment preserved the recovered checkpoint byte for byte.

**Status: Accepted.** The owner retained the recovered Shell construction
and rejected the dual loft. The December 27 review identified no later
result that supersedes the retained Shell checkpoint.

**Status: Unverified.** The recovered model and both Fusion representations
differ in sampled geometry and topology. No equivalence tolerance is
established. Regeneration and the limited trials establish only the stated
CAD outcomes. The intake design remains unaccepted and is subject to
[RESEARCH-0006](RESEARCH-0006-intake-and-throttle-body-interface.md).

**Review: Technical Review Required**

**NOT FOR MANUFACTURE OR ENGINE OPERATION**

[Research register](README.md) | [Documentation index](../INDEX.md)

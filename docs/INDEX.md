# Documentation Index

**Purpose:** Provide navigation for the XJ900S OEM+ project documentation.

## Project documentation

- [Project source files in Google Drive](references/drive-source-files.md)
- [System requirements](requirements/system-requirements.md)
- [FDS-02 Fuel Delivery System Requirements (Rev. 0.3)](requirements/fuel-delivery-system-requirements.md)
- [First-start DBW requirements (Draft / Proposal)](requirements/dbw-first-start-requirements.md)
- [System architecture](architecture/system-architecture.md)
- [Decisions](decisions/README.md)
- [ADR-0004: Project Priority Order](decisions/ADR-0004-project-priority-order.md)
- [Research](research/README.md)
- [Components](components/README.md)
- [Purchased / on-hand component inventory](components/PURCHASED-ON-HAND-INVENTORY.md)
- [Implementation roadmap](implementation/roadmap.md)
- [Test strategy](testing/test-strategy.md)
- [Documentation templates](templates/README.md)

## Current EFI and charging records

- [Level 1 I/O and trigger requirements](research/RESEARCH-0002-level-1-io-and-trigger-requirements.md)
- [Trigger and synchronization strategy](research/RESEARCH-0003-trigger-and-synchronization-strategy.md)
  - [CKP mechanical evidence and Step A](research/evidence/RESEARCH-0003-xj900s-ckp-mechanical-evidence.md)
  - [CKP MitCad migration evidence](research/evidence/RESEARCH-0003-ckp-mitcad-migration.md)
- [RESEARCH-0004: rusEFI dual-bank short-term fuel trim](research/RESEARCH-0004-rusefi-dual-bank-stft.md)
- [COMP-0005: Owner-reported 2022 MT-10 throttle-body assembly](components/COMP-0005-2022-mt10-throttle-body-assembly.md)
- [COMP-0010: Owner-observed B5Y-marked module candidate](components/COMP-0010-owner-observed-b5y-marked-module-candidate.md)
- [COMP-0011: Yamaha 1WS-82380-00-00 pressure-sensor candidate](components/COMP-0011-yamaha-1ws-82380-00-00-pressure-sensor-candidate.md)
- [RESEARCH-0006: XJ900S to MT-10 Intake and Throttle-Body Interface](research/RESEARCH-0006-intake-and-throttle-body-interface.md)
- [RESEARCH-0014: MitCad pilot and installation plan](research/RESEARCH-0014-mitcad-pilot.md)
- [RESEARCH-0015: rusEFI MCP integration and staged diagnostic pilot](research/RESEARCH-0015-rusefi-mcp-integration.md)
- [RESEARCH-0016: Fuel system and supply](research/RESEARCH-0016-fuel-system-and-supply.md)
- [RESEARCH-0007: Super uaEFI Stage 1 hardware feasibility](research/RESEARCH-0007-super-uaefi-stage1-hardware-feasibility.md)
  - [Delivered-unit and firmware evidence](research/evidence/RESEARCH-0007-delivered-unit-and-firmware-evidence.md)
  - [Engine-management sensor evidence](research/evidence/RESEARCH-0007-engine-management-sensor-evidence.md)
- [RESEARCH-0009: Smart ignition coil candidate evaluation](research/RESEARCH-0009-smart-ignition-coil-candidate-evaluation.md)
- [1997-on electrical baseline, donor evidence and interface gaps](research/RESEARCH-0005-1997-on-electrical-baseline.md)
- [Original pickup characterization plan](testing/TEST-PLAN-0001-original-pickup-characterization.md)
- [Trigger decoder and timing validation plan](testing/TEST-PLAN-0002-trigger-decoder-and-timing-validation.md)
- [TEST-PLAN-0004: Staged rusEFI MCP pilot verification](testing/TEST-PLAN-0004-rusefi-mcp-staged-pilot.md)
- [ADR-0003: Retain Original Field-Regulated Charging Architecture](decisions/ADR-0003-retain-original-field-regulated-charging-architecture.md)

## Current lighting and body-control records

- [RESEARCH-0012: XJ900S LED turn-indicator and flasher integration](research/RESEARCH-0012-led-turn-indicator-flasher-integration.md)

- [RESEARCH-0017: Level 2 body control and instrumentation architecture](research/RESEARCH-0017-level-2-body-control-and-instrumentation-architecture.md)

## Current chassis and brake records

- [RESEARCH-0013: XJ900S handlebar, switchgear and bar-end integration](research/RESEARCH-0013-handlebar-switchgear-bar-end-integration.md)
- [COMP-0001: MT-07 front brake master cylinder and lever](components/COMP-0001-2022-mt07-front-brake-master-cylinder.md)
- [COMP-0009: R1 Blue Spot front brake calipers](components/COMP-0009-r1-blue-spot-front-brake-calipers.md)
- [RESEARCH-0008: Front brake system integration](research/RESEARCH-0008-front-brake-system-integration.md)
- [RESEARCH-0010: XJ900S front-fork upgrade and pre-installation verification](research/RESEARCH-0010-front-fork-upgrade-pre-installation-verification.md)
- [RESEARCH-0011: XJ900S rear-brake caliper candidate evaluation](research/RESEARCH-0011-rear-brake-caliper-candidate-evaluation.md)
- [RESEARCH-0008 brake evidence companion](research/evidence/RESEARCH-0008-front-brake-system-evidence.md)
- [TEST-PLAN-0003: Front brake system validation](testing/TEST-PLAN-0003-front-brake-system-validation.md)
- [TEST-PLAN-0006: Rear brake system validation](testing/TEST-PLAN-0006-rear-brake-system-validation.md)

## Documentation conventions

Use the labels defined in [AGENTS.md](../AGENTS.md): `Document status` records
document maturity, `Status` records information confidence, and `Review`
records technical review separately for safety-critical claims.

Templates are indexed in [Documentation templates](templates/README.md),
including the reusable [connector identification
template](templates/connector-identification-template.md) for connector,
terminal, locking, depinning, crimping, and compatibility evidence.

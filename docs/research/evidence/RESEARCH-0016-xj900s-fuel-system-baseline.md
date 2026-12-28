# RESEARCH-0016 evidence — XJ900S original fuel-system baseline

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR FABRICATION, FUEL SYSTEM PRESSURIZATION OR ENGINE OPERATION.**

This companion distinguishes Yamaha reference documentation, the secondary
1997-on wiring scan, market-specific catalogue entries and the owner-reported
configuration of `XJ900S-01`. The project records a 1997 XJ900S in the 4KM family.
Exact production-code and market matching for the installed fuel system is
Unverified.

## Primary and secondary source register

| ID | Source and applicability | Provenance and SHA-256 |
| --- | --- | --- |
| XJ-FUEL-SRC-001 | Yamaha *XJ900S(G) '95 Service Manual*, `4KM-28197-20`, XJ900S 4KM1. [Project copy](https://drive.google.com/file/d/1CuA2ohoYdb2L09hYATOlSnM1i05vPWjo/view) | Original project name `manualxj900s.pdf`, 34,031,046 bytes. Project cache, New Volume, local Downloads and Drive SHA-256 match. Transferred 2026-09-23. `2013016646b61a865bcc0e0bb2fab443abf4755d17741461b9f6f30b8c3717b4` |
| XJ-FUEL-SRC-002 | Three images of a diagram marked `XJ900S 1997-on` and `8•24 Electrical system`. Secondary manual scan referred to as Haynes in project history. Exact edition, publisher attribution and market/production-code applicability remain Unverified. [Project copy](https://drive.google.com/file/d/1VkbjNyyK2TAcF1Q3lAcFMadl0zYO7P4b/view) | Original project filename `Skannat dokument.pdf`, 9,756,212 bytes, transferred 2026-09-23. Drive filename `Yamaha-XJ900S-1997-Elschema-3-sidor--Skannat-dokument.pdf`. Project cache, New Volume and Drive SHA-256 match. `0629ab5f0ba8acf4c5aced6a0eadbc9dfe018cae306b57a492123227720b9323` |
| XJ-FUEL-SRC-003 | 1997 Yamaha parts listings reproduced by dealers. [German 4KM5 tank fiche](https://www.cmsnl.com/yamaha-xj900s-1997-4km5-germany-274km-332g1_model38935/partslist/0029.html), [1997 4KM5 catalogue entry](https://www.bike-parts-yam.com/yamaha-motorcycle/900-MOTO/1997/DIVERSION/XJ900S/CATALOGUE/50_4985-4985/BPREFACE/0/30363), [1997 Electrical 1 fiche](https://www.bike-parts-yam.com/yamaha-motorcycle/900-MOTO/1997/DIVERSION/XJ900S/ELECTRICAL-1/50_4985-4985/B47/0/30363), [Australian cock listing](https://shop.yamahacity.com.au/part/yamaha/4KM2450020) | Web lookup on 2026-12-28. Catalogue applications and replacement references are market-specific. No immutable file digest retained. |
| XJ-FUEL-SRC-004 | Yamaha XJ900S '98 parts catalogue for 4KM7/4KM8 and XJ900SK 4PS4. [Fuel tank fig. 28](https://www.recambios-motos.com/yamaha/pdf/XJ900S%20DIVERSION%201998.pdf#page=48), [Electrical 1 fig. 48](https://www.recambios-motos.com/yamaha/pdf/XJ900S%20DIVERSION%201998.pdf#page=74) | Manufacturer catalogue on a third-party host, reviewed 2026-12-28. Adjacent-year comparator. No file digest retained. |
| XJ-FUEL-OBS-001 | Owner reported an **ON/OFF fuel tap with one hose connection** on the project motorcycle. | Retained owner observation supplied for this reconciliation. Original observation date, photo and physical marking were not supplied. |

A vehicle-matched 1997 Yamaha fuel-system service manual or supplement remains
missing. XJ-FUEL-SRC-002 supplies the missing source locator for
[RESEARCH-0005](../RESEARCH-0005-1997-on-electrical-baseline.md) (`ELEC-SRC-002`).
The filename does not establish Yamaha authorship.

## 1995 service reference

**Status: Confirmed** for the 1995 4KM1 documentation.

- Printed 2-1 lists 24 L tank capacity and 5 L reserve. Those figures do not
  establish a selectable reserve position or usable EFI pickup volume.
- Printed 3-3 shows tank service access, a cock with an OFF position and the
  fuel hose and sender coupler as distinct connections. The chapter 2 fuel
  gauge table gives 4–10 Ω full and 90–100 Ω empty at 20 °C.
- Printed 7-53–7-54 show a carburetion-era pump circuit with a fuel-pump relay,
  engine-stop switch and ignition-unit pump control. Printed 8-1 identifies
  the filter, strainer, tank drain and rollover/breather hoses as separate
  troubleshooting items.

## 1997-on electrical scan and parts catalogues

**Status: Confirmed** for source content. Installed application is Unverified.

- Printed 8•24 shows the pump relay within a relay assembly, its internal
  relationship to the starting cut-off circuit and a separate fuel-level
  sensor. RESEARCH-0005 `ELB-05/06` and `SCH-012`–`SCH-016` record the
  Red/Black path, Blue/Red link to ignition control, Blue/Black relay-to-pump
  path, Black earth and the internal link. The Blue/Black occurrence at the
  ignition unit remains separately recorded as `SCH-004`. The scan does
  not establish installed terminal numbering, continuity, polarity, contact
  and fuse capacity, or prime/crank/run/post-stall behavior.
- The German 1997 4KM5 fiche shows an external `4KM-13907-00` pump, filter,
  lines and mounting parts. `4KM-13907-01` is listed as a retailer-reported
  replacement. The 1997 electrical fiche lists sender `4KM-85752-00`, service
  listing `4KM-85752-11`, sender gasket `5G3-85753-00` and relay assembly
  `4KM-81950-00`. The Australian 1997 listing associates cock
  `4KM-24500-20` with its fiche application. These listings do not identify
  the components installed on `XJ900S-01`.
- The adjacent 1998 catalogue shows an external pump, inline filter and
  separately catalogued sender on its stated variants. Catalogue drawings
  establish parts relationships. Tank opening dimensions, attachment geometry
  and clearances require separate evidence.

## Actual motorcycle and unresolved interfaces

**Status: Unverified** beyond the scope of the owner observation. The reported
ON/OFF markings and one hose connection do not establish the tap's OEM
identity, construction, restriction, flow capacity or EFI suitability.
Installed inlet/outlet routing, separate vent and drain paths, pickup depth
and usable fuel at low level and under motion remain open.

Record sender opening and fastener geometry, seal land and material, inner
depth and obstructions, sender sweep and gauge behavior once evidence is
available. Establish markings and actual paths for the pump, filter, relay,
fuses, wiring, grounds and hoses. Service access needs tank, airbox and frame
clearances, connector access and the extraction envelope. The recovered
historical image estimates are retained in the
[primary record](../RESEARCH-0016-fuel-system-and-supply.md#research-chronology-and-recovered-history).

For installed electrical connectors, housing family and exact mate, terminals
and cavity orientation, locks and retainers, seals, depinning and crimp or
replacement data remain unknown. Conductor colour and schematic symbols do
not establish connector identity. Apply the
[connector evidence template](../../templates/connector-identification-template.md).
Original carburetor-system behavior remains separate from the proposed Level 1
EFI interface.

[Fuel system research](../RESEARCH-0016-fuel-system-and-supply.md) ·
[Research index](../README.md) · [Documentation index](../../INDEX.md)
